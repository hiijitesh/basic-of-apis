# Basics of APIs

Study notes covering API fundamentals, HTTP protocols, data formats, authentication (Basic Auth, API keys, and OAuth), REST API design, real-time communication (polling and webhooks), and API implementation.

## Chapters

| Chapter | File | Core Topics |
| --- | --- | --- |
| Chapter 1: API Introduction | [Chapter 1 API introduction.md](./Chapter%201%20API%20introduction.md) | Servers, clients, APIs as machine-readable interfaces, system integrations |
| Chapter 2: API Protocols | [Chapter 2 API protocols.md](./Chapter%202%20API%20protocols.md) | HTTP request-response cycle, URLs, verbs (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), headers, bodies, status codes |
| Chapter 3: API Types & Formats | [Chapter 3 API types and formats.md](./Chapter%203%20API%20types%20and%20formats.md) | Internal, external, partner, and composite APIs; JSON vs. XML; `Content-Type` and `Accept` headers |
| Chapter 4: Authentication (Part 1) | [Chapter 4 API authentication, part 1 (basic vs. key).md](./Chapter%204%20API%20authentication%2C%20part%201%20%28basic%20vs.%20key%29.md) | Authentication vs. authorization, Basic Auth (Base64 `Authorization` header), API key authentication |
| Chapter 5: Authentication (Part 2 — OAuth) | [Chapter 5 API authentication, part 2 (OAuth).md](./Chapter%205%20API%20authentication%2C%20part%202%20%28OAuth%29.md) | OAuth 2.0 flow, callback URLs, authorization codes, access tokens, scopes, OAuth 1.0 differences |
| Chapter 6: API Design | [Chapter 6 API design.md](./Chapter%206%20API%20design.md) | REST vs. SOAP, resources and endpoints, linking resources, query strings, filtering, pagination |
| Chapter 7: Real-Time Communication | [Chapter 7 Real-time API communication.md](./Chapter%207%20Real-time%20API%20communication.md) | Client-driven vs. server-driven updates, polling, long polling, webhooks, subscription webhooks |
| Chapter 8: API Implementation | [Chapter 8 API implementation.md](./Chapter%208%20API%20implementation.md) | API documentation, generic HTTP clients, SDKs/client libraries, AI-assisted development |

## Chapter Overview

### 1. [API Introduction](./Chapter%201%20API%20introduction.md)
- Explains what an API is: a contract/interface allowing two separate systems (a **server** and a **client**) to exchange data programmatically.
- Contrasts human-facing websites with computer-friendly APIs for automation and app integrations.

### 2. [API Protocols](./Chapter%202%20API%20protocols.md)
- Breaks down **HTTP** and the **Request-Response Cycle**.
- **Request**: URL (resource address), method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), headers (`User-Agent`), and body.
- **Response**: Status codes (`200`, `404`, `503`), headers, and body.

### 3. [API Types and Formats](./Chapter%203%20API%20types%20and%20formats.md)
- Compares **internal**, **external**, **partner**, and **composite** APIs.
- Contrasts **JSON** (keys, values, arrays, nested objects) and **XML** (root/child nodes), and explains content negotiation via `Content-Type` and `Accept` headers.

### 4. [API Authentication, Part 1 (Basic vs. Key)](./Chapter%204%20API%20authentication%2C%20part%201%20%28basic%20vs.%20key%29.md)
- Covers **Basic Authentication** (Base64-encoded `username:password` in the `Authorization` header, `401` responses).
- Covers **API Key Authentication** (scoped keys passed via headers, query parameters, or request bodies to avoid sharing account passwords).

### 5. [API Authentication, Part 2 (OAuth)](./Chapter%205%20API%20authentication%2C%20part%202%20%28OAuth%29.md)
- Walks through the **OAuth 2.0** flow: user consent, callback URL redirect, authorization code exchange with client secret, access token usage, and token expiration/refresh.
- Contrasts **OAuth 1.0** (request tokens, non-expiring tokens, digital request signing) and explains **scopes** for granular authorization.

### 6. [API Design](./Chapter%206%20API%20design.md)
- Compares **REST** (resource-oriented, flexible) and **SOAP** (XML-based, strict enterprise contracts).
- Covers designing REST endpoints (`/orders`, `/orders/<order_id>`), associating resources (`/customers/5/orders` vs. flat IDs), query parameters, and **pagination** (`page`, `size`).

### 7. [Real-Time API Communication](./Chapter%207%20Real-time%20API%20communication.md)
- Contrasts client-driven integrations with server-driven updates.
- Explains **polling**, **long polling**, **webhooks** (client callback URLs receiving server pushes), and **subscription webhooks**.

### 8. [API Implementation](./Chapter%208%20API%20implementation.md)
- Covers reading **API documentation**, testing endpoints with generic HTTP clients, writing custom clients using **SDKs/client libraries**, and using AI tools or low-code platforms.
