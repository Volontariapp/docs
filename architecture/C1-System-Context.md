# C1 - System Context (Macro View)

Volontariapp separates synchronous requests from asynchronous processing: an HTTP request is acknowledged once the business write and its outbox row are committed, and the slower work (geocoding, social graph updates, ranking, file scanning) runs in the background.

The **System Context** (level 1 of the C4 model) shows Volontariapp as a black box and highlights how users and external systems interact with the platform.

## Context Diagram

```mermaid
flowchart TD
    %% System Context diagram for Volontariapp

    user(["User (volunteer / organizer)
    Uses the mobile or web app"])

    subgraph c1 ["Volontariapp ecosystem"]
        frontend["Nativapp (client)
        React Native mobile app (Expo)"]
        backend["Volontariapp backend
        Event-driven core system"]
    end

    user -- "Interacts with the UI" --> frontend
    frontend -- "API calls and WSS" --> backend
    frontend -- "Direct file upload (signed URL)" --> s3[("S3 object storage")]
    backend -- "Semantic judgment (optional)" --> jev["Jev (TypeSafe AI)"]
    backend -- "File storage and scanning" --> s3
```

## Components

### 1. Actors (users)
Volontariapp users fall into two main groups (both use the same system):
- **Volunteers**: look for events, follow organizations and read the news feed.
- **Organizers**: create events, manage participation and publish content.

### 2. The client (frontend / nativapp)
The direct point of contact with the user. The client is a "dumb client": it does not run complex business logic.
- It triggers an HTTP action (for example "create an event").
- It immediately shows a visual **pending** state (loading indicator).
- It listens to **ws-service** (WebSockets) for the server's feedback ("success" or "error"), which moves it to the **done** state.

### 3. External systems
- **S3 object storage** (MinIO): the client uploads images (posts, events, avatars, badge icons) directly through a signed URL; the bytes never go through the backend. See [File storage](../stockage-fichiers/README.md).
- **Jev (TypeSafe AI)**: an AI model called over HTTP (`POST /v1/systemone`) in the background by `worker-ranking` to judge how relevant an event is to a user. It is optional: it is used only when `RANKING_JEV_ENABLED` is on and `TYPESAFE_API_KEY` is set, sits behind a circuit breaker, and otherwise falls back to the structural score (`NoopRankingScorer`). See [Personalized ranking](../matching/README.md).

### 4. Volontariapp backend (the black box)
The core of the system, opened up in **[C2 - Containers](C2-Containers.md)**.
At this level of abstraction, the backend is responsible for:
- Authentication and authorization.
- Strict validation of business rules (Domain-Driven Design).
- Persistent storage of data.
- Asynchronous propagation of information (event-driven), so that an HTTP request is acknowledged without waiting for background work (for example geocoding or building the social graph) that can take several seconds.
