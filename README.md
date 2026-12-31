# MiNu Store

[![Tests](https://github.com/ill-soul077/MiNu/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ill-soul077/MiNu/actions/workflows/ci.yml)

An online marketplace where sellers open stores, customers place orders, and an admin approves accounts and manages the platform. Built with Spring Boot, PostgreSQL and Docker by a team of two for the Software Engineering Lab at KUET.

## Features

**Customers**
- Browse and search products
- Add items to a cart that lasts for the login session
- Check out and see past orders with their status

**Sellers** (after an admin verifies the account)
- Open one store and edit its details
- Add, edit and delete their own products and stock

**Admins**
- Verify, reject or delete accounts
- View all stores, products and orders
- Delete products and update order status

## How It Works

- **Roles:** Spring Security limits `/admin/**`, `/seller/**` and `/cart/**` + `/orders/**` to the matching role. The service layer also checks that a seller is verified and owns the product being changed.
- **Accounts:** passwords are hashed with BCrypt. Nobody can register as an admin.
- **Checkout:** the order, its items and the stock changes are saved in one transaction. If any item is short of stock, nothing is saved.
- **Prices:** each order item stores the price at purchase, so later price changes do not alter old orders.

```text
Thymeleaf pages -> Controllers -> Services -> Spring Data JPA -> PostgreSQL
```

```mermaid
erDiagram
    USERS ||--o| STORES : owns
    USERS ||--o{ ORDERS : places
    STORES ||--o{ PRODUCTS : lists
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : "referenced by"
```

## Tech Stack

| Part | Technology |
|---|---|
| Backend | Java 17, Spring Boot 3.2.5, Spring Security, Spring Data JPA |
| Frontend | Thymeleaf, CSS, JavaScript |
| Database | PostgreSQL 16 (H2 in memory for tests) |
| Tests | JUnit 5, Mockito, MockMvc |
| Tooling | Maven, Docker Compose, GitHub Actions |

## Run It

You need Docker.

```bash
git clone https://github.com/ill-soul077/MiNu.git
cd MiNu
docker compose up --build
```

Open <http://localhost:8081>. These demo accounts are created on first start:

| Username | Password | Role |
|---|---|---|
| `admin` | `admin123` | Admin |
| `seller` | `seller123` | Seller |
| `customer` | `customer123` | Customer |

> The demo accounts and the database password in `compose.yaml` are for local use only. Change them before putting the app online.

### Run Without Docker

The app needs a PostgreSQL database. Set these variables, then run `./mvnw spring-boot:run` (`mvnw.cmd spring-boot:run` on Windows) and open <http://localhost:8080>.

| Variable | Example |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5432/minu_db` |
| `SPRING_DATASOURCE_USERNAME` | `minu_user` |
| `SPRING_DATASOURCE_PASSWORD` | your database password |
| `PORT` | `8080` (optional) |

## Tests

```bash
./mvnw test
```

The 177 tests use an in-memory database, so they need neither Docker nor PostgreSQL.

| Area | Tests |
|---|---:|
| Services | 90 |
| Controllers | 55 |
| Repositories | 17 |
| Full application flows and startup | 15 |

GitHub Actions runs them on every push and pull request to `main`.

## Main Routes

| Route | Who | Purpose |
|---|---|---|
| `/products`, `/products/{id}` | Everyone | Browse and view products |
| `/register`, `/login` | Everyone | Accounts |
| `/cart`, `/orders` | Customer | Cart, checkout and order history |
| `/seller/store`, `/seller/products` | Seller | Store and products |
| `/admin/dashboard` | Admin | Users, stores, products and orders |

## Project Structure

```text
src/main/java/com/minuStore/MiNu/
  config/       security rules, login redirect, demo accounts
  controller/   web routes
  service/      business rules
  repository/   database access
  model/        entities
  dto/          form and transfer objects
  exception/    error handling
src/main/resources/templates/   Thymeleaf pages
src/test/                       tests
```

## Not Built Yet

- The seller orders page is a placeholder. For now, only admins can update orders.

## Team

- Al Shariar Hossain ([@alshariarmithu](https://github.com/alshariarmithu))
- Hassan Mohammed Naquibul Hoque ([@ill-soul077](https://github.com/ill-soul077))
