# Baozi Store API

API REST em Java com Spring Boot para controle de clientes, produtos e pedidos.

## Tecnologias

- Java 17
- Spring Boot
- Spring Data JPA
- H2 Database
- Maven

## Como rodar

Na pasta do projeto, execute:

```bash
mvn spring-boot:run
```

A API roda em:

```text
http://localhost:8080
```

Console do H2:

```text
http://localhost:8080/h2-console
```

Dados do H2:

```text
JDBC URL: jdbc:h2:mem:baozistore
User Name: sa
Password: deixe em branco
```

## Endpoints

### Clientes

```text
POST   /clientes
GET    /clientes
GET    /clientes/{id}
PUT    /clientes/{id}
DELETE /clientes/{id}
```

Exemplo:

```json
{
  "nome": "",
  "clienteDesde": ""
}
```

### Produtos

```text
POST   /produtos
GET    /produtos
GET    /produtos/{id}
PUT    /produtos/{id}
DELETE /produtos/{id}
```

Exemplo:

```json
{
  "nome": "",
  "preco": 0,
  "estoque": false
}
```

### Pedidos

```text
POST   /pedidos
GET    /pedidos
GET    /pedidos/{id}
PUT    /pedidos/{id}
DELETE /pedidos/{id}
```

Exemplo:

```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 1
}
```
