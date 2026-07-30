# API de Clínica Médica

API REST para gerenciamento de uma clínica médica, desenvolvida em Java com Spring Boot. O sistema permite o cadastro e gerenciamento de médicos, pacientes e consultas, com autenticação e autorização via JWT.

## 🚀 Tecnologias utilizadas

- **Java 21**
- **Spring Boot**
- **Spring Security 6+** — autenticação e autorização via JWT
- **Spring Data JPA / Hibernate**
- **Flyway** — versionamento e controle de migrations do banco de dados
- **MySQL** — banco de dados relacional
- **Maven** — gerenciador de dependências
- **JWT (JSON Web Token)** — autenticação stateless

## 📋 Funcionalidades

- Cadastro, listagem, atualização e exclusão (lógica) de médicos
- Cadastro, listagem, atualização e exclusão (lógica) de pacientes
- Agendamento e cancelamento de consultas
- Autenticação de usuários via login e senha, com geração de token JWT
- Proteção de rotas via Spring Security, exigindo token válido para acesso

## 🔧 Como rodar o projeto localmente

### Pré-requisitos

- Java 21 instalado
- Maven instalado (ou usar o Maven Wrapper incluso no projeto)
- MySQL rodando localmente

### Configuração

1. Clone o repositório:
```bash
git clone https://github.com/angeloromano3/Api-de-clinica-medica.git
```

2. Crie o banco de dados no MySQL

3. Configure o arquivo `src/main/resources/application.properties` com suas credenciais locais (esse arquivo **não é versionado**, você precisa criá-lo):
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/nome_do_banco
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update

spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration

api.security.token.secret=seu_secret_jwt
```

4. Rode a aplicação:
```bash
./mvnw spring-boot:run
```

A API estará disponível em `http://localhost:8080`.

## 📚 Estrutura do projeto

```
src/main/java/
├── controller/    # Endpoints da API
├── domain/        # Entidades e regras de negócio
├── infra/         # Configurações de segurança e tratamento de exceções
└── repository/    # Interfaces de acesso ao banco de dados
```

## 📝 Licença

Este projeto foi desenvolvido para fins de estudo.
