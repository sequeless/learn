---
layout: page
title: Glossary
permalink: /glossary/
---

This glossary defines the terms that the course teaches, and that the system glossary does not define. For the Sequeless terms, such as Ontology, Schema, Behaviour and Store, read the [system glossary](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md).

### Triple

A fact with three parts: a subject, a predicate and an object. For example, the subject is a task, the predicate is its title, and the object is the title text.

### Graph

A set of triples. Any program can merge two graphs by joining their sets of triples.

### IRI

An Internationalized Resource Identifier. It names a thing in a form that works across systems. An IRI looks like a URL, and it can contain characters outside ASCII.

### Literal

A value, such as a number, a date or a text. A literal has a datatype, such as `xsd:decimal`.

### Blank node

A node that has no IRI. A blank node exists only inside a graph. Turtle writes one with square brackets, `[ ]`.

### RDF

The Resource Description Framework. It is a data model that writes each fact as a triple. Programs can merge RDF data from different sources.

### RDFS

RDF Schema. A vocabulary for describing classes and properties. It includes terms such as `rdfs:subClassOf` and `rdfs:domain`.

### OWL

The Web Ontology Language. It describes classes, properties and restrictions. A reasoner can add facts that follow from these descriptions.

### SHACL

Shapes Constraint Language. A language for rules that data must satisfy. A validator reports each rule that the data breaks.

### SHACL shape

A set of rules that a group of nodes must satisfy. A shape names the nodes that it checks, and the constraints that those nodes must meet.

### Open-world assumption

A fact that is missing is unknown, not false. A reasoner that uses this assumption does not conclude that a missing fact is false.

### Turtle

A text syntax for triples. Turtle files use the extension `.ttl`. Turtle has prefixes, the keyword `a` for the type of a node, and the separators `;` and `,`.

### JSON-LD

JSON for Linked Data. It is JSON that is also RDF. A context maps each short JSON key to an IRI.

### HATEOAS

Hypermedia as the engine of application state. The server tells the client what it can do next, with links in each response.

### Hydra

A vocabulary, written in RDF, that describes the links and the operations of a web API.

### Richardson Maturity Model

A model with four levels that shows how far an API follows the rules of REST. Level 0 has one endpoint. Level 1 has resources. Level 2 uses HTTP methods and status codes. Level 3 adds hypermedia controls.

### ETag

An HTTP header that names one version of a resource. A client can send the ETag back in an `If-Match` header, so that a change applies only to the version that it read.

### Content negotiation

A way for a client and a server to agree on a format. The client names the media types that it accepts in the `Accept` header. The server chooses one of them.

### Problem details

A standard shape for the body of an HTTP error response. It is defined in RFC 9457, and it has fields such as `type`, `title`, `status` and `detail`.

### Outbox pattern

A way to publish events without losing them. The service writes each event to an outbox table in the same transaction as the change. A separate process reads the outbox and publishes the events.
