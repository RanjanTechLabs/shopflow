I've now mapped the entire codebase. Here's the full architecture analysis.

---

# 🏗️ ShopFlow Architecture Analysis

## 1. Overall Topology — 8 Spring Boot microservices + a React SPA

```
                        ┌─────────────────────────┐
                        │     React SPA            │
                        │   (Vite, port 5173)      │
                        │   shopflow-frontend      │
                        └───────────┬─────────────┘
                                    │  HTTP / JSON
                                    ▼
                        ┌─────────────────────────┐
                        │     API Gateway          │
                        │   (port 8080)            │
                        │   Spring Cloud Gateway   │
                        └───────────┬─────────────┘
                                    │
            ┌───────────────────────┼───────────────────────┐
            │                       │                       │
            ▼                       ▼                       ▼
    ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
    │  auth-service │   │product-service│   │ order-service │
    │    (8081)     │   │   (8082)      │   │   (8083)      │
    └───────┬───────┘   └───────┬───────┘   └───────┬───────┘
            │                   │                   │
            ▼                   ▼                   ▼
     ┌──────────┐       ┌──────────┐        ┌──────────┐
     │PostgreSQL│       │ MongoDB  │        │PostgreSQL│
     │(5500)    │       │(27017)   │        │(5432)    │
     └──────────┘       └──────────┘        └──────────┘
```

Plus four more backend services that the **React app currently does NOT call** (they're wired for Kafka-driven orchestration):
- `payment-service` (8084) → PostgreSQL `shopflow_payment`
- `inventory-service` (8085) → PostgreSQL `shopflow_inventory`
- `delivery-service` (8086) → PostgreSQL `shopflow_delivery`
- `eureka-server` (8761) → service registry

---

## 2. How React Communicates with the Spring Boot Backend

### The direct (current) path — no gateway, no auth

The frontend talks **straight to individual service ports**, not through the API Gateway. This is the single most important thing to understand:

| What | Evidence |
|---|---|
| **Transport** | Native `fetch()` — no Axios, no React Query, no client SDK |
| **Base URL** | Hardcoded in `src/services/productService.js`: `http://localhost:8082/api/products` |
| **No auth header** | `productService.js` sends **no `Authorization` header** — so JWT auth exists on the backend but is **not yet wired to the frontend** |
| **CORS** | `ProductController` has `@CrossOrigin(origins = "http://localhost:5173")` — the Vite dev server port — because the browser blocks cross-origin requests otherwise |

### The "intended" path (aspirational, not yet used)

`api-gateway/application.yml` defines **Spring Cloud Gateway routes** that would route `/api/products/**` → `lb://product-service`, `/api/orders/**` → `lb://order-service`, etc., resolving service names via **Eureka** (the load-balancer `lb://` prefix). But the frontend never hits `:8080` — it hardcodes `:8082`. So the gateway and Eureka are **scaffolded but bypassed** today.

### Data flow for a product lookup (the only live path today)

1. **`Products.jsx`** mounts → `useEffect` calls `getAllProducts(page, 6)`
2. **`productService.js`** → `fetch("http://localhost:8082/api/products?page=0&size=6")`
3. **`ProductController`** (`@RequestMapping("/api/products")`, `@GetMapping`) → reads `Pageable` from query params (default size=6, sort by name ASC)
4. **`ProductService.findAll()`** → `repository.findAll(pageable)` (MongoDB) → maps `Product` entities → `ProductResponse` DTOs
5. Returns Spring `Page<ProductResponse>` JSON → frontend reads `data.content`, `data.totalPages`, `data.first`, `data.last`

`ProductDetails.jsx` does the same via `getProductById(id)` → `GET /api/products/{id}` → `@Cacheable("products")` (Redis-backed).

---

## 3. API Endpoints — Full Inventory

### `product-service` — port 8082 — **the only one the frontend calls**
| Method | Path | Purpose | Auth |
|---|---|---|---|
| `GET` | `/api/products` | Paginated list (Spring `Page`) | none |
| `GET` | `/api/products/{id}` | Single product (cached in Redis) | none |
| `POST` | `/api/products` | Create product | none |
| `PUT` | `/api/products/{id}` | Update product | none |
| `DELETE` | `/api/products/{id}` | Delete product | none |

### `auth-service` — port 8081 — **wired but frontend not implemented**
| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/auth/register` | Create user (BCrypt-encodes password, defaults role=USER) |
| `POST` | `/api/auth/login` | Authenticate → returns JWT (`AuthResponse`) |
| `GET` | `/api/auth/users` | List all users |
| `GET` | `/api/auth/users/{id}` | Get user by id |
| `PUT` | `/api/auth/users/{id}` | Update user |
| `DELETE` | `/api/auth/users/{id}` | Delete user |

### `order-service` — port 8083
| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/orders` | List orders |
| `GET` | `/api/orders/{id}` | Single order |
| `POST` | `/api/orders` | Create order |
| `PUT` | `/api/orders/{id}` | Update order |
| `DELETE` | `/api/orders/{id}` | Delete order |

### `inventory-service` — port 8085
| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/inventory` | List inventory |
| `GET` | `/api/inventory/{id}` | Single inventory record |
| `POST` | `/api/inventory` | Create |
| `PUT` | `/api/inventory/{id}` | Update |
| `DELETE` | `/api/inventory/{id}` | Delete |

### `payment-service` — port 8084
| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/payments` | List payments |
| `GET` | `/api/payments/{id}` | Single payment |
| `POST` | `/api/payments` | Create |
| `PUT` | `/api/payments/{id}` | Update |
| `DELETE` | `/api/payments/{id}` | Delete |

### `delivery-service` — port 8086
| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/deliveries` | List deliveries |
| `GET` | `/api/deliveries/{id}` | Single delivery |
| `POST` | `/api/deliveries` | Create |
| `PUT` | `/api/deliveries/{id}` | Update |
| `DELETE` | `/api/deliveries/{id}` | Delete |

### `api-gateway` — port 8080 (not yet used by frontend)
Routes: `/api/products/**` → `product-service`, `/api/orders/**` → `order-service`, `/api/inventory/**` → `inventory-service`, `/api/auth/**` → `auth-service` (all via Eureka service discovery).

---

## 4. Services Layer (Spring `@Service`)

| Service | Responsibilities |
|---|---|
| **`ProductService`** | CRUD over MongoDB; maps entities ↔ DTOs; **publishes `ProductCreatedEvent` to Kafka** on create; uses `@Cacheable/@CachePut/@CacheEvict` (Redis) |
| **`AuthService`** | Register (BCrypt encode + default role), login (delegates to `AuthenticationManager` → JWT), user CRUD, `verifyPassword`, password hashing |
| **`OrderEntityService`** | Plain CRUD over PostgreSQL |
| **`InventoryService`** | Plain CRUD |
| **`PaymentService`** | Plain CRUD |
| **`DeliveryService`** | Plain CRUD |

---

## 5. Controllers → Services → Repositories → Database

Every service follows the same 4-layer pattern:

```
Controller (@RestController, @RequestMapping)   ← HTTP boundary
        │
        ▼
Service (@Service)                              ← Business logic, Kafka events
        │
        ▼
Repository (Spring Data JPA / MongoRepository)  ← Data access abstraction
        │
        ▼
Database
```

### Database connections (per service, from `application.properties`)

| Service | Port | DB Type | DB URL | Database Name |
|---|---|---|---|---|
| `auth-service` | 8081 | **PostgreSQL** (JPA/Hibernate) | `jdbc:postgresql://localhost:5500/shopflow_auth` | `shopflow_auth` |
| `product-service` | 8082 | **MongoDB** (Spring Data MongoDB) | `mongodb://localhost:27017/shopflow_product` | `shopflow_product` |
| `order-service` | 8083 | **PostgreSQL** (JPA/Hibernate) | `jdbc:postgresql://localhost:5432/shopflow_order` | `shopflow_order` |
| `payment-service` | 8084 | **PostgreSQL** (JPA/Hibernate) | `jdbc:postgresql://localhost:5432/shopflow_payment` | `shopflow_payment` |
| `inventory-service` | 8085 | **PostgreSQL** (JPA/Hibernate) | `jdbc:postgresql://localhost:5432/shopflow_inventory` | `shopflow_inventory` |
| `delivery-service` | 8086 | **PostgreSQL** (JPA/Hibernate) | `jdbc:postgresql://localhost:5432/shopflow_delivery` | `shopflow_delivery` |

**Notable:** `auth-service` connects to PostgreSQL on **port 5500** while the others use **5432** — likely a different Postgres instance or a misconfiguration. All use the same credentials `postgres` / `Shubham@2904`.

**Entity ↔ table mapping:**
- `User` → `users` table (auth, JPA)
- `Product` → `products` collection (MongoDB, `@Document`)
- `OrderEntity` → `orders` table (order, JPA)
- `Inventory` → `inventory` table (JPA)
- `Payment` → `payments` table (JPA)
- `Delivery` → `deliveries` table (JPA)

---

## 6. Authentication & Security (auth-service)

This is a **JWT bearer-token** scheme, but it's **not yet consumed by the frontend**:

1. **`SecurityConfig`** — disables CSRF, permits `/api/auth/register` & `/api/auth/login` publicly, requires **all other requests to be authenticated**, and inserts `JwtAuthenticationFilter` before the standard login filter.
2. **`JwtAuthenticationFilter`** — on every request, reads `Authorization: Bearer <token>`, extracts the username, loads `UserDetails` via `CustomUserDetailsService`, validates the token, and populates the `SecurityContext`.
3. **`JwtService`** — generates/validates HS256 tokens using `jwt.secret` (from properties: `ShopFlowSecretKeyForJwtAuthentication2026VerySecure`), 24h expiration (`86400000` ms).
4. **`CustomUserDetailsService`** — loads the user by email from `UserRepository.findByEmail()`.
5. **`AuthService.authenticateUser()`** — uses `AuthenticationManager` with `UsernamePasswordAuthenticationToken`, then calls `jwtService.generateToken()`.
6. Passwords are **BCrypt-encoded** at registration and never stored raw.

**Gap:** `Login.jsx` and `Register.jsx` are stubs (`<h1>Login Page</h1>`) — they don't call `/api/auth/login` or store the returned JWT, so no authenticated requests flow from the SPA today.

---

## 7. Kafka Event Bus (async orchestration)

Every service except `auth-service` and `eureka-server` has Kafka producers/consumers. The event flow is a **saga-style chain**:

```
order-service
  │  POST /api/orders → emits "order-created"
  │
  ├─► inventory-service (consumes "order-created") → reserves stock → emits "inventory-reserved"
  │
  └─► payment-service   (consumes "order-created") → processes payment → emits "payment-success"
        │
        └─► order-service  (consumes "payment-success") → updates order status
        └─► delivery-service (consumes "payment-success") → creates delivery → emits "delivery-created"
```

| Topic | Producer | Consumers |
|---|---|---|
| `order-created` | `order-service` (`OrderEntityEventProducer`) | `inventory-service`, `payment-service` |
| `inventory-reserved` | `inventory-service` (`InventoryEventProducer`) | *(none wired)* |
| `payment-success` | `payment-service` (`PaymentEventProducer`) | `order-service`, `delivery-service` |
| `delivery-created` | `delivery-service` (`DeliveryEventProducer`) | *(none wired)* |
| `product-events` | `product-service` (`ProductEventProducer`) | *(none wired)* |

All consumers currently just `System.out.println` — no real side effects yet. Kafka broker: `localhost:9092`.

---

## 8. Cross-cutting concerns

- **Service discovery:** Eureka Server (8761) + every service registers with it (`eureka.client.service-url.defaultZone`). The gateway uses `lb://` to resolve service IDs. **Not used by the frontend.**
- **Caching:** `product-service` uses Redis (`localhost:6379`) via `@EnableCaching` on `findById`/`create`/`update`/`delete`.
- **Monitoring:** All services expose Actuator `health,info` endpoints.
- **Build:** Maven wrapper (`mvnw`) per service; frontend is Vite.

---

## 9. Key architectural gaps (for your awareness)

1. **Frontend bypasses the API Gateway** — it hardcodes `:8082` instead of `:8080`, so load balancing, routing, and Eureka aren't in the request path.
2. **No frontend auth layer** — `Login.jsx`/`Register.jsx` are stubs; no `Authorization` header is sent; the JWT infrastructure is backend-only.
3. **Only the product service is actually used** — orders, cart, profile pages are all stubs, so 5 of 6 backend services have no live caller yet.
4. **`context/`, `hooks/`, `layout/`, `utils/`** are empty scaffolds waiting for auth/cart state, custom hooks, a layout wrapper, and helpers.
5. **Mixed databases** — MongoDB for products, PostgreSQL for everything else. Fine for a demo, but worth noting for migrations.
6. **Auth DB on port 5500** while others use 5432 — verify this is intentional.

---

Want me to dig deeper into any layer — for example, the exact JWT token flow, the Kafka topic wiring, or how you'd wire the frontend to use the gateway and auth?
