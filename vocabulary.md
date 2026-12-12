---
layout: page
title: Vocabulary
permalink: /vocabulary/
---

`sq:` is a small annotation vocabulary on top of OWL. It gives the application the data that it shows and enforces. OWL cannot give this data.

## Namespace

- Namespace IRI: `https://sequeless.org/ns/meta#`
- Prefix: `sq:`
- Import: an ontology that uses `sq:` terms imports this vocabulary with `owl:imports <https://sequeless.org/ns/meta>`.

## Schema terms

Each row has an `id` that equals the local name of its term. For example, `https://sequeless.org/learn/vocabulary/#label` opens the row of `sq:label`.

{% assign schema_terms = site.data.vocabulary | where: "group", "Schema" %}<div class="table">
<table>
<thead><tr><th>Term</th><th>Kind</th><th>Applies to</th><th>Value</th><th>Default</th><th>Meaning</th></tr></thead>
<tbody>
{% for v in schema_terms %}<tr id="{{ v.term }}"><td><code>sq:{{ v.term }}</code></td><td>{{ v.kind }}</td><td>{{ v.applies_to }}</td><td>{{ v.value }}</td><td>{{ v.default }}</td><td>{{ v.meaning }}</td></tr>{% endfor %}
</tbody>
</table>
</div>

## Behaviour terms

{% assign behaviour_terms = site.data.vocabulary | where: "group", "Behaviour" %}<div class="table">
<table>
<thead><tr><th>Term</th><th>Kind</th><th>Applies to</th><th>Value</th><th>Default</th><th>Meaning</th></tr></thead>
<tbody>
{% for v in behaviour_terms %}<tr id="{{ v.term }}"><td><code>sq:{{ v.term }}</code></td><td>{{ v.kind }}</td><td>{{ v.applies_to }}</td><td>{{ v.value }}</td><td>{{ v.default }}</td><td>{{ v.meaning }}</td></tr>{% endfor %}
</tbody>
</table>
</div>

## Sources

- [`sq-schema.ttl`](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/resources/ontology/sq-schema.ttl) in sequeless-ontology declares the Schema terms.
- [`sq-behaviour.ttl`](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/resources/ontology/sq-behaviour.ttl) in sequeless-ontology declares the Behaviour terms.
- The [system glossary](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md) in sequeless-home defines the terms that all Sequeless repositories use.
