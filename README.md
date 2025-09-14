# Tarefa API

## Descrição
Projeto de API de tarefas desenvolvido com Spring Boot e MySQL. Permite criar, listar, atualizar e deletar tarefas.

## Tecnologias utilizadas
- Java 24
- Spring Boot
- Spring Data JPA
- MySQL
- Maven

## Como executar
1. Crie o banco de dados `tarefasdb` no MySQL.
2. Configure o `application.properties` com usuário e senha do MySQL.
3. Execute a aplicação: `DemoApplication.main()`.
4. Teste os endpoints usando Postman ou outra ferramenta.

## Endpoints
- `POST /api/tarefas` → Criar tarefa
- `GET /api/tarefas` → Listar todas as tarefas
- `GET /api/tarefas/{id}` → Buscar tarefa por ID
- `PUT /api/tarefas/{id}` → Atualizar tarefa
- `DELETE /api/tarefas/{id}` → Deletar tarefa
