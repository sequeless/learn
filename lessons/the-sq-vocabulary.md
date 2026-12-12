---
layout: lesson
part: 4
slug: the-sq-vocabulary
title: "The sq: vocabulary"
permalink: /lessons/the-sq-vocabulary/
---

## You already know

Alex adds a `@Label` annotation to a field, so that the UI shows "Due date" and not `dueDate`. The framework reads the annotation for display, and the class does not change. The familiar idea is an annotation that tells a UI how to show a field, such as a hidden flag.

## The idea

**An annotation property adds data that the logic does not use.**

OWL describes what a thing is. OWL calls a term that only adds data an `owl:AnnotationProperty`. For example, `rdfs:label "Task"` gives `ex:Task` a human name, and a reasoner does not use that name to draw conclusions.

A vocabulary groups such terms under one namespace. A namespace is a base IRI with a prefix, such as `sq:`. For example, `sq:label` and `rdfs:label` share the local name `label`, and the prefix keeps them apart.

Some vocabularies add terms that tell an application what to show. For example, `sq:displayOrder "2"` gives `ex:status` a display order of 2. The application reads the term as a setting.

## In Sequeless

Alex opens [reference.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl) and reads the `status` property. The `sq:` namespace is `https://sequeless.org/ns/meta#`. Its terms are declared in [sq-schema.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/resources/ontology/sq-schema.ttl) and [sq-behaviour.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/resources/ontology/sq-behaviour.ttl). The product site publishes the namespace at [sequeless.org/ns/meta/](https://sequeless.org/ns/meta/). Alex can also compare the terms on the [Vocabulary page]({{ "/vocabulary/" | relative_url }}) of this course.

The vocabulary document says that `sq:` describes what the application needs to display and enforce. OWL has no term for these needs. See [sq-vocabulary.md](https://github.com/sequeless/sequeless-prototype/blob/main/docs/architecture/sq-vocabulary.md).

The Turtle example below shows `ex:status` as it appears in `reference.ttl`. It declares its prefixes.

```turtle
@prefix ex:   <https://sequeless.org/ns/ref#> .
@prefix sq:   <https://sequeless.org/ns/meta#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

ex:status
    a owl:DatatypeProperty ;
    rdfs:domain ex:WorkItem ;
    rdfs:range xsd:string ;
    sq:label "Status" ;
    sq:facet "true"^^xsd:boolean ;
    sq:indexed "true"^^xsd:boolean ;
    sq:displayOrder "2"^^xsd:integer .
```

The diagram groups the `sq:` terms by their job.

```mermaid
flowchart LR
  subgraph display ["Display"]
    dlabel["sq:label"]
    dorder["sq:displayOrder"]
    dgroup["sq:displayGroup"]
    dhidden["sq:hidden"]
    ddisplay["sq:displayLabel"]
  end
  subgraph search ["Search and facets"]
    sfacet["sq:facet"]
    sindexed["sq:indexed"]
    ssearch["sq:searchable"]
  end
  subgraph hints ["Query hints"]
    hfilter["sq:filterable"]
    hsort["sq:sortable"]
  end
  subgraph derived ["Derived values"]
    dderived["sq:derivedBy"] --> rollup["sq:Rollup"]
    dderived --> plugin["sq:Plugin"]
  end
```

The display terms are `sq:label`, `sq:displayOrder`, `sq:displayGroup`, `sq:hidden` and `sq:displayLabel`. The search and facet terms are `sq:facet`, `sq:indexed` and `sq:searchable`. The query hints are `sq:filterable` and `sq:sortable`. When `sq:sortable` is absent, it is true exactly when the cardinality maximum is 1.

A derived value uses `sq:derivedBy`, which points to a `sq:Rollup` or a `sq:Plugin`. In `reference.ttl`, `ex:totalEstimatedHours` sums `ex:estimatedHours` over the Tasks of a Project.

The vocabulary document says that `sq:label` overrides `rdfs:label` when both are on the same subject. The reason is that imported vocabularies often reuse `rdfs:label` for other purposes.

The app reads these terms as settings. They control display, search and derived values. They are not logical axioms.

## Check yourself

1. Alex wants the app to show "Status" for `ex:status`, and `rdfs:label` is also on that property. Which term gives the label that the app shows, and what does it override?

<details markdown="1">
<summary>Answer</summary>

`sq:label`. It overrides `rdfs:label` when both are on the same subject.

</details>

2. Alex has a property with a cardinality maximum of 1 and no `sq:sortable` term. Can the app sort by that property?

<details markdown="1">
<summary>Answer</summary>

Yes. When `sq:sortable` is absent, the property is sortable exactly when its cardinality maximum is 1. Otherwise it is not sortable.

</details>

3. Alex adds `sq:label` to a property. Does that change what the Ontology logically says?

<details markdown="1">
<summary>Answer</summary>

No. `sq:label` is an `owl:AnnotationProperty`, so it adds data for the app and does not change the logic.

</details>
