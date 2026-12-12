---
layout: lesson
part: 4
slug: state-machines-and-guards
title: State machines and guards
permalink: /lessons/state-machines-and-guards/
---

## You already know

Alex finds an `if` statement in the order service that decides who may set an order to `Shipped`. To learn the rule, Alex must read the code, and a rule change means a code change. The familiar idea is an `if` check that guards a status change.

## The idea

**A state machine has a set of states, one initial state, and transitions that move an object from one state to another.**

A transition moves an object from one state to another. For example, the `activate` transition moves an `ex:Project` from `Draft` to `Active`.

A guard is a condition that must be true before a transition can fire. For example, a Project must have an owner before it can be activated. A guard that is false makes the transition unavailable, and the object stays in its state.

A guard message can tell the caller why the transition is not available. For example, the message can say that a Project must have an owner before it can be activated.

The state machine is data. The states, the transitions and the guards can be read and changed without changing the service code.

## In Sequeless

Alex opens [reference.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl) and finds a state machine for `ex:Project`. Sequeless defines a state machine in the Ontology with three terms: `sq:StateMachine`, `sq:State` and `sq:Transition`. See [sq-behaviour.ttl](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/resources/ontology/sq-behaviour.ttl).

`sq:appliesTo` attaches a state machine to a class. `sq:initialState` names the first state of a new object. Each `sq:Transition` has `sq:name`, `sq:from` and `sq:to`. It can also have `sq:guard` and `sq:guardMessage`.

The example below keeps only the states and the `activate` transition from that file. It declares its prefixes. The `activate` transition has a guard.

```turtle
@prefix ex: <https://sequeless.org/ns/ref#> .
@prefix sq: <https://sequeless.org/ns/meta#> .

ex:ProjectLifecycle
    a sq:StateMachine ;
    sq:appliesTo ex:Project ;
    sq:initialState ex:Draft ;
    sq:state ex:Draft, ex:Active, ex:OnHold, ex:Closed ;
    sq:transition
        [ a sq:Transition ;
          sq:name "activate" ;
          sq:from ex:Draft ;
          sq:to ex:Active ;
          sq:trigger sq:UserAction ;
          sq:guard "self.owner != null" ;
          sq:guardMessage "Project must have an owner before it can be activated" ] .
```

The diagram shows the `activate` transition and its guard.

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Active : activate, guard self.owner != null
```

The guard is a string of JEXL source, and the `jexl` expression adapter is set in [application.yaml](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/resources/application.yaml). The guard reads the object's properties as `self.<name>`. A guard passes only when it returns `true`. A guard that returns any other value counts as failed. See [StateMachineInterpreter.java](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/core/statemachine/StateMachineInterpreter.java). A guard is an [Expression](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#expressions) of the Ontology.

Firing a transition uses `POST /api/objects/{type}/{id}/transitions/{name}`. When the guard fails, the response is 409 with the problem type `transition-not-available`. See [ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java) and [rest-api.md](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md).

Two routes show availability without a change. `GET /api/objects/{type}/{id}/transitions` lists each user action transition that leaves the current state, with `available` and `reason`. See [ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java). `POST /api/types/{type}/transitions/{name}/dry-run` tests a guard for a made-up object. Its body can hold `state`, `properties` and `guard`. A `guard` in the body replaces the stored guard for that call only. Nothing is stored, fired, rendered or applied. See [TransitionDryRunController.java](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/TransitionDryRunController.java).

The prototype has no login. Every request is reported with an anonymous principal, so a guard on the caller cannot tell users apart yet. See the [README](https://github.com/sequeless/sequeless-prototype/blob/main/README.md).

## Check yourself

1. Alex writes a state machine for `ex:Project`. Which term attaches it to the type?

<details markdown="1">
<summary>Answer</summary>

`sq:appliesTo`. Its object is the class, such as `ex:Project`.

</details>

2. Alex sends a dry run with a `guard` in the body. What happens to the stored guard?

<details markdown="1">
<summary>Answer</summary>

The dry run replaces the stored guard for that one call. Nothing is stored, fired, rendered or applied.

</details>

3. Alex fires a transition whose guard is false. Which response does the API give?

<details markdown="1">
<summary>Answer</summary>

409, with the problem type `transition-not-available`.

</details>
