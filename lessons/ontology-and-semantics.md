---
layout: lesson
part: 1
slug: ontology-and-semantics
title: Ontology and semantics
permalink: /lessons/ontology-and-semantics/
---

## You already know

Alex finds a column named `total` in a table. Alex cannot tell whether the total includes tax, or whether zero is allowed. The answer lives in a wiki page, in a code comment or in a colleague's head. A database schema says what a column holds, but it does not say what the number means. Like a database schema, an ontology describes data before the data arrives.

## The idea

**Semantics is meaning that a machine can read, and an ontology is the written model that carries it.**

A program that reads semantic data does not need a person to explain it. It can check the data, combine it with other data and draw conclusions from it.

An ontology is a written model of a domain. It names four things: the kinds of things, their properties, their relations and their rules.

```mermaid
flowchart LR
  Ontology --> Kinds["Kinds of things, such as ex:Task"]
  Ontology --> Properties["Properties, such as ex:title"]
  Ontology --> Relations["Relations, such as ex:belongsToProject"]
  Ontology --> Rules["Rules, such as ex:TaskShape"]
```

The kinds of things come first. For example, `ex:Task` is a kind of `ex:WorkItem`.

Properties and relations follow. An `ex:Task` has an `ex:title`, and it belongs to an `ex:Project` through `ex:belongsToProject`.

Rules come last. `ex:TaskShape` limits `ex:estimatedHours` to values from 0 to 1000.

Two languages write most ontologies. OWL describes what things are and how they relate, such as `ex:Task` as a kind of `ex:WorkItem`. SHACL checks data against rules that it must meet, such as `ex:TaskShape`. Both are standards of the World Wide Web Consortium.

## In Sequeless

Alex wants to see how Sequeless writes `ex:Task`, so they start with the Ontology. The [Ontology](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it) is OWL and SHACL source, written as a document. An author imports it in Turtle with `POST /api/ontology`, and `GET /api/ontology` exports it. Both routes are in [`OntologyController.java`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/OntologyController.java). [Lesson 9]({{ "/lessons/turtle/" | relative_url }}) explains Turtle.

The Ontology compiles into a Schema and a Behaviour. [`JenaOntologyPort.java`](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/JenaOntologyPort.java) implements the readers of both. Each activation of an Ontology is an [Ontology version](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it). The Schema and the Behaviour of one activation carry the same number. The [`OntologyAdministration` port](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-core/src/main/java/org/sequeless/ontology/api/OntologyAdministration.java) says so in its contract. The Postgres store keeps each Ontology document in the [`sq_ontology_document` table](https://github.com/sequeless/sequeless-store/blob/main/store-postgres-jsonb-adapter/src/main/resources/db/migration/sequeless/postgres/V1__objects_ontology_outbox.sql), with a `version` column and an `active` flag.

OWL describes the types. Alex opens [`reference.ttl`](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl) to read the example domain of this course. The prefix `ex:` names its types. In that file, `ex:Task` is a subclass of `ex:WorkItem`, and `owl:maxCardinality` restrictions set how many values a property may have. [Lesson 11]({{ "/lessons/rdfs-and-owl/" | relative_url }}) and [lesson 12]({{ "/lessons/open-world-and-reasoning/" | relative_url }}) explain these terms.

SHACL enforces the rules. The same `reference.ttl` holds `sh:NodeShape` shapes, such as `ex:TaskShape`, which has `sh:targetClass ex:Task`. [`ShaclValidationPort.java`](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/ShaclValidationPort.java) checks an object against these shapes. [Lesson 13]({{ "/lessons/shacl/" | relative_url }}) explains them.

Alex might expect a triple store and a SPARQL endpoint. Sequeless has neither. The [prototype ADR 0001](https://github.com/sequeless/sequeless-prototype/blob/main/docs/adr/0001-one-body-for-json-and-json-ld.md) says the app adds no RDF store. The Postgres store keeps each object as a JSONB row, as [the first migration](https://github.com/sequeless/sequeless-store/blob/main/store-postgres-jsonb-adapter/src/main/resources/db/migration/sequeless/postgres/V1__objects_ontology_outbox.sql) defines. The prototype's REST API lists no SPARQL route in its [REST API contract](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md).

## Check yourself

1. A colleague asks whether the column `total` includes tax. Can a database schema answer that question?

<details markdown="1">
<summary>Answer</summary>

No. A database schema says what a column holds, but it leaves out what the data means. An ontology states that meaning in a form that a machine can read.

</details>

2. Alex imports a new Ontology and checks its version. Which number does the Schema carry?

<details markdown="1">
<summary>Answer</summary>

The number of the Ontology version that compiled it. Each activation of an Ontology has one number.

</details>

3. Alex needs a rule that every `ex:Task` must meet. Should Alex write it in OWL or in SHACL?

<details markdown="1">
<summary>Answer</summary>

SHACL. SHACL checks data against rules. OWL describes what things are and how they relate.

</details>
