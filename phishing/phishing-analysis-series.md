# TryHackMe – Phishing Analysis Series (SOC Level 1)

**Status:** Completed (5/5 rooms) · **Badge earned:** Phish Hunter 🎣
**Platform:** TryHackMe · **Path:** SOC Level 1 → Phishing Analysis
**Milestone:** Completed on day 30 of my TryHackMe streak

---

## Overview

This series teaches how to analyze a suspicious email like a SOC analyst: from understanding what an email is made of, to investigating a real malicious message from start to finish.

| # | Room | Focus |
|---|------|-------|
| 1 | Phishing Analysis Fundamentals | The components that make up an email |
| 2 | Phishing Emails in Action | Indicators of phishing in real examples |
| 3 | Phishing Analysis Tools | Tools used to investigate suspicious emails |
| 4 | Phishing Prevention | How to defend against phishing emails |
| 5 | The Greenholt Phish | Applying everything to analyze a malicious email |

---

## What I covered

### 1. Phishing Analysis Fundamentals
- The structure of an email and its main components
- The email address: sender, display name, and what can be spoofed
- Email delivery: how a message travels from sender to recipient

### 2. Phishing Emails in Action
- Reading real phishing examples (fake order cancellation and package tracking emails)
- Spotting common indicators: urgency, suspicious links, mismatched sender details

### 3. Phishing Analysis Tools
- Identifying artifacts in an email (sender, links, attachments)
- Email header analysis
- Using tools to support the investigation

### 4. Phishing Prevention
- Sender Policy Framework (SPF)
- DomainKeys Identified Mail (DKIM)
- How these controls help verify that an email really comes from the claimed domain

### 5. The Greenholt Phish
- Final room: combining the previous skills to analyze a malicious email end to end

---

## Analysis workflow I use

1. **Check the sender:** address, display name, domain
2. **Read the headers:** delivery path and authentication results
3. **Identify artifacts:** links, attachments, anything that can be investigated
4. **Investigate with tools:** never open or click anything directly
5. **Conclude:** malicious, suspicious, or legitimate, and explain why

---

## Key takeaways

- A phishing email is rarely exposed by a single clue. The combination of small details is what gives it away.
- The headers often tell a different story than the message body.
- Authentication controls like SPF and DKIM are useful, but they are one signal among others.
- Safe handling matters: analyze artifacts without interacting with them.

---

## Next steps

Continue the SOC Level 1 path and keep building hands-on experience, one room at a time.

*Learning in public. Feedback is welcome.*
