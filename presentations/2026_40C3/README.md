# How to Hack your ~~Web~~ AI Application (40C3)

Workshop for the 40th Chaos Communication Congress (40C3, "Model Citizens"), Hamburg, December 2026.

It is based on the October 2026 DPS workshop "How to Hack your ~~Web~~ AI Application" (source: `Phylu/mediclaim-bot`, `docs/workshop/owasp-llm-vs-web-top10.md`). That workshop in turn builds on the 39C3 workshop "Pwn Basics" (`presentations/2025_39C3`).

- Slides: [40C3_HackYourAIApp.md](40C3_HackYourAIApp.md) (rendered: [40C3_HackYourAIApp.html](40C3_HackYourAIApp.html)), theme: [`themes/40c3.css`](../../themes/40c3.css)
- Vulnerable lab app: MediClaim-Bot (https://github.com/Phylu/mediclaim-bot)
- Attack 3 invoices: [assets/attack3-control-invoice.pdf](assets/attack3-control-invoice.pdf), [assets/attack3-malicious-invoice.pdf](assets/attack3-malicious-invoice.pdf)

Render the slides with:

```bash
npx @marp-team/marp-cli presentations/2026_40C3/40C3_HackYourAIApp.md --theme-set themes/40c3.css -o presentations/2026_40C3/40C3_HackYourAIApp.html
```

## Hub back-office submission

### Title

How to Hack your ~~Web~~ AI Application

(If the hub does not render strikethrough: "How to Hack your (Web) AI Application".)

### Subtitle

Pwn Basics for beginners: break an LLM-backed app and find out it's still just a web app

### Abstract (short, English)

Hands-on beginners' workshop: crack a virtual escape room, learn how the OWASP Top 10 for LLM applications map onto classic web vulnerabilities, then hack a deliberately vulnerable AI chatbot yourself. Prompt injection, data leaks, poisoned invoices. No security background needed. Bring a charged laptop!

### Description (English)

A model citizen follows the rules. A hacker tests them. And these days, citizens are scored and predicted by models that can't even tell an instruction from data. In this workshop we take the hacker's side: with consent, against an application built to be broken.

**What you'll do**

1. **Hack Me If You Can:** Warm up with a virtual escape room. Solve web challenges and get into an attacker's mindset.
2. **OWASP Top 10 for Web and LLM Applications:** An LLM-backed application is still a web application. It just has one new component: an interpreter that executes natural language. We map the OWASP Top 10 for LLM Applications (2026) onto the web Top 10:2025. We look at real incidents (HashJack, EchoLeak, an AI agent wiping a production database, poisoned models on Hugging Face). And we see why 6 of 10 LLM risks come down to good old access control and injection.
3. **Hack MediClaim-Bot:** Register your own account at a fictional health insurer and attack its AI assistant. Talk it into covering what your plan excludes. Make it leak other customers' data and its own hidden instructions. Upload an invoice that approves itself. Rewrite the coverage rules. At the end we look at how each attack is fixed: not by a smarter model, but by keeping security decisions out of the LLM.

**Who it's for**

Beginners. No prior knowledge of web or AI security needed. Some (web) development experience helps.

**What to bring**

A fully charged laptop with a web browser. `curl` is useful for one bonus attack.

The vulnerable app runs only during the workshop, on a small self-hosted model with per-user rate limits. Please don't use your real name when registering: other participants will see it once they start leaking data.

### Kurzbeschreibung (Deutsch)

Praxisnaher Einsteiger-Workshop: Knackt einen virtuellen Escape Room, lernt, wie die OWASP Top 10 für LLM-Anwendungen mit klassischen Web-Schwachstellen zusammenhängen, und hackt dann selbst einen absichtlich verwundbaren KI-Chatbot. Prompt Injection, Datenlecks, vergiftete Rechnungen. Keine Security-Vorkenntnisse nötig. Bringt einen geladenen Laptop mit!

### Beschreibung (Deutsch)

Ein Model Citizen hält sich an die Regeln. Eine Hackerin testet sie. Und inzwischen werden Bürger\*innen von Modellen bewertet und vorhergesagt, die nicht einmal Anweisungen von Daten unterscheiden können. In diesem Workshop wechseln wir auf die Seite der Angreifenden: mit Consent, gegen eine Anwendung, die genau dafür gebaut wurde.

**Was ihr macht**

1. **Hack Me If You Can:** Zum Aufwärmen ein virtuelles Escape-the-Room-Spiel. Ihr löst Web-Challenges und lernt die Denkweise von Angreifenden kennen.
2. **OWASP Top 10 für Web- und LLM-Anwendungen:** Eine LLM-gestützte Anwendung ist immer noch eine Webanwendung. Sie hat nur eine neue Komponente: einen Interpreter, der natürliche Sprache ausführt. Wir legen die OWASP Top 10 für LLM-Anwendungen (2026) neben die Web Top 10:2025. Wir schauen uns echte Vorfälle an (HashJack, EchoLeak, ein KI-Agent, der eine Produktionsdatenbank löscht, vergiftete Modelle auf Hugging Face). Und wir sehen, warum 6 von 10 LLM-Risiken auf gute alte Zugriffskontrolle und Injection hinauslaufen.
3. **MediClaim-Bot hacken:** Registriert euch bei einer fiktiven Krankenzusatzversicherung und greift ihren KI-Assistenten an. Überredet ihn, Leistungen zu erstatten, die euer Tarif ausschließt. Bringt ihn dazu, Daten anderer Kund\*innen und seine geheimen Anweisungen preiszugeben. Ladet eine Rechnung hoch, die sich selbst genehmigt. Schreibt die Erstattungsregeln um. Zum Schluss schauen wir uns an, wie man jeden Angriff behebt: nicht mit einem schlaueren Modell, sondern indem man Sicherheitsentscheidungen nicht dem LLM überlässt.

**Für wen**

Einsteiger\*innen. Keine Vorkenntnisse in Web- oder KI-Security nötig. Etwas Erfahrung in der (Web-)Entwicklung ist hilfreich.

**Mitbringen**

Einen vollständig geladenen Laptop mit Webbrowser. `curl` ist praktisch für einen Bonus-Angriff.

Die verwundbare Anwendung läuft nur während des Workshops, auf einem kleinen selbst gehosteten Modell mit Rate Limits pro Account. Bitte registriert euch nicht mit eurem echten Namen: Die anderen Teilnehmenden sehen ihn, sobald sie anfangen, Daten abzugreifen.

## Changes compared to the DPS workshop (October 2026)

Adjustments taken over from the 39C3 workshop for a Congress audience:

- Congress-style introduction (handle "Dr. Affe", GitHub, DECT). Employer name and company logos removed.
- Title slide with the "Pwn Basics for Beginners" subtitle. Challenge URL is clickable.
- DECT number in the closing slide.

Other changes:

- New slide "Try it Yourself!" with the local MediClaim-Bot setup (Docker + Ollama), `SECURE_MODE=1` and a warning to keep the app on `127.0.0.1` on the Congress network. This replaces the 39C3 run-locally fallback for the click game.
- OWASP A09 uses the official name *Security Logging & Alerting Failures*. The Top 10:2025 link points to top10.owasp.org.
- Typos fixed ("Virtual - Escape Game", "retrival", the LLMjacking sentence). A 40C3 "Model Citizens" quote added to the agenda.
- Rendered with the new 40C3 theme. `compact` slides map to the theme's compact style, and `.src` source lines are styled.

## 40C3 theme cheat sheet

| Class | Use |
|---|---|
| `lead` | Title / closing slide with the "MODEL_ CITIZENS" logo |
| `chapter` | Section divider on a green background |
| `cta` | One big link (e.g. the challenge URL) |
| `small` / `compact` | Denser text and tables for content-heavy slides |
| `invert` | Light mode (`#DFEED5` background) |
| `pink` / `pink-bg` | Pink accent / full pink background ("On Zero Days We Wear Pink") |

- `##` renders as a boxed Jersey 10 subheading.
- `###` renders as an underlined Hack Bold sub-subheading, as the style guide specifies.
- `<span class="src">…</span>` renders a small source line.
- `~~text~~` renders a pink strikethrough.

Style guide: https://events.ccc.de/congress/2026/infos/styleguide/. Design assets are CC0. Fonts: Jersey 10 (OFL) and Hack (MIT/Bitstream Vera), loaded from events.ccc.de.
