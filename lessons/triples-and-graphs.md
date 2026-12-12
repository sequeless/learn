---
layout: lesson
part: 3
slug: triples-and-graphs
title: Triples and graphs
permalink: /lessons/triples-and-graphs/
---

## You already know

Alex stores each task as one row in a `task` table. The `project_id` column points to a row in the `project` table. That link works only inside one database. A row holds facts about one thing, and this lesson builds on the foreign key, a link from one row to another.

## The idea

**A fact is a [triple]({{ "/glossary/#triple" | relative_url }}) with three parts: a subject, a predicate and an object.**

The subject names the thing that the fact is about. In the first row of the table below, the subject is task 42.

The predicate names the property. In the second row, the predicate is estimated hours.

The object gives the value, or it names another thing. In the first row, the object is project 7. In the second row, the object is the number 3.5.

| Subject | Predicate | Object |
|---|---|---|
| task 42 | belongs to | project 7 |
| task 42 | estimated hours | 3.5 |

Each row of the table is one triple. A foreign key is one kind of triple: the column name is the predicate.

A set of triples is a [graph]({{ "/glossary/#graph" | relative_url }}). Triples can share a subject or an object, so the facts form a network of linked nodes. Any program can merge two graphs. The merged graph holds every triple of both graphs, and a triple that appears in both counts once. For example, two services that both send the triple of task 42 give one copy of it.

## In Sequeless

Alex starts with the product site. Its hero shows one triple as a diagram. The diagram reads `ex:Order42`, `ex:total` and `129.00`, and it labels the parts subject, predicate and object ([hero markup](https://github.com/sequeless/sequeless.github.io/blob/main/index.html)). They then compare that triple with a task.

Alex then models a task in the example domain of this course. A task belongs to a project and has an estimate. The predicates come from [reference.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl).

```turtle
@prefix ex: <https://sequeless.org/ns/ref#> .

ex:task42 ex:belongsToProject ex:project7 .
ex:task42 ex:estimatedHours 3.5 .
```

[Lesson 9]({{ "/lessons/turtle/" | relative_url }}) explains this syntax. Read each line as one triple. Together, the two lines form a small graph:

```mermaid
flowchart LR
  t42["ex:task42"] -->|ex:belongsToProject| p7["ex:project7"]
  t42 -->|ex:estimatedHours| h35["3.5"]
```

Sequeless does not keep these triples in a triple store. The [Store](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#reading-and-changing-state) keeps each object as one row of the table `sq_object` in PostgreSQL. The column `props` holds the properties as JSONB ([PostgresObjectStore.java](https://github.com/sequeless/sequeless-store/blob/main/store-postgres-jsonb-adapter/src/main/java/org/sequeless/store/postgres/PostgresObjectStore.java)).

Sequeless builds the triples of an object only when a request or a check needs them. A Turtle response builds a Jena model from the JSON-LD of the response body. That body can be an object, a page or a type detail ([JsonLdTurtleConverter.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/config/JsonLdTurtleConverter.java)). [Lesson 10]({{ "/lessons/json-ld/" | relative_url }}) explains that response. The SHACL check builds a graph for one object ([ShaclDataGraphBuilder.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/ShaclDataGraphBuilder.java)). [Lesson 13]({{ "/lessons/shacl/" | relative_url }}) explains that check.

The prototype has no SPARQL endpoint and no RDF store. Its architecture decision record says: "The app adds no SPARQL endpoint and no RDF store." ([ADR 0001](https://github.com/sequeless/sequeless-prototype/blob/main/docs/adr/0001-one-body-for-json-and-json-ld.md)).

## Check yourself

1. Alex reads the line `ex:task42 ex:estimatedHours 3.5 .`. Which part is the subject, and which part is the object?

<details markdown="1">
<summary>Answer</summary>

`ex:task42` is the subject. The number `3.5` is the object.

</details>

2. Alex asks whether the Store keeps each task as a set of triples. What is the answer?

<details markdown="1">
<summary>Answer</summary>

No. The Store keeps each object as one JSONB row in PostgreSQL. It builds the triples of an object only when a response or a check needs them.

</details>

3. Two services each send Alex a graph that holds the same triple. What does the merged graph hold?

<details markdown="1">
<summary>Answer</summary>

The triples of both graphs. A triple that both graphs hold appears once.

</details>
