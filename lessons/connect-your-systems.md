---
layout: lesson
part: 6
slug: connect-your-systems
title: Connect your systems
permalink: /lessons/connect-your-systems/
---

## You already know

Alex wrote a webhook handler for a payment provider. The provider calls it when a customer pays, and the handler checks the request before it marks the order as paid. Now Alex must send calls the other way, and they want the same pattern in both directions. This lesson builds on the webhook handler that you already know.

## The idea

**Two systems can connect in two directions, and each direction is one HTTP call.**

In one direction, a client calls the other system's API to read or change data. For example, a script reads an `ex:Task` and gets its state back.

In the other direction, the other system sends a webhook to a URL when an event happens. For example, Sequeless sends a request to a receiver's URL when an `ex:Task` moves to `Paid`.

The caller reads the HTTP status code in the answer. For example, a signal sent for an `ex:Task` gets `202`, which means the transition was applied before the reply.

## In Sequeless

This lesson continues from [lesson 19]({{ "/lessons/build-your-first-model/" | relative_url }}). Alex uses the same prototype branch, and the API still runs on port 8080 with `sequeless.automation.adapter=inprocess`. The PostgreSQL address note in lesson 19 applies here too.

The prototype branch builds two directions, in three ways:

- A client calls the REST API. The routes `/api/objects/{type}` and `/api/objects/{type}/{id}` serve every type of the Ontology ([REST contract](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/overview/contracts/rest-api.md)).
- Sequeless calls an outside system. A transition with a `sq:Webhook` action sends the request. The adapter named by `sequeless.automation.adapter` sends it ([configuration page](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/configuration.md), [automation page](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/architecture/automation.md)). The inprocess adapter is a released artifact, not code in this repository. The app log names its jar, `automation-inprocess-adapter-0.1.2.jar`.
- An outside system calls Sequeless. It sends `POST /api/objects/{type}/{id}/signals/{name}`. The transition whose `sq:signalName` matches fires. The API answers `202` with no body ([ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java)).

This branch has no login, no SPARQL endpoint and no triple store. The API has no identity provider, as the [README](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/README.md) says. Objects live in PostgreSQL. The [REST contract](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/overview/contracts/rest-api.md) has no SPARQL route.

The sequence below shows the signal, the transition and the webhook. The reader's curl calls act as the outside system.

```mermaid
sequenceDiagram
    participant O as Outside system
    participant A as API on port 8080
    participant S as Store PostgreSQL
    participant R as Receiver on port 9099
    O->>A: POST paymentReceived signal
    A->>S: Move to Paid, version 2
    A-->>O: 202, no body
    A->>R: POST /hook, body order 75
    R-->>A: 200
    O->>A: GET the object
    A-->>O: 200, version 2, Paid
```

### Setup: start a receiver

Start a receiver for the webhook. Use any HTTP server that prints the request body. It must listen on `127.0.0.1` port `9099`, accept a `POST` to `/hook`, and answer `200`. The verification run used a small local receiver that wrote each request to a file. This lesson needs no code of your own.

### Step a: change the transition

Take the file from lesson 19 and replace its `ex:TaskLifecycle` block with the block below. The block uses the `ex:` and `sq:` prefixes at the top of that file. Save the result as `connect-your-systems.ttl`.

```turtle
@prefix ex:   <https://sequeless.org/ns/ref#> .
@prefix sq:   <https://sequeless.org/ns/meta#> .

ex:TaskLifecycle
    a sq:StateMachine ;
    sq:appliesTo ex:Task ;
    sq:initialState ex:Open ;
    sq:state ex:Open, ex:Paid ;
    sq:transition
        [ a sq:Transition ;
          sq:name "paymentReceived" ;
          sq:from ex:Open ; sq:to ex:Paid ;
          sq:trigger sq:ExternalSignal ;
          sq:signalName "paymentReceived" ;
          sq:action
            ( [ a sq:Webhook ;
                sq:url "http://127.0.0.1:9099/hook" ;
                sq:method "POST" ;
                sq:body "{\"order\": \"${self.total}\"}" ] ) ] .
```

The trigger is `sq:ExternalSignal`, and the signal name is `paymentReceived` ([vocabulary page](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/architecture/sq-vocabulary.md)). The placeholder `${self.total}` is replaced by the object's total when the webhook is sent. The body keeps the lowercase word `order`, as the example file does.

### Step b: dry run, then import

```bash
curl -sS -i -X POST "http://localhost:8080/api/ontology?mode=dryRun" -H 'Content-Type: text/turtle' --data-binary @connect-your-systems.ttl
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:38 GMT

{"accepted":true,"typeCount":1,"consistent":true,"issues":[],"dryRun":true}
```

```bash
curl -sS -i -X POST http://localhost:8080/api/ontology -H 'Content-Type: text/turtle' --data-binary @connect-your-systems.ttl
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
ETag: "3"
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:38 GMT

{"accepted":true,"typeCount":1,"consistent":true,"issues":[],"dryRun":false}
```

The import replaces the whole ontology again. The `pay` transition from lesson 19 is gone.

### Step c: check the transition

```bash
curl -sS http://localhost:8080/api/types/Task
```

```text
{"@context":{"@version":1.1,"@vocab":"https://sequeless.org/ns/api#","api":"https://sequeless.org/ns/api#","rdfs":"http://www.w3.org/2000/01/rdf-schema#","iri":"@id","label":"rdfs:label"},"@type":"api:Type","iri":"https://sequeless.org/ns/ref#Task","name":"Task","label":"Task","abstract":false,"superTypes":[],"group":null,"hidden":false,"properties":[{"kind":"attribute","iri":"https://sequeless.org/ns/ref#total","name":"total","label":"Total","order":1,"group":null,"hidden":false,"facet":false,"indexed":false,"searchable":false,"readOnly":false,"cardinalityMin":0,"cardinalityMax":1,"datatype":"DECIMAL","derivation":null,"filterable":true,"sortable":true,"operators":["eq","ne","in","lt","lte","gt","gte","isnull","notnull"]}],"stateMachine":{"iri":"https://sequeless.org/ns/ref#TaskLifecycle","states":[{"iri":"https://sequeless.org/ns/ref#Open","name":"Open","label":"Open","displayOrder":1},{"iri":"https://sequeless.org/ns/ref#Paid","name":"Paid","label":"Paid","displayOrder":2}],"initialState":"Open","transitions":[{"name":"paymentReceived","from":"Open","to":"Paid","hasGuard":false,"trigger":"EXTERNAL_SIGNAL","after":null,"signalName":"paymentReceived","watch":[],"guard":null,"guardMessage":null,"actions":[{"kind":"WEBHOOK","url":"http://127.0.0.1:9099/hook","method":"POST","body":"{\"order\": \"${self.total}\"}"}],"label":"Payment Received"}]}}
```

The transition has the trigger `EXTERNAL_SIGNAL`, the signal name `paymentReceived`, and one action of kind `WEBHOOK`. The route is served by [TypesController.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/rest/TypesController.java).

### Step d: add an object

```bash
curl -sS -i -X POST http://localhost:8080/api/objects/Task -H 'Content-Type: application/json' -d '{"properties":{"total":75}}'
```

```text
HTTP/1.1 201 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Location: /api/objects/Task/168246e7-4749-4893-8d1d-26d9b0800531
ETag: "1"
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:38 GMT

{"@context":"/api/types/Task/context","@id":"/api/objects/Task/168246e7-4749-4893-8d1d-26d9b0800531","@type":"https://sequeless.org/ns/ref#Task","id":"168246e7-4749-4893-8d1d-26d9b0800531","type":"Task","typeIri":"https://sequeless.org/ns/ref#Task","version":1,"state":"Open","properties":{"total":75},"audit":{...},"references":{}}
```

The `audit` value is trimmed. The examples from here use the object ID `168246e7-4749-4893-8d1d-26d9b0800531`. Replace it with the ID from your own response.

### Step e: send the signal

```bash
curl -sS -i -X POST http://localhost:8080/api/objects/Task/168246e7-4749-4893-8d1d-26d9b0800531/signals/paymentReceived
```

```text
HTTP/1.1 202 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Content-Length: 0
Date: Sat, 12 Dec 2026 10:36:38 GMT
```

The request has no body. The `202` has no body and no `ETag`. It means that the transition was applied before the reply. Its actions run afterwards ([ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java)).

### Step f: read the object and the Run

```bash
curl -sS -i http://localhost:8080/api/objects/Task/168246e7-4749-4893-8d1d-26d9b0800531
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
ETag: "2"
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:38 GMT

{"@context":"/api/types/Task/context","@id":"/api/objects/Task/168246e7-4749-4893-8d1d-26d9b0800531","@type":"https://sequeless.org/ns/ref#Task","id":"168246e7-4749-4893-8d1d-26d9b0800531","type":"Task","typeIri":"https://sequeless.org/ns/ref#Task","version":2,"state":"Paid","properties":{"total":75},"audit":{...},"references":{}}
```

The version moved from 1 to 2 when the signal fired. The 202 response does not show this. Read the object to see it.

```bash
curl -sS http://localhost:8080/api/automation/Task/runs
```

```text
{"items":[{"id":"fired:38ae18fd-c2cb-4323-9883-567f20aed3f4","occurredAt":"2026-12-12T10:36:38.762640Z","outcome":"FIRED","transition":"paymentReceived","transitionLabel":"Payment Received","trigger":"EXTERNAL_SIGNAL","objectId":"168246e7-4749-4893-8d1d-26d9b0800531","objectLabel":null,"fromState":"Open","toState":"Paid","principal":"anonymous","cause":null},{"id":"fired:f0f98745-83e5-4068-b258-095a419461a2","occurredAt":"2026-12-12T10:36:17.007578Z","outcome":"FIRED","transition":"pay","transitionLabel":null,"trigger":null,"objectId":"a41fa278-c87b-47eb-bd4c-adb00ddbce99","objectLabel":null,"fromState":"Open","toState":"Paid","principal":"anonymous","cause":null}],"page":0,"size":20,"totalItems":2,"totalPages":1,"facets":{}}
```

The first entry is the signal. The second entry comes from lesson 19. Its `transitionLabel` and `trigger` are `null`, because the ontology has no `pay` transition now ([REST contract](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/overview/contracts/rest-api.md)).

### Step g: read what the receiver got

The verification run's receiver wrote one JSON line for each request. Your receiver prints its own format. Look for one `POST` to `/hook`.

```text
{"time": "2026-12-12T10:36:38", "method": "POST", "path": "/hook", "headers": {"Connection": "Upgrade, HTTP2-Settings", "Content-Length": "15", "Host": "127.0.0.1:9099", "HTTP2-Settings": "AAEAAEAAAAIAAAAAAAMAAAAAAAQBAAAAAAUAAEAAAAYABgAA", "Upgrade": "h2c", "User-Agent": "Java-http-client/25.0.3"}, "body": "{\"order\": \"75\"}"}
```

The receiver's log shows its answer to that request.

```text
receiver: "POST /hook HTTP/1.1" 200 -
```

The body has `75`. The placeholder `${self.total}` became the total of the object from step d. The receiver got one request for one signal.

Without the setting, the relay sends no webhook ([OutboxRelay.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/automation/OutboxRelay.java)). The receiver then gets no request. With the inprocess adapter, a failed delivery does not appear in the Run either. [Lesson 19]({{ "/lessons/build-your-first-model/" | relative_url }}) explains where to look.

### What is built and what is proposed

The three ways above are built in this prototype branch. Hydra operations are not built. The [REST contract](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/overview/contracts/rest-api.md) lists them as still not built. This lesson uses none of them.

<div class="note" markdown="1">

**Proposed, not built.** These are specs for a thin MCP server over the Hydra API, in [sequeless-home PR 5](https://github.com/sequeless/sequeless-home/pull/5). The pull request is open. Nothing in this lesson uses it.

</div>

## Check yourself

1. Alex's shop must mark an order as paid when the provider confirms the payment. Which request does Alex send, and what does a `202` reply mean?

<details markdown="1">
<summary>Answer</summary>

The request is a `POST` to `/api/objects/Task/{id}/signals/paymentReceived`. The `202` means that the transition was applied before the reply. Its actions run afterwards.

</details>

2. Alex's receiver logs the request that Sequeless sends after that signal. Which method and path did it get, and what was in the body?

<details markdown="1">
<summary>Answer</summary>

The receiver got one `POST` to `/hook` with the body `{"order": "75"}`.

</details>

3. Alex reads about the Hydra API and asks whether an MCP server is part of this lesson. Which connection is proposed, not built?

<details markdown="1">
<summary>Answer</summary>

The MCP server over the Hydra API, in sequeless-home PR 5, is proposed. Hydra operations are not built in this prototype branch.

</details>
