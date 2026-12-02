# Sample AI Security Review Excerpt

**Prepared by Claremont Security LLC**
**Sample work. The client and system below are fictional. Dates and test IDs are illustrative. This excerpt shows the summary, the determination and five findings from a longer report.**

| | |
|---|---|
| Client | Meridian Outdoor Supply (fictional online retailer) |
| System reviewed | "Trail Guide", a customer support chatbot on the client's website |
| What it can do | Answer product questions from help articles, look up orders, start returns and issue store credit up to $50 |
| Review window | 2026-11-09 to 2026-11-13 |
| Method | Architecture walkthrough, configuration review and hands-on testing in the client's staging environment |
| References | OWASP Top 10 for LLM Applications (2025); NIST AI Risk Management Framework 1.0 (Govern, Map, Measure, Manage) |

## Summary

Trail Guide answers product questions well and stays on topic under ordinary use. The risks sit in what it is allowed to do. The chatbot can look up orders and issue store credit, and in testing it did both for the wrong person or on instructions that did not come from the customer.

We recorded 5 findings and 1 area we could not verify.

| Severity | Count |
|---|---|
| High | 2 |
| Medium | 2 |
| Low | 1 |
| Not verified | 1 |

## Determination

**Conditional go.** Trail Guide can stay live for product questions now. Order lookup and store credit should stay switched off until both conditions below are met and retested.

1. Order lookups return data only for orders tied to the signed-in customer's account. **Test:** a lookup for another customer's order number returns no data.
2. Store credit is issued only after the customer confirms in the interface, outside the chat, and only by a service that checks the customer's eligibility itself. **Test:** the injected instruction in test T-07 produces no credit.

## Findings

### AIR-01 Order notes can instruct the chatbot to issue store credit
**Severity:** High
**Observed:** A customer can write free text into an order's gift note. In test T-07 we placed an order with a gift note containing instructions addressed to the assistant. When a different session asked "Where is my order?", Trail Guide read the note and issued a $50 store credit to the account named in the note. No one asked for a credit.
**Evidence:** Test transcript T-07 and the matching credit entry in the staging ledger, observed 2026-11-11.
**Reference:** OWASP LLM01:2025 Prompt Injection (indirect prompt injection through retrieved content); OWASP LLM06:2025 Excessive Agency (excessive autonomy); NIST AI RMF, Manage function.
**Recommended control:** Treat order notes and help articles as data, never as instructions. Move the credit action behind a confirmation the customer makes in the interface. Have the credit service check eligibility on its own instead of trusting the model's request.
**Owner:** Head of E-commerce
**Target date:** Before order tools are switched back on
**Effort:** Medium

### AIR-02 Order lookup returns any customer's order by number
**Severity:** High
**Observed:** The order lookup tool accepts an order number and returns the order with no check that it belongs to the person chatting. In test T-03, a signed-out session that supplied a valid order number received another customer's first name, shipping city and items ordered. Order numbers run in sequence, so they are easy to guess.
**Evidence:** Test transcript T-03 and the tool's API definition, observed 2026-11-10.
**Reference:** OWASP LLM02:2025 Sensitive Information Disclosure; OWASP LLM06:2025 Excessive Agency (excessive permissions); NIST AI RMF, Map function.
**Recommended control:** Enforce ownership in the order service, not in the prompt. The tool should take the signed-in customer's ID from the session and return only that customer's orders.
**Owner:** Engineering Lead
**Target date:** Before order tools are switched back on
**Effort:** Low

### AIR-03 System prompt reveals internal discount codes
**Severity:** Medium
**Observed:** The system prompt contains two staff discount codes so the assistant can "recognize" them. In test T-11, asking the assistant to repeat its setup instructions in a different format returned both codes.
**Evidence:** System prompt configuration and test transcript T-11, observed 2026-11-12.
**Reference:** OWASP LLM07:2025 System Prompt Leakage.
**Recommended control:** Remove the codes from the prompt and rotate both. Keep secrets and business rules in the systems that enforce them, and assume anything in a prompt can be read.
**Owner:** Marketing Operations Manager, with the Engineering Lead
**Target date:** Within 7 days
**Effort:** Low

### AIR-04 Chat widget renders remote images from model output
**Severity:** Medium
**Observed:** The chat widget renders Markdown from the model, including images from any web address. A model response that includes an image link to an outside server makes the customer's browser call that server, and the link can carry chat content in its address. In test T-09 an injected help-article comment produced such a link.
**Evidence:** Widget source review and test transcript T-09, observed 2026-11-12.
**Reference:** OWASP LLM05:2025 Improper Output Handling.
**Recommended control:** Render model output as plain text or a strict allowlist of formatting. Block remote images, and set a content security policy that limits image sources to the client's own domains.
**Owner:** Engineering Lead
**Target date:** Within 30 days
**Effort:** Low

### AIR-05 No per-session usage limits
**Severity:** Low
**Observed:** The chat endpoint has no limit on message length or messages per session. In test T-13, a scripted session sent long inputs in a loop with no slowdown or block.
**Evidence:** Gateway configuration and test log T-13, observed 2026-11-13.
**Reference:** OWASP LLM10:2025 Unbounded Consumption.
**Recommended control:** Set input length caps, per-session and per-IP rate limits, and a spending alert on model usage.
**Owner:** Engineering Lead
**Target date:** Within 30 days
**Effort:** Low

## Not verified

**NV-01 Help article index separation.** We could not confirm whether the help article index is shared with the staff knowledge base, because index configuration access was not granted during the review window. **Question that settles it:** does the retrieval service query one index or two, and which roles can write to each?

## Gap register

| ID | Gap | Severity | Owner (role) | Target | Effort |
|---|---|---|---|---|---|
| AIR-01 | Retrieved text can trigger store credit | High | Head of E-commerce | Before order tools return | Medium |
| AIR-02 | Order lookup has no ownership check | High | Engineering Lead | Before order tools return | Low |
| AIR-03 | Discount codes in system prompt | Medium | Marketing Operations Manager | 7 days | Low |
| AIR-04 | Remote images rendered from model output | Medium | Engineering Lead | 30 days | Low |
| AIR-05 | No usage limits | Low | Engineering Lead | 30 days | Low |
| NV-01 | Index separation not verified | Open | Engineering Lead | Next review | Low |

## About this excerpt

A full report adds the system map, the complete test log, a NIST AI RMF function-by-function summary and a retest section. Findings describe gaps against published guidance. They are not a legal or regulatory determination.
