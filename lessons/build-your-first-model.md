---
layout: lesson
part: 6
slug: build-your-first-model
title: Build your first model
permalink: /lessons/build-your-first-model/
---

## You already know

Alex keeps a Zod schema for the order form, and the schema rejects a negative price. A second script saves orders without loading that schema, so a negative price gets through. Alex finds the gap later, and they must copy the rule into the script by hand. This lesson builds on the schema idea: write the rules once, and let every check read them.

## The idea

**A model is a written description of the kinds of things in a domain.**

A model names each kind of thing. In the course domain, `ex:Task` and `ex:Project` are two kinds.

A model also names the properties of each kind. A task has a `total` property, and it takes one value.

A model states the rules that a value must meet. The shape `ex:TaskShape` says that a total cannot be negative.

A model can describe how a thing changes. The transition `pay` moves an `ex:Task` from `Open` to `Paid`.

A service loads the model and checks each `ex:Task` against it. The model is a text file, so a team can read and change it.

## In Sequeless

This lesson runs the [sequeless-prototype](https://github.com/sequeless/sequeless-prototype/tree/spec/sequeless-org-namespace) API. Alex starts the prototype, loads a model into it, and checks what the API does with the model. Each response below comes from one verification run of the prototype.

### Before you start

- The prototype needs JDK 25, Maven 3.9 or later, and Docker. The [README](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/README.md) lists these prerequisites.
- Maven reads the parent POM from GitHub Packages. The README says that a `github` server entry with a read:packages token is needed in `~/.m2/settings.xml`.
- The API listens on port 8080, as the README says. The commands in this lesson use that port.
- The verification run connected to PostgreSQL at the container address `172.24.0.2:5432`, because `localhost:5432` was not reachable from its shell. This lesson uses `localhost:5432`, which [application.yaml](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/resources/application.yaml) sets, as the README says. The container address is a deviation of the verification run only.
- The commands use the object ID `a41fa278-c87b-47eb-bd4c-adb00ddbce99`, which the verification run created. Your IDs differ. Replace the ID with the one that your step c response gives you.
- The features in this lesson need the `.org` namespace. They are on the local branch `spec/sequeless-org-namespace` of sequeless-prototype, and `main` does not have them yet. Push that branch before this lesson is published, or the prototype links will not resolve.

### Setup 1: check out the prototype

Check out the branch `spec/sequeless-org-namespace`, in a clone of sequeless-prototype.

```bash
git checkout spec/sequeless-org-namespace
```

The verification run printed this output. Git first reports the new local branch. The last line is a message about tracking the branch.

```text
Switched to a new branch 'spec/sequeless-org-namespace'
branch 'spec/sequeless-org-namespace' set up to track 'origin/spec/sequeless-org-namespace'.
```

Run the next commands in the folder of that checkout.

### Setup 2: build the API

Use JDK 25, as the README asks. Run this command:

```bash
mvn -B -DskipTests package
```

The verification run printed these lines at the end of the build.

```text
[INFO] Reactor Summary for sequeless-prototype 0.1.0-SNAPSHOT:
[INFO] 
[INFO] sequeless-prototype ................................ SUCCESS [  0.286 s]
[INFO] sequeless-app ...................................... SUCCESS [ 24.055 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  25.895 s
[INFO] Finished at: 2026-12-12T10:34:55Z
[INFO] ------------------------------------------------------------------------
```

### Setup 3: start PostgreSQL

```bash
docker compose up -d
```

The [compose file](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docker-compose.yml) starts PostgreSQL 18 on port 5432. It also starts a Temporal dev server. The API uses Temporal only when `sequeless.automation.adapter` is `temporal`, as the README says.

After a few seconds, run `docker ps`. It should list a Postgres container with the status `healthy`. The container name depends on the name of your folder.

### Setup 4: start the API with the automation adapter

```bash
SEQUELESS_AUTOMATION_ADAPTER=inprocess mvn -pl sequeless-app spring-boot:run
```

The README starts the API with `mvn -pl sequeless-app spring-boot:run`. This command adds one variable. The variable sets the property `sequeless.automation.adapter` to `inprocess`. That property chooses the automation adapter, which applies the actions of each transition, including the webhook. Its values are `inprocess` and `temporal`. It is unset by default, so no adapter is wired ([configuration page](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/configuration.md)). The [application.yaml](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/resources/application.yaml) file does not set it. The configuration page also shows the environment variable form, `SEQUELESS_AUTHZ_ADAPTER`, for another property.

Without this setting, the transition in step g fires, but no webhook is sent. Step h shows what you see.

The verification run also set `SEQUELESS_PERSISTENCE_URL` to the container address. This lesson does not set it, so the API uses `localhost:5432` from `application.yaml`.

The verification run printed these log lines when the API started.

```text
2026-12-12T10:35:54.202Z  INFO 3716927 --- [sequeless-app] [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat started on port 8080 (http) with context path '/'
2026-12-12T10:35:54.210Z  INFO 3716927 --- [sequeless-app] [           main] org.sequeless.app.SequelessApplication   : Started SequelessApplication in 3.391 seconds (process running for 3.649)
```

Keep this terminal open. The API runs in it.

### Setup 5: check that the API answers

```bash
curl -sS -i http://localhost:8080/api/whoami
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Content-Type: application/json
Content-Length: 165
Date: Sat, 12 Dec 2026 10:36:02 GMT

{"tenant":"default","principal":"anonymous","displayName":"anonymous","roles":[],"decision":{"allowed":true,"reason":"permit-all adapter: all requests are allowed"}}
```

The API has no login yet. The README says that no identity provider is wired up yet. The [permit-all adapter](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/adapter/authz/permitall/PermitAllAuthorizationPort.java) allows every request.

Alex makes the calls in steps a to h in order. The sequence below shows each call and its reply.

```mermaid
sequenceDiagram
    participant R as Reader curl
    participant A as API on port 8080
    participant S as Store PostgreSQL
    participant W as Webhook receiver
    R->>A: GET /api/types
    A-->>R: 200, five reference types
    R->>A: POST /api/ontology?mode=dryRun
    A-->>R: 200, dryRun true, no ETag
    R->>A: POST /api/ontology
    A-->>R: 200, ETag 2
    R->>A: POST /api/objects/Task
    A->>S: Save object, version 1
    A-->>R: 201, ETag 1
    R->>A: GET object as JSON-LD
    A-->>R: 200, ETag 1
    R->>A: GET object as Turtle
    A-->>R: 200, Turtle
    R->>A: PUT total -5, If-Match 1
    A-->>R: 400, source shacl
    R->>A: PUT total 150, If-Match 1
    A->>S: Save version 2
    A-->>R: 200, ETag 2
    R->>A: PUT total 160, If-Match 1
    A-->>R: 409, stale version
    R->>A: PUT total 160, no version
    A-->>R: 428, version required
    R->>A: GET transitions
    A-->>R: 200, pay available
    R->>A: POST transitions pay, If-Match 2
    A->>S: Move to Paid, version 3
    A-->>R: 200, ETag 3
    A-xW: Webhook POST, not delivered here
    R->>A: GET /api/automation/Task/runs
    A-->>R: 200, one FIRED run
```

### Step a: write the ontology

Download the example file, [build-your-first-model.ttl]({{ "/examples/build-your-first-model.ttl" | relative_url }}), into the folder where you run curl. It is a complete Ontology in Turtle. It has three parts:

- `ex:Task` is a type. Its `total` property takes one value.
- `ex:TaskShape` is a [SHACL shape]({{ "/glossary/#shacl-shape" | relative_url }}). It requires `total` to be zero or more. A negative total breaks the rule.
- `ex:TaskLifecycle` is a state machine. It has two states, `Open` and `Paid`. Its transition `pay` has one `sq:Webhook` action.

The state machine part of the file is this excerpt. It keeps the two prefixes that the block uses. It leaves out the comment above the block.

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
          sq:name "pay" ;
          sq:from ex:Open ; sq:to ex:Paid ;
          sq:trigger sq:UserAction ;
          sq:action
            ( [ a sq:Webhook ;
                sq:url "https://example.org/hooks/order-paid" ;
                sq:method "POST" ;
                sq:body "{\"order\": \"${self.total}\"}" ] ) ] .
```

A `sq:Webhook` action sends an HTTP request to its `sq:url` when the transition fires. The [automation page](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/architecture/automation.md) describes the in-process delivery. The [vocabulary page](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/architecture/sq-vocabulary.md) lists `sq:url`, `sq:method` and `sq:body`. The URL path and the body use the lowercase word `order`, as the example file does.

### Step b: dry run, then import

Before you import, list the types. The list holds the reference types that the API loads at startup ([application.yaml](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/resources/application.yaml)).

```bash
curl -sS http://localhost:8080/api/types
```

```text
[{"iri":"https://sequeless.org/ns/ref#Deliverable","name":"Deliverable","label":"Deliverable","abstract":true,"superTypes":[]},{"iri":"https://sequeless.org/ns/ref#Person","name":"Person","label":"Person","abstract":false,"superTypes":[]},{"iri":"https://sequeless.org/ns/ref#Project","name":"Project","label":"Project","abstract":false,"superTypes":["Deliverable","WorkItem"]},{"iri":"https://sequeless.org/ns/ref#Task","name":"Task","label":"Task","abstract":false,"superTypes":["Deliverable","WorkItem"]},{"iri":"https://sequeless.org/ns/ref#WorkItem","name":"WorkItem","label":"Work Item","abstract":true,"superTypes":["Deliverable"]}]
```

A dry run checks the document and changes nothing. An [Ontology dry run](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#automation) builds and checks a document without making it the active version. Run the dry run first.

```bash
curl -sS -i -X POST "http://localhost:8080/api/ontology?mode=dryRun" -H 'Content-Type: text/turtle' --data-binary @build-your-first-model.ttl
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:02 GMT

{"accepted":true,"typeCount":1,"consistent":true,"issues":[],"dryRun":true}
```

A dry run returns no `ETag`. The import is the same request without `mode`. It replaces the whole ontology ([OntologyController.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/rest/OntologyController.java)).

```bash
curl -sS -i -X POST http://localhost:8080/api/ontology -H 'Content-Type: text/turtle' --data-binary @build-your-first-model.ttl
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
ETag: "2"
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:02 GMT

{"accepted":true,"typeCount":1,"consistent":true,"issues":[],"dryRun":false}
```

The `ETag` holds the ontology version ([OntologyController.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/rest/OntologyController.java)).

List the types again.

```bash
curl -sS http://localhost:8080/api/types
```

```text
[{"iri":"https://sequeless.org/ns/ref#Task","name":"Task","label":"Task","abstract":false,"superTypes":[]}]
```

Only one `Task` remains. The import replaced the reference types. The new `Task` has no supertypes. The reference `Task` had two.

### Step c: add an object

```bash
curl -sS -i -X POST http://localhost:8080/api/objects/Task -H 'Content-Type: application/json' -d '{"properties":{"total":129.00}}'
```

```text
HTTP/1.1 201 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Location: /api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99
ETag: "1"
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:16 GMT

{"@context":"/api/types/Task/context","@id":"/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99","@type":"https://sequeless.org/ns/ref#Task","id":"a41fa278-c87b-47eb-bd4c-adb00ddbce99","type":"Task","typeIri":"https://sequeless.org/ns/ref#Task","version":1,"state":"Open","properties":{"total":129.0},"audit":{...},"references":{}}
```

The `audit` value is trimmed. The request sends `129.00`, and the response returns `129.0`. The `Location` header gives the path of the new object. The `ETag` holds the version of the object, `1`. Step f uses it.

### Step d: read the object as JSON-LD and as Turtle

The `Accept` header chooses the format. The [configuration page](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/configuration.md) says that the API accepts `Accept: text/turtle`.

```bash
curl -sS -i -H 'Accept: application/ld+json' http://localhost:8080/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
ETag: "1"
Content-Type: application/ld+json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:16 GMT

{"@context":"/api/types/Task/context","@id":"/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99","@type":"https://sequeless.org/ns/ref#Task","id":"a41fa278-c87b-47eb-bd4c-adb00ddbce99","type":"Task","typeIri":"https://sequeless.org/ns/ref#Task","version":1,"state":"Open","properties":{"total":129.0},"audit":{...},"references":{}}
```

The `audit` value is trimmed. The `@id` is a path, not a full IRI. The base IRI is unset, so the identifiers are path-only ([configuration page](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/configuration.md)).

```bash
curl -sS -i -H 'Accept: text/turtle' http://localhost:8080/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
ETag: "1"
Cache-Control: no-store
Content-Type: text/turtle
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:16 GMT
```

```turtle
PREFIX api:   <https://sequeless.org/ns/api#>
PREFIX ex:    <https://sequeless.org/ns/ref#>
PREFIX hydra: <http://www.w3.org/ns/hydra/core#>
PREFIX owl:   <http://www.w3.org/2002/07/owl#>
PREFIX rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sh:    <http://www.w3.org/ns/shacl#>
PREFIX sq:    <https://sequeless.org/ns/meta#>
PREFIX xsd:   <http://www.w3.org/2001/XMLSchema#>

<http://localhost:8080/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99>
        a            ex:Task;
        api:audit    [ api:createdAt  "2026-12-12T10:36:16.639268Z"^^xsd:dateTime;
                       api:createdBy  "anonymous";
                       api:updatedAt  "2026-12-12T10:36:16.639268Z"^^xsd:dateTime;
                       api:updatedBy  "anonymous"
                     ];
        api:id       "a41fa278-c87b-47eb-bd4c-adb00ddbce99";
        api:state    "Open";
        api:type     "Task";
        api:typeIri  "https://sequeless.org/ns/ref#Task";
        api:version  "1"^^xsd:long;
        ex:total     "129"^^xsd:decimal .
```

The Turtle response starts with eight `PREFIX` lines, for `api`, `ex`, `hydra`, `owl`, `rdfs`, `sh`, `sq` and `xsd`. The block above shows all of them, with no trimming.

The Turtle base is the request URL. With `sequeless.api.base-iri` unset, the Turtle resolves against the request URL ([application.yaml](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/resources/application.yaml)). So the subject is an absolute IRI on the port that you call. The base IRI follows the port.

The Turtle shows `"129"^^xsd:decimal`, and the JSON shows `129.0`.

### Step e: send an edit that fails validation

```bash
curl -sS -i -X PUT http://localhost:8080/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99 -H 'Content-Type: application/json' -H 'If-Match: "1"' -d '{"properties":{"total":-5}}'
```

```text
HTTP/1.1 400 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Content-Type: application/problem+json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:16 GMT
Connection: close

{"detail":"Validation failed (SHACL): 1 violation(s): [Violation[path=https://sequeless.org/ns/ref#total, message=Data value \"-5\"^^xsd:decimal is not greater than or equal to 0]]","instance":"/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99","status":400,"title":"Validation failed","type":"https://sequeless.org/problems/validation","source":"shacl","violations":[{"property":"total","propertyIri":"https://sequeless.org/ns/ref#total","message":"Data value \"-5\"^^xsd:decimal is not greater than or equal to 0"}]}
```

The shape from step a rejects the value. The error body is a [problem detail]({{ "/glossary/#problem-details" | relative_url }}). Its `source` is `shacl`, and `violations` names the property. The 400 status covers SHACL failures ([ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java)). The object keeps version 1, which step f needs.

### Step f: send edits with a version

Each edit, and each `POST` to `.../transitions/{name}`, needs a version. Send it in the `If-Match` header, or in the body as `version` for an edit or `expectedVersion` for a transition. An edit or a transition with neither gets 428 ([ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java)). One with an old version gets 409 ([ObjectsController.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java)).

This edit has the right version:

```bash
curl -sS -i -X PUT http://localhost:8080/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99 -H 'Content-Type: application/json' -H 'If-Match: "1"' -d '{"properties":{"total":150}}'
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
ETag: "2"
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:16 GMT

{"@context":"/api/types/Task/context","@id":"/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99","@type":"https://sequeless.org/ns/ref#Task","id":"a41fa278-c87b-47eb-bd4c-adb00ddbce99","type":"Task","typeIri":"https://sequeless.org/ns/ref#Task","version":2,"state":"Open","properties":{"total":150},"audit":{...},"references":{}}
```

This edit uses the old version 1, after the object moved to version 2:

```bash
curl -sS -i -X PUT http://localhost:8080/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99 -H 'Content-Type: application/json' -H 'If-Match: "1"' -d '{"properties":{"total":160}}'
```

```text
HTTP/1.1 409 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Content-Type: application/problem+json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:16 GMT

{"detail":"Stale version for ObjectId[value=a41fa278-c87b-47eb-bd4c-adb00ddbce99]: expected 1","instance":"/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99","status":409,"title":"Stale object version","type":"https://sequeless.org/problems/stale-object","expectedVersion":1}
```

This edit has no version:

```bash
curl -sS -i -X PUT http://localhost:8080/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99 -H 'Content-Type: application/json' -d '{"properties":{"total":160}}'
```

```text
HTTP/1.1 428 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Content-Type: application/problem+json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:16 GMT

{"detail":"A version is required: supply either a body 'version' or an 'If-Match' header","instance":"/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99","status":428,"title":"Precondition required","type":"https://sequeless.org/problems/precondition-required"}
```

### Step g: fire the transition

First, list the transitions that the object can take.

```bash
curl -sS http://localhost:8080/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99/transitions
```

```text
[{"name":"pay","label":"Pay","available":true,"reason":null}]
```

Fire `pay`. The `If-Match` value is `"2"`, the version after step f.

```bash
curl -sS -i -X POST http://localhost:8080/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99/transitions/pay -H 'Content-Type: application/json' -H 'If-Match: "2"'
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
ETag: "3"
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 12 Dec 2026 10:36:17 GMT

{"@context":"/api/types/Task/context","@id":"/api/objects/Task/a41fa278-c87b-47eb-bd4c-adb00ddbce99","@type":"https://sequeless.org/ns/ref#Task","id":"a41fa278-c87b-47eb-bd4c-adb00ddbce99","type":"Task","typeIri":"https://sequeless.org/ns/ref#Task","version":3,"state":"Paid","properties":{"total":150},"audit":{...},"references":{}}
```

The response shows state `Paid` and version 3. It does not show whether the webhook was sent.

### Step h: read the Run

```bash
curl -sS -i http://localhost:8080/api/automation/Task/runs
```

```text
HTTP/1.1 200 
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
Content-Type: application/json
Content-Length: 394
Date: Sat, 12 Dec 2026 10:36:29 GMT

{"items":[{"id":"fired:f0f98745-83e5-4068-b258-095a419461a2","occurredAt":"2026-12-12T10:36:17.007578Z","outcome":"FIRED","transition":"pay","transitionLabel":"Pay","trigger":"USER_ACTION","objectId":"a41fa278-c87b-47eb-bd4c-adb00ddbce99","objectLabel":null,"fromState":"Open","toState":"Paid","principal":"anonymous","cause":null}],"page":0,"size":20,"totalItems":1,"totalPages":1,"facets":{}}
```

A [Run](https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#automation) is one recorded outcome of an automated transition: fired or failed. The Run has one entry, the `pay` transition from step g. Your `id` differs.

### What the Run does not show

With the inprocess adapter, a failed webhook does not appear in the Run. The Run still reads `FIRED` after the delivery fails. The Run comes from what the Store already records ([REST contract](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/docs/overview/contracts/rest-api.md)), and the Store recorded the transition.

The app log shows the failed delivery. The outbox gives up after three failed attempts ([OutboxRelay.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/automation/OutboxRelay.java)). The log has three warnings for this webhook and no fourth. The first warning reads as below. The other two have the same message and later timestamps. The stack trace after the exception line is not shown.

```text
2026-12-12T10:36:17.940Z  WARN 3716927 --- [sequeless-app] [cess-timer-tick] o.sequeless.app.automation.OutboxRelay   : Failed to ingest one outbox row; leaving it for a later poll

org.sequeless.automation.inprocess.WebhookDeliveryException: Webhook delivery to https://example.org/hooks/order-paid failed after 3 attempts
```

The warning comes from [OutboxRelay.java](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/automation/OutboxRelay.java). The exception comes from the released inprocess adapter.

The verification environment has no outbound network. The request to `https://example.org/hooks/order-paid` is therefore not delivered there. On a machine with network access, the call may succeed. This lesson does not show that result.

Without the setting, no adapter is configured. The [relay](https://github.com/sequeless/sequeless-prototype/blob/spec/sequeless-org-namespace/sequeless-app/src/main/java/org/sequeless/app/automation/OutboxRelay.java) returns before it reads any outbox row. So no webhook is sent.

## Check yourself

1. Alex wants to check a new ontology before it goes live. Which request does Alex send, and does its response include an `ETag`?

<details markdown="1">
<summary>Answer</summary>

`POST /api/ontology?mode=dryRun` checks the document and changes nothing. Its response has no `ETag`.

</details>

2. Alex sees `FIRED` in the Run, but the webhook never arrives. Where does Alex look, and what does the Run show about the delivery?

<details markdown="1">
<summary>Answer</summary>

Look in the app log for `OutboxRelay` warnings about the webhook. The Run does not show the delivery failure. If the log has no such warnings, check that `sequeless.automation.adapter` is set to `inprocess`.

</details>

3. Alex sends an edit that sets `total` to `-5`. Which status code does Alex get, and what does the `source` field say?

<details markdown="1">
<summary>Answer</summary>

The status is 400. The `source` field is `shacl`.

</details>
