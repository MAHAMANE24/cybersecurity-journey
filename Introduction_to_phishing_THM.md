# TryHackMe SOC Scenario: Introduction to Phishing

## Summary

I completed the **Introduction to Phishing** scenario on TryHackMe, where I act as a SOC analyst and triage a queue of security alerts.

**Result:** 150 points, 100% true positive rate, 100% false positive rate.

The AI feedback at the end pointed out one weakness: my reports lacked structure. This write-up covers the alerts I handled and what I learned about writing better incident reports.

---

## Objective

- Review each alert in the queue.
- Decide if it is a **true positive** (a real threat) or a **false positive** (harmless).
- Write a short report for each true positive.

---

## Alerts handled

| ID | Alert rule | Severity | Type | Time to resolve | My verdict |
|------|------------|----------|------|-----------------|------------|
| 8814 | Inbound Email Containing Suspicious External Link | Medium | Phishing | 16.37 min | False positive |
| 8815 | Inbound Email Containing Suspicious External Link | Medium | Phishing | 7.28 min | True positive |
| 8816 | Access to Blacklisted External URL Blocked by Firewall | High | Firewall | 22.77 min | True positive |
| 8817 | Inbound Email Containing Suspicious External Link | Medium | Phishing | 8 min | True positive |

All four classifications were marked **Correct** by the platform.

True positives table<img width="847" height="216" alt="true-positives" src="https://github.com/user-attachments/assets/a2364a17-533c-43ea-a6e9-43c4a77600b5" />


False positives table<img width="895" height="242" alt="false-positives" src="https://github.com/user-attachments/assets/5f3c2820-65f5-4c9a-8f1f-86ac2b15d662" />


Score and identification rates<img width="860" height="388" alt="Identification_rates" src="https://github.com/user-attachments/assets/8f045523-15c6-4856-bda0-5e92bfd630ab" />


---

## What I learned about triage

- Two alerts can have the same rule name and still be different. Alert 8814 looked like the others, but it was harmless. An alert rule only says "look here", it does not give the verdict.
- A blocked connection (alert 8816) is not the end of the story. The firewall stopped the access, but the alert still shows that a user or system tried to reach a blacklisted URL.
- The High severity alert took the longest to resolve. Taking more time on the most serious alert is reasonable, but response time is something I want to keep improving.

---

## The feedback that changed how I write

The platform's AI analysis said my reports showed good effort in spotting suspicious indicators, but I left the structured fields blank in all three reports. It also said I should clearly name the affected entities and give recommended remediation actions.

AI overall analysis<img width="825" height="146" alt="overall-analysis" src="https://github.com/user-attachments/assets/152eea68-0a2c-44ea-aacc-d184a1dd34f3" />


My analysis was correct. My communication was incomplete. In a real SOC, a report that the team cannot act on has failed, even if the investigation was right.

---

## My report template

I now use the same five parts for every phishing report:

1. **What happened**: one sentence summary.
2. **Evidence**: what I observed that proves it (sender address, link, urgency, alert details).
3. **Affected entities**: who or what is concerned (user, mailbox, device, company).
4. **Severity**: low, medium or high, with a short reason.
5. **Recommended actions**: what the team should do next (block the sender or URL, delete the email, warn the user).

### Template

```
Report ID:
Alert ID:

1. What happened:
   <one sentence>

2. Evidence:
   - <indicator 1>
   - <indicator 2>
   - <indicator 3>

3. Affected entities:
   - <user / mailbox / host>

4. Severity: <low | medium | high>
   Reason: <short justification>

5. Recommended actions:
   - <action 1>
   - <action 2>
```

---

## Key takeaways

- Finding the threat is half the job. Explaining it clearly is the other half.
- A fixed template removes guesswork and makes sure no field is left empty.
- Evidence must be specific: say what I saw, not only what I think.
- Every report should end with actions the team can take.

## Next steps

- Reuse this template in the next SOC scenarios.
- Practice writing the evidence section in a clear, factual way.
- Work on reducing the time to resolve each alert.

---

*Platform: TryHackMe | Scenario: Introduction to Phishing | Topics: phishing, alert triage, SOC, incident reporting*
