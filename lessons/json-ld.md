---
layout: lesson
part: 3
slug: json-ld
title: JSON-LD
permalink: /lessons/json-ld/
---

## You already know

Alex writes a client for a JSON response with keys such as `title` and `estimatedHours`. The client code maps `title` to a field of its own class. The response itself does not say what each key means. This lesson builds on that mapping from JSON fields to class fields.

## The idea

**[JSON-LD]({{ "/glossary/#json-ld" | relative_url }}) is JSON that is also RDF.**

A JSON-LD document has a context. The context maps each short key to an IRI. For example, the key `title` can map to `https://sequeless.org/ns/ref#title`.

```mermaid
flowchart LR
  title["JSON key: title"] -->|context maps to| titleIri["https://sequeless.org/ns/ref#title"]
  hours["JSON key: estimatedHours"] -->|context maps to| hoursIri["https://sequeless.org/ns/ref#estimatedHours"]
```

Two keys have a special role. `@id` gives the identity of the thing. `@type` gives its type. For example, the `@type` of a task is `https://sequeless.org/ns/ref#Task`.

A JSON-LD reader turns each key into an IRI, so the document becomes triples. The example below describes one task.

```json
{
  "@context": {
    "title": "https://sequeless.org/ns/ref#title",
    "estimatedHours": {
      "@id": "https://sequeless.org/ns/ref#estimatedHours",
      "@type": "http://www.w3.org/2001/XMLSchema#decimal"
    }
  },
  "@id": "https://example.org/api/objects/Task/42",
  "@type": "https://sequeless.org/ns/ref#Task",
  "title": "Write the report",
  "estimatedHours": "3.5"
}
```

The context does the work of prefixes in this document. The `@type` inside the `estimatedHours` entry makes the string `"3.5"` a decimal value.

## In Sequeless

Alex asks the prototype for the context of the type `Task`. Each type has a [Context document](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#api). `GET /api/types/{type}/context` returns it with the media type `application/ld+json`. Use the short name of the type, such as `Task` ([TypeContextController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/TypeContextController.java)). The base path `/api` comes from [application.yaml](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/resources/application.yaml).

An IRI in place of the short name gives 404 ([TypeContextController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/TypeContextController.java)). The response carries an `ETag` with the Ontology version, and `Cache-Control: no-cache` ([TypeContextController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/TypeContextController.java)).

An object response is JSON and JSON-LD at the same time. With no `Accept` header, or with `application/json`, the object has the keys `@context`, `@id` and `@type` ([rest-api.md](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md)). With `Accept: application/ld+json`, the same body has that media type. The setting `sequeless.api.json-ld.enabled` is `true` by default ([application.yaml](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/resources/application.yaml)).

With `Accept: text/turtle`, `JsonLdTurtleConverter` writes the same data as Turtle. The object, page and type detail bodies take this path ([rest-api.md](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md)). The converter supports only `text/turtle`, and it reads no request body ([JsonLdTurtleConverter.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/config/JsonLdTurtleConverter.java)). [JsonLdConfiguration.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/config/JsonLdConfiguration.java) adds the converter to the message converters.

Without a base IRI, the `@id` values are relative, such as `/api/objects/Project/<id>` ([rest-api.md](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md)). The setting `sequeless.api.base-iri` makes them absolute ([rest-api.md](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md)).

The context marks `properties` and `references` with `@nest`. The keys inside those objects therefore use the same context ([TypeContexts.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/jsonld/TypeContexts.java)).

The prototype adds no SPARQL endpoint and no RDF store. Turtle is a view of one response ([ADR 0001](https://github.com/sequeless/sequeless-prototype/blob/main/docs/adr/0001-one-body-for-json-and-json-ld.md)).

The prototype's main still writes `https://sequeless.dev/ns/api#` for its `api:` terms ([TypeContexts.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/jsonld/TypeContexts.java)). Its ontology copy, [reference.ttl](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/resources/ontology/reference.ttl), uses `sequeless.dev` too. This course uses `sequeless.org`.

## Check yourself

1. Alex reads a JSON-LD document with the key `title`. What does the `@context` say about that key?

<details markdown="1">
<summary>Answer</summary>

It maps `title` to an IRI, so a reader knows what the key means.

</details>

2. Alex needs the context document of the type `Task` in the prototype. Which URL serves it?

<details markdown="1">
<summary>Answer</summary>

`/api/types/Task/context`, under the base path `/api`. It returns the media type `application/ld+json`.

</details>

3. Alex sends `Accept: text/turtle` for a task. What does the response contain?

<details markdown="1">
<summary>Answer</summary>

The same data as Turtle, written by JsonLdTurtleConverter. Turtle is a view of one response, not a query.

</details>
