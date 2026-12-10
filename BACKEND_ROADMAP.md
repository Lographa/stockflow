# StockFlow — Backend Roadmap

## Objetivo

Construir um backend de gerenciamento de estoque com Java, Spring Boot, MySQL, Redis, Spring Security, JWT e Docker, praticando arquitetura, segurança, processamento assíncrono e escalabilidade horizontal.

## Stack planejada

- [x] Java 21
- [x] Spring Boot
- [x] Maven
- [x] Spring Web
- [x] Spring Data JPA / Hibernate
- [x] MySQL
- [x] Bean Validation
- [x] Lombok
- [x] Spring Security (perfis e regras de acesso configurados; autenticação JWT ainda pendente)
- [ ] JWT
- [x] Spring Data Redis (dependência e configuração presentes; ainda sem uso funcional)
- [ ] Redis Streams para processamento assíncrono
- [x] JUnit 5 e Mockito
- [ ] Docker e Docker Compose

---

## Fase 1 — CRUD de produtos

### Modelagem e estrutura

- [x] Configurar a conexão com MySQL por variáveis de ambiente.
- [x] Conferir a estrutura de pacotes por funcionalidade.
- [x] Criar a entidade `Product`.
- [x] Configurar os campos e as colunas da entidade.
- [x] Configurar `createdAt` e `updatedAt`.
- [x] Criar `ProductRepository`.
- [x] Criar DTOs de requisição e resposta.
- [x] Criar `ProductMapper`.

### Regras de negócio

- [x] Criar `ProductService`.
- [x] Implementar cadastro de produtos.
- [x] Impedir cadastro de produtos com SKU duplicado.
- [x] Implementar busca de produto por ID.
- [x] Implementar listagem de produtos.
- [x] Implementar atualização de produtos.
- [x] Implementar exclusão de produtos (lógica/soft delete).
- [x] Criar `ProductController`.
- [x] Validar campos obrigatórios, preço e quantidade.
- [x] Retornar códigos HTTP adequados.
- [x] Criar tratamento global de exceções.

### Testes e conclusão

- [x] Criar testes unitários do serviço.
- [x] Criar testes para validações e erros.
- [x] Testar os endpoints por testes HTTP de controller e integração (alternativa automatizada a Postman/Insomnia).
- [x] Confirmar que a API não expõe diretamente a entidade JPA.
- [x] Documentar os endpoints iniciais no `README.md` e em `IMPLEMENTATION_PLAN.md`.

**Critério para concluir:** CRUD funcional, validações funcionando e testes passando.

---

## Fase 2 — Movimentações de estoque

### Modelagem

- [x] Criar a entidade de movimentação (`Movements`).
- [x] Relacionar a movimentação ao produto.
- [x] Definir os tipos `ENTRY` e `EXIT`.
- [x] Criar repository, DTOs e mapper de movimentações.

### Regras de negócio

- [x] Implementar entrada de estoque.
- [x] Implementar saída de estoque.
- [x] Impedir saída maior que o estoque disponível.
- [x] Atualizar a quantidade do produto ao registrar movimentações.
- [x] Usar `@Transactional` para manter as operações consistentes.
- [x] Criar consulta do histórico de movimentações por produto.
- [x] Impedir alterações inconsistentes no estoque.
- [x] Avaliar concorrência em movimentações simultâneas com `PESSIMISTIC_WRITE`.

### Testes e conclusão

- [x] Testar entrada e saída.
- [x] Testar estoque insuficiente.
- [x] Testar rollback em caso de erro (8/8 testes de integração executados com sucesso).
- [x] Testar movimentações concorrentes (24/24 testes de integração executados com sucesso em MySQL 8.4/Testcontainers).

**Critério para concluir:** o estoque só muda quando a movimentação é válida e a operação é concluída corretamente.

---

## Fase 3 — Login e segurança

### Usuários e autenticação

- [ ] Criar a entidade `User`.
- [ ] Criar repository, DTOs, service e controller necessários.
- [x] Configurar Spring Security por perfil; autenticação de usuários continua pendente.
- [ ] Implementar cadastro de usuários.
- [ ] Armazenar senhas com BCrypt.
- [ ] Implementar login.
- [ ] Gerar e validar JWT.
- [ ] Configurar o filtro de autenticação JWT.
- [x] Definir endpoints abertos em `dev`/`test` e protegidos no perfil padrão.
- [x] Retornar `401 Unauthorized` no perfil padrão quando não houver autenticação.

### Autorização

- [ ] Criar roles como `USER` e `ADMIN`.
- [ ] Restringir operações administrativas.
- [ ] Aplicar autorização nos endpoints.
- [ ] Garantir que usuários não acessem recursos de outros usuários indevidamente.
- [ ] Não confiar em roles ou IDs enviados livremente pelo cliente.
- [ ] Configurar expiração do token.
- [ ] Avaliar estratégia de refresh token, se necessário.

### Testes e conclusão

- [ ] Testar login correto e incorreto.
- [ ] Testar token ausente, inválido e expirado.
- [ ] Testar permissões de cada role.
- [ ] Testar acesso não autorizado a recursos.

**Critério para concluir:** endpoints protegidos e regras de autorização verificadas por testes.

---

## Fase 4 — API de geração de etiquetas assíncrona

Inicialmente, simular a geração de uma etiqueta para não depender de uma transportadora externa.

### API e processamento

- [ ] Criar endpoint para solicitar uma etiqueta.
- [ ] Validar os dados da solicitação.
- [ ] Criar um identificador único para cada trabalho.
- [ ] Retornar `202 Accepted` com o identificador do trabalho.
- [ ] Definir estados como `PENDING`, `PROCESSING`, `COMPLETED` e `FAILED`.
- [ ] Criar um serviço de processamento em background.
- [ ] Enfileirar trabalhos no Redis Streams.
- [ ] Criar um consumidor para processar os trabalhos.
- [ ] Persistir o estado do trabalho no MySQL.
- [ ] Criar endpoint para consultar o status.
- [ ] Disponibilizar o resultado da etiqueta quando concluída.
- [ ] Simular falhas no processamento.
- [ ] Implementar política de retry e tratamento de mensagens com falha.

### Confiabilidade

- [ ] Evitar processar o mesmo trabalho duas vezes de forma indevida.
- [ ] Definir estratégia para mensagens que falham repetidamente.
- [ ] Garantir que o status persistido seja consistente com o processamento.
- [ ] Avaliar o comportamento se a aplicação reiniciar durante um trabalho.

### Testes e conclusão

- [ ] Testar solicitação e consulta de status.
- [ ] Testar processamento bem-sucedido.
- [ ] Testar falhas e tentativas de reprocessamento.
- [ ] Testar solicitações duplicadas.

**Critério para concluir:** a API aceita uma solicitação rapidamente e o trabalho é processado separadamente, com status consultável.

---

## Fase 5 — Redis e estado compartilhado

### Integração

- [x] Configurar Redis por variáveis de ambiente.
- [x] Centralizar a configuração de conexão nas propriedades da aplicação.
- [ ] Definir separadamente o uso de cache e de fila.
- [ ] Usar Redis Streams para comunicação assíncrona.
- [ ] Configurar grupos de consumidores quando apropriado.

### Cache

- [ ] Identificar consultas que se beneficiam de cache.
- [ ] Implementar cache para uma consulta de leitura, se fizer sentido.
- [ ] Definir TTL.
- [ ] Invalidar ou atualizar o cache quando os dados mudarem.
- [ ] Evitar retornar dados desatualizados indevidamente.

### Testes e conclusão

- [ ] Testar conexão e indisponibilidade do Redis.
- [ ] Testar expiração e invalidação do cache.
- [ ] Testar consumo de mensagens por mais de um consumidor.
- [ ] Documentar como o sistema se recupera de falhas.

**Critério para concluir:** cache e processamento assíncrono funcionam sem depender de estado armazenado apenas na memória de uma instância.

---

## Fase 6 — Docker e ambiente reproduzível

### Containerização

- [ ] Criar `Dockerfile` para o backend.
- [ ] Usar build em múltiplos estágios quando apropriado.
- [ ] Executar a aplicação com usuário não privilegiado.
- [ ] Criar `docker-compose.yml`.
- [ ] Configurar serviços do backend, MySQL e Redis.
- [ ] Configurar rede e persistência do MySQL.
- [ ] Configurar persistência do Redis quando necessária.
- [ ] Configurar variáveis de ambiente.
- [ ] Adicionar health checks.
- [ ] Garantir que a aplicação aguarde as dependências ficarem disponíveis.
- [ ] Não incluir senhas ou segredos na imagem.
- [ ] Documentar como subir e parar o ambiente.

### Testes e conclusão

- [ ] Construir a imagem do backend.
- [ ] Subir o ambiente do zero com Docker Compose.
- [ ] Testar os endpoints no ambiente containerizado.
- [ ] Confirmar que os dados persistem após reiniciar os containers.
- [ ] Testar reinício de serviços.

**Critério para concluir:** outra pessoa consegue executar o backend e suas dependências seguindo as instruções do projeto.

---

## Fase 7 — Escalabilidade horizontal

### Múltiplas instâncias

- [ ] Garantir que o backend não dependa de estado local para autenticação.
- [ ] Garantir que sessões, quando existentes, sejam compartilhadas ou evitadas.
- [ ] Configurar múltiplas instâncias da API.
- [ ] Adicionar um balanceador de carga, como Nginx.
- [ ] Distribuir requisições entre as instâncias.
- [ ] Manter banco e Redis acessíveis pelas instâncias.
- [ ] Avaliar limites de conexões com o MySQL.
- [ ] Configurar limites de concorrência do processamento assíncrono.
- [ ] Verificar que consumidores do Redis Streams não processam indevidamente a mesma mensagem.
- [ ] Definir estratégia para mensagens pendentes após falha de um consumidor.
- [ ] Validar idempotência das operações críticas.

### Testes de escala

- [ ] Executar duas ou mais instâncias do backend.
- [ ] Testar autenticação através do balanceador.
- [ ] Testar movimentações simultâneas de estoque.
- [ ] Testar processamento assíncrono com múltiplos consumidores.
- [ ] Executar um teste de carga básico.
- [ ] Observar latência, erros e uso de recursos.
- [ ] Documentar gargalos e melhorias possíveis.

**Critério para concluir:** a aplicação funciona com múltiplas instâncias sem depender da memória local para compartilhar estado.

---

## Fase 8 — Qualidade, observabilidade e documentação

- [ ] Revisar a cobertura dos testes.
- [x] Adicionar testes de integração para os fluxos principais de produtos, movimentações, rollback e concorrência.
- [ ] Padronizar respostas de erro.
- [ ] Configurar logs úteis sem expor senhas ou tokens.
- [ ] Configurar Spring Boot Actuator e health checks.
- [x] Revisar validação de entrada.
- [ ] Revisar autenticação/autorização por usuário e roles (JWT ainda pendente).
- [x] Revisar configurações por ambiente (`application.properties`, perfil `dev` e `.env.example`).
- [x] Documentar endpoints e exemplos de requisição.
- [x] Documentar arquitetura e decisões técnicas em `IMPLEMENTATION_PLAN.md`.
- [x] Atualizar README com instalação, execução e testes.
- [x] Documentar as limitações conhecidas do projeto no README.

**Critério para concluir:** projeto reproduzível, documentado e com os principais fluxos cobertos por testes.

---

## Regras de trabalho com o Cursor

1. Trabalhar em apenas uma fase por vez.
2. Não implementar automaticamente as fases seguintes.
3. Antes de alterar arquivos, analisar a estrutura existente.
4. Explicar brevemente o objetivo de cada alteração.
5. Preferir mudanças pequenas e incrementais.
6. Não substituir código existente sem explicar o motivo.
7. Não adicionar dependências sem justificar sua necessidade.
8. Criar ou atualizar testes junto com as funcionalidades.
9. Executar os testes pertinentes ao terminar cada tarefa.
10. Marcar uma tarefa como concluída somente depois de verificar seu funcionamento.
11. Se houver uma decisão arquitetural importante, explicar alternativas e recomendar uma.
12. Ao terminar uma tarefa, informar quais arquivos foram alterados, como testar e qual é a próxima tarefa.
13. Manter este arquivo atualizado, sem marcar tarefas que ainda não foram verificadas.
14. Priorizar explicações que ajudem a entender Java e Spring Boot, em vez de apenas gerar código.

## Estado atual

Checklist atualizado após conferir o código, schema, documentação e testes existentes. As fases 1 e 2 estão implementadas; os testes de integração de rollback e concorrência foram executados com sucesso (8/8 e 24/24). A Fase 3 está parcialmente pronta: configuração de segurança existe, mas usuários, login, JWT e autorização por roles continuam pendentes. Próximo foco: concluir autenticação/autorização antes de avançar para as fases assíncronas e de infraestrutura.
