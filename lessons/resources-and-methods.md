---
layout: lesson
part: 2
slug: resources-and-methods
title: Resources and methods
permalink: /lessons/resources-and-methods/
---

## You already know

Alex adds a second service that also needs a user. The new service has its own paths, field names and API docs. Alex already knows the rule behind `GET /users/42`: the path names one record, and the method says what to do with it.

## The idea

**REST models a system as resources, and each HTTP method has a defined meaning.**

A resource is anything that a client can name, and each resource has a URI. An `ex:Task` that a team tracks is a resource. A client can name it with a path such as `/tasks/7`.

`GET` is safe. A client sends `GET` to read an `ex:Task`, and the request does not change it. The method reads a representation and does not change state.

`PUT` and `DELETE` are idempotent. Sending the same request twice gives the same result as sending it once. Two identical `PUT` requests that set the title of an `ex:Task` leave it with one title.

`POST` is neither safe nor idempotent. Each request can create another resource or change state again. Each `POST` that adds an `ex:Task` can create one more task.

## In Sequeless

Alex expects one route for each type, such as `ex:Task` and `ex:Project`. Sequeless has no such routes. It serves one set of routes for every type that the Ontology defines. The type is a path segment, so the same routes serve `Task`, `Project` and every other type.

```mermaid
flowchart TD
  R["/api/objects/{type}"] --> M1["GET browse and POST add"]
  R --> R2["/api/objects/{type}/{id}"]
  R2 --> M2["GET read, PUT replace, DELETE soft-delete"]
```

| Method | Route | Purpose | Success status |
|---|---|---|---|
| `GET` | `/api/objects/{type}` | Browse the objects of one type | 200 |
| `POST` | `/api/objects/{type}` | Add an object | 201, with `Location` and `ETag` |
| `GET` | `/api/objects/{type}/{id}` | Read one object | 200, with `ETag` |
| `PUT` | `/api/objects/{type}/{id}` | Replace all properties of an object | 200, with `ETag` |
| `DELETE` | `/api/objects/{type}/{id}` | Soft-delete an object | 204 |

The `{type}` segment takes a short name, such as `Task`, or the full IRI of the type. The `{id}` segment is the UUID of the object. A `PUT` also needs a version, which [lesson 6]({{ "/lessons/http-semantics/" | relative_url }}) explains.

Alex opens `ObjectsController.java` and finds the five object routes in the table. The complete method table is in the [contract of the REST API](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md). The object routes are in [ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java). The prefix `/api` comes from `sequeless.api.base-path` in [application.yaml](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/resources/application.yaml).

Sequeless has no login. Each call runs as an anonymous principal in one default tenant. The class comment of `ObjectsController` says that no inbound identity provider is wired up yet.

## Check yourself

1. Alex wants a method that reads an `ex:Task` and never changes it. Which method does Alex use, and which two methods are idempotent?

<details markdown="1">
<summary>Answer</summary>

`GET` is safe. `PUT` and `DELETE` are idempotent. `POST` is neither.

</details>

2. Alex adds a new type, `ex:Project`, to the Ontology. Does Alex need a new route for it?

<details markdown="1">
<summary>Answer</summary>

No. `/api/objects/{type}` and `/api/objects/{type}/{id}` serve every type. The `{type}` segment selects the type.

</details>

3. Alex adds an `ex:Task` with `POST`. What does the response return, and which headers come with it?

<details markdown="1">
<summary>Answer</summary>

It returns 201 Created. It has a `Location` header that names the new object, and an `ETag` header that holds its version.

</details>
