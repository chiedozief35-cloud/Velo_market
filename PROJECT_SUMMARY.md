# VeloMarket Project Summary

**Project owner and accountable engineer** — Chiedozie, Senior DevOps Engineer

## Purpose

VeloMarket is a bicycle marketplace demo and a Docker Compose teaching project. The storefront lets visitors browse a sample catalog, save bikes, and submit inquiries. Separate services supply sample reviews, sales offers, and workshop availability. The project demonstrates how to build, publish, and run independently packaged services behind a single browser-facing application.

## Architecture

The web service serves the storefront and its JSON API from one Node.js process. Browser requests stay on the storefront origin. The web service handles catalog and inquiry requests directly and forwards reviews, offers, and workshop requests to their respective services over the Compose network.

```mermaid
flowchart LR
    Browser["Browser"] -->|"Host port 8080"| Web["Web service · 3000"]
    Web -->|"HTTP · 3001"| Reviews["Reviews service"]
    Web -->|"HTTP · 3002"| Offers["Offers service"]
    Web -->|"HTTP · 3003"| Workshop["Workshop service"]
```

| Compose service | Container port | Responsibility | Published image |
| --- | ---: | --- | --- |
| `web` | 3000 | Serves the frontend, owns the catalog and inquiry API, and routes requests to the other services | `macdozzy/velomarket-web:v1.0.0` |
| `reviews-service` | 3001 | Returns sample customer reviews from `GET /reviews` | `macdozzy/velomarket-reviews:v1.0.0` |
| `offers-service` | 3002 | Returns sample promotions from `GET /offers` | `macdozzy/velomarket-offers:v1.0.0` |
| `workshop-service` | 3003 | Returns sample service windows from `GET /slots` | `macdozzy/velomarket-workshop:v1.0.0` |

All four services use Node.js built-in modules and have no third-party npm dependencies. The browser uses HTML, CSS, and vanilla JavaScript. Catalog and hero photos are fetched from Unsplash by the browser. Only the web service publishes a host port. Compose resolves the backend service names on its default network. [Compose configuration](docker-compose.yml)

## Storefront and data flows

1. **Browse and filter bikes.** The web service starts with six catalog entries across five bike categories. The browser requests matching bikes as filters change. Search matches brand, model, bike type, and city without regard to case. Type and frame filters match their selected values, and the price filter applies an inclusive upper bound. The storefront formats prices in US dollars. [Catalog and filtering](server.js)
2. **Save bikes.** The browser stores bike IDs in `localStorage`, so saved selections persist in that browser across reloads. The Saved view reads from the currently loaded inventory results. Active filters can therefore hide a saved bike while it still contributes to the saved count. [Frontend logic](public/app.js)
3. **Submit an inquiry.** The request drawer sends a name, phone number, bike ID, and optional message as JSON. The web service assigns an ID and timestamp, stores the record in memory, and returns a confirmation. Restarting the web process clears those records. The project has no workflow to notify an advisor or retrieve inquiries. [Inquiry form](public/index.html) · [Inquiry API](server.js)
4. **View reviews, offers, and workshop windows.** The browser requests all three sections and aggregate service health in parallel. Each backend serves a static sample dataset. The workshop service lists availability without reserving appointments. If any of the four requests fails, the storefront shows an unavailable state for the three service panels. [Frontend logic](public/app.js) · [Backend services](services/)

## Browser-facing API

| Method and path | Response or behavior |
| --- | --- |
| `GET /` | Returns the storefront HTML. |
| `GET /api/bikes` | Returns `{ bikes }`. Accepts `search`, `type`, `frame`, and `maxPrice` query parameters. |
| `GET /api/stats` | Returns `totalBikes`, `averagePrice`, `inquiries`, and `categories`. Catalog statistics cover the full sample inventory. The inquiry count comes from the current web process. |
| `POST /api/inquiries` | Accepts JSON with `name`, `phone`, `bikeId`, and optional `message`. Returns `201` with the stored record and confirmation on success. Missing required fields or invalid JSON produce `400`. |
| `GET /api/reviews` | Returns `{ reviews }` from the reviews service. |
| `GET /api/offers` | Returns `{ offers }` from the offers service. |
| `GET /api/workshop-slots` | Returns `{ slots }` from the workshop service. |
| `GET /api/health` | Returns the web status and a `dependencies` array containing each backend status. The route can return HTTP `200` with a dependency marked `unavailable`. |

The three data proxy routes return `502` when their upstream service cannot provide a successful JSON response. [API handlers](server.js)

## Container build and local operation

Each service has its own Dockerfile. All four use `node:24-alpine`, copy the files required at runtime, and run as the non-root `node` user. The web image also includes the `public/` directory. The web container checks its local `/api/bikes` endpoint. Each backend checks its local `/health` endpoint. A healthy web container confirms that the catalog endpoint responds. Use `/api/health` to check its connectivity to the backends.

The repository's Compose file builds from source and maps host port `8080` to container port `3000`. For a local run that binds the storefront to loopback only, set the mapping to `127.0.0.1:8080:3000` in the run configuration.

```bash
docker compose up --build -d --wait
docker compose ps
curl -fsS http://127.0.0.1:8080/api/health
curl -fsS 'http://127.0.0.1:8080/api/bikes?type=Road&maxPrice=5000'
```

Open `http://127.0.0.1:8080` to use the storefront. Run `docker compose stop` to stop the containers for this Compose project.

The web service takes its backend addresses from `REVIEWS_SERVICE_URL`, `OFFERS_SERVICE_URL`, and `WORKSHOP_SERVICE_URL`. Compose sets these variables to service names and internal ports. Outside Compose, the web service defaults to the three backend ports on localhost. Each process also accepts a `PORT` override. [Source and Compose run commands](README.md) · [Web configuration](server.js)

## Verification completed

- `docker compose build` completed for all four images. Compose configuration and JavaScript syntax checks passed.
- All four `v1.0.0` tags were pushed to Docker Hub. A remote manifest inspection confirmed each digest matched the digest reported by its push.
- A separate local Compose run pulled those published images by digest and bound the storefront to loopback. All four containers reached `healthy`. Live HTTP checks passed for the storefront, inventory, reviews, offers, workshop availability, and aggregate backend health.
- The live checks covered read endpoints. They did not exercise inquiry submission, browser interactions, or a production deployment.

## Current scope and production considerations

VeloMarket demonstrates catalog browsing and service composition. Checkout, payments, accounts, and live workshop bookings are outside the current implementation. Catalog records and backend datasets are defined in source. Inquiry records live in a single process, and saved bikes are local to the browser.

Before using the inquiry form with real customer contact details, define retention and access controls, add durable storage and an advisor workflow, validate bike IDs and field lengths, and add request limits. The current API echoes the submitted contact details to the caller and retains accepted inquiries in an unbounded in-memory array.

The repository has no automated test suite or CI/CD workflow. The container probes and aggregate health route provide basic operational signals. Production use would also need security scanning, centralized telemetry, and explicit upstream request timeouts.

## Repository guide

| Path | Contents |
| --- | --- |
| [`README.md`](README.md) | Build, run, service-check, and image-publishing commands |
| [`docker-compose.yml`](docker-compose.yml) | Build contexts, image names, networking, and service configuration |
| [`Dockerfile`](Dockerfile) and [`server.js`](server.js) | Web image and Node.js server |
| [`public/`](public/) | Storefront markup, styles, and browser JavaScript |
| [`services/`](services/) | Source, package metadata, and Dockerfiles for reviews, offers, and workshop |
