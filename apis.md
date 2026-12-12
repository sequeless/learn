---
layout: page
title: APIs
permalink: /apis/
description: "How a client learns the Sequeless API: an OpenAPI contract read up front, Hydra discovery while the API runs, and a thin MCP client on the roadmap."
---

A client can learn an API in two ways. An **OpenAPI** document is a contract you read before anything runs. **Hydra** is a description the API returns while it runs, so a client can start at one URL and follow what the responses link to. Sequeless publishes both, and they answer different questions.
{: .note}

**Status.** The REST API and its OpenAPI document are built. The Hydra documents are built, except for operations. The MCP client is a proposal.

## Two ways to learn an API

<div class="compare">
<div class="card">
<h3>OpenAPI: a contract up front</h3>
<dl>
<dt>When the client learns it</dt><dd>Before anything runs, from a document.</dd>
<dt>What it knows in advance</dt><dd>Every endpoint, parameter and schema. The URLs are fixed, and the client knows them before it starts.</dd>
<dt>When the server changes</dt><dd>The client is usually regenerated.</dd>
<dt>Typical use</dt><dd>Generated client code, reference docs, tests.</dd>
<dt>In Sequeless</dt><dd>Generated from the Java controllers, at <code>/v3/api-docs</code>.</dd>
</dl>
</div>
<div class="card">
<h3>Hydra: discovery while it runs</h3>
<dl>
<dt>When the client learns it</dt><dd>While it runs, from the responses.</dd>
<dt>What it knows in advance</dt><dd>One entry point URL, and what the vocabulary terms mean.</dd>
<dt>When the server changes</dt><dd>The client follows the links it is given, so the server can change a URL without breaking it.</dd>
<dt>Typical use</dt><dd>Generic clients, linked data, AI agents.</dd>
<dt>In Sequeless</dt><dd>Generated from the ontology, at <code>/api/doc</code>.</dd>
</dl>
</div>
</div>

## Why it matters for an ontology that changes

An ontology can change while the system runs. The OpenAPI document describes the generic routes, such as `/api/objects/{type}`, with the same schema for every type. It does not list the fields of each type. The Hydra document lists the real types, such as `Project` and `Person`, with their properties. When the ontology changes, the Hydra document changes with it, and no code is edited.

Use OpenAPI to build a client for Sequeless itself. Use Hydra to build a client for whatever a given deployment's ontology describes.

## How a generic client starts

1. Send any request. The `Link` header on the response names the API documentation.
2. Fetch the documentation at `/api/doc`. It lists each type and its properties. A property that points at another type is a link the client can follow.
3. Fetch a collection, such as `/api/objects/Project`. Each item names its type, and each reference has an `@id` the client can follow.

<div class="seq">
<svg viewBox="0 0 640 470" role="img" aria-label="A client sends any request to the Sequeless API and reads the Link header in the response. It then fetches /api/doc to read the types, and fetches the Project collection to read the data.">
<path class="life" d="M140 52V450"/><path class="life" d="M500 52V450"/>
<rect x="70" y="12" width="140" height="40" rx="8" class="box"/><text x="140" y="37" text-anchor="middle" class="h">Client</text>
<rect x="430" y="12" width="140" height="40" rx="8" class="box"/><text x="500" y="37" text-anchor="middle" class="h">Sequeless API</text>
<rect x="10" y="70" width="620" height="26" rx="6" class="ph"/><text x="20" y="88" text-anchor="start" class="h">Step 1: Find the API documentation</text>
<text x="320" y="121" text-anchor="middle">any request</text><path d="M140 128H492"/><path d="M482 123L491 128L482 133"/>
<text x="320" y="169" text-anchor="middle">response with a Link header</text><path d="M500 176H148" stroke-dasharray="5 4"/><path d="M158 171L149 176L158 181"/>
<rect x="10" y="200" width="620" height="26" rx="6" class="ph"/><text x="20" y="218" text-anchor="start" class="h">Step 2: Read the types</text>
<text x="320" y="251" text-anchor="middle">GET /api/doc</text><path d="M140 258H492"/><path d="M482 253L491 258L482 263"/>
<text x="320" y="299" text-anchor="middle">types and their properties</text><path d="M500 306H148" stroke-dasharray="5 4"/><path d="M158 301L149 306L158 311"/>
<rect x="10" y="330" width="620" height="26" rx="6" class="ph"/><text x="20" y="348" text-anchor="start" class="h">Step 3: Read the data</text>
<text x="320" y="381" text-anchor="middle">GET /api/objects/Project</text><path d="M140 388H492"/><path d="M482 383L491 388L482 393"/>
<text x="320" y="429" text-anchor="middle">items, each with @type and @id</text><path d="M500 436H148" stroke-dasharray="5 4"/><path d="M158 431L149 436L158 441"/>
</svg>
</div>

## What is built

<div class="table" markdown="1">

| Built in the prototype | Not built yet |
|---|---|
| The entry point and the API documentation | Operations to create, edit, delete and change state |
| Types, properties and links, from the ontology | Search templates for filters |
| Objects that are plain JSON and JSON-LD at once | Paging links on collections |
| A JSON-LD context document for each type | Links from the entry point to each collection |
| Content negotiation for JSON, JSON-LD and Turtle | |

</div>

Until operations exist, a client reads what it can do with a type from `/api/types/{type}`: its transitions, guards and actions. Operations are the missing piece for the full hypermedia idea, where a response also tells the client what it can do next.

## A third way: a thin MCP client

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io) lets an AI assistant call tools. The proposed `sequeless-mcp` server would sit between the assistant and the API. It reads the Hydra documents at run time and exposes three tools: `discover_operations`, `describe_operation` and `call_operation`. The tools stay the same when the ontology changes, and the operations they list come from the API. The server holds no Sequeless paths or type names in its code, so a new type appears without a release.

It needs Hydra operations, which are not built yet, so it is on the roadmap.

## Read the specs

- [A thin MCP server over the Hydra API](https://github.com/sequeless/sequeless-home/pull/5): the proposed MCP client.
- [The REST API contract](https://github.com/sequeless/sequeless-prototype/blob/main/docs/overview/contracts/rest-api.md) in sequeless-prototype.
