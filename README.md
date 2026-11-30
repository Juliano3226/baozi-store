# Baozi Store – API REST

API REST da Baozi Store (loja de pão chinês) para controle de **clientes**, **produtos** e **pedidos**.
Trabalho da disciplina **Desenvolvimento Web Back-End**.

## Tecnologias
- Java 17
- Spring Boot 3 (Web + Data JPA)
- Banco relacional H2 (arquivo local) – com configuração pronta para MySQL
- JSON nos endpoints
- Padrão MVC (pacotes `model`, `repository`, `controller`)

## Como executar
**Opção rápida:** baixe o `baozi-store-1.0.0.jar` na aba **Releases** deste repositório (gerado automaticamente pelo GitHub Actions) e execute `java -jar baozi-store-1.0.0.jar` (ou dê dois cliques no arquivo, com o Java 17 instalado).

**Pelo IntelliJ:**
1. Instale o **JDK 17** (ou superior) e o **IntelliJ IDEA Community**.
2. Abra a pasta do projeto no IntelliJ (ele baixa as dependências do Maven sozinho).
3. Rode a classe `BaoziStoreApplication`.
4. A API sobe em `http://localhost:8080`.

Console do banco H2: `http://localhost:8080/h2-console`
(JDBC URL: `jdbc:h2:file:./data/baozidb`, usuário `sa`, senha em branco).

## Entidades
| Entidade | Campos |
|---|---|
| Cliente | id (Long), nome (String), clienteDesde (LocalDate) |
| Produto | id (Long), nome (String), preco (BigDecimal), estoque (Boolean) |
| Pedido  | id (Long), clienteId (Long), produtoId (Long), quantidade (Integer) |

## Endpoints
| Método | Endpoint | Ação |
|---|---|---|
| POST | /clientes | Cria cliente |
| GET | /clientes | Lista clientes |
| GET | /clientes/{id} | Consulta cliente por ID |
| PUT | /clientes/{id} | Atualiza cliente (opcional) |
| DELETE | /clientes/{id} | Apaga cliente |
| POST | /produtos | Cria produto |
| GET | /produtos | Lista produtos |
| GET | /produtos/{id} | Consulta produto por ID |
| PUT | /produtos/{id} | Atualiza produto (opcional) |
| DELETE | /produtos/{id} | Apaga produto |
| POST | /pedidos | Cria pedido (valida cliente e produto) |
| GET | /pedidos | Lista pedidos |
| GET | /pedidos/{id} | Consulta pedido por ID |
| PUT | /pedidos/{id} | Atualiza pedido (opcional) |
| DELETE | /pedidos/{id} | Apaga pedido |

## Exemplos de JSON
```json
POST /clientes
{ "nome": "Juliano2732424", "clienteDesde": "2026-11-30" }

POST /produtos
{ "nome": "Baozi Tradicional de Porco", "preco": 8.50, "estoque": true }

POST /pedidos
{ "clienteId": 1, "produtoId": 1, "quantidade": 6 }
```
