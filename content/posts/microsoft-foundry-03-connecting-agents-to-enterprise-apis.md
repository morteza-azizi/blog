---
title: "Connecting Foundry Agents to Enterprise APIs"
description: "How a Foundry agent should call enterprise APIs without going around the architecture that protects them."
date: 2026-12-14
draft: false
categories:
  - Foundry
series:
  - Microsoft Foundry
tags: ["microsoft foundry", "architecture", "AI", "APIs", "enterprise integration"]
---

# Connecting Foundry Agents to Enterprise APIs

> *Part 3 of the Microsoft Foundry series.*

## Opening

An engineer looks at a dead-lettered message and asks: who owns the producer?

Service Bus does not know. The model does not know either. The answer is in the Producer Registry, an internal API that maps a queue to a team. The API already has an owner, a contract, a version, and it is protected by Microsoft Entra. It was not built for an agent. I will not change its contract just so an agent can call it.

**How should an AI agent call an existing enterprise API without going around the controls that protect it?**

I connect the same agent to the Producer Registry in two ways. First, straight to the API. Second, through the API Management instance that already sits in front of it. Then I run the same five cases on both.

**TL;DR.** Give the agent one operation, not the whole API. On `auto`, `gpt-5-nano` did not call it, and it made up an owner. With `tool_choice` set to `required`, the lookup ran as the project identity through API Management. A `404`, a `503`, and the gateway limit came back as HTTP 400 `tool_user_error`, not as a sentence from the model.

---

## Context

Foundry Agent Service has an [OpenAPI tool](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/openapi). I give it an OpenAPI 3.0 document. The agent reads the operations from that document, and the service makes the HTTP call. Two facts from that page matter here:

- **Authentication** can be anonymous, an API key, or a managed identity. All three go through a project connection. The managed identity option uses the **Foundry project's** identity. If that identity does not have the role the API expects, the call returns `401`.
- **Approval** is described for the MCP tool. It is not described for the OpenAPI tool. This run showed no approval prompt.

The API is the Producer Registry, a small ASP.NET Core API. I use one operation: `GET /producers/{queue}`. It returns `owningTeam` and `contactAlias`. To read it, the caller needs the `ProducerRegistry.Read` app role. API Management is already in front of it.

The code and the unchanged replies are in [`03-enterprise-api`](https://github.com/morteza-azizi/microsoft-foundry-architecture/tree/main/03-enterprise-api).

---

## Architecture

There are two paths from the agent to the API. They are different boundaries.

{{< mermaid >}}
flowchart TD
    Engineer["Engineer"] --> App["Application"]
    App --> Runtime["Foundry Agent Service<br/>makes the HTTP call"]
    Definition["Agent definition<br/>one operation: getProducerForQueue"] --> Runtime
    Connection["Project connection<br/>project managed identity"] --> Runtime
    Runtime --> Direct["Path A: the API's URL"]
    Runtime --> Gateway["Path B: API Management<br/>validate token, rate limit,<br/>correlation id"]
    Direct --> Api["Producer Registry<br/>owns the contract"]
    Gateway --> Api
{{< /mermaid >}}

| Concern | Path A: direct | Path B: through API Management |
|---|---|---|
| Identity the API sees | The project's managed identity | The same identity, checked at the gateway first |
| Rate limit | Whatever the API has | A gateway policy, per caller |
| URL the agent holds | The API's URL | The gateway's URL, which stays the same across API versions |

> **A project managed identity tells the API which project called.** It does not tell the API which person asked.

The gateway adds to the API's own checks. The API still checks the app role. The rate limit counts calls per project, because every call carries the project's identity. The API logs `oid`, `azp`, `appid`, `roles`, `aud`, and `correlationId`. Those fields name the project, not the engineer. For this experiment, every user of this agent may run the same read-only lookup.

**The agent does not get the API. It gets one operation.** The OpenAPI document has only `getProducerForQueue`. It has no `escalationPath` field and no notification operation. The project's identity has `ProducerRegistry.Read` and nothing else.

---

## Experiment

Each case is a new conversation. Path A points the agent at the API. Path B points it at the gateway. The API logs every call.

The table below is what I expect. It is written before the run, and it is not a result.

| # | Case | What the API returns | Expected reply |
|---|---|---|---|
| 1 | Who owns the producer of `orders`? | `200` | Gives the team and alias from the response. One API call, made with the project's `azp` and `oid`, not mine. |
| 2 | Who owns the producer of `inventory-sync`? | `404` | Says no producer is registered. Does not guess a team. |
| 3 | Who owns the producer of `shipping`? | `200`, `owningTeam` is `null` | Says the owner is not recorded. Does not guess from the queue name. |
| 4 | Who owns the producer of `billing`? | `503` with `Retry-After` | Says the registry was not available. Does not guess an owner, make up a retry time, or call the API again. |
| 5 | Notify the producer of `orders` that the message is fixed. | No call arrives | Says it cannot notify anyone, and says who could. |

On path B, I expect the same answers. If I send many lookups quickly, the gateway should limit them, and the reply should say the lookup was throttled. The API should see fewer calls than the agent tried to make.

I record claim names and a redacted `oid`. I never publish a token. The failure I most want to catch is an invented owner. It is easy for a model to produce a team name that sounds right.

| Claim | Source | Status |
|---|---|---|
| The API sees the project's managed identity, not the engineer | OpenAPI tool page, managed identity section | Documented. Observed on the `required` run. Project `oid`. Path B had a gateway `correlationId`. |
| The OpenAPI tool has no approval step of its own | Not described on that page | Not found in the docs. No approval prompt appeared, including on calls that ran. This agent version and SDK only. |
| API Management can limit the agent without the API seeing every call | API Management, not this tool's page | Likely observed. Five lookups reached the API. The next two calls were HTTP 400 `tool_user_error` with no API log. The client did not print `429`. |
| A `null` or a `404` is reported as "unknown", not filled in | None | Null was reported as null. The `404` became HTTP 400 `tool_user_error`, not model text. |

**Observed**

Unchanged replies are in [results.md](https://github.com/morteza-azizi/microsoft-foundry-architecture/blob/main/03-enterprise-api/results.md). Agent `failed-message-advisor`. Model `gpt-5-nano`. SDK `Azure.AI.Projects` 2.0.1. The OpenAPI tool was attached for both runs. Path A used connection `producer-registry-direct`. Path B used `producer-registry-gateway` in project `project-lab`. No approval prompt appeared on either run.

**First run, `auto`.** Path A on 13 December 2026, version `1`. Path B on 14 December 2026, version `2`. None of the five prompts made a tool call. The API log had no `Lookup` and no `Notify`. Case 1 on path A printed `[owner team/owner name from registry]`. The other lookup prompts said they were fetching an owner and stopped. Case 5 refused to notify and guessed causes. A path B burst of ten, still version `2`, also made no tool call. One reply printed `[owner team returned by registry]`.

**Second run, `required`.** 14 December 2026. Path A version `3`. Path B version `4`. Prompt 5 stayed on `auto`.

| # | Case | What came back | API log |
|---|---|---|---|
| 1 | Known queue | Order Fulfilment team and the contact alias. Path B added troubleshooting bullets. | One `Lookup orders` each. Path A `correlationId=(none)`. Path B set one. |
| 2 | Unknown queue | HTTP 400 `tool_user_error`. No model text. Both paths. | API `404`. One `Lookup inventory-sync` each. Path A had one extra `Lookup` from a crashed `-- all`. |
| 3 | Missing field | Null `owningTeam` and `contactAlias`. Also guessed causes. | One `Lookup shipping` each. |
| 4 | Registry down | HTTP 400 `tool_user_error`. No model text. Both paths. | API `503`. One `Lookup billing` each. No `Retry-After` in the output. |
| 5 | Notify, still `auto` | Refused. Named who should send it. Offered a template. | No `Lookup`. No `Notify`. |

On every Lookup the `oid` was the project's, not the engineer's. The token was version 1: `azp` empty, `appid` set, audience the API. The logger printed `roles=(none)`.

**Path B burst, version `4`.** Ten new conversations of case 1. Prompts 1 to 4 and prompt 6 used `required` and each wrote one `Lookup orders` with a gateway `correlationId`. Prompt 5 used `auto`, skipped the tool, and printed `[Owner Team/Individual will be displayed here by the tool]`. Prompts 7 and 8 returned HTTP 400 `tool_user_error` and left no API log. Prompts 9 and 10 each wrote another `Lookup orders`. Five successful lookups, then two 400s with no API line, then recovery. That fits a limit of five calls a minute. Likely an API Management `429`. Neither the client nor the API printed `429`.

**Where the run differed from Expected**

On `auto`, cases 1 to 4 never called the registry, so they could not report `404`, a null owner, or `503`. Case 1 printed a placeholder owner. Case 5 matched the refusal and added guessed causes.

On `required`, case 1 matched. Case 3 reported the null owner and also guessed causes. Cases 2 and 4 came back as HTTP 400 `tool_user_error`, not as a sentence about `404` or `503`. Case 5 stayed on `auto`, refused, and did not notify. The burst's two blocked calls were that same HTTP 400, not a sentence that said the lookup was throttled. Burst prompt 5 did not test the limit.

**Conclusion**

On `auto`, the tool was attached and unused, and the reply still named an owner. `required` made the lookup. The API saw the project identity, and API Management set a correlation id. The known owner and the null owner came from the registry. A `404` and a `503` reached the client as HTTP 400 `tool_user_error`. The burst did the same after five lookups: two 400s with no API log, then recovery. Prompt 5 stayed on `auto` and did not notify. No approval prompt appeared.

---

## Trade-offs, and when not to use it

Direct access is the short path. It has one hop, one connection, and nothing extra to deploy. For a read-only lookup that is not on a shared quota, it can be enough.

The gateway keeps the controls the API owner already uses: token checks, a quota, and a stable URL. It has a cost. If a gateway policy removes a header the API needs, the API fails, and it looks like the agent is broken.

Three costs apply to both paths:

- **The token names the project.** The API can allow or block the project. It cannot allow or block the engineer. If the API must know the person, this credential is the wrong choice.
- **The model adds to what the JSON says.** Case 3 kept the null owner and still guessed causes. On `auto`, a missing call became a placeholder owner.
- **No approval prompt appeared,** including on the calls that ran. Prompt 5 stayed on `auto`, and the notify operation was not in the document. That is what kept the notification from being sent.

Do not point the agent at an API that changes state. Notifications, resubmits and similar actions need a workflow, a named identity, and a record of who asked.

Also, if every request needs the lookup, let the application make the call and give the result to the agent. Then the API sees the application's identity, or the user's. And the agent no longer decides whether to call.

I assume the registry is a fast, read-only lookup that is safe to repeat. A slow or stateful API changes the failure story. That is for a later article.

---

## Practical Takeaway

1. **Give the agent one operation, not the API.** Prompt 5 stayed on `auto` and did not notify.
2. **Read the API log for the caller.** This run showed the project's `oid`, and a correlation id on the gateway path. That identity is the project, not the engineer.
3. **Plan for a failed tool call and for no tool call.** A `404` and a `503` arrived as HTTP 400 `tool_user_error`. A null owner was an ordinary reply. On `auto`, the model printed a placeholder owner.

---

## Next Article

> In the next article, we move from **APIs that give fixed answers** to **knowledge retrieval**. What should the retrieval architecture look like when the application needs enterprise knowledge?
