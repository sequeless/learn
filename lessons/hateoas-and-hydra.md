---
layout: lesson
part: 2
slug: hateoas-and-hydra
title: HATEOAS and Hydra
permalink: /lessons/hateoas-and-hydra/
---

## You already know

Alex writes a client with hard-coded URLs. When the server changes a path, Alex edits the client or regenerates it from an OpenAPI file. Alex knows the client needs the whole map of the API before its first call.

## The idea

**HATEOAS means that the server tells the client what it can do next, with links in each response.**

HATEOAS stands for hypermedia as the engine of application state. Each response carries links to related resources and to actions. An `ex:Task` response can link to its `ex:Project`, so the client follows that link instead of building the URL itself.

The client follows those links, so it needs fewer fixed URLs. If the server moves an `ex:Task` to another path, the link in the response carries the new path.

Hydra is an RDF vocabulary for describing a web API. A Hydra document names the entry point, the types and their properties. For an `ex:Task`, it names the type and each property that the type has.

Hydra also has terms for operations, which describe the requests that a client can send to an `ex:Task`. Sequeless does not build those yet, as the note below explains.

## In Sequeless

Sequeless has a Discovery surface. It is the entry point, the API documentation and the Discovery link together, as the [system glossary](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#api) defines it. Alex builds a client on these parts. All of them are built:

- Every response from a REST controller carries this header: `Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"`. The header is added only to handlers in the org.sequeless.app.rest package, so Actuator and springdoc responses do not carry it.
- `GET /api/entrypoint` returns the entry point. Its only link goes to the API documentation. It has no links to the collections yet. The code is in [DiscoveryController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/hydra/DiscoveryController.java).
- `GET /api/doc` returns the ApiDocumentation. It has one `hydra:supportedClass` for each type of the Ontology, and each class lists its properties. The [ApiDocumentationMapper.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/hydra/ApiDocumentationMapper.java) file builds it.
- `GET /api/objects/{type}/{id}/transitions` lists the transitions that a user can fire from the object's current state. Each entry has `name`, `label`, `available` and `reason`. The `reason` is null when `available` is true. The list holds only user-fired transitions. An automation or a signal fires the others. The route is in [ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java).

Alex's client reads an object, then follows the `Link` header to `/api/doc`. The object response does not link to the transitions list, so the client already knows that path.

```mermaid
sequenceDiagram
  participant Client
  participant API
  Client->>API: GET /api/objects/Task/{id}
  API-->>Client: 200 with object and Link header
  Client->>API: GET /api/doc
  API-->>Client: 200 with one class per type
  Client->>API: GET /api/objects/Task/{id}/transitions
  API-->>Client: 200 with available and reason flags
```

The [APIs page]({{ "/apis/" | relative_url }}) compares OpenAPI with Hydra.

<div class="note" markdown="1">

**Proposed, not built:** Hydra operations. A Hydra operation would list, in the Discovery documents, the actions that a client can call. The ApiDocumentation has no operations.

</div>

## Check yourself

1. Alex reads the response headers of a Sequeless API call and wants the API documentation. Which header names it, and where does it point?

<details markdown="1">
<summary>Answer</summary>

The `Link` header has the rel `http://www.w3.org/ns/hydra/core#apiDocumentation`. It points to `/api/doc`.

</details>

2. Alex needs the transitions that a user can fire on one `ex:Task`. Which endpoint lists them?

<details markdown="1">
<summary>Answer</summary>

`GET /api/objects/{type}/{id}/transitions`. Each entry has an `available` flag, and a `reason` when the transition is not available.

</details>

3. Alex looks for Hydra operations in `/api/doc`. Are they built in Sequeless?

<details markdown="1">
<summary>Answer</summary>

No. They are proposed, not built. The ApiDocumentation at `/api/doc` describes types and properties only.

</details>
