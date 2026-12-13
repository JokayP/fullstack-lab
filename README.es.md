# Fullstack Lab

**Laboratorio universitario · Desarrollo web y pruebas de software** &nbsp; / &nbsp; [English](README.md)

Dos aplicaciones de React exploran cómo manejar datos. **Paper & Form** guarda productos mediante una API en Java. **Portal** combina personajes, ubicaciones y episodios de la API pública de Rick and Morty en el navegador.

![React](https://img.shields.io/badge/React-15516b?logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-235b9b?logo=typescript&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-35713c?logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-355772?logo=postgresql&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-425144?logo=vitest&logoColor=white)

| [Paper & Form](apps/storefront/README.md) | [Portal](apps/character-explorer/README.md) |
| --- | --- |
| ![Catálogo con precios y existencias](docs/screenshots/storefront.jpg) | ![Búsqueda de personajes y filtros](docs/screenshots/character-explorer.jpg)<br>![Portal](docs/screenshots/portal-related-details.png) |
| Filtra el catálogo, agrega un producto, modifica las existencias o confirma una eliminación. | Busca al escribir y abre un resultado para consultar su ubicación y episodios. |

[Vistas móviles](docs/screenshots/mobile-review.jpg) · [Ficha de personaje](docs/screenshots/portal-related-details.png)

## ¿Qué ocurre si falla el guardado?

![Secuencia de prueba. Tras un error HTTP 500 simulado, el nombre permanece en el formulario.](docs/screenshots/save-es.gif)

La [prueba de componente con Vitest](apps/storefront/src/App.test.tsx) envía un producto llamado `Ruler` a una API simulada. Comprueba que aparezca un aviso, que el formulario conserve el nombre, que el catálogo no agregue una tarjeta y que el botón de guardar se habilite de nuevo.

## Arquitectura y aprendizajes

```mermaid
flowchart LR
  A["Paper & Form · React"] -->|/api/products| B["Spring Boot · Java 21"]
  B -->|JPA| C["PostgreSQL / H2"]
  D["Portal · React"] -->|REST| E["Rick and Morty API"]
```

- **Paper & Form** filtra los productos en memoria sin hacer otra petición al escribir. Al eliminar un producto, la API responde con HTTP 204 y el [cliente](apps/storefront/src/services/products-api.ts) evita leer un cuerpo JSON vacío.
- **Portal** agrupa las solicitudes y [relaciona registros por identificador](apps/character-explorer/src/services/character-directory.ts). Así cada episodio corresponde al personaje correcto aunque cambie el orden de los resultados. El ejercicio establece una carga mínima de cuatro segundos.

## Ejecución local

Usa JDK 21, Node.js 22.12+ y npm 10+. Configura `JAVA_HOME` con la ruta del JDK. Abre tres terminales en la raíz del repositorio.

**1 · API** — En Windows, sustituye `bash ./mvnw` por `.\mvnw.cmd`.

```sh
bash ./mvnw --batch-mode --no-transfer-progress clean verify
java -jar target/products-crud-1.0.0.jar --spring.profiles.active=h2
```

**2 · [Paper & Form](http://127.0.0.1:5173)** — Espera a que arranque la [API de productos](http://localhost:8080/api/products).

```sh
npm ci
npm run dev:store
```

**3 · [Portal](http://127.0.0.1:5174)** — Una vez instaladas las dependencias, inicia Portal. Consulta datos externos por internet.

```sh
npm run dev:characters
```

H2 conserva los registros en `data/products`. La API de práctica local carece de autenticación. Usa solo datos de ejemplo.

## Pruebas y despliegue

La verificación local del 13 de diciembre de 2026 superó **50 pruebas**.

| Conjunto | Comando | Ejemplos verificados |
| --- | --- | --- |
| [Vitest](docs/FRONTEND_VERIFICATION.md) · 42 | `npm run verify` | Búsqueda, cancelación, reintentos y respuestas inválidas |
| [Spring Boot](src/test/java/com/example/products/ProductApiTest.java) · 8 | `bash ./mvnw verify` | CRUD, validación de datos y CORS con H2 en memoria |

[GitHub Actions](.github/workflows) verifica ambas compilaciones. El [flujo de EC2](docs/EC2_CONTINUOUS_DEPLOYMENT.md) prepara las versiones y permite desplegar desde `main` cuando el entorno de prácticas está configurado.

[Contrato de la API, PostgreSQL y solución de problemas](docs/REFERENCE.md) · [Integración del frontend en español](docs/CONNECT_FRONTEND_ES.md)
