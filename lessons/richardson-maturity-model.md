---
layout: lesson
part: 2
slug: richardson-maturity-model
title: The Richardson Maturity Model
permalink: /lessons/richardson-maturity-model/
---

## You already know

Alex calls an API that its documentation describes as RESTful. Every call goes to one URL, usually with `POST`, and the body names the action. Alex sees a remote procedure call with a REST label on it.

## The idea

**Leonard Richardson described four levels of REST maturity, and each level adds one idea to the level below it.**

Level 0 has one endpoint. An API at this level sends every call, such as adding or reading an `ex:Task`, to one URI with one HTTP method.

Level 1 adds resources. Each `ex:Task` gets its own URI, such as `/tasks/7`, so a client can name the record it wants.

Level 2 adds HTTP methods and status codes. A `GET` reads an `ex:Task`, and a request that adds one returns 201 Created. Each method and each status code has its defined meaning.

Level 3 adds hypermedia controls. A response for an `ex:Task` carries links, and the links tell the client what it can do next. Level 3 is the part that [lesson 5]({{ "/lessons/hateoas-and-hydra/" | relative_url }}) covers as HATEOAS.

The four levels form a chain, as this flow shows.

```mermaid
flowchart LR
  L0["Level 0: one endpoint"] --> L1["Level 1: resources"]
  L1 --> L2["Level 2: methods and status codes"]
  L2 --> L3["Level 3: hypermedia controls"]
```

## In Sequeless

Alex sends a request for an `ex:Task` to the Sequeless API. Sequeless is at level 3. Levels 1 and 2 are built.

Each object has its own URI, such as `/api/objects/Task/{id}`. This is the level 1 idea, which [lesson 3]({{ "/lessons/resources-and-methods/" | relative_url }}) explains. Each response uses a status code with its meaning. A new object returns 201. A `PUT` without a version returns 428.

Level 3 is built in these parts:

- Every response from a REST controller carries a `Link` header. The header names the API documentation at `/api/doc`. The interceptor that adds it is [ApiDocumentationLinkInterceptor.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/hydra/ApiDocumentationLinkInterceptor.java).
- A new object returns a `Location` header with the path of the new object.
- In a JSON-LD response, each object and each reference carries an `@id` with its URI.
- The Discovery documents at `/api/entrypoint` and `/api/doc` describe the API. The `/api/doc` document lists the types of the current Ontology. [ApiDocumentationMapper.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/hydra/ApiDocumentationMapper.java) builds them from the schema.

<div class="note" markdown="1">

**Proposed, not built:** Hydra operations. An operation would tell a client which actions it can call. The Discovery documents do not describe operations. The [APIs page]({{ "/apis/" | relative_url }}) says that operations are the missing piece for the full hypermedia idea. Read level 3 with that limit in mind.

</div>

## Check yourself

1. Alex sends every call of a service to one URL, usually with `POST`. Which level of the model is that?

<details markdown="1">
<summary>Answer</summary>

Level 0 has one endpoint that receives every call, usually with one HTTP method.

</details>

2. Alex wants each `ex:Task` to have its own URI. Which level adds this idea?

<details markdown="1">
<summary>Answer</summary>

Level 1 adds resources. Each resource has its own URI.

</details>

3. Which part of level 3 is not built in Sequeless?

<details markdown="1">
<summary>Answer</summary>

Hydra operations are not built. They would tell a client which actions it can take. Sequeless has the `Link` header and the Discovery documents, but no operations.

</details>
