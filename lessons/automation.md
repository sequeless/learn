---
layout: lesson
part: 5
slug: automation
title: Automation
permalink: /lessons/automation/
---

## You already know

Alex wants a message sent when a project closes. Alex already writes a cron job, a database trigger and a webhook handler, and each one lives in its own program. The new idea keeps the familiar pattern of a trigger that starts an action, but the model declares both parts.

## The idea

**A trigger starts an action, and the action runs after the change is saved.**

A trigger starts when something happens. A condition can stop it before anything changes. For example, a change to an `ex:Task` can trigger a change to its `ex:Project`.

A trigger can also be a user request, a timer or a signal from outside. For example, a timer can close an `ex:Project` that has been on hold for 72 hours. Each kind of trigger starts the same kind of step, so one set of rules covers all of them.

An action runs in reply to the trigger. An action can set a property, create an object, call a webhook or write a log message. For example, the `activate` transition of an `ex:Project` calls a webhook.

The action runs after the change that started it is saved. If the action fails, the change stays saved, and the failure leaves a record. For example, an `ex:Project` stays Active when its webhook fails.

The flow below shows the order of these steps.

```mermaid
flowchart LR
  Trig[Trigger starts] --> Check{Condition holds?}
  Check -- no --> Stop[Nothing runs]
  Check -- yes --> Save[Change saved]
  Save --> Act[Action runs]
```

## In Sequeless

Alex declares the trigger and the action in the Ontology. The [Behaviour](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it) holds the automation of a type. A transition in a state machine, from [lesson 15]({{ "/lessons/state-machines-and-guards/" | relative_url }}), has one trigger. The Ontology vocabulary defines four trigger kinds in [`sq-behaviour.ttl`](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-jena-adapter/src/main/resources/ontology/sq-behaviour.ttl).

- `sq:UserAction`: a user fires the transition with `POST /api/objects/{type}/{id}/transitions/{name}`.
- `sq:OnChange`: the transition fires when a related object changes. The `sq:watch` property names the relationship.
- `sq:Timer`: the transition fires after the duration in `sq:after`, such as `"PT72H"`, once the object enters the source state.
- `sq:ExternalSignal`: the transition fires when a caller posts the signal named by `sq:signalName` to `POST /api/objects/{type}/{id}/signals/{name}`. The endpoint answers 202.

The vocabulary also defines four action kinds. An action runs when its transition fires. The system glossary calls such an action a [Side effect](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#automation).

- `sq:SetProperty` sets one property to a value or to an expression.
- `sq:CreateObject` creates an object of the type in `sq:type`, with its property assignments.
- `sq:Webhook` calls the URL in `sq:url`. The default method is POST, and `sq:body` is optional.
- `sq:Log` records the message in `sq:message`.

The `autoClose` transition in [`reference.ttl`](https://github.com/sequeless/sequeless-ontology/blob/main/ontology-testfixtures/src/main/resources/ontology/reference.ttl) uses an `sq:OnChange` trigger. It moves an `ex:Project` from Active to Closed when no open task remains. Its `sq:guard` checks that no open task remains, and its `sq:guardMessage` gives the reason when the check fails.

```turtle
@prefix ex: <https://sequeless.org/ns/ref#> .
@prefix sq: <https://sequeless.org/ns/meta#> .

[ a sq:Transition ;
  sq:name "autoClose" ;
  sq:from ex:Active ;
  sq:to ex:Closed ;
  sq:trigger sq:OnChange ;
  sq:watch ex:belongsToProject ;
  sq:guard "self.openTaskCount == 0" ;
  sq:guardMessage "Project still has open tasks" ] .
```

The `activate` transition in the same file has a `sq:CreateObject` action and a `sq:Webhook` action.

### Runs record the outcome

A Run records each fired transition, including the transitions that a user fires. It also records each automation activity that failed after its retries. Its outcome is `FIRED` or `FAILED`. The [`RunOutcome`](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/spi/RunOutcome.java) type of the Store has these two values.

Read the Runs of one type with `GET /api/automation/{type}/runs`. The route is in [`AutomationRunsController`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/rest/AutomationRunsController.java). It takes the parameters `page`, `size`, `outcome`, `transition` and `objectId`. The `outcome` parameter takes `FIRED` or `FAILED`. The newest Run comes first.

A refused transition leaves no Run. For a user request, the Store throws `TransitionNotAvailableException` in [`DefaultTransitionService`](https://github.com/sequeless/sequeless-store/blob/main/store-core/src/main/java/org/sequeless/store/core/usecase/DefaultTransitionService.java) before it commits anything.

### Actions run after the commit

The Store commits a `TransitionFired` row in the same transaction as the state change. [`OutboxRelay`](https://github.com/sequeless/sequeless-prototype/blob/main/sequeless-app/src/main/java/org/sequeless/app/automation/OutboxRelay.java) in sequeless-prototype claims that row. The automation port then applies the actions. The state change is already committed, so a failed action does not undo it.

## Check yourself

1. A project still has an open task, so the guard of `autoClose` refuses the transition. Does a Run appear?

<details markdown="1">
<summary>Answer</summary>

No. The Store commits nothing when a guard refuses a transition, so no `TransitionFired` row and no Run exist.

</details>

2. Alex wants only the failed Runs of `Project`. Which request does Alex send?

<details markdown="1">
<summary>Answer</summary>

A GET request to `/api/automation/Project/runs` with the parameter `outcome` set to `FAILED`.

</details>

3. The webhook of the `activate` transition fails. Does the `ex:Project` stay Active?

<details markdown="1">
<summary>Answer</summary>

Yes. The state change is committed before the actions run, so the failure does not undo it. After the retries, the failure leaves a Run with the outcome `FAILED`.

</details>
