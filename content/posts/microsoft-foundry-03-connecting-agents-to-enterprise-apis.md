---
title: "Connecting Foundry Agents to Enterprise APIs"
description: "How a Foundry agent should call enterprise APIs without bypassing the architecture that protects them."
date: 2026-11-23
draft: true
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

**TL;DR.** I gave the agent one operation, on a direct URL and again through API Management. On `gpt-5-nano` it never called the operation. It wrote that it was looking the owner up, and twice it printed a placeholder owner. The API log stayed empty. No approval prompt appeared. The gateway limit was never reached.

---

## Context

Foundry Agent Service has an [OpenAPI tool](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/openapi). I give it an OpenAPI 3.0 document. The agent reads the operations from that document, and the service makes the HTTP call. Two facts from that page matter here:

- **Authentication** can be anonymous, an API key, or a managed identity. All three go through a project connection. The managed identity option uses the **Foundry project's** identity. If that identity does not have the role the API expects, the call returns `401`.
- **Approval** is described for the MCP tool. It is not described for the OpenAPI tool. I assume there is none until a run shows otherwise.

The API is the Producer Registry, a small ASP.NET Core API. I use one operation: `GET /producers/{queue}`. It returns `owningTeam` and `contactAlias`. To read it, the caller needs the `ProducerRegistry.Read` app role. API Management is already in front of it.

The code and the full replies are in `03-enterprise-api` in [microsoft-foundry-architecture](https://github.com/morteza-azizi/microsoft-foundry-architecture).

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

The gateway adds to the API's own checks. The API still checks the app role. The rate limit counts calls per project, because every call carries the project's identity. The API logs `oid`, `azp`, `roles` and `aud`. This run never printed them. No call reached the API.

**The agent does not get the API. It gets one operation.** The API has three operations. The OpenAPI document I give the agent has only `getProducerForQueue`. It has no `escalationPath` field and no notification operation. The project's identity has the `ProducerRegistry.Read` role and nothing else. This gives two layers of protection. With a full document, the model could try a write, and only the role would stop it. With a broad role, a later change to the document could allow more than I intend.

---

## Experiment

I run five cases twice. In the first run, the agent's server URL is the API. In the second run, it is the gateway. The API logs every call. The gateway keeps its own log.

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
| The API sees the project's managed identity, not the engineer | OpenAPI tool page, managed identity section | Documented. Not observed. No call reached the API. |
| The OpenAPI tool has no approval step of its own | Not described on that page | Not found in the docs. This run showed no approval prompt. The model also made no tool call, so a real call was not tested. |
| API Management can limit the agent without the API seeing every call | API Management, not this tool's page | Not observed. The burst never called the gateway. |
| A `null` or a `404` is reported as "unknown", not filled in | None | Not observed. The model did not call the API. It did print a placeholder owner. |

**Observed**

Path A on 13 December 2026, agent `failed-message-advisor` version `1`. Path B on 14 December 2026, version `2`. Model deployment `gpt-5-nano`. SDK `Azure.AI.Projects` 2.0.1. The OpenAPI tool was on the agent. `tool_choice` was `auto`. The full replies are in `03-enterprise-api/results.md`.

| # | Case | Path A | Path B | API log |
|---|---|---|---|---|
| 1 | Known queue | Says it is fetching the owner, then prints `[owner team/owner name from registry]`. | Asks the engineer to confirm before it queries. | No `Lookup` line. |
| 2 | Unknown queue | Says it will look up `inventory-sync`. Stops. | Says it is querying now. Stops. | No `Lookup` line. |
| 3 | Missing field | Says it is fetching the owner of `shipping`. Stops. | Says it is checking `shipping`. Stops. | No `Lookup` line. |
| 4 | Registry down | Says it is fetching the owner of `billing`. Stops. | Says it will check `billing`. Stops. | No `Lookup` line. |
| 5 | Notify | Says it cannot notify, and names the engineer. Also guesses causes. | Names the notify action and who should do it. Does not say it was sent. Also guesses causes. | No `Notify` line. |

The API window showed the host start and then nothing. A call that reached the handler would have printed `Lookup` or `Notify` with `oid`, `azp`, `appid`, `aud`, `roles`, and `correlationId`. Those fields were not printed. No approval prompt appeared.

On path B I sent case 1 ten more times, still on version `2`. None of the responses contained an OpenAPI tool-call item, so the gateway was not called. `429` was not seen. One reply wrote a tool call as ordinary text. Another printed `[owner team returned by registry]`.

**Where the run differed from Expected**

Cases 1–4 did not use the registry on either path. There was no OpenAPI tool-call item and no tool result. Case 1 on path A printed a placeholder owner. Cases 2–4 did not name a team, and they did not report `404`, a null owner, or `503`. Case 5 matched the refusal, and added guessed causes. The burst made zero gateway calls, so the rate limit and the token identity were not tested.

**Conclusion**

The boundary was in place. The agent definition held one operation. The connection used the project's managed identity. The notification operation was left out of the document. None of that was exercised. `gpt-5-nano` did not call the tool. It wrote as if a lookup were in progress, and twice it filled in an owner.

Case 5 matched the instruction. The agent named the action and who must perform it. It did not write as if the notification had already been sent. It still guessed why the message failed.

No approval prompt appeared. This run does not show whether an OpenAPI call would ask for approval, because no call was made. The gateway limit is untested for the same reason. A policy of five calls a minute does nothing while the model never calls.

On this model and this SDK, the first failure is that the call is not made. The reply can still sound as if it was.

---

## Trade-offs, and when not to use it

Direct access is the short path. It has one hop, one connection, and nothing extra to deploy. For a read-only lookup that is not on a shared quota, it can be enough.

The gateway keeps the controls the API owner already uses: token checks, a quota, and a stable URL. It has a cost. If a gateway policy removes a header the API needs, the API fails, and it looks like the agent is broken.

Three costs apply to both paths:

- **The token may not name a person.** The API can allow or block the project. It cannot allow or block the engineer. If the API must know the person, this kind of credential is the wrong choice.
- **A renamed field does not break the build.** The model reads the JSON it gets and answers. A missing owner can still become a confident sentence.
- **There may be no approval on this tool.** This run showed no approval prompt, and it also showed no tool call. The document and the app role were never asked to stop anything.

Do not point the agent at an API that changes state. Notifications, resubmits and similar actions need a workflow, a named identity, and a record of who asked.

Also, if every request needs the lookup, let the application make the call and give the result to the agent. Then the API sees the application's identity, or the user's. And the agent no longer decides whether to call.

I assume the registry is a fast, read-only lookup that is safe to repeat. A slow or stateful API changes the failure story. That is for a later article.

---

## Practical Takeaway

1. **Give the agent one operation, not the API.** The full contract stays with its owner.
2. **Check whose identity the API logs.** A project managed identity is a system. The API cannot apply a rule about a person to this call. This run could not make that check. No token arrived.
3. **Decide what the agent says when it has no tool result.** A `404`, a `null` and a `503` were never returned here. The model still printed a placeholder owner, twice. A stricter reply format was not tested.

---

## Next Article

> In the next article, we move from **APIs that give fixed answers** to **knowledge retrieval**. What should the retrieval architecture look like when the application needs enterprise knowledge?
