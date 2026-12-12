---
layout: lesson
part: 4
slug: rdfs-and-owl
title: RDFS and OWL
permalink: /lessons/rdfs-and-owl/
---

## You already know

Alex adds a `Task` type and copies the fields of `WorkItem` into it by hand. Alex misses one field, and the copy drifts from the original. The familiar idea here is `extends`: a `Task` that extends `WorkItem` gets every field of a `WorkItem` with no copy.

## The idea

**RDFS and OWL describe types as triples, and a subclass is a smaller set inside its superclass.**

Unlike a TypeScript interface, an RDF class does not list its fields. A class is a set of things. For example, every `ex:Task` is also an `ex:WorkItem`, so the set of Tasks sits inside the set of WorkItems.

A property is a separate term, and its domain says which classes can have it. For example, `ex:priority` has the domain `ex:Task`, so any subject with a priority is inferred to be a Task.

RDFS gives the basic terms. `rdfs:subClassOf` links a class to its superclass. `rdfs:range` says that the object of a property is an instance of a class, or a value of a datatype. For example, the range of `ex:assignedTo` is `ex:Person`.

OWL adds more precise terms. `owl:Class` declares a class. `owl:DatatypeProperty` and `owl:ObjectProperty` declare the two kinds of property. For example, `ex:priority` is a datatype property, and `ex:assignedTo` is an object property.

An `owl:Restriction` states a rule for one property of a class. For example, `owl:maxCardinality 1` on `ex:priority` says that each Task has at most one priority.

The Turtle example below uses these terms. It declares the prefixes that it needs.

```turtle
@prefix ex:   <https://sequeless.org/ns/ref#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

ex:Task
    a owl:Class ;
    rdfs:subClassOf ex:WorkItem ,
        [ a owl:Restriction ;
          owl:onProperty ex:priority ;
          owl:maxCardinality "1"^^xsd:nonNegativeInteger ] .
```

## In Sequeless

Alex opens [reference.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl) in sequeless-ontology to find the same rules. The file makes `ex:Task` a subclass of `ex:WorkItem`, and `ex:WorkItem` a subclass of `ex:Deliverable`. It also gives `ex:Task` an `owl:maxCardinality` of 1 on `ex:priority`.

```mermaid
classDiagram
  Deliverable <|-- WorkItem
  WorkItem <|-- Task
  WorkItem <|-- Project
```

Sequeless takes the OWL classes and properties from the Ontology, and it compiles them into the [Schema](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it). The Jena adapter in sequeless-ontology does this work. [JenaOntologyPort.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/JenaOntologyPort.java) implements `SchemaSource`. The class [SnapshotMapper.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/internal/SnapshotMapper.java) turns each class into a `TypeDefinition`.

Before each add and each edit, the Store reads the Schema. [DefaultBusinessObjectService.java](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/core/usecase/DefaultBusinessObjectService.java) does this read.

Sequeless does not store objects as triples. The Postgres adapter stores each object as a row of the `sq_object` table, with its values in the `props` column. See [PostgresObjectStore.java](https://github.com/sequeless/sequeless-store/blob/main/store-postgres-jsonb-adapter/src/main/java/org/sequeless/store/postgres/PostgresObjectStore.java). The comments in `reference.ttl` name the same column.

## Check yourself

1. Alex wants to know which class `ex:Task` extends in `reference.ttl`. Which class is it?

<details markdown="1">
<summary>Answer</summary>

`ex:WorkItem`, through `rdfs:subClassOf`.

</details>

2. Alex sets a maximum cardinality of 1 on a property. What does that do to the property in the Schema?

<details markdown="1">
<summary>Answer</summary>

The property has at most one value. The file's comments say that such a value is stored as one value, not as a list.

</details>

3. Alex asks whether Sequeless stores each Task as triples. Does it?

<details markdown="1">
<summary>Answer</summary>

No. The values of each object sit in the `props` column of the `sq_object` table, not in a triple store.

</details>
