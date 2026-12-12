---
layout: lesson
part: 3
slug: turtle
title: Turtle
permalink: /lessons/turtle/
---

## You already know

Alex opens a YAML file to change one deploy setting. Then Alex opens a SQL `CREATE TABLE` script in the same editor, with no special tool. Both files are plain text that a program reads. Each file describes one structure, and each has its own syntax. This lesson builds on that idea: a text file with a syntax of its own.

## The idea

**[Turtle]({{ "/glossary/#turtle" | relative_url }}) is a text syntax for triples.**

Each statement ends with a full stop. A statement names a subject, then one or more pairs of predicate and object. For example, `ex:Task rdfs:subClassOf ex:WorkItem .` is one statement.

A `@prefix` line gives a short name to a namespace, such as `ex:`.

The word `a` means `rdf:type`. It says what kind of thing the subject is, as in `ex:Task a owl:Class`. A semicolon repeats the subject for another predicate and object.

A comma repeats the subject and the predicate for another object. Square brackets write a [blank node]({{ "/glossary/#blank-node" | relative_url }}), which is an object with no IRI of its own.

## In Sequeless

An [Ontology](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it) is a Turtle document, so Alex writes a small one in Turtle. The Jena adapter in sequeless-ontology reads it as Turtle and loads it into a Jena model ([OntModelBuilder.java](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/internal/OntModelBuilder.java)).

`POST /api/ontology` imports an Ontology. The body is the Turtle document, and the request has the header `Content-Type: text/turtle` ([OntologyController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/OntologyController.java)).

`GET /api/ontology` exports the current Ontology as Turtle. The response has an `ETag` that holds the Ontology version ([OntologyController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/OntologyController.java)).

The example below is an excerpt of [reference.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl). It keeps the prefixes and the class `ex:Task`. Other parts of the file are left out.

```turtle
@prefix ex:   <https://sequeless.org/ns/ref#> .
@prefix sq:   <https://sequeless.org/ns/meta#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix sh:   <http://www.w3.org/ns/shacl#> .

ex:Task
    a owl:Class ;
    rdfs:subClassOf ex:WorkItem ,
        [ a owl:Restriction ;
          owl:onProperty ex:title ;
          owl:minCardinality "1"^^xsd:nonNegativeInteger ] ,
        [ a owl:Restriction ;
          owl:onProperty ex:assignedTo ;
          owl:maxCardinality "1"^^xsd:nonNegativeInteger ] ,
        [ a owl:Restriction ;
          owl:onProperty ex:priority ;
          owl:maxCardinality "1"^^xsd:nonNegativeInteger ] ,
        [ a owl:Restriction ;
          owl:onProperty ex:dueDate ;
          owl:maxCardinality "1"^^xsd:nonNegativeInteger ] ,
        [ a owl:Restriction ;
          owl:onProperty ex:estimatedHours ;
          owl:maxCardinality "1"^^xsd:nonNegativeInteger ] ;
    sq:label "Task" .
```

In this excerpt, `a owl:Class` says that `ex:Task` is a class. The semicolons separate the predicates of one subject. The commas separate the objects of `rdfs:subClassOf`. Each pair of square brackets holds one blank node that describes a restriction.

Read as triples, the block gives `ex:Task` several facts. The diagram shows four of them:

```mermaid
flowchart LR
  task["ex:Task"] -->|a is rdf:type| cls["owl:Class"]
  task -->|rdfs:subClassOf| work["ex:WorkItem"]
  task -->|rdfs:subClassOf| res["Blank node, one of five restrictions"]
  task -->|sq:label| lbl["Task"]
```

## Check yourself

1. Alex reads `ex:Task a owl:Class` in a Turtle file. What does the word `a` mean?

<details markdown="1">
<summary>Answer</summary>

`a` is shorthand for `rdf:type`. It states what kind of thing the subject is.

</details>

2. Alex sees a semicolon after `ex:Task a owl:Class` and then `sq:label "Task" .`. What does the semicolon do?

<details markdown="1">
<summary>Answer</summary>

It repeats the subject, so Alex can add another predicate and object for it.

</details>

3. Alex wants to import an Ontology file into Sequeless. Which request does this, and what does the body hold?

<details markdown="1">
<summary>Answer</summary>

`POST /api/ontology` with the header `Content-Type: text/turtle`. The body holds the Turtle document.

</details>
