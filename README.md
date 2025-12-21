# User Service

Serviço responsável por **gerenciamento de usuários**. Mantém informações de usuários, roles e validação de credenciais.

## 📋 Visão Geral

O User Service é responsável por:

- ✅ Criação, atualização e exclusão de usuários
- ✅ Listagem e busca de usuários
- ✅ Gerenciamento de roles (USER, ADMIN)
- ✅ Validação de credenciais (email/senha)
- ✅ Criptografia de senhas (BCrypt)
- ✅ Suporte para autenticação service-to-service

## 🚀 Executando

### Com Docker Compose

```bash
docker-compose up -d user-service
```

### Localmente

```bash
cd user
mvn spring-boot:run
```

**Dependências**: Service Discovery (Eureka) e banco de dados PostgreSQL devem estar rodando.

## 🌐 Acesso

- **Base URL**: http://localhost:8081
- **Porta padrão**: 8081
- **Swagger UI** (via Gateway): http://localhost:8080/user/swagger-ui.html

## 📡 Endpoints

### GET /users/{id}

Busca um usuário por ID.

**Autenticação**: SERVICE ou ADMIN

**Response:**
```json
{
  "id": 1,
  "name": "João Silva",
  "email": "joao@example.com",
  "role": "USER",
  "createdAt": "2024-01-01T10:00:00",
  "updatedAt": "2024-01-01T10:00:00"
}
```

### GET /users

Lista todos os usuários com paginação.

**Autenticação**: ADMIN

**Query Parameters:**
- `page`: Número da página (padrão: 0)
- `size`: Tamanho da página (padrão: 20)
- `sort`: Campo para ordenação (padrão: id)

### POST /users

Cria um novo usuário.

**Autenticação**: SERVICE ou ADMIN

**Request:**
```json
{
  "name": "João Silva",
  "email": "joao@example.com",
  "password": "senha123",
  "role": "USER"
}
```

**Response:**
```json
{
  "id": 1,
  "name": "João Silva",
  "email": "joao@example.com",
  "role": "USER",
  "createdAt": "2024-01-01T10:00:00",
  "updatedAt": "2024-01-01T10:00:00"
}
```

### PUT /users/{id}

Atualiza um usuário existente.

**Autenticação**: ADMIN

**Request:**
```json
{
  "name": "João Silva Atualizado",
  "email": "joao@example.com",
  "password": "novaSenha123",
  "role": "USER"
}
```

### DELETE /users/{id}

Exclui um usuário.

**Autenticação**: ADMIN

### GET /users/me

Retorna o usuário atual (autenticado).

**Autenticação**: USER ou ADMIN

**Response:**
```json
{
  "id": 1,
  "name": "João Silva",
  "email": "joao@example.com",
  "role": "USER",
  "createdAt": "2024-01-01T10:00:00",
  "updatedAt": "2024-01-01T10:00:00"
}
```

### PUT /users/me

Atualiza o usuário atual (autenticado).

**Autenticação**: USER ou ADMIN

### GET /users/email/{email}

Busca um usuário por email.

**Autenticação**: SERVICE ou ADMIN

### POST /users/validate-credentials

Valida credenciais (email e senha) e retorna informações do usuário com role.

**Autenticação**: SERVICE ou ADMIN

**Request:**
```json
{
  "email": "joao@example.com",
  "password": "senha123"
}
```

**Response:**
```json
{
  "id": 1,
  "name": "João Silva",
  "email": "joao@example.com",
  "role": "USER"
}
```

## 🔐 Autenticação

O serviço suporta dois tipos de autenticação:

### 1. Gateway Authentication (para usuários)

Requisições vindas do API Gateway incluem headers HTTP:
- `X-User-Id`
- `X-User-Email`
- `X-User-Role`

### 2. Service Authentication (para comunicação entre serviços)

Requisições de outros serviços usam header:
- `X-Service-Secret`: Secret compartilhado entre serviços

## 🔗 Comunicação com Outros Serviços

### Auth Service

O User Service é chamado pelo Auth Service para:
- Criar novos usuários
- Validar credenciais
- Buscar usuário por email ou ID

## ⚙️ Configuração

### application.properties

```properties
spring.application.name=user
server.port=8081

# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/ms-user
spring.datasource.username=postgres
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.jpa.hibernate.ddl-auto=update

# Eureka
eureka.client.serviceUrl.defaultZone=http://localhost:8761/eureka/

# Service-to-Service Authentication
app.service.secret=${SERVICE_SECRET}
```

### Variáveis de Ambiente

- `SERVER_PORT`: Porta do serviço (padrão: 8081)
- `SPRING_DATASOURCE_URL`: URL do banco de dados PostgreSQL
- `SPRING_DATASOURCE_USERNAME`: Usuário do banco
- `SPRING_DATASOURCE_PASSWORD`: Senha do banco
- `SERVICE_SECRET`: Secret compartilhado para comunicação entre serviços
- `EUREKA_SERVER_URL`: URL do Eureka Server

## 🗄️ Banco de Dados

### Tabela: users

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | BIGSERIAL | ID único do usuário |
| name | VARCHAR | Nome do usuário |
| email | VARCHAR(UNIQUE) | Email do usuário |
| password | VARCHAR | Senha criptografada (BCrypt) |
| role | VARCHAR | Role do usuário (USER, ADMIN) |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data de atualização |

## 📁 Estrutura do Projeto

```
user/
├── src/main/java/com/ms/user/
│   ├── UserApplication.java
│   ├── controller/
│   │   └── UserController.java        # Endpoints REST
│   ├── service/
│   │   └── UserService.java           # Lógica de negócio
│   ├── repository/
│   │   └── UserRepository.java        # JPA Repository
│   ├── model/
│   │   ├── User.java                  # Entidade JPA
│   │   └── Role.java                  # Enum de roles
│   ├── dto/
│   │   ├── UserDTO.java               # DTO de resposta
│   │   ├── UserCreateDTO.java         # DTO de criação
│   │   └── UserWithRoleDTO.java       # DTO com role
│   ├── auth/
│   │   ├── GatewayAuthenticationFilter.java
│   │   ├── ServiceAuthenticationFilter.java
│   │   └── CurrentUserService.java
│   ├── config/
│   │   └── SecurityConfig.java        # Configuração de segurança
│   └── exception/
│       ├── ResourceNotFoundException.java
│       └── DuplicateResourceException.java
└── src/main/resources/
    └── application.properties
```

## 🔑 Componentes Principais

### UserService

Lógica de negócio principal:

- `saveUser()`: Cria novo usuário (criptografa senha)
- `updateUser()`: Atualiza usuário existente
- `deleteUser()`: Exclui usuário
- `findById()`, `findByEmail()`: Busca usuários
- `validateCredentials()`: Valida email e senha
- `getUserWithRoleByEmail()`: Retorna usuário com role

### UserRepository

Repositório JPA para acesso a dados:

- `findByEmail()`: Busca por email
- Herda métodos padrão do JpaRepository

### GatewayAuthenticationFilter

Filtro que lê headers HTTP injetados pelo Gateway:
- Configura `SecurityContext` do Spring Security
- Permite uso de anotações como `@PreAuthorize`

### ServiceAuthenticationFilter

Filtro para autenticação service-to-service:
- Valida header `X-Service-Secret`
- Concede role `SERVICE` para comunicação entre serviços

## 🛠️ Tecnologias

- **Spring Boot 3.5.8**
- **Spring Data JPA** - Persistência
- **PostgreSQL** - Banco de dados
- **Spring Security** - Autenticação e autorização
- **BCrypt** - Criptografia de senhas
- **Spring Cloud Netflix Eureka Client** - Service Discovery

## 📝 Exemplos de Uso

### Criar Usuário (via Auth Service)

```bash
curl -X POST http://localhost:8080/user/users \
  -H "X-Service-Secret: change-this-service-secret-in-production" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "João Silva",
    "email": "joao@example.com",
    "password": "senha123",
    "role": "USER"
  }'
```

### Buscar Usuário Atual (autenticado via Gateway)

```bash
curl -X GET http://localhost:8080/user/users/me \
  -H "Authorization: Bearer <token>"
```

### Listar Todos os Usuários (admin)

```bash
curl -X GET "http://localhost:8080/user/users?page=0&size=20" \
  -H "Authorization: Bearer <admin-token>"
```

### Validar Credenciais (via Auth Service)

```bash
curl -X POST http://localhost:8080/user/users/validate-credentials \
  -H "X-Service-Secret: change-this-service-secret-in-production" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "joao@example.com",
    "password": "senha123"
  }'
```

## 🔒 Segurança

- Senhas são criptografadas usando **BCrypt**
- Roles são validadas via Spring Security
- Service-to-service authentication via secret compartilhado
- Gateway authentication via headers HTTP

---

**👤 Serviço de gerenciamento de usuários**

