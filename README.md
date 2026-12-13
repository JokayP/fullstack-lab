# Fullstack Lab

**University lab · Web development and software testing** &nbsp; / &nbsp; [Español](README.es.md)

Two React applications explore different ways to handle data. **Paper & Form** saves products through a Java API. **Portal** combines characters, locations and episodes from the public Rick and Morty API in the browser.

![React](https://img.shields.io/badge/React-15516b?logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-235b9b?logo=typescript&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-35713c?logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-355772?logo=postgresql&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-425144?logo=vitest&logoColor=white)

| [Paper & Form](apps/storefront/README.md) | [Portal](apps/character-explorer/README.md) |
| --- | --- |
| ![Product catalog with prices and stock](docs/screenshots/storefront.jpg) | ![Character search and filters](docs/screenshots/character-explorer.jpg)<br>![Portal](docs/screenshots/portal-related-details.png) |
| Filter locally, add a product, edit stock or confirm deletion. | Search as you type and open a result to explore its location and episodes. |

[Mobile screenshots](docs/screenshots/mobile-review.jpg) · [Character details](docs/screenshots/portal-related-details.png)

## What happens when a save fails?

![Test sequence. A simulated HTTP 500 keeps the product name in the form.](docs/screenshots/save.gif)

The [Vitest component test](apps/storefront/src/App.test.tsx) submits a product named `Ruler` to a mocked API. It checks that the user sees an error, the name stays in the form, no new card appears and the save button is enabled again.

## Architecture and lessons from the lab

```mermaid
flowchart LR
  A["Paper & Form · React"] -->|/api/products| B["Spring Boot · Java 21"]
  B -->|JPA| C["PostgreSQL / H2"]
  D["Portal · React"] -->|REST| E["Rick and Morty API"]
```

- **Paper & Form** filters products already in memory. Typing does not trigger extra HTTP requests. A successful delete returns HTTP 204, so the [API client](apps/storefront/src/services/products-api.ts) skips JSON parsing.
- **Portal** groups related IDs and [matches records by ID](apps/character-explorer/src/services/character-directory.ts). This keeps episodes attached to the right character even when responses arrive out of order. The lab sets a four-second minimum loading time.

## Run locally

Use JDK 21, Node.js 22.12+ and npm 10+. Set `JAVA_HOME` to the JDK directory. From the repository root, open three terminals.

**1 · API** — On Windows, replace `bash ./mvnw` with `.\mvnw.cmd`.

```sh
bash ./mvnw --batch-mode --no-transfer-progress clean verify
java -jar target/products-crud-1.0.0.jar --spring.profiles.active=h2
```

**2 · [Paper & Form](http://127.0.0.1:5173)** — Wait for the [Products API](http://localhost:8080/api/products) to start.

```sh
npm ci
npm run dev:store
```

**3 · [Portal](http://127.0.0.1:5174)** — Once npm has installed dependencies, start Portal. It needs internet access only for external data.

```sh
npm run dev:characters
```

H2 stores demo records in `data/products`. The API is for local practice and has no authentication. Use sample data only.

## Verification and deployment

Local verification on 13 December 2026 passed **50 tests**.

| Suite | Command | Coverage examples |
| --- | --- | --- |
| [Vitest](docs/FRONTEND_VERIFICATION.md) · 42 | `npm run verify` | Search, cancellation, retries and malformed responses |
| [Spring Boot](src/test/java/com/example/products/ProductApiTest.java) · 8 | `bash ./mvnw verify` | CRUD, input validation and CORS with in-memory H2 |

[GitHub Actions](.github/workflows) checks both builds. The [EC2 workflow](docs/EC2_CONTINUOUS_DEPLOYMENT.md) packages releases and can deploy from `main` when the lab environment is configured.

[API contract, PostgreSQL and troubleshooting](docs/REFERENCE.md) · [Integración del frontend en español](docs/CONNECT_FRONTEND_ES.md)
