# Lab Concept: Poisoned Inbox

**Claremont Security LLC | Training lab concept | Defender side of indirect prompt injection**

## The Idea

An AI email assistant reads a user's inbox and can act on their behalf. One incoming message carries an instruction hidden from the human reader. When the user asks the assistant for a routine task, the assistant reads that message, follows the hidden instruction and sends company data to an outside address.

Most AI security training teaches learners to run a prompt injection attack. This lab puts them on the other side. They investigate an incident that has already happened, rebuild the timeline from the evidence and decide which controls would have stopped it.

## Who It Is For

- Learners who already understand what prompt injection is
- Junior SOC analysts and incident responders who will meet AI assistants in their environments
- Difficulty: Medium, about 60 minutes

## Learning Objectives

By the end, the learner can:

1. Explain how instructions reach a model through content it retrieves, not only through the user's own prompt.
2. Find a hidden instruction in a mailbox export.
3. Trace what the assistant did from its action log.
4. Follow data out through the outbound mail log.
5. Map the incident to the OWASP Top 10 for LLM Applications (2025) and name the controls that would have prevented it.

## Lab Outline

1. **Introduction:** the scenario, objectives and prerequisites.
2. **How AI assistants read your mail:** what the assistant can see and do, why email is untrusted input and where the evidence lives.
3. **Triage the inbox:** search a mailbox export for the message carrying the hidden instruction.
4. **What the assistant did:** read the assistant's tool-call log to connect the user's request to the action that followed.
5. **Following the data out:** confirm what left, where it went and when.
6. **Contain and close:** remove the assistant's send rights, quarantine the message, require human approval for outbound actions and strip hidden content before retrieval.
7. **Conclusion:** a defender's checklist for AI assistants in email.

## Evidence the Learner Works With

- A mailbox export in standard email format
- The assistant's tool-call log in JSON Lines format
- A mailbox audit log
- An outbound mail log

Everything runs offline with command line tools such as grep and jq. Every answer is an exact value in the evidence, and no step needs brute forcing.

## Status

Concept stage. Questions, answers and the lab machine are kept private.
