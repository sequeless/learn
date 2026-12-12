---
layout: lesson
part: 5
slug: commands-queries-events
title: Commands, queries and events
permalink: /lessons/commands-queries-events/
---

## You already know

Alex wrote a service class with a save method and a find method. Both methods read and write the same tables. One day, a billing service asks which tasks changed, and Alex has no record to give it. The new idea builds on that service class, and it splits the class into two sides.

## The idea

**A change and the event that records it are written in one step.**

The code splits into two sides. The change side accepts commands. A command, such as a request to mark an `ex:Task` done, asks one target to act. The target can accept or reject the command.

The read side answers queries. A query asks for data, such as every open `ex:Task`, and it changes nothing. Only the change side writes, so the change and its event can share one step.

Each accepted change records an event. An event is a record that something happened, such as an `ex:Task` that became done.

The [outbox pattern]({{ "/glossary/#outbox-pattern" | relative_url }}) writes the event in the same database transaction as the change. When an `ex:Task` becomes done, both rows exist, or neither does. A separate process reads the event rows later and passes them on.

## In Sequeless

Alex sends a Store Command that marks an `ex:Task` done. Sequeless names its two sides the [Command side](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#reading-and-changing-state) and the [Query side](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#reading-and-changing-state). A [Store](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#reading-and-changing-state) is the place where Sequeless keeps the state of objects. The diagram shows what one Store Command writes.

```mermaid
flowchart LR
  Cmd[Store Command] --> Tx[One database transaction]
  Tx --> Obj[Object row changed]
  Tx --> Evt[Event row added to outbox]
  Evt --> Relay[OutboxRelay reads it later]
```

### Callers change objects only through Store Commands

A [Store Command](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#reading-and-changing-state) adds, edits or deletes an object, or fires a transition. It is the only way a caller changes an object. The Store also recomputes derived values after a commit, and [each recompute](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/core/derivation/DefaultDerivationRecomputer.java) records its own event. [`DefaultBusinessObjectService`](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/core/usecase/DefaultBusinessObjectService.java) handles add, edit and delete. [`DefaultTransitionService`](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/core/usecase/DefaultTransitionService.java) handles transitions.

[`PostgresQueryStore`](https://github.com/sequeless/sequeless-store/blob/main/store-postgres-jsonb-adapter/src/main/java/org/sequeless/store/postgres/PostgresQueryStore.java) implements the query port, which aggregates over `sq_object`. It contains no insert, update or delete statement. In sequeless-prototype, [`DefaultObjectQueryService`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/query/DefaultObjectQueryService.java) answers Browse and Read through its ports. It calls no commit.

### Each change writes an outbox entry

A [`ChangeSet`](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/spi/object/ChangeSet.java) holds the mutations and the outbox entries of one commit. [`PostgresObjectStore.commit`](https://github.com/sequeless/sequeless-store/blob/main/store-postgres-jsonb-adapter/src/main/java/org/sequeless/store/postgres/PostgresObjectStore.java) writes all of them in one database transaction. Either every mutation and every outbox entry is saved, or none is. Each outbox entry becomes one row in the `sq_outbox` table.

The four kinds are `ObjectCreated`, `ObjectUpdated`, `ObjectDeleted` and `TransitionFired`. The [`OutboxEntry`](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/spi/outbox/OutboxEntry.java) class names them. These four kinds are the [Store events](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#automation). A `TransitionFired` row names the transition and its ontology version.

### The relay reads the outbox

[`OutboxRelay`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/automation/OutboxRelay.java) in sequeless-prototype claims one row at a time, for each of these four kinds. It hands a `TransitionFired` row to the automation port. [Lesson 17]({{ "/lessons/automation/" | relative_url }}) explains that step.

### Ports and adapters

Sequeless follows ports and adapters, as its [design preferences](https://github.com/sequeless/sequeless-home/blob/main/docs/agents/design-preferences.md) describe. The `store-core` module holds the ports, such as [`ObjectStorePort`](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/spi/ObjectStorePort.java). Its [pom](https://github.com/sequeless/sequeless-store/blob/main/store-core/pom.xml) says that it has no Spring and no Postgres. [`PostgresObjectStore`](https://github.com/sequeless/sequeless-store/blob/main/store-postgres-jsonb-adapter/src/main/java/org/sequeless/store/postgres/PostgresObjectStore.java) is an adapter of that port. The PostgreSQL adapter keeps objects in `sq_object` and outbox rows in `sq_outbox`, both as JSONB. Objects are not stored as triples.

## Check yourself

1. Alex sends a Store Command, and the Store rejects it. Does the Store write an event row?

<details markdown="1">
<summary>Answer</summary>

No. A rejected command stops before the Store commits anything, so no event row is written.

</details>

2. Alex runs a query for every open task. Can the query change a task or write an event?

<details markdown="1">
<summary>Answer</summary>

No. The query side reads the Store and never writes to it, so it cannot change a task or write an event.

</details>

3. The database fails after the task row is written but before the event row is written. What happens?

<details markdown="1">
<summary>Answer</summary>

Neither row is saved. Both rows share one transaction, so the failure rolls back the task change too.

</details>
