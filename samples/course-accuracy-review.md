# Sample Course Accuracy Review

**Prepared by Claremont Security LLC**
**Sample work. The client, course and module below are fictional. Dates are illustrative.**

| | |
|---|---|
| Client | Northfield Learning (fictional) |
| Course | Security Operations Foundations |
| Module reviewed | Module 4: Investigating a Phishing Alert (video script, reading, quiz and lab guide) |
| Audience | Learners preparing for entry-level SOC analyst roles |
| Review type | Technical accuracy and job-fit review |
| Review date | 2026-11-18 |
| Reviewer | Claremont Security review team |

## Summary

Module 4 teaches the right workflow in the right order: triage the alert, inspect the message, check the indicators, contain, and document. The teaching is clear and the lab is well paced.

We logged 9 findings. Three are accuracy errors a learner would carry into a job interview or a real ticket, and one is a safety issue in the lab guide. None needs a module rewrite. Most fixes are one or two sentences.

| Severity | Count |
|---|---|
| High (wrong or unsafe; fix before release) | 4 |
| Medium (misleading or incomplete) | 3 |
| Low (polish and clarity) | 2 |

## How we reviewed

1. Read every script line, reading page, quiz item and lab step against the primary standard or vendor documentation it describes.
2. Worked the lab end to end as a learner would, noting every place the guide and the lab environment disagree.
3. Compared the module's skills against what entry-level SOC analyst postings ask for, to judge whether a learner who finishes it can do the work described.
4. Logged each finding with its location, what the module says, what is correct, the source, and a suggested fix in the course's own voice.

## Findings log

### High

**F-01 Email headers read in the wrong order**
- **Location:** Reading 4.2, paragraph 3; Quiz item 6
- **Module says:** "Read the Received headers from top to bottom to follow the message from sender to inbox."
- **Correct:** Each mail server that handles the message adds its own Received line above the ones already there. The top line is the last hop, and the bottom line is closest to the sender. Analysts read Received headers from the bottom up.
- **Source:** RFC 5321 (SMTP), sections 3.6.3 and 4.4 on trace information.
- **Suggested fix:** "Read the Received headers from the bottom up. Each server adds its line at the top, so the lowest line is the earliest hop." Update Quiz item 6 to match.

**F-02 SPF described as checking the visible sender**
- **Location:** Video script, 03:40 to 04:15
- **Module says:** "SPF confirms that the From address the user sees is allowed to send for that domain."
- **Correct:** SPF checks the HELO and MAIL FROM identities, the envelope sender, against the sending server's IP. It does not check the From header the user sees. DMARC is what ties a passing SPF or DKIM result to the visible From domain through alignment.
- **Source:** RFC 7208 (SPF), sections 2.3 and 2.4; RFC 7489 (DMARC), section 3.1, Identifier Alignment. RFC 7489 has since been replaced by newer DMARC RFCs, so cite the current ones in the published course.
- **Suggested fix:** "SPF checks the envelope sender, which the user never sees. DMARC links that result to the From address the user does see."

**F-03 DMARC p=none described as blocking spoofed mail**
- **Location:** Reading 4.3, table "DMARC policies"
- **Module says:** "p=none: spoofed messages are blocked but no report is sent."
- **Correct:** p=none is monitoring only. The domain owner asks receivers to take no specific action on delivery. Reports are controlled by separate tags.
- **Source:** RFC 7489, section 6.3, the p tag.
- **Suggested fix:** "p=none: monitor only. Receivers deliver as normal, and reports show who is sending as the domain."

**F-04 Lab tells learners to open the attachment on their own machine**
- **Location:** Lab guide, step 7
- **Module says:** "Download the attachment and open it to see what it does."
- **Correct:** Analysts never open a suspicious attachment on a workstation. They hash it, check the hash, and detonate it in an isolated sandbox if needed. Even with a harmless lab file, this step teaches a habit that causes real incidents.
- **Suggested fix:** "Do not open the attachment. Record its SHA-256 hash, check the hash against your threat intelligence source, and submit it to the lab sandbox."

### Medium

**F-05 ATT&CK sub-technique mislabeled**
- **Location:** Reading 4.5, mapping table
- **Module says:** "T1566.001 Spearphishing Link"
- **Correct:** T1566.001 is Spearphishing Attachment. Spearphishing Link is T1566.002. The lab message carries a link, so the correct mapping is T1566.002.
- **Source:** MITRE ATT&CK, technique T1566, Phishing, and its sub-techniques.
- **Suggested fix:** Change the row to "T1566.002 Spearphishing Link".

**F-06 DKIM pass presented as proof the email is safe**
- **Location:** Video script, 05:10
- **Module says:** "If DKIM passes, you know the email is legitimate."
- **Correct:** A DKIM pass shows the signed parts of the message were not changed and ties the signature to a domain. An attacker can pass DKIM for a domain they own. It says nothing about intent.
- **Suggested fix:** "A DKIM pass tells you which domain signed the message. It does not tell you whether that domain is one you trust."

**F-07 No step to share indicators safely**
- **Location:** Lab guide, steps 9 and 10
- **Gap:** Learners paste live URLs into the ticket. Real teams defang indicators before sharing them so no one clicks them by mistake.
- **Suggested fix:** Add one line: "Defang URLs and domains before pasting them, for example hxxps://example[.]com."

### Low

**F-08 MD5 used as the primary hash**
- **Location:** Lab guide, step 8
- **Note:** MD5 still works for lookups, but SHA-256 is the identifier most tools and reports use today. Lead with SHA-256 and mention MD5 as a fallback.

**F-09 Closing summary skips the write-up**
- **Location:** Video script, closing
- **Note:** The summary recaps triage and containment but not documentation. Add one sentence on writing the ticket so the module's last step matches its first objective.

## Job-fit review

We compared what Module 4 teaches against the tasks entry-level SOC analyst postings ask for.

| Posting skill | Covered in Module 4 | Notes |
|---|---|---|
| Triage email and phishing alerts | Yes | Strong |
| Read email headers and authentication results | Yes | Fix F-01, F-02, F-03 first |
| Look up indicators in threat intelligence sources | Yes | Add defanging (F-07) |
| Write clear incident tickets | Partly | Lab produces a ticket, but the module never shows a good one |
| Query a SIEM for related activity | No | Learners never check whether other users got the same message |
| Escalate with a clear handoff | No | No escalation criteria are given |

**Recommendation:** add one short lab step where the learner searches the SIEM for every recipient of the same message and decides whether to escalate. That single step covers the two biggest gaps between this module and the job.

## What happens next

1. The course team accepts, edits or declines each finding in this log.
2. Claremont re-reviews the changed lines only and closes each finding.
3. The final log goes to the client with every finding marked closed, deferred or declined, with the reason.
