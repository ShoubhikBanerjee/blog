---
title: "Minimal modular-monolith starter for Go REST APIs released"
slug: "minimal-modular-monolith-starter-for-go-rest-apis-released"
description: "A new minimal modular-monolith starting point for REST APIs in Go on `net/http` has been released. The project enforces Clean Architecture layers through architecture tests, implements RFC 9457..."
date: 2026-11-30T18:09:48+05:30
tags: [Go, CleanArchitecture, ModularMonolith, OpenTelemetry, PostgreSQL, DevTools]
categories: ["AI", "Software Engineering", "Web Development", "Databases", "Observability"]
image: "https://avatars.githubusercontent.com/u/71829822?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Minimal modular-monolith starter for Go REST APIs released

A new minimal modular-monolith starting point for REST APIs in Go on `net/http` has been released. The project enforces Clean Architecture layers through architecture tests, implements RFC 9457 errors, and integrates PostgreSQL via `pgx` and `goose`, OpenTelemetry, and an `AGENTS.md` file defining rules for human developers and coding agents.

## 🔍 Overview
The core is a minimal, REST-first starting point for HTTP APIs in Go. It ships with one reference module, `article`, and provides seams commonly needed by services, including units of work, settings per module, authentication, and in-process events.

## 🧩 How it works
Feature modules live under `internal/modules`, each containing Clean Architecture layers: a domain, use cases that own their ports, a REST transport, and a Postgres gateway. These are served by `net/http` over shared platform packages.

Key architectural enforcement includes:
*   Entities guard their own state.
*   Use cases return plain output models.
*   Ports belong to the use cases.
*   A test enforces the import rules to keep the architecture honest.

Units of work allow repositories to run on a pool or a transaction, ensuring writes across multiple repositories commit or roll back together; updates hold the entity's row lock.

## ⚙️ Key details
*   **HTTP & Middleware:** Uses `net/http` routing with `ServeMux` patterns, graceful shutdown, and health/readiness probes. Middleware includes request IDs, structured access logs, panic recovery, security headers, CORS, and body limits. Client IPs are derived from `X-Forwarded-For` only behind trusted proxies.
*   **Errors & Validation:** Implements RFC 9457 problem responses with stable error codes and request IDs. Validation messages are designed to never repeat the submitted value.
*   **Database:** PostgreSQL connectivity via `pgx` with embedded `goose` migrations that tolerate versions merged out of order.
*   **Authentication:** An authentication seam supports any credential scheme with roles. JWT access tokens plug into this, alongside bcrypt password hashing and random codes/tokens for a sign-in module.
*   **Background Jobs:** Email is sent over SMTP through a bounded background queue so requests do not wait for the mail server.
*   **Security:** Secret settings (passwords, tokens, connection strings) are kept out of logs and formatted output.
*   **Lifecycle:** Components run and stop together, with resources closed in reverse order.
*   **Observability:** Production logging uses `log/slog` in text or JSON. OpenTelemetry traces and metrics include W3C trace context, spans per request and SQL query, request/query durations, connection pool statistics, and Go runtime metrics. Data is pushed over OTLP/HTTP to a collector. Request IDs equal the trace ID.
*   **Configuration & Docs:** Configuration is read from environment variables with an optional `.env` file; each module reads its own settings. OpenAPI is generated from handler annotations and served with Swagger UI.

## 🚀 Availability
A compose profile is provided that includes an OpenTelemetry Collector and Jaeger.

#Go #CleanArchitecture #ModularMonolith #OpenTelemetry #PostgreSQL #DevTools

---

*Source: [snykk/go-rest-boilerplate](https://github.com/snykk/go-rest-boilerplate)*
