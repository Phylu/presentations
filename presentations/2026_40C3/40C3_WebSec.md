---
marp: true
theme: 40c3
paginate: true
footer: 40C3 · Pwn Basics · Hacking Web Applications for Beginners
---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _footer: "" -->

# Pwn Basics
## Hacking Web Applications for Beginners

Janosch "Dr. Affe" Braukmann · 40C3 · Hamburg · December 2026

---

# Today's Agenda

1. Introduction
2. "Hack Me If You Can" – Virtual Escape Game
3. OWASP Top 10:2025
4. Hacking a Vulnerable Web Application

> A model citizen is supposedly exemplary, but in hacker culture that means questioning rules rather than following them: testing systems, uncovering what's hidden. — *40C3 Model Citizens*

---

<!-- _class: chapter -->

# Introduction

---

# Who am I?

- Hi 👋, I'm Janosch, on Congress you can find me as **Dr. Affe**
- Playing around reading passwords through JavaScript when ~16 years old
- Founded a security startup in 2017 (exit to Veracode)
- Worked with and contributed to several OSS security tools
- Team Lead Cloud & Information Security Officer at a health insurance
- Special interest: security automation & the psychology of security

### Contact
[https://github.com/Phylu](https://github.com/Phylu)

---

# Disclaimer

## Hacking is like Sex…

- Exciting
- Needs some stamina
- Few people talk about it openly
- There are many variations
- More fun if not done alone

## But most importantly:

**You need consent! 🤝**

---

<!-- _class: chapter -->

# Hack Me If You Can

---

<!-- _class: cta -->

# Hack Me If You Can

[https://janosch-braukmann.de:8000](https://janosch-braukmann.de:8000)

---

<!-- _class: chapter -->

# OWASP Top 10:2025

---

# OWASP Top Ten

> The OWASP Top Ten lists are awareness documents, meant to bring awareness to the most critical risks of whichever topic they cover. They are not meant to be a complete list, only a starting place.

- 8th installment, **final release** of the OWASP Top 10:2025
- 589 CWEs analyzed, 248 CWEs grouped into 10 categories
- 8 categories from contributed data, 2 from the community survey
- Focus on the **root cause** over the symptom

---

# Information Security Goals

```
    Confidentiality
          / \
         /   \
        /     \
       /  CIA  \
      /         \
     /___________\
Integrity     Availability
```

- **Confidentiality:** Data is only accessible to authorized parties
- **Integrity:** Data remains accurate and unaltered
- **Availability:** Systems and data are accessible when needed

---

# What's New in the OWASP Top 10:2025?

![OWASP Top 10 2021 to 2025 mapping h:220](assets/owasp_top10_2025_mappings.png)

## 🆕 Two New Categories
- **A03: Software Supply Chain Failures** (expanded from Vulnerable & Outdated Components)
- **A10: Mishandling of Exceptional Conditions** (completely new)

---

# What's New in the OWASP Top 10:2025?

![OWASP Top 10 2021 to 2025 mapping h:220](assets/owasp_top10_2025_mappings.png)

## 📊 Major Position Changes
- **Security Misconfiguration:** #5 → #2 (⬆️ 3 positions)
- **Cryptographic Failures:** #2 → #4 (⬇️ 2 positions)
- **Injection:** #3 → #5 (⬇️ 2 positions)

---

# What's New in the OWASP Top 10:2025?

![OWASP Top 10 2021 to 2025 mapping h:220](assets/owasp_top10_2025_mappings.png)

## 🔄 Consolidations & Renames
- **SSRF** merged into Broken Access Control (#1)
- **Authentication Failures** (#7), previously *Identification and Authentication Failures*
- **Security Logging & Alerting Failures** (#9), previously *… Monitoring Failures*

---

<!-- _class: small -->

# A01:2025 – Broken Access Control
**➡️ Remains #1** | SSRF merged into this category

Access control enforces policy such that users cannot act outside of their intended permissions. Failures lead to unauthorized information disclosure, modification or destruction of data, or performing a business function outside the user's limits.

### Example
Changing a URL parameter shows someone else's account: `https://example.com/app/accountInfo?acct=notmyacct` – or (SSRF) letting the server fetch internal Prometheus metrics endpoints for you.

## Do's
- **Deny by Default:** Except for public resources, deny by default
- **Server-Side Enforcement:** Implement access control in trusted server-side code, once, and re-use it
- **Log & Rate Limit:** Log failures, alert on repeated attempts, and rate limit API access

---

<!-- _class: small -->

# A02:2025 – Security Misconfiguration
**⬆️ #5 → #2** | Increasing as software becomes more configuration-driven

Security misconfiguration is when a system, application, or cloud service is set up incorrectly from a security perspective, creating vulnerabilities.

### Example
The US Department of Defense set `X-XSS-Protection: DENY` – a valid value for `X-Frame-Options`, but invalid here. The header was effectively ignored, increasing the attack surface for XSS.

## Do's
- **Repeatable Hardening Process:** Automate secure deployment with identical configuration across all environments
- **Minimal Platform:** Remove unused features, components, permissions and samples
- **Automated Verification:** Continuously verify configurations across all environments

---

<!-- _class: small -->

# A03:2025 – Software Supply Chain Failures
**🆕 NEW at #3** | Expansion of A06:2021 Vulnerable and Outdated Components

Software supply chain failures are breakdowns or other compromises in the process of building, distributing, or updating software, caused by vulnerabilities or malicious changes in third-party code, tools, or other dependencies.

### Example
*Shai-Hulud* (2025): the first self-propagating npm worm stole secrets via post-install scripts and used stolen npm tokens to publish malicious versions of further packages – 500+ package versions affected.

## Do's
- **Maintain a Software Bill of Materials (SBOM):** Track and manage all dependencies
- **Continuous Monitoring:** Automate vulnerability scanning and dependency updates
- **Trusted Sources Only:** Obtain signed components from official sources

---

<!-- _class: small -->

# A04:2025 – Cryptographic Failures
**⬇️ #2 → #4**

All data in transit should be encrypted at the transport layer. Beyond that, determine what data needs encryption at rest and what data needs extra encryption in transit at the application layer.

### Example
*Personal experience:* Session IDs were generated with the current timestamp as seed. Knowing roughly when a user logged in, the session could be brute-forced in 2–3 minutes.

## Do's
- **Classify & Encrypt Data:** Label sensitive data, encrypt it at rest and in transit
- **Strong Key Management:** Use hardware security modules for sensitive keys
- **Strong Encryption:** Use strong standard algorithms, avoid deprecated cryptographic functions

---

<!-- _class: small -->

# A05:2025 – Injection
**⬇️ #3 → #5**

An injection vulnerability allows an attacker to insert malicious code or commands into a program's input, tricking the system into executing them as if they were part of the system. Ranges from Cross-Site Scripting (frequent, lower impact) to SQL Injection (rarer, high impact).

### Example
*Live demo:* SQL Injection & Cross-Site Scripting

<!--
Payloads:

SQLI:
' OR '1' = '1

XSS:
<script>alert('You got Hacked!')</script>
-->

## Do's
- **Use Safe APIs:** Prefer parameterized interfaces or ORMs that avoid interpreters
- **Separate Data from Commands:** Never concatenate user input into queries
- **Positive Server-Side Validation:** Validate input against allowed patterns, escape special characters when needed

---

<!-- _class: small -->

# A06:2025 – Insecure Design
**⬇️ #4 → #6**

Insecure design is "missing or ineffective control design". An insecure design cannot be fixed by a perfect implementation, as the needed security controls were never created to defend against specific attacks.

### Example
The *Luca* app key rings let you check in by showing a QR code – and anyone holding the QR code could view the location history. Every check-in station saw it by design.

## Do's
- **Secure Development Lifecycle:** Involve security in feature planning and user stories
- **Threat Modeling & Testing:** Model critical flows (authentication, access control, business logic) and write tests validating threat resistance
- **Architectural Segregation:** Separate system/network tiers and isolate tenants

---

<!-- _class: small -->

# A07:2025 – Authentication Failures
**➡️ Remains #7** | Previously "Identification and Authentication Failures"

When an attacker is able to trick a system into recognizing an invalid or incorrect user as legitimate, this vulnerability is present.

### Example
*Personal experience:* During a database migration for a social network, I got access to all user data – including passwords stored in plain text.

## Do's
- **Implement MFA & Strong Passwords:** Enforce MFA, check for breached credentials
- **Rate Limiting & Attack Detection:** Limit failed attempts, log all failures, prevent account enumeration with consistent error messages
- **Secure Session Management:** Use a well-trusted system to handle authentication, identity, and sessions

---

<!-- _class: small -->

# A08:2025 – Software or Data Integrity Failures
**➡️ Remains #8**

Software and data integrity failures relate to code and infrastructure that does not protect against integrity violations, e.g. relying on plugins, libraries, or modules from untrusted sources without integrity verification at runtime (CDNs) or build time (CI/CD).

### Example
Attackers planted malicious code in the *SolarWinds Orion* updater, which was then distributed as a signed update to more than 18,000 organizations.

## Do's
- **Verify Integrity:** Use digital signatures to verify software/data is from the expected source and unaltered
- **Trusted Dependencies:** Use internal, vetted repositories
- **Secure CI/CD Pipeline:** Ensure segregation, access control and review in CI/CD

---

<!-- _class: small -->

# A09:2025 – Security Logging & Alerting Failures
**➡️ Remains #9** | Previously "Security Logging and Monitoring Failures"

Without logging and monitoring, attacks and breaches cannot be detected, and without alerting it is very difficult to respond quickly and effectively during a security incident.

### Example
In 2018, Marriott detected that one of its subsidiaries had been breached – an attack that started before the acquisition and went unnoticed for more than four years.

## Do's
- **Comprehensive Security Logging:** Log login, access control and input validation failures with user context
- **Effective Alerting:** Alert on suspicious behavior and ensure alerts trigger appropriate action
- **Incident Response Plan:** Have a process, train developers to recognize attacks

---

<!-- _class: small -->

# A10:2025 – Mishandling of Exceptional Conditions
**🆕 NEW at #10**

Mishandling exceptional conditions happens when programs fail to prevent, detect, and respond to unusual and unpredictable situations, which leads to crashes, unexpected behavior, and sometimes vulnerabilities.

### Example
A database error shows the full stack trace to the user. The attacker keeps forcing errors to learn about the system and craft a better SQL injection.

## Do's
- **Fail Closed & Centralized Exception Handling:** Catch all exceptions globally and roll back transactions
- **Rate Limiting & Resource Quotas:** Throttle and limit to prevent denial of service
- **Secure Error Responses:** Display generic errors to users, log detailed ones

---

<!-- _class: chapter -->

# More OWASP Top 10

---

<!-- _class: small -->

# OWASP Top 10 for LLM Applications (2025)

### LLM01: Prompt Injection (See: A05)
Malicious prompts manipulate LLM behavior to bypass restrictions – directly via user prompts or indirectly through external sources (documents, websites, …).

### LLM02: Sensitive Information Disclosure (See: A04)
LLMs inadvertently reveal sensitive data in responses, such as training data, PII, credentials, and proprietary information.

### LLM03: Supply Chain (See: A03)
Risks from third-party models, datasets, and plugins: compromised pre-trained models, poisoned datasets, malicious plugins or extensions.

---

<!-- _class: small -->

# Attacks from the Wild

**[LLM01: Prompt Injection](https://www.golem.de/news/prompt-injection-mehrere-ki-browser-mit-nur-einem-zeichen-ueberlistet-2511-202610.html)** (November 2025)

> HashJack is an indirect prompt injection technique that conceals malicious instructions after the # in legitimate URLs. When AI browsers send the full URL […] to their AI assistants, those hidden prompts get executed.

**[LLM09: Misinformation](https://genai.owasp.org/llmrisk/llm092025-misinformation/)** ("slopsquatting")

> Attackers experiment with popular coding assistants to find commonly hallucinated package names. […] they publish malicious packages with those names to widely used repositories. Developers, relying on the coding assistant's suggestions, unknowingly integrate these poisoned packages into their software.

---

<!-- _class: chapter -->

# OWASP Top 10 Summary

---

# OWASP Top 10 Summary

## Key Takeaways

- **Broken Access Control** remains the #1 threat
- **Supply chain security** is now a top-3 priority
- **Logging without alerting** is insufficient
- **Fail closed** when things go wrong

## Sources & Further Reading

- [OWASP Top 10:2025](https://top10.owasp.org/2025/)
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OWASP Mobile Top 10 2024](https://owasp.org/www-project-mobile-top-10/)
- [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/)

---

<!-- _class: chapter -->

# Hacking a Vulnerable Web App

---

<!-- _class: cta -->

# Hacking a Vulnerable Web Application

[http://janosch-braukmann.de:8080](http://janosch-braukmann.de:8080)

---

# How do I Play?

1. Log in & play a game
2. Check out the highscore
3. See what you can break
4. Remember the OWASP Top 10

**SQL Injection:**
```
' OR '1' = '1
```

**Cross-Site Scripting:**
```
<script>alert("You got hacked!")</script>
```

---

# Congress Wi-Fi Acting Up? Run it Locally!

You only need a `golang` environment:

```bash
git clone https://github.com/Phylu/vulnerable-click-game
cd vulnerable-click-game
go run .
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

> Spoiler alert: the README lists the built-in vulnerabilities. Only read it once you are stuck!

---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _footer: "" -->

# Stay Secure!

- **Connect at Congress:** DECT 5009
- **Source Code:** [github.com/Phylu/vulnerable-click-game](https://github.com/Phylu/vulnerable-click-game)
- **Resources:** [owasp.org](https://owasp.org), licensed under CC BY-SA 4.0
