---
layout: lesson
part: 1
slug: the-problem
title: The problem
permalink: /lessons/the-problem/
---

## You already know

Alex, a web developer, adds one field to a customer. The billing service, the API docs and the front end each define a customer by hand. Alex changes all three and hopes that the copies still match. Every program needs to know what its data looks like. Many teams already share one schema file between a server and a front end.

## The idea

**Write the meaning of the data once, and let every program read it from that one source.**

When meaning lives in code, each program defines it again. A field called `status` on `ex:Task` may mean "finished" in one service and "archived" in another.

The copies drift apart over time. After a year, two services disagree about which `ex:Task` objects are open. Nobody notices until a report is wrong.

People and AI agents then guess what the data means. A new developer must guess what `status` means on an `ex:Task`.

The fix is to write the meaning once, in a form that every program can read. A single written definition names `ex:Task`, its title and its status.

```mermaid
flowchart LR
  Definition["One written definition"] --> Billing["Billing service"]
  Definition --> Api["API"]
  Definition --> Front["Front end"]
```

Each program takes its types and rules from that one source. The billing service and the front end both read `ex:Task` from it. The definitions cannot drift apart, because there is only one of them.

## In Sequeless

Alex opens the prototype to find out who reads its Ontology. Sequeless writes the types and rules once, in an [Ontology](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it). The Ontology is the authored source. Authors write it in OWL and SHACL, which [lesson 2]({{ "/lessons/ontology-and-semantics/" | relative_url }}) explains. The Ontology defines the object types, their properties, their relationships and their rules. The [prototype README](https://github.com/sequeless/sequeless-prototype/blob/main/README.md) says so.

Four parts of Sequeless read the Ontology. Alex finds each one:

- **The API.** One set of routes serves every type. `GET /api/objects/{type}` and `GET /api/objects/{type}/{id}` are in [`ObjectsController.java`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java).
- **The checks.** The API checks each object against the SHACL shapes of the Ontology before it stores the object. [`ShaclValidationPort.java`](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/ShaclValidationPort.java) runs these shapes. [Lesson 13]({{ "/lessons/shacl/" | relative_url }}) explains them.
- **The queries.** A property is filterable only when it is single-valued and its definition does not switch off `sq:filterable`, which is on by default. [`PropertyOperators.java`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/query/PropertyOperators.java) reads that flag.
- **The automation.** A transition can do four kinds of action: `sq:SetProperty`, `sq:CreateObject`, `sq:Webhook` and `sq:Log`. The [`sq:` vocabulary](https://github.com/sequeless/sequeless-prototype/blob/main/docs/architecture/sq-vocabulary.md) names them. [Lesson 14]({{ "/lessons/the-sq-vocabulary/" | relative_url }}) explains that vocabulary.

The Ontology compiles into two parts, a Schema and a Behaviour. Alex sees the split in the diagram below.

```mermaid
flowchart LR
  Ontology["Ontology: OWL and SHACL source"] --> Schema["Schema: object types"]
  Ontology --> Behaviour["Behaviour: state machines and automation"]
```

The [Schema](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it) holds the object types, with their properties and their query hints. The [Behaviour](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it) holds the state machines and the automation. [`JenaOntologyPort.java`](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/JenaOntologyPort.java) implements the readers of the Schema and the Behaviour. A separate [`AutomationSource`](https://github.com/sequeless/sequeless-ontology/blob/main/automation-contract/src/main/java/org/sequeless/ontology/automation/spi/AutomationSource.java) port reads the automation.

Alex then asks where an object is kept. The [Store](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#reading-and-changing-state) keeps the state of the objects. Only Store Commands change it. The setting `sequeless.persistence.adapter` selects the Store adapter, and the [prototype sets it to `postgres`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/resources/application.yaml). Each object is one row in the `sq_object` table, as [the first migration](https://github.com/sequeless/sequeless-store/blob/main/store-postgres-jsonb-adapter/src/main/resources/db/migration/sequeless/postgres/V1__objects_ontology_outbox.sql) defines. Its properties sit in a JSONB column named `props`. Sequeless does not keep objects in a triple store. The [ObjectStorePort](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/spi/ObjectStorePort.java) is the port that every object passes through.

## Check yourself

1. Alex adds a SHACL shape for `ex:Task`. When does the API use that shape?

<details markdown="1">
<summary>Answer</summary>

The API checks each object against the shapes before it stores the object. The check runs on add and on edit.

</details>

2. Alex wants to filter the `ex:Task` list by status. What must the property definition say?

<details markdown="1">
<summary>Answer</summary>

Nothing extra. `sq:filterable` is true when absent, and `ex:status` is single-valued, so the queries accept a filter on it. Only a definition that sets `sq:filterable` to false blocks it.

</details>

3. Alex needs the stored row for one `ex:Task`. Which table and which column hold its properties?

<details markdown="1">
<summary>Answer</summary>

The `sq_object` table holds one row for each object. The `props` column, a JSONB column, holds its properties.

</details>
