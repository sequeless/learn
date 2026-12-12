---
layout: lesson
part: 3
slug: iris-and-literals
title: IRIs and literals
permalink: /lessons/iris-and-literals/
---

## You already know

Alex sends the number `id = 42` to a partner system. The partner stores the number, but it cannot tell what 42 names. Only the database that holds the row knows that. A URL names a page, and any browser can open it, so this lesson builds on the URL.

## The idea

**An [IRI]({{ "/glossary/#iri" | relative_url }}) is a name that works everywhere.**

An IRI looks like a URL, but it does not have to open in a browser. It names a thing, a property or a type. For example, `https://sequeless.org/ns/ref#Task` names the type Task. Two systems that use the same IRI refer to the same thing.

A full IRI is long, so writers use a prefix. A prefix is a short name, such as `ex:`, that stands for the start of an IRI. If `ex:` stands for `https://sequeless.org/ns/ref#`, then `ex:Task` is the full IRI `https://sequeless.org/ns/ref#Task`.

```mermaid
flowchart LR
  short["ex:Task"] -->|expands to| full["https://sequeless.org/ns/ref#Task"]
```

A [literal]({{ "/glossary/#literal" | relative_url }}) is a value, such as the text `Write the report` or the number 3.5. A literal can carry a datatype.

The datatype tells a reader how to read the value. The datatype `xsd:decimal` means a decimal number. A literal with no datatype is a plain string.

```turtle
@prefix ex:  <https://sequeless.org/ns/ref#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:task42 ex:estimatedHours "3.5"^^xsd:decimal .
```

The subject and the predicate are IRIs. The object is a literal with the datatype `xsd:decimal`. The same triple with full IRIs needs no prefix:

```turtle
<https://sequeless.org/ns/ref#task42> <https://sequeless.org/ns/ref#estimatedHours> "3.5"^^<http://www.w3.org/2001/XMLSchema#decimal> .
```

[Lesson 9]({{ "/lessons/turtle/" | relative_url }}) explains the syntax of these examples.

## In Sequeless

Alex checks the names in the prototype before writing a file. The `sq:` namespace is `https://sequeless.org/ns/meta#`. Its vocabulary page is [Vocabulary]({{ "/vocabulary/" | relative_url }}) in this course. The product site serves its own page at [sequeless.org/ns/meta/](https://sequeless.org/ns/meta/) ([vocabulary.md](https://github.com/sequeless/sequeless.github.io/blob/main/vocabulary.md)).

The `ex:` prefix in [reference.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl) stands for `https://sequeless.org/ns/ref#`. Each type and each property has an IRI. A response gives the full IRI of the object's type in `typeIri` ([BusinessObjectResponse.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/BusinessObjectResponse.java)).

Facets on properties are keyed by property IRI. `QueryResult.facets` uses the full IRI of each faceted property as its key ([QueryResult.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/spi/query/QueryResult.java), [ReleasedBrowsePortAdapterTest.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/test/java/org/sequeless/app/query/ReleasedBrowsePortAdapterTest.java)). The state facet is the exception. Its key is `state`, not an IRI ([DefaultObjectQueryServiceStateTest.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/test/java/org/sequeless/app/query/DefaultObjectQueryServiceStateTest.java)).

When Sequeless validates an object, it names the object `urn:uuid:<id>` in the graph for that one object ([ShaclDataGraphBuilder.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/ShaclDataGraphBuilder.java)).

The Postgres codec for the properties tags each value with its kind, such as `decimal` or `dateTime` ([ValueJsonCodec.java](https://github.com/sequeless/sequeless-store/blob/main/store-postgres-jsonb-adapter/src/main/java/org/sequeless/store/postgres/ValueJsonCodec.java)).

The prototype's main still writes `https://sequeless.dev/ns/meta#` for `sq:` and `https://sequeless.dev/ns/ref#` for `ex:` in its copy of [reference.ttl](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/resources/ontology/reference.ttl). The course uses `sequeless.org`. Check the prefix lines of the file that you import.

## Check yourself

1. Alex's partner system receives the IRI `https://sequeless.org/ns/ref#Task`. Why can the partner use it without a shared database?

<details markdown="1">
<summary>Answer</summary>

An IRI is a global name, so any system can use it. A primary key has meaning only inside the database that holds it.

</details>

2. Alex maps `ex:` to `https://sequeless.org/ns/ref#`. What is the full IRI of `ex:estimatedHours`?

<details markdown="1">
<summary>Answer</summary>

`https://sequeless.org/ns/ref#estimatedHours`.

</details>

3. Alex writes `3.5` in one Turtle file and `"3.5"` in another. What is the difference?

<details markdown="1">
<summary>Answer</summary>

The unquoted 3.5 is a decimal with the datatype `xsd:decimal`. The quoted `"3.5"` has no datatype, so it is a plain string.

</details>
