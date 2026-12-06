# Lab 1 — Threat vs Vulnerability Analysis

![Course](https://img.shields.io/badge/Course-IKB21403%20Vulnerability%20Analysis-blue)
![Lab](https://img.shields.io/badge/Lab-1%20Threat%20vs%20Vulnerability-green)
![Type](https://img.shields.io/badge/Type-Concept%20Analysis-orange)

| | |
|---|---|
| **Name** | RANIA BATRISYIA BINTI ABDUL RAHIM |
| **Student ID** | 52215125343 |
| **Class / Group** | L01-B04 |
| **Course** | IKB21004 / IKB21403 — Vulnerability Analysis |
| **Lab Title** | Lab 1 — Threat vs Vulnerability Analysis |

---

## 1. Introduction

Security terminology often gets thrown around loosely, and "threat" and "vulnerability" are two of the most commonly confused terms in the field — even though they describe two completely different halves of the risk equation. This lab works through ten short, real-world-style scenarios and classifies each one as either a threat or a vulnerability, with a short justification for every decision.

The point of the exercise isn't just to label things correctly — it's to build the habit of asking "is this the attacker/event, or is this the weakness being attacked?" before deciding how to respond. That distinction directly affects whether a security team reaches for a patch, a policy change, or a defensive control.

## 2. Key Definitions

- **Threat** — any person, event, or circumstance with the potential to cause harm to a system or organisation. A threat is the *source* of danger — an attacker, a piece of malware, a natural disaster, a malicious or careless insider. Threats exist independently of whether any particular system is weak.
- **Vulnerability** — a flaw or weakness in a system's design, configuration, implementation, or in human behaviour that a threat can exploit to cause harm. A vulnerability is the *opening*, not the attacker — it is something that can usually be fixed, patched, or hardened.
- **Risk** — the measure of potential loss that results when a threat successfully exploits a vulnerability. It is commonly expressed as:

  > **Risk = Threat × Vulnerability**

A threat alone is only a possibility; a vulnerability alone is only a weakness. Risk only materialises when the two meet — which is why removing either side of the equation lowers the overall risk.

## 3. Scenario Analysis

| No | Scenario | Category | Reasoning |
|---|---|---|---|
| 1 | An employee receives an email from "HR Department" asking to verify their login details via a link. | **Threat** | Phishing — an external malicious attempt to trick a user into revealing credentials. |
| 2 | A company server is running Windows Server 2012, which no longer receives security updates. | **Vulnerability** | Outdated/unpatched software — exploitable weakness due to lack of updates. |
| 3 | A developer accidentally uploads API keys to a public GitHub repository. | **Vulnerability** | Sensitive information exposure due to misconfiguration or human error. |
| 4 | A hacker uses a botnet to flood a website with traffic until it becomes unavailable. | **Threat** | DDoS (Distributed Denial of Service) — an active external attack. |
| 5 | The firewall in a branch office is misconfigured to allow all inbound traffic. | **Vulnerability** | Weak configuration that could be exploited. |
| 6 | An insider copies confidential customer data onto a personal USB drive. | **Threat** | Insider threat — intentional malicious activity by an authorized person. |
| 7 | The organization's password policy allows users to set "12345" as their password. | **Vulnerability** | Weak access control due to poor policy enforcement. |
| 8 | Cybercriminals send ransomware through email attachments to multiple employees. | **Threat** | Ransomware — a direct cyberattack designed to harm and demand payment. |
| 9 | A company website doesn't validate user input in its contact form, allowing malicious SQL commands. | **Vulnerability** | SQL Injection risk — a coding flaw in input validation. |
| 10 | Attackers use fake job advertisements on social media to trick users into sharing personal data. | **Threat** | Social engineering — psychological manipulation used to gain sensitive information. |

## 4. Conclusion

Going through all ten scenarios made the dividing line a lot easier to see in practice: whenever the scenario describes *someone or something actively trying to cause harm* — a phisher, a botnet operator, a malicious insider, a social engineer — it was classified as a **threat**. Whenever it instead describes *a gap that was simply left open* — outdated software, a leaked key, a misconfigured firewall, a weak password rule, unvalidated input — it was classified as a **vulnerability**.

The two are always linked: a phishing email only works because people can be fooled, and a leaked API key is only dangerous because someone out there is looking for exactly that kind of exposure. Being able to tell them apart is what lets a security response target the right side of the problem — closing the gap when it's a vulnerability, or building defences and detection when it's a threat.

## 5. Reference

1. IKB21403 Vulnerability Analysis — Week 2 lecture material ("Threats and Vulnerabilities").
2. NIST — *Glossary: threat, vulnerability, risk*. https://csrc.nist.gov/glossary
