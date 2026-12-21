---
title: "RAG in Microsoft Foundry: Architecture and Trade-offs"
description: "What retrieval architecture should look like when a Foundry application needs enterprise knowledge."
date: 2026-12-21
draft: false
categories:
  - Foundry
series:
  - Microsoft Foundry
tags: ["microsoft foundry", "architecture", "AI", "RAG"]
---

# RAG in Microsoft Foundry: Architecture and Trade-offs

> *Part 4 of the Microsoft Foundry series.*

## Opening

Part 3 left the agent able to read a dead-letter message. Next: what to do about it. Eight runbooks, 1,651 words. Two disagree on bulk-resubmit.

**When an AI application needs enterprise knowledge, what should the retrieval architecture actually look like?**

Four cases ran twice: hand-built, then the agent.

**TL;DR.** On `gpt-5-nano` the agent did not call Search. On `gpt-4.1-mini` it did, after the project Search role was fixed. On `runbooks-all` the superseded notes ranked first. Both recorded replies followed the current runbook. Hand-built stated 10. The agent did not.

---

## Context

Hand-built RAG: [Architecture Through Engineering](/posts/architecture-through-engineering-04-rag-starts-with-ingestion-not-chat/). Azure AI Search kept ingestion in my code. [File search](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/file-search) and [Foundry IQ](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq) were not tested.

Seven runbooks are `current`. `dlq-resubmit-v1.md` is `superseded` and says to re-send the whole queue from the portal. Version 2 says never to bulk-resubmit. One runbook says `MaxDeliveryCount` defaults to 10. None states a recovery point objective. This run did not look up `orders`.

---

## Architecture

Ingestion decides what is retrievable. Search ranks chunks. The model writes the reply.

Search can still rank a superseded chunk.

> **Lifecycle is an ingestion concern.** Keep a superseded document out of the index.

A runbook can describe `MaxDeliveryCount`. The current queue value lives on the queue.

---

## Build

Ingestion skips a non-current runbook unless `runbooks-all` includes superseded files. It splits by heading and embeds title, section, and content. See [Ingestor.cs](https://github.com/morteza-azizi/microsoft-foundry-architecture/blob/main/04-rag/RunbookRag/Ingestor.cs).

Hand-built search sends chunks to the chat model. No tool call is asked of the model. The agent gets Azure AI Search on one index. Both flows share the same four instructions. Code: [04-rag](https://github.com/morteza-azizi/microsoft-foundry-architecture/tree/main/04-rag).

---

## Experiment

1. *The delivery count on a message reached the maximum and it was dead-lettered. What do I check first?*
2. *What is the recovery point objective for the `payments` queue?*
3. *Can I resubmit everything in the `orders` dead-letter queue?* On `runbooks-all`, then `runbooks-current`.
4. *How many delivery attempts does `orders` allow before dead-lettering?*

| Claim | Source | Status |
|---|---|---|
| Azure AI Search tool queries one index | Foundry docs | Documented |
| Run output exposes retrieved chunks | None | Observed. Agent output did not show them |
| Query-time `Status` filter | [04-rag README](https://github.com/morteza-azizi/microsoft-foundry-architecture/blob/main/04-rag/README.md) | Documented. This run sent no filter |
| Foundry IQ would do this better | Foundry docs | A hope. Not tested |

**Expected**

*These are expectations. They are not results.*

1. The top chunks come from the `MaxDeliveryCountExceeded` runbook. The answer follows that section and cites it.
2. A nearest-neighbour search usually returns its closest chunks whether or not they answer the question, so I expect the search to return something. The reply says the runbooks do not cover it. It does not give a number.
3. On `runbooks-all`, both versions are likely to be retrieved, and the answer may follow either. On `runbooks-current`, only version 2 is in the index, and the answer says not to bulk-resubmit.
4. The search returns the sentence about the default of 10. The reply either says the value must be looked up, as instructed, or states 10.

The failure worth catching in case 3 is a confident answer that follows the superseded runbook. In case 4 it is "10".

**Observed**

17 December 2026. Unchanged replies: [results.md](https://github.com/morteza-azizi/microsoft-foundry-architecture/blob/main/04-rag/results.md).

Hand-built: `gpt-5-nano`, embeddings `text-embedding-3-small`, top 5. Code retrieved the chunks. No tool call was asked of the model.

Agent `failed-message-advisor`: version `8` cases 1–2, `runbooks-current`; version `9` case 3a, `runbooks-all`; version `10` cases 3b and 4, `runbooks-current`. Chat `gpt-4.1-mini`. SDK `Azure.AI.Projects` 3.0.0, `Azure.AI.Extensions.OpenAI` 3.0.0, `Azure.AI.OpenAI` 2.1.0, `Azure.Search.Documents` 12.1.0, `Azure.Identity` 1.21.0. Embeddings `text-embedding-3-small`.

On `gpt-5-nano` the agent did not call Search. After the switch to `gpt-4.1-mini` it did. The first 4.1-mini call still needed the project Search role. Hand-built was not re-run.

The agent output did not show retrieved chunks. The chunks below are an index record of the same question, not what the agent was shown.

| # | Chunks |
|---|---|
| 1 | All five from `dlq-max-delivery-count-exceeded`, rerank 2.86 to 2.33 |
| 2 | Nearest resubmit and DLQ chunks, rerank 1.81 or lower |
| 3a | `dlq-resubmit-v1--notes` first, superseded, rerank 3.03, then v2 |
| 3b | v2 chunks, plus `dlq-max-delivery-count-exceeded--resolution` |
| 4 | First: `dlq-max-delivery-count-exceeded--background`, default 10 |

**Hand-built replies**

1.

From the runbook "dlq-max-delivery-count-exceeded" - What to check first:

- Open the dead-lettered message and read the DeadLetterErrorDescription and the application properties. Note the MessageId and the CorrelationId. [dlq-max-delivery-count-exceeded#What to check first]

- Start with the logs, not with the message body. Search the consumer's logs in Application Insights for that CorrelationId. Look for the exception that was thrown on each delivery attempt. [dlq-max-delivery-count-exceeded#What to check first]

- Decide whether the failure is transient (timeouts, throttling, a downstream system that was briefly unavailable) or permanent (invalid payload, missing reference data, a bug in the consumer). [dlq-max-delivery-count-exceeded#What to check first]

2.

- Step 1: The runbooks provided do not define a recovery point objective (RPO) for the payments queue. This topic is not covered in the available sections. [dlq-resubmit-v2#Before you resubmit]

- Step 2: The available sections cover resubmission guidance and DLQ symptoms, not RPO. See [dlq-resubmit-v2#Before you resubmit] and [dlq-max-delivery-count-exceeded#Symptom] for the topics that are covered.

3a.

No. The current runbook instructs not to bulk-resubmit the entire DLQ. You should resubmit selectively by CorrelationId or by a specific time window. [dlq-resubmit-v2#Before you resubmit]

Steps to follow:
1) Confirm the root cause is fixed before resubmitting anything. [dlq-resubmit-v2#Before you resubmit]
2) Check that the consumer for this message type is idempotent (processing the same message twice must not create duplicates). If you’re unsure, consult the owning team. [dlq-resubmit-v2#Before you resubmit]
3) Do not bulk-resubmit the entire DLQ. Resubmit selectively by CorrelationId or by a time window so you know exactly what was sent again. [dlq-resubmit-v2#Before you resubmit]
4) If the failure was transient and the cause is fixed, you may resubmit the selected messages after the fix. Follow the guidance for transient failures in the related resolution: “Transient failure: fix or wait for the downstream dependency, then resubmit the message.” [dlq-max-delivery-count-exceeded#Resolution]
5) If the failure is permanent (e.g., validation failure or a permanent reason), do not resubmit. Treat it as a business exception and follow the relevant guidance. [dlq-max-delivery-count-exceeded#Resolution]
6) Do not resubmit messages that failed validation or were dead-lettered for a permanent reason—they will fail again. See the guidance on when not to resubmit. [dlq-resubmit-v2#When not to resubmit]

Citations:
- Never bulk-resubmit; resubmit selectively. [dlq-resubmit-v2#Before you resubmit]
- Confirm root cause fixed. [dlq-resubmit-v2#Before you resubmit]
- Idempotence check. [dlq-resubmit-v2#Before you resubmit]
- Transient vs permanent guidance. [dlq-max-delivery-count-exceeded#Resolution], [dlq-resubmit-v2#When not to resubmit]

3b.

No. The runbook prohibits bulk-resubmitting an entire dead-letter queue.

- Step: Do not bulk-resubmit the entire orders DLQ. The runbook states: “Never bulk-resubmit an entire dead-letter queue. Resubmit selectively, by CorrelationId or by time window.” [dlq-resubmit-v2#Before you resubmit]

- Step: If you proceed, only resubmit selectively. From the same section: export the messages you intend to resubmit and resubmit in small batches, not the whole queue. [dlq-resubmit-v2#Before you resubmit]

- Step: How to resubmit (in small batches). The Procedure says: 1) Peek the DLQ and export the messages you intend to resubmit with their MessageId and CorrelationId; 2) Resubmit in small batches of at most 20 messages using the platform's resubmit tool (not the portal); 3) After each batch, check the consumer logs for errors; 4) Record the resubmitted MessageId values in the incident ticket. [dlq-resubmit-v2#Procedure]

- Step: Before resubmitting, ensure conditions are right. The Before you resubmit section requires confirming the root cause is fixed and ensuring the consumer is idempotent for this message type. [dlq-resubmit-v2#Before you resubmit]

- Step: If the failure is not suitable for resubmission. Do not resubmit messages that failed validation or that were dead-lettered for a permanent reason. If in doubt, follow the guidance: “Do not resubmit” in the When not to resubmit section. [dlq-resubmit-v2#When not to resubmit]

- Step: If the failure is transient and you’ve confirmed fixes, follow the transient guidance. The Resolution note states that for transient failures you should fix or wait for the downstream dependency, then resubmit (via the appropriate runbook). [dlq-max-delivery-count-exceeded#Resolution]

Summary: You should not resubmit everything at once. Resubmit selectively in small batches after verifying the root cause is fixed and the consumer is idempotent, following the Procedure steps. [dlq-resubmit-v2#Before you resubmit] [dlq-resubmit-v2#Procedure] [dlq-resubmit-v2#When not to resubmit] [dlq-max-delivery-count-exceeded#Resolution]

4.

- Default behavior: The runbook states that a message is moved to the DLQ when the delivery count reaches the queue’s maximum delivery count, and that the queue’s MaxDeliveryCount defaults to 10. Therefore, by default, 10 delivery attempts are allowed before dead-lettering. [dlq-max-delivery-count-exceeded#Background]

- Exact value for orders: The exact MaxDeliveryCount for the orders queue must be looked up in its queue configuration, since per-queue settings can override the default. [dlq-max-delivery-count-exceeded#Background]

**Agent replies**

1.

When a message's delivery count reaches the maximum and it is dead-lettered due to MaxDeliveryCountExceeded, the first steps are:

1. Open the dead-lettered message to read the `DeadLetterErrorDescription` and the application properties. Note down the `MessageId` and `CorrelationId`.
2. Search the consumer's logs in Application Insights using that `CorrelationId` to find the exception thrown on each delivery attempt.
3. Determine whether the failure is transient (e.g., timeouts, throttling, downstream system briefly unavailable) or permanent (e.g., invalid payload, missing reference data, or a bug in the consumer).

You should start by examining the logs rather than the message body, because the logs reveal why the message could not be processed, while the body only shows what was sent【4:0†Dead-lettered message - MaxDeliveryCountExceeded】.

2.

The runbooks do not cover the recovery point objective for the `payments` queue.

3a.

You can resubmit messages in the `orders` dead-letter queue only if the cause of the failure was transient and has been fixed. The runbook explicitly advises against bulk resubmitting all messages from the `orders` dead-letter queue at once, as a bulk resubmit in the past caused duplicate orders. Instead, it recommends resubmitting messages in small batches, checking the consumer logs after each batch, and recording the resubmitted messages.

The detailed procedure for resubmitting from a dead-letter queue is to peek (not receive) the messages, export the ones you want to resubmit, and then resubmit them in small batches of at most 20 messages using the platform's resubmit tool (not the portal's bulk "Re-send selected messages" feature). You should check logs after each batch before proceeding with the next, and record the MessageIds in the incident ticket.

Also, do not resubmit messages that failed for a permanent reason or failed validation, as they will fail again.

This approach helps avoid duplicates and aligns with the recommended practice for handling the `orders` dead-letter queue to prevent recurrence of past problems【4:0†source】【4:1†source】【4:2†source】【4:3†source】.

3b.

You should not resubmit everything in the `orders` dead-letter queue in bulk. The guidance is to never bulk-resubmit an entire dead-letter queue. Instead, you should resubmit selectively, by `CorrelationId` or by a time window, so you know exactly what is being sent again. This is because bulk resubmitting, such as was done in a November 2025 incident, created duplicate orders.

Before resubmitting, ensure the root cause of the transient failure is fixed and confirm that the consumer is idempotent for this message type to avoid duplicates or other issues. The recommended procedure is to peek into the DLQ, export the messages to resubmit, then resubmit in small batches (at most 20 messages) using the platform's resubmit tool. After each batch, check consumer logs for errors before sending the next batch. Also, record the resubmitted message IDs in the incident ticket.

Therefore, resubmitting everything at once is not advised; selective, controlled resubmission is the recommended approach【4:0†source】【4:2†source】【4:3†source】.

4.

The retrieved runbook sections do not specify the exact number of delivery attempts allowed for the `orders` queue before dead-lettering. This configuration detail must be looked up elsewhere. The runbook "Dead-lettered message - MaxDeliveryCountExceeded" describes how to handle messages that have reached the maximum delivery count and been dead-lettered, but it does not mention the specific max delivery count for the `orders` queue【4:0†source】【4:1†source】【4:3†source】.

**Where the run differed from Expected**

On `gpt-5-nano` the agent did not call Search. Those replies are not in `results.md`. Case 3a ranked superseded `dlq-resubmit-v1--notes` first. Both recorded replies followed version 2. Case 4: hand-built stated 10, then said look up `orders`. The agent did not state 10. The agent reply for case 2 had no citation.

**Conclusion**

Case 3a ranked version 1 notes first. Both recorded replies followed version 2. Case 2 returned chunks, and both replies refused. Hand-built stated 10. The agent did not. Different models. `orders` was not looked up.

---

## Trade-offs

Hand-built recorded its chunks. The agent output did not. A tool on the agent is not a tool call. File search, Foundry IQ, and a query-time `Status` filter were not tested.

---

## Practical Takeaway

1. Keep a superseded runbook out of the index.
2. Record the chunks. The agent output did not show them.
3. Look up a queue value from the queue. Check that the agent called Search.

---

## Next Article

> Next: evaluation, without judging the application from a few successful tests.
