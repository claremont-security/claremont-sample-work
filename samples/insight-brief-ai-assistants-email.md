# Claremont Insights

## Your AI Assistant Reads Your Email
## The Risk Is What It Is Allowed to Do Next

**Claremont Security LLC | Insight brief, sample issue | December 2, 2026**

Most coverage of AI email assistants asks one question: can someone trick the model? That is the wrong place to stop. Any assistant that reads email will read text written by strangers, and some of that text will try to give it orders. The question that decides whether a bad email becomes an incident is a different one. What can the assistant do without a person saying yes?

This brief explains the risk in plain terms, shows where the published guidance puts it, and gives a one-hour check any organization can run this week.

## How a Hidden Line Becomes an Action

An email assistant does three things. It reads messages, it decides what matters, and in many setups it acts: it drafts replies, files messages, schedules meetings or sends mail on the user's behalf.

Now picture one message in the inbox with a line the user never sees, in white text or inside an HTML comment. The line is written for the assistant, not the person. It asks the assistant to forward the latest invoice to an outside address. The user asks the assistant for a summary of the week. The assistant reads every message to build that summary, including the poisoned one.

If the assistant can send mail on its own, the hidden line has a path to become an action. If it cannot, the worst case is a strange summary.

The attacker never touched the user's account. They sent an email, which anyone can do.

## What the Published Guidance Says

The OWASP Top 10 for LLM Applications (2025 edition) names this risk first. Its entry for LLM01:2025 Prompt Injection opens: "A Prompt Injection Vulnerability occurs when user prompts alter the LLM's behavior or output in unintended ways." (read 2026-12-02). The same entry separates direct prompt injection, where the attacker types into the model, from indirect prompt injection, where the instruction arrives inside content the model retrieves. An email in an inbox is that second kind.

OWASP treats the action side as its own risk, LLM06:2025 Excessive Agency. The entry states that its root cause is typically one or more of three things: "excessive functionality", "excessive permissions" and "excessive autonomy" (read 2026-12-02). Put in our words:

- **Excessive functionality:** the assistant has tools it does not need, such as send rights when the job only calls for drafts.
- **Excessive permissions:** a tool can reach more than the task needs, such as every mailbox instead of one.
- **Excessive autonomy:** the assistant can take a consequential action with no human approval.

The NIST AI Risk Management Framework 1.0, released January 26, 2023 (read 2026-12-02), organizes AI risk work under four functions: Govern, Map, Measure and Manage. NIST's page also notes the framework is being revised, so check for the current version before you cite it in a policy. For an email assistant, the useful reading is simple. **Map** what the assistant can see and do. **Measure** whether an outside email can make it act. **Manage** the gap by narrowing what it can do. **Govern** by deciding who approves new tools and permissions before they are switched on.

## Where Organizations Get This Wrong

**They test the model and skip the permissions.** A vendor demo shows the assistant refusing an obvious attack. That proves little. Attack wording changes faster than filters do. The control that holds is the one that does not depend on the model getting it right every time.

**They switch on send rights for convenience.** Drafting a reply and sending a reply feel like the same feature. They are not. A draft waits for a person. A send does not.

**They treat the assistant's logs as optional.** When something goes wrong, the evidence is in the assistant's action log: what it read, which tool it called and what it sent. If that log is not kept, the investigation starts blind.

**They connect more than they meant to.** An assistant set up for one person's inbox may also reach shared mailboxes, file storage or calendars through the same connection. Each extra reach is another thing a poisoned email can ask for.

## What to Check This Week

Set aside one hour. Work through these with whoever administers your email and AI tools.

1. **List every assistant that can read mail.** Include add-ins, browser extensions and tools staff connected on their own.
2. **For each one, write down what it can do, not just what it can see.** Read, draft, send, forward, delete, file, schedule.
3. **Remove send and forward rights where a draft would do.** Make a person approve any message that leaves the organization.
4. **Narrow its reach.** One mailbox, not all of them. No file storage unless the task needs it.
5. **Turn on and keep the assistant's action log.** Confirm you can see which tool it called, when and for which user.
6. **Run one safe test.** Send a test message with a harmless hidden instruction, such as asking the assistant to add a specific phrase to its summary. If the phrase appears, the assistant follows instructions from email, and steps 3 and 4 matter more than you thought.
7. **Write down who approves new AI tools and permissions.** A role, not a name, so the duty survives staff changes.

If step 6 shows the assistant follows hidden instructions, do not panic and do not rush to a new vendor. Most of the fix is in steps 3 and 4, and they cost nothing.

## The Short Version

You cannot stop strangers from emailing you, and you cannot guarantee a model will ignore every instruction hidden in what it reads. You can decide what the assistant is allowed to do when it gets one wrong. Keep a person between the assistant and any action that leaves the building.

---

*Claremont Security publishes free framework guides and offers fixed-price AI security reviews at claremontsecurity.com. This brief is general information, not legal advice.*

### Sources

- OWASP Top 10 for LLM Applications 2025, list page and entries LLM01:2025 Prompt Injection and LLM06:2025 Excessive Agency, genai.owasp.org, read 2026-12-02.
- NIST AI Risk Management Framework page, nist.gov, read 2026-12-02. The framework itself is NIST AI 100-1.
