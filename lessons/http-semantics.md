---
layout: lesson
part: 2
slug: http-semantics
title: HTTP semantics
permalink: /lessons/http-semantics/
---

## You already know

Alex edits an `ex:Task` after reading it. Another user changed the task in the meantime, and each API shapes its errors in its own way. Alex already knows optimistic locking with a version column.

## The idea

**HTTP has three standard features for choosing a format, guarding an update and reporting an error.**

Content negotiation lets the client choose a format. The client sends an `Accept` header that lists the media types it can read. For an `ex:Task`, it can ask for JSON or Turtle, and the server picks a representation that matches.

Conditional requests guard an update. The server sends an `ETag` with an `ex:Task`, such as `"3"`. The client sends that value back in an `If-Match` header, so the server can refuse a change to a version that has changed. A server can also require the header, and it answers 428 when the header is missing.

Problem details give errors a standard shape. RFC 9457 defines one JSON shape for errors. It has `type`, `title`, `status`, `detail` and `instance` members. A problem type can add its own members, such as a member that names the expected version of an `ex:Task`.

## In Sequeless

Alex sends a `PUT` to change an `ex:Task`. The request must carry a version, either in the body or in the `If-Match` header. Alex also sets the `Accept` header to choose the format of the response.

### Representations

Sequeless picks the representation of an object, a page of objects or a type detail from the `Accept` header.

| `Accept` header | Response body |
|---|---|
| Absent, `*/*` or `application/json` | JSON, with the keys `@context`, `@id` and `@type` added. A type detail gets only `@context` and `@type`. |
| `application/ld+json` | The same JSON, sent with the media type `application/ld+json` |
| `text/turtle` | Turtle, written from the same decorated JSON. Only object, page and type-detail responses have it. |
| Any other type | 406 problem with the type `not-acceptable` |

Turtle covers only object, page and type-detail responses. A `text/turtle` request for a body that Turtle does not cover, such as the transitions list, also gets 406. The export of the Ontology at `GET /api/ontology` is not part of this table. It always produces `text/turtle`. The code is in [JsonLdResponseAdvice.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/jsonld/JsonLdResponseAdvice.java), [JsonLdTurtleConverter.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/config/JsonLdTurtleConverter.java) and [JsonLdNotAcceptableAdvice.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/jsonld/JsonLdNotAcceptableAdvice.java).

### Versions, ETag and If-Match

Alex sends two requests for the same `ex:Task`. The first `PUT` has no version, so the server answers 428. The second `PUT` carries version 3, but the stored version is 4, so the server answers 409.

```mermaid
sequenceDiagram
  participant Client
  participant API
  Client->>API: PUT Task with no version
  API-->>Client: 428 precondition-required
  Client->>API: PUT Task with If-Match 3
  API-->>Client: 409 stale-object, stored version 4
```

- A response for one object carries an `ETag` with its version in quotes, such as `"3"`. Create, read, edit and transition responses carry it. The browse list does not. [ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java) sets it.
- `PUT` and the transition `POST` need a version. The version comes from the body, as `version` for `PUT` and as `expectedVersion` for the transition, or from the `If-Match` header. `DELETE` takes an optional `If-Match`.
- With neither source, the server returns 428 with the type `precondition-required`. This is the body, abridged:

```json
{
  "type": "https://sequeless.org/problems/precondition-required",
  "title": "Precondition required",
  "status": 428,
  "detail": "A version is required: supply either a body 'version' or an 'If-Match' header"
}
```

- When the body and the header both give a version, and the two differ, the server returns 400 with the type `bad-request`.
- When the stored version is not the expected one, the server returns 409 with the type `stale-object`. The problem also has an `expectedVersion` member. The exception class comes from a released library, so this repository shows only the mapping to 409.
- A transition that is not available returns 409 with the type `transition-not-available`. The problem has a `transitionName` member.
- The server removes one pair of surrounding quotes from `If-Match`. So `"3"` and `3` both work.
- Sequeless does not send 412. RFC 9110 uses 412 for a failed `If-Match`, but Sequeless uses 409 for a stale version.

The version rules are in [ApiExceptionAdvice.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/ApiExceptionAdvice.java) and in the version helpers of [ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java).

### Errors

Most errors are problem documents with the media type `application/problem+json`. Each problem type URI begins with `https://sequeless.org/problems/`. Earlier releases used `sequeless.dev`. A missing type (404) or a denied request (403) returns an `ErrorResponse`, which has a `message` member. A rejected ontology import (422) returns an `OntologyReportResponse`.

A validation error returns 400 with the type `validation`. It has a `source` member, which is `structural` or `shacl`, and a `violations` array. Each violation has `property`, `propertyIri` and `message`. The `property` and `propertyIri` members are null for a violation on the whole object.

## Check yourself

1. Alex sends a `PUT` for an `ex:Task` with no version in the body and no `If-Match` header. What does the server return?

<details markdown="1">
<summary>Answer</summary>

It returns 428 Precondition Required, with the problem type `precondition-required`.

</details>

2. Alex wants the Turtle of one `ex:Task`. Which `Accept` header and which request does Alex send?

<details markdown="1">
<summary>Answer</summary>

Alex sends `Accept: text/turtle` with `GET /api/objects/{type}/{id}`. The server then returns Turtle for that object.

</details>

3. Alex sends a `PUT` with `If-Match` set to 3, but the stored version is 4. Which status does Sequeless return?

<details markdown="1">
<summary>Answer</summary>

It returns 409 with the problem type `stale-object`. It does not return 412.

</details>
