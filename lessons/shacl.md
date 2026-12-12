---
layout: lesson
part: 4
slug: shacl
title: SHACL
permalink: /lessons/shacl/
---

## You already know

Alex's Zod schema rejects an estimate of -5 hours before the save runs. Bean Validation does the same with annotations such as `@Min(0)`, and Alex now needs the same kind of rule for RDF data from another service. The familiar idea is a rule for each field that rejects data which breaks it.

## The idea

**A SHACL shape selects some RDF nodes and lists the constraints that those nodes must meet.**

SHACL, the Shapes Constraint Language, is a W3C standard for rules about RDF data. Its rules are written in RDF, so a rule is a graph of triples. The [shape]({{ "/glossary/#shacl-shape" | relative_url }}) is the unit of a rule.

A target selects the nodes. For example, `sh:targetClass ex:Task` selects every Task.

A property constraint states a rule for one property. For example, `sh:minInclusive 0` says that the value of `ex:estimatedHours` is 0 or more.

A validator checks a data graph against the shapes. It returns a report that lists each violation, with its property and a message.

SHACL checks the data as it is. A missing value fails `sh:minCount 1`, and SHACL does not infer the missing value. This differs from OWL, which [lesson 12]({{ "/lessons/open-world-and-reasoning/" | relative_url }}) covers.

## In Sequeless

Alex finds the shape for tasks in [reference.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl). The Turtle example below is that shape. It declares its prefixes.

```turtle
@prefix ex: <https://sequeless.org/ns/ref#> .
@prefix sh: <http://www.w3.org/ns/shacl#> .

ex:TaskShape
    a sh:NodeShape ;
    sh:targetClass ex:Task ;
    sh:property [
        sh:path ex:estimatedHours ;
        sh:minInclusive 0 ;
        sh:maxInclusive 1000 ;
    ] .
```

In the prototype, each add and each edit passes a SHACL check before the Store commits it. Alex sends a `POST` to `/api/objects/{type}`, and the diagram shows what happens next.

```mermaid
flowchart LR
  write["Add or edit"] --> structural["Store structural checks"]
  structural -->|"violations"| report["400 with violations"]
  structural -->|"no violations"| dataGraph["Data graph for one object"]
  dataGraph --> validate["SHACL validator with shapes"]
  validate -->|"violations"| report
  validate -->|"no violations"| commit["Store commits the object"]
```

The Store runs its structural checks first. These cover required properties, cardinality, datatypes and references. See [ValidationPort.java](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/spi/ValidationPort.java).

Then the Store calls its validation port with the candidate object. An add and an edit both make this call. If the port reports a violation, the Store throws before it commits. See [DefaultBusinessObjectService.java](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/core/usecase/DefaultBusinessObjectService.java).

The prototype wires the SHACL adapter when `sequeless.validation.adapter` is `shacl`. The adapter needs the Jena ontology adapter. See [ShaclValidationAutoConfiguration.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/adapter/ontology/jena/ShaclValidationAutoConfiguration.java).

The Jena adapter in sequeless-ontology builds a data graph for that one object. [ShaclDataGraphBuilder.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/ShaclDataGraphBuilder.java) makes the object `urn:uuid:<id>`. It adds an `rdf:type` triple for the object's type and one for each supertype.

The adapter attaches no reasoner. Its comments say that the plain `ShaclValidator` runs none, so the builder must write each supertype as an `rdf:type` triple. The builder gets the supertypes from [SchemaValidationSchema.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/SchemaValidationSchema.java), which walks them transitively.

The shapes come from the live Ontology. [ShaclValidationPort.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/ShaclValidationPort.java) reads them at each call.

A rejected write returns 400. The problem type is `validation`. Its `source` member is `shacl`, and a `violations` array lists each failure. See [rest-api.md](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md).

The product site shows a rejected `total` of -5 in [why-ontologies-for-ai.md](https://github.com/sequeless/sequeless.github.io/blob/main/why-ontologies-for-ai.md). That example uses `ex:Order`. Its message is `Data value "-5"^^xsd:decimal is not greater than or equal to 0`. The reference file has a similar rule for `ex:estimatedHours` on `ex:Task`.

The adapter builds its graph in memory for one check. Sequeless stores objects in PostgreSQL, not in a triple store, so it does not keep this graph. See the [README](https://github.com/sequeless/sequeless-prototype/blob/main/README.md).

## Check yourself

1. Alex wants SHACL checks in the prototype. Which setting turns on the SHACL validation adapter?

<details markdown="1">
<summary>Answer</summary>

`sequeless.validation.adapter=shacl`. The Jena ontology adapter must also be active.

</details>

2. Why does the adapter write every supertype as an `rdf:type` triple?

<details markdown="1">
<summary>Answer</summary>

The plain validator runs no reasoner. A shape that targets a superclass fires only when the graph holds that `rdf:type` triple.

</details>

3. Alex sends a Task with `estimatedHours` set to -5. What does the API return?

<details markdown="1">
<summary>Answer</summary>

A 400 response with the `validation` problem type. Its `source` is `shacl`, and its `violations` array names the failed property and a message.

</details>
