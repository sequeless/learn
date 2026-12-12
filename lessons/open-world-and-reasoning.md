---
layout: lesson
part: 4
slug: open-world-and-reasoning
title: The open world and reasoning
permalink: /lessons/open-world-and-reasoning/
---

## You already know

Alex's build fails because an object lacks a required `title`. The checker reads the gap as a mistake, so Alex fixes the code before the build passes. The familiar idea is the required field, and OWL treats the same gap in another way.

## The idea

**A system that reads a missing fact can treat it as false, or as unknown.**

A closed world treats a fact that is not stated as false. Most database queries work this way. If a row for a Task has no title, the query finds no title.

An open world treats a fact that is not stated as unknown. OWL uses the [open-world assumption]({{ "/glossary/#open-world-assumption" | relative_url }}). A missing fact does not make the data invalid in OWL. For example, a Task without an `ex:title` is still valid OWL data.

A restriction that says a value must exist adds a claim. For example, `ex:Task` has `owl:minCardinality 1` on `ex:title`. That restriction adds the claim that a title exists. It does not reject a Task that has none.

A reasoner adds facts that follow from the axioms. If `ex:task42` is an `ex:Task`, and `ex:Task` is a subclass of `ex:WorkItem`, the reasoner adds that `ex:task42` is an `ex:WorkItem`.

The diagram shows both results. The reasoner adds a fact, and the missing title stays unknown.

```mermaid
flowchart LR
  task["ex:task42"] -->|"rdf:type"| taskClass["ex:Task"]
  taskClass -->|"rdfs:subClassOf"| workItem["ex:WorkItem"]
  task -.->|"inferred rdf:type"| workItem
  task -.->|"ex:title not stated"| title["Unknown, not false"]
```

## In Sequeless

Alex looks for the reasoner in Sequeless. The vocabulary document in sequeless-prototype says that reasoning applies only to the ontology, never to business object instances. See [sq-vocabulary.md](https://github.com/sequeless/sequeless-prototype/blob/main/docs/architecture/sq-vocabulary.md).

Alex finds one setting, `sequeless.ontology.reasoner`. Its Spring binding is in [JenaOntologyProperties.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/adapter/ontology/jena/JenaOntologyProperties.java), which defaults to `owl`.

The setting takes the values `OWL`, `RDFS` or `NONE`, as [ReasonerSetting.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/ReasonerSetting.java) defines them. The shipped [application.yaml](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/resources/application.yaml) sets `reasoner: owl`, in lower case.

Under `none`, the superclass list of `Task` holds only `WorkItem`. Under `owl` and `rdfs`, the list also holds `Deliverable`. The vocabulary document states this for `Task`. The [acceptance test](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/test/java/org/sequeless/ontology/jena/JenaOntologyPortAcceptanceTest.java) checks the `owl` and `none` cases.

Alex runs the consistency check on the test fixture [inconsistent.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/inconsistent.ttl). Only `owl` detects the inconsistency in that fixture. The check runs under `owl` and `rdfs`, but RDFS inference does not see `owl:disjointWith`, so `rdfs` reports the fixture as valid. Under `none`, no reasoner is attached, so the check reports no issues. See [ConsistencyChecker.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/internal/ConsistencyChecker.java) and [ConsistencyCheckerTest.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/test/java/org/sequeless/ontology/jena/internal/ConsistencyCheckerTest.java).

Alex reads the hazard about `rdfs:domain` in the vocabulary document. The document says that `rdfs:domain` triples combine by intersection, not union. If a property has two domains, a rule-based reasoner infers both classes for each subject. The document gives this as the reason that `sq:property` and `sq:value` have no `rdfs:domain`. The current [sq-schema.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/resources/ontology/sq-schema.ttl) declares no `rdfs:domain` on either term.

## Check yourself

1. Alex sends a Task without an `ex:title` to Sequeless. Does OWL reject that object?

<details markdown="1">
<summary>Answer</summary>

No. OWL treats the missing fact as unknown. The Store still checks required properties itself, before its SHACL check.

</details>

2. Alex sets `sequeless.ontology.reasoner` in a configuration file. Which values can it take, and which one does the shipped file use?

<details markdown="1">
<summary>Answer</summary>

The values are `OWL`, `RDFS` and `NONE`. Spring binds them case-insensitively, so the shipped `application.yaml` uses `owl`.

</details>

3. Alex gives a property two `rdfs:domain` values. What does a rule-based reasoner infer?

<details markdown="1">
<summary>Answer</summary>

It infers that each subject of that property has both classes. Domain triples combine by intersection, not union.

</details>
