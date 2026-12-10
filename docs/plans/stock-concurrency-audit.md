# Auditoria de concorrência e integridade do estoque

**Escopo:** implementação atual de movimentos de estoque, exclusão lógica e ajuste de saldo; análise estática de código/testes e execução da suíte de concorrência/rollback.  
**Data:** 10/12/2026  
**Alterações de produção:** nenhuma (estratégia `PESSIMISTIC_WRITE` mantida; sem `@Version`, retry ou mudança de schema).  
**Alterações só de teste/documentação:** harness de `TransactionRollbackIntegrationTest` ajustado; cenários de isolamento efetivo e independência entre produtos acrescentados em `StockConcurrencyIntegrationTest`.

## Resumo executivo

A implementação escolhe corretamente o saldo no MySQL como fonte oficial e serializa operações concorrentes do mesmo produto com `SELECT ... FOR UPDATE` (`PESSIMISTIC_WRITE`). A leitura bloqueante, a validação do saldo, a atualização da entidade e a gravação do histórico ficam no mesmo fluxo transacional. Os testes existentes usam MySQL 8.4 real e cobrem disputas sobre o mesmo produto, além de rollback.

Não há evidência de que `@Version` seja necessário para a arquitetura atual. Adicioná-lo junto ao lock pessimista acrescentaria uma coluna e tratamento de conflito sem remover a espera que protege os movimentos.

**Validação empírica (10/12/2026, Docker Desktop + Testcontainers `mysql:8.4`):**

| Suite | Resultado |
|---|---|
| `StockConcurrencyIntegrationTest` (baseline pré-novos cenários) | **20/20** (BUILD SUCCESS) |
| `TransactionRollbackIntegrationTest` | **8/8** (BUILD SUCCESS; harness de teste ajustado) |
| `StockConcurrencyIntegrationTest` (isolamento + A/B + exclusão via `data_lock_waits`) | **24/24** (BUILD SUCCESS) |

O harness de rollback foi corrigido **apenas em teste**: `failAfterSavingMovement` deixou de usar `invocation.callRealMethod()` em `MovementsRepository.save` (método abstrato de interface Spring Data) e passou a persistir via `EntityManager.persist` + `flush` na mesma transação antes de lançar a falha simulada. Nenhuma classe de produção foi alterada por esse ajuste.

**Conclusão:** manter o pessimistic locking atual. Não implementar `@Version` nem outro mecanismo antes de medir contenção ou identificar escritores de saldo que contornem o serviço.

## Arquitetura atual de concorrência

### Caminho de uma movimentação

1. `MovementsController.postMovement` recebe o DTO com `@Valid`; `CreateMovementRequest` valida produto, tipo e quantidade positiva.
2. `StockMovementService.register` é `@Transactional` e obtém o produto ativo por `ProductRepository.findActiveByIdForUpdate`.
3. O método do repositório usa `@Lock(LockModeType.PESSIMISTIC_WRITE)` em uma consulta por `id` (`@Query`). O `id` é a chave primária. O Hibernate/JPA traduz o lock pessimista para a forma de locking read do dialeto MySQL; o teste de exclusão concorrente também é evidência comportamental de que a chamada espera a transação que detém a linha.
4. `StockMovementService.apply` roda com `Propagation.MANDATORY`: exige que já haja transação, valida novamente produto/tipo/quantidade, calcula o saldo com a entidade bloqueada e lança `InsufficientStockException` antes de alterar ou persistir se uma saída exceder o saldo.
5. Para entrada, `Math.addExact` evita overflow silencioso. Em seguida, o serviço altera `Product.quantity` e chama `MovementsRepository.save`. O flush/commit persiste o saldo e o histórico na mesma transação.
6. O DTO de resposta usa o saldo calculado após a operação. O transaction interceptor confirma a transação ao sair do método ou reverte se uma exceção runtime escapar.

Referências no código: [StockMovementService.java](../../backend/src/main/java/com/stockFlow/stockflow_api/movements/StockMovementService.java#L44-L96), [ProductRepository.java](../../backend/src/main/java/com/stockFlow/stockflow_api/products/ProductRepository.java#L28-L31), [MovementsController.java](../../backend/src/main/java/com/stockFlow/stockflow_api/movements/MovementsController.java), [CreateMovementRequest.java](../../backend/src/main/java/com/stockFlow/stockflow_api/movements/dto/CreateMovementRequest.java).

### Outros caminhos que escrevem saldo

- `ProductService.updateProduct` inicia transação e carrega a linha ativa pelo mesmo método com lock. Um novo saldo é convertido em movimento de entrada/saída pelo `adjustStock`; não há gravação direta do saldo solicitado.
- `ProductService.deleteProduct` também obtém o lock antes de definir `deletedAt`. Isso coordena exclusão lógica com movimento e ajuste concorrentes.
- `ProductService.createProduct` cria a linha com saldo zero e, se houver saldo inicial, aplica uma entrada na mesma transação. A linha recém-inserida é propriedade da transação e ainda não está disponível para outras transações.
- No código de produção pesquisado, a alteração de quantidade está concentrada em `StockMovementService.apply`; a exceção é a atribuição de zero na criação. Isso é uma convenção arquitetural reforçada pelos chamadores, não uma restrição de visibilidade do setter da entidade.

Referências: [ProductService.java](../../backend/src/main/java/com/stockFlow/stockflow_api/products/ProductService.java#L49-L83), [ProductService.java](../../backend/src/main/java/com/stockFlow/stockflow_api/products/ProductService.java#L86-L156).

## Mecanismos já implementados

- `PESSIMISTIC_WRITE` na busca da linha do produto, com filtro de produto ativo.
- A busca bloqueante acontece dentro de uma transação de escrita para movimento, atualização e exclusão.
- `Propagation.MANDATORY` na operação interna `apply`, impedindo seu uso fora de uma transação Spring.
- Validação defensiva no serviço além das anotações do DTO: quantidade positiva e saldo suficiente.
- Restrições do schema: `products.quantity >= 0`, `stock_movements.quantity > 0`, tipo limitado a `ENTRY`/`EXIT` e FK para produto. [init.sql](../../database/init.sql#L17-L69)
- Redis não participa da decisão ou da escrita de estoque. A classe de integração deliberadamente aponta Redis para uma porta indisponível. [AbstractMySqlIntegrationTest.java](../../backend/src/test/java/com/stockFlow/stockflow_api/integration/AbstractMySqlIntegrationTest.java#L34-L57)
- Tratamento de saldo insuficiente como `409 Conflict`. Exceções de banco não classificadas seguem o handler genérico e resultam em `500`. [GlobalExceptionHandler.java](../../backend/src/main/java/com/stockFlow/stockflow_api/exception/GlobalExceptionHandler.java#L46-L58), [GlobalExceptionHandler.java](../../backend/src/main/java/com/stockFlow/stockflow_api/exception/GlobalExceptionHandler.java#L91-L112)

## Banco e isolamento transacional

O datasource está configurado para MySQL (`application.properties`), e a suíte de integração sobe `mysql:8.4` com o próprio `database/init.sql`. Não há `isolation` declarado em `@Transactional`, propriedade Spring de isolamento, nem ajuste de `transaction-isolation` no schema de teste. Portanto, Spring usa `Isolation.DEFAULT` e deixa o nível efetivo ao datasource/servidor.

No MySQL 8.4 com InnoDB, o padrão documentado é `REPEATABLE READ`. A busca `FOR UPDATE` é uma leitura bloqueante que lê/locka a versão atual da linha, em vez de decidir sobre uma cópia antiga de uma leitura consistente. Como a condição usa a PK `id`, espera-se lock no registro encontrado, e não uma varredura ampla. A consulta também verifica `deletedAt is null`; após esperar um commit de exclusão, os testes esperam que a movimentação encontre o estado atualizado e retorne produto inexistente.

O teste de integração `conexaoDoPool_expoeIsolamentoRepeatableRead_semOverrideNaAplicacao` lê `@@transaction_isolation` dentro de uma transação aberta pelo `PlatformTransactionManager` (mesmo pool da aplicação) e espera `REPEATABLE-READ`, **sem** alterar configuração Spring/MySQL. Isso documenta o isolamento efetivo do ambiente de teste; instalações de produção ainda podem divergir se o servidor for reconfigurado.

Referências: [application.properties](../../backend/src/main/resources/application.properties#L1-L14), [MySqlTestContainer.java](../../backend/src/test/java/com/stockFlow/stockflow_api/integration/support/MySqlTestContainer.java#L14-L27), [AbstractMySqlIntegrationTest.java](../../backend/src/test/java/com/stockFlow/stockflow_api/integration/AbstractMySqlIntegrationTest.java#L51-L69), [documentação MySQL — níveis de isolamento InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html), [documentação MySQL — locking reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html).

## Comportamento concorrente esperado

### Duas ou mais movimentações do mesmo produto

As transações disputam a mesma linha `products`. Uma obtém o lock primeiro; as demais esperam. Ao obterem a vez, validam o saldo atualizado e então registram o resultado. Logo, saídas concorrentes não devem consumir o mesmo saldo duas vezes. Se o saldo restante for insuficiente, a transação rejeita a saída sem alterar saldo nem histórico.

O teste da aplicação demonstra isso com 30 tarefas simultâneas: saídas unitárias contra saldo 10, saídas em quantidades que não dividem o saldo, mistura de entradas e saídas e mistura de `PUT quantity` com movimentos. Os asserts comparam saldo final, somas do histórico e quantidade de registros. As variantes de HTTP também verificam status `201`/`409`. **Execução confirmada: 20/20 em `StockConcurrencyIntegrationTest`.**

### Movimentações simultâneas de produtos diferentes

Cada consulta procura um produto pela PK e, em condições normais, as transações seguram locks exclusivos em linhas diferentes. InnoDB usa locks por linha e permite que sessões modifiquem registros distintos; portanto, a estratégia não serializa deliberadamente todos os produtos.

O cenário `produtoB_progrideEnquantoProdutoA_mantemLock` segura `FOR UPDATE` no produto A com latches (`lockHeld` / `releaseA`), executa movimentação no produto B e exige que B termine com a future de A ainda aberta — sincronização determinística, sem `Thread.sleep`.

Referência: [documentação MySQL — locking interno InnoDB](https://dev.mysql.com/doc/refman/8.4/en/internal-locking.html).

## Deadlocks e falhas transientes

Nos fluxos atuais de estoque, cada transação toma lock explícito em **um** produto e, depois, altera essa linha e grava uma movimentação vinculada. Não há transferência entre produtos ou loop que bloqueie vários produtos em ordens diferentes. Assim, o fluxo normal tem baixa oportunidade de formar ciclo de espera entre as linhas de produto; a disputa comum por um produto é espera serial, não deadlock.

Deadlocks não podem ser declarados impossíveis: InnoDB pode detectá-los em operações que envolvem índices/FKs ou operações concorrentes externas, e o risco aumenta se funcionalidades futuras bloquearem vários produtos ou tabelas em ordens inversas. A aplicação não mostra retry ou tratamento específico de deadlock/lock timeout; o handler genérico os apresentaria como `500`. O InnoDB, com detecção padrão habilitada, escolhe uma transação para rollback. Não há teste de deadlock induzido nem de comportamento de retry. Qualquer retry futuro deve repetir a transação inteira e ser limitado; uma política de repetição de POST também deve considerar idempotência.

Referências: [documentação MySQL — deadlocks InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html), [detecção de deadlocks](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlock-detection.html), [como minimizar e tratar deadlocks](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html).

## Atomicidade e rollback

`register` e os chamadores de `apply` relevantes são transacionais; `apply` exige transação já ativa. A alteração da entidade gerenciada e a inserção da movimentação participam da mesma unidade de trabalho JPA. Restrições de integridade e exceções runtime também fazem a transação falhar.

`TransactionRollbackIntegrationTest` injeta falha depois de persistir a movimentação e forçar flush do saldo (via `EntityManager` no harness de teste). Faz leitura dentro da transação para confirmar que o saldo já foi enviado ao MySQL e, após a falha, verifica que saldo e histórico voltam ao estado anterior. Cobre entrada, saída, API HTTP, criação com saldo inicial e ajuste via `PUT`. `ProductMovementFlowIntegrationTest` ainda verifica que `apply` fora de transação é rejeitado.

**Execução confirmada: 8/8.** O harness foi ajustado em teste para não chamar `callRealMethod()` no `save` da interface Spring Data.

Referências: [TransactionRollbackIntegrationTest.java](../../backend/src/test/java/com/stockFlow/stockflow_api/integration/TransactionRollbackIntegrationTest.java), [ProductMovementFlowIntegrationTest.java](../../backend/src/test/java/com/stockFlow/stockflow_api/integration/ProductMovementFlowIntegrationTest.java#L40-L52).

## Qualidade e cobertura dos testes existentes

### Pontos fortes

- Integração com MySQL 8.4 real, não H2, e validação JPA contra o DDL do projeto.
- 30 threads com latch de largada e coleta individual de sucesso/erro em `Concurrently`.
- Cenários repetidos (`@RepeatedTest`) para reduzir a chance de uma corrida passar acidentalmente.
- Cobertura de service e HTTP, saídas que esgotam saldo, saldo não divisível, entradas concorrentes, ajustes de saldo via `PUT`, exclusão simultânea e verificação matemática de saldo versus histórico.
- Cenário determinístico para exclusão versus saídas: a transação de exclusão mantém o lock enquanto as tarefas são lançadas; a chegada ao bloqueio é observada em `performance_schema.data_lock_waits` (products / PRIMARY / `LOCK_DATA` do produto) via `MySqlTestContainer.rootConnection`, sem `Thread.sleep` fixo; há também uma corrida real pela API.
- Testes de rollback após flush, com harness baseado em `EntityManager`.
- Assert do isolamento efetivo (`@@transaction_isolation`) e prova de progresso independente entre produtos distintos (latches, sem `sleep`).

### Limitações

- Não há cenário que provoque deadlock, lock wait timeout ou verifique apresentação/recuperação de erro transiente.
- A repetição de 2–3 vezes e 20–30 tarefas é boa regressão funcional, mas não é teste de carga.
- O assert de isolamento cobre o ambiente de teste/CI com MySQL 8.4 padrão; não substitui verificação operacional em cada instalação de produção.

Referências: [StockConcurrencyIntegrationTest.java](../../backend/src/test/java/com/stockFlow/stockflow_api/integration/StockConcurrencyIntegrationTest.java), [Concurrently.java](../../backend/src/test/java/com/stockFlow/stockflow_api/integration/support/Concurrently.java#L13-L79), [MySqlTestContainer.java](../../backend/src/test/java/com/stockFlow/stockflow_api/integration/support/MySqlTestContainer.java#L56-L80).

## `@Version` versus estratégia atual

| Critério | Pessimistic locking atual | Optimistic locking com `@Version` |
|---|---|---|
| Duas saídas disputando saldo | Serializa antes de ler/validar; cada operação avalia o saldo que ficou | Ambas podem ler a mesma versão; uma falha no update de versão e precisa repetir ou retornar conflito |
| Sem contenção | Faz lock de escrita mesmo se não houver concorrente; overhead pequeno e direto por linha | Evita lock de leitura antecipado, mas mantém update e detecção no commit |
| Alta contenção no mesmo SKU | Fila de espera previsível; o produto muito disputado vira gargalo natural | Pode gerar muitas falhas de versão/retries, trabalho desperdiçado e mais complexidade para recalcular suficiência |
| Segurança contra escritor que ignora o serviço | Lock é eficaz somente se o escritor também usar a mesma disciplina/transação | Detecta updates concorrentes feitos por caminhos JPA que carreguem e atualizem a versão; não protege writes SQL diretos que não atualizem `version` |
| Mudanças exigidas | Nenhuma coluna adicional | Coluna `version`, ajuste/validação do schema e tratamento de `OptimisticLockException`/retry ou conflito |

**Recomendação:** manter `PESSIMISTIC_WRITE`; não adicionar `@Version` nesta etapa.

## Cenários de teste adicionais

1. ~~**Produtos distintos progridem em paralelo**~~ — coberto por `produtoB_progrideEnquantoProdutoA_mantemLock`.
2. ~~**Isolamento real da conexão**~~ — coberto por `conexaoDoPool_expoeIsolamentoRepeatableRead_semOverrideNaAplicacao`.
3. ~~**Determinismo do lock (exclusão)**~~ — `exclusaoVsSaidas_deterministico_nenhumaSaidaEAceitaAposOCommitDaExclusao` aguarda `performance_schema.data_lock_waits` até as 8 saídas bloquearem.
4. **Deadlock e rollback integral:** só se o domínio introduzir locks multi-produto.
5. **Lock wait timeout:** contrato HTTP para erro transitório distinto de estoque insuficiente.
6. **Idempotência/retry:** apenas se houver política de retry de POST.

## Recomendações e decisão

1. Não trocar nem complementar os locks atuais com `@Version` agora.
2. Manter o padrão MySQL (`REPEATABLE READ`); o teste de integração documenta o valor efetivo sem forçar override na aplicação.
3. Só investir em deadlock/retry funcional se o domínio introduzir transações multi-produto ou se telemetria registrar deadlocks/timeouts.
4. Definir, antes de uma política de retry, a resposta HTTP de falhas transitórias e a estratégia de idempotência do endpoint de movimentação.

**Decisão final:** não há evidência de defeito que justifique adicionar mecanismo de concorrência agora. A estratégia pessimista é apropriada ao invariante e aos caminhos existentes; a suíte de concorrência/rollback e os cenários de isolamento, independência entre produtos e exclusão com espera observável em `data_lock_waits` foram validados empiricamente. Permanecem lacunas menores (falhas transitórias/deadlock).
