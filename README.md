# ecommerce-api-postman-suite
# E-Commerce API Portfolio Suite (Postman + JavaScript)

An end-to-end automated REST API test suite built with **Postman** and **JavaScript** against [FakeStoreAPI](https://fakestoreapi.com). Designed to mirror real-world mobile and e-commerce backend workflows—covering authentication, catalog validation, full CRUD cart operations, negative/boundary checks, and response-time SLAs.

## Key Features
- **Dynamic Request Chaining:** Automatically extracts and stores `auth_token` (JWT), `product_id`, and `cart_id` into Postman environment variables so requests run sequentially with zero hardcoded IDs.
- **Schema & Data-Type Validation:** Verifies required JSON keys, array structures, and strict data types (e.g., ensuring `price` is a positive number rather than a string) to prevent mobile client parsing crashes.
- **Negative & Security Testing:** Validates invalid passwords (`401 Unauthorized`), missing credentials (`400`/`401`, never `500`), and non-leaked tokens in error payloads.
- **Performance SLA Checks:** Enforces a configurable response-time threshold (`{{sla_ms}}`, default `2000ms`) across endpoints.
- **Boundary & Edge-Case Coverage:** Tests query parameters (`limit=3`) and non-existent resource IDs (`/products/999999`) to verify graceful handling without server crashes.

![Collection Runner Results](runner-results.png)

## Project Structure
```text
ecommerce-api-postman-suite/
├── E-Commerce_API_Portfolio_Suite.postman_collection.json
├── FakeStore_QA.postman_environment.json
└── README.md
