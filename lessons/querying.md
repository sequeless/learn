---
layout: lesson
part: 5
slug: querying
title: Querying
permalink: /lessons/querying/
---

## You already know

Alex builds a search page for `ex:Task` objects. A filter narrows the list, and a count beside each status shows how many tasks match. The new idea uses the same two parts: a `WHERE` clause that selects, and counts for each value.

## The idea

**A query only reads, and it counts the values of the objects that it selects.**

A filter selects the objects that match some conditions. For example, the condition `status is 'open'` keeps the open `ex:Task` objects.

A page returns one part of the result. For example, page 0 with a size of 20 gives the first 20 matches. A paged result also reports the total count.

A facet counts the values of one field across all matching objects. It gives one bucket for each value, and each bucket holds a count. For example, a `status` facet over all `ex:Task` objects gives one bucket for each status value. A user can pick a bucket to narrow the result.

A query language that only reads cannot change data. Its statements select, count and sort. They never insert, update or delete.

The flow below shows how one query builds its result.

```mermaid
flowchart LR
  Filter[Filter selects matches] --> Facets[Facets count each value]
  Filter --> Sort[Sort orders the matches]
  Sort --> Page[Page of items]
  Facets --> Result[Items, totals and facets]
  Page --> Result
```

## In Sequeless

Alex asks Browse for the open tasks, with counts, and they get both in one response. Sequeless has two read operations, [Browse and Read](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#reading-and-changing-state). Browse asks for the objects of one type that match a filter. It also takes a sort order and a page, and it returns facet counts. Read asks for one object by its identity.

Sequeless has no SPARQL endpoint. Browse uses its own filter language instead. The [decision record](https://github.com/sequeless/sequeless-prototype/blob/main/docs/adr/0001-one-body-for-json-and-json-ld.md) says that the app adds no SPARQL endpoint and no RDF store.

### The routes

Browse is `GET /api/objects/{type}`. The method is [`ObjectsController.browse`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java). Read is `GET /api/objects/{type}/{id}`, served by `ObjectsController.read` in the same file.

- `filter` holds a filter-language text of at most 2000 characters.
- `facets` names the fields to count, such as `status`.
- `sort` names the sort keys. A leading minus sign means descending.
- `page` is the 0-based page number. `size` sets the page size. It defaults to 20 and is capped at 200.

### The filter language

A condition names a field and an operator. Most operators also take a value. Conditions join with `and` or `or`, and parentheses group them. The [filter grammar](https://github.com/sequeless/sequeless-filter/blob/main/filter-core/src/main/antlr4/org/sequeless/filter/internal/parser/Filter.g4) makes `and` bind tighter than `or`. The operators include `is`, `is not`, `is greater than`, `contains`, `starts with`, `is in`, `exists` and `does not exist`. The [API contract](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md) lists them all.

This filter selects Tasks with the status `open` and an assignee. The [end-to-end test](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/test/java/org/sequeless/app/FilterEndToEndTest.java) uses this form. In the [reference domain](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl), `status` is declared on `ex:WorkItem`, and `assignedTo` on `ex:Task`.

```text
status is 'open' and assignedTo exists
```

The state of an object is a field too, named `state`. For example, `state is 'Draft'` selects the Projects in the Draft state. The [end-to-end test](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/test/java/org/sequeless/app/StateQueryEndToEndTest.java) uses this form.

### Sort, page and facets

This request combines the `filter`, `facets`, `sort`, `page` and `size` parameters. Encode the spaces as `%20` when you send it.

```text
GET /api/objects/Task?filter=status is 'open' and assignedTo exists&facets=status&sort=-priority,dueDate&page=0&size=20
```

The sort keys are applied in order. `-priority` sorts by priority in descending order, and `dueDate` breaks the ties.

The response has the members `items`, `page`, `size`, `totalItems`, `totalPages` and `facets`. Each facet bucket has a `value` and a `count`. A relationship facet bucket also gives the `id` and the `label` of the target object. The response types are [`QueryResultResponse`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/QueryResultResponse.java) and [`FacetBucketResponse`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/FacetBucketResponse.java).

## Check yourself

1. Alex wants the count for each status across all matching tasks, not only the tasks on the first page. Which parameter does Alex add?

<details markdown="1">
<summary>Answer</summary>

`facets=status`. A facet counts the values across all matching objects, not only the objects on one page.

</details>

2. Alex needs one task by its identity. Which operation does Alex use, and which route serves it?

<details markdown="1">
<summary>Answer</summary>

Read. It is served by `GET /api/objects/{type}/{id}`.

</details>

3. Alex types `status is 'open' or assignedTo exists and priority is 3`, and means open tasks with an assignee and a priority of 3. Does the filter say that?

<details markdown="1">
<summary>Answer</summary>

No. `and` binds tighter than `or`, so the filter means `status is 'open'`, or an assignee and a priority of 3. Alex can write `status is 'open' and assignedTo exists and priority is 3` instead.

</details>
