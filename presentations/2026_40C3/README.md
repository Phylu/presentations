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

(If the back office does not render strikethrough, use "How to Hack your (Web) AI Application".)

### Subtitle

Pwn Basics for beginners: break an LLM-backed app and find out why it's still just a web app

### Abstract (short, English)

A hands-on beginners' workshop on hacking AI applications. Crack a virtual escape room, map the OWASP Top 10 for LLM applications onto the classic web Top 10, and then hack a deliberately vulnerable AI chatbot together: prompt injection, data exfiltration, poisoned invoices and more. No security background needed. Bring a charged laptop!

### Description (English)

A model citizen follows the rules. A hacker tests them. And these days, citizens are scored and predicted by models that cannot even tell an instruction from data. In this beginners' workshop we take the hacker's side, with consent and against applications built to be broken.

No prior knowledge of (AI) security is needed. Some (web) development experience helps.

1. **Hack Me If You Can:** We start with a virtual escape room. You solve challenges in a web application and learn to think like an attacker.
2. **OWASP Top 10 for Web and LLM Applications:** An LLM-backed application is still a web application. It just has one new component: an interpreter that executes natural language. We map the OWASP Top 10 for LLM Applications (2026) onto the web Top 10:2025, look at real-world incidents (HashJack, EchoLeak, the Replit database wipe, poisoned models on Hugging Face) and learn why 6 out of 10 LLM risks come down to good old access control and injection.
3. **Hack a vulnerable AI application:** Then we attack MediClaim-Bot together. It is a deliberately vulnerable chatbot for a fictional health insurer, running on a small local model. You suggest the attacks, we try them live: override the insurance policy via chat, exfiltrate other customers' data, get a manipulated invoice approved, poison the coverage rules. Finally we see how each one is fixed: not by a smarter model, but by keeping security decisions out of the LLM.

Please bring your (fully charged) laptop. Optional: Docker and Ollama, if you want to run MediClaim-Bot yourself.

### Kurzbeschreibung (Deutsch)

Ein praxisnaher Einsteiger-Workshop zum Hacken von KI-Anwendungen. Knackt einen virtuellen Escape Room, lernt die OWASP Top 10 für LLM-Anwendungen im Vergleich zu den klassischen Web Top 10 kennen und hackt dann gemeinsam einen absichtlich verwundbaren KI-Chatbot: Prompt Injection, Datenabfluss, manipulierte Rechnungen und mehr. Keine Security-Vorkenntnisse nötig. Bringt einen geladenen Laptop mit!

### Beschreibung (Deutsch)

Ein Model Citizen hält sich an die Regeln. Eine Hackerin testet sie. Und inzwischen werden Bürger\*innen von Modellen bewertet und vorhergesagt, die nicht einmal Anweisungen von Daten unterscheiden können. In diesem Einsteiger-Workshop wechseln wir auf die Seite der Angreifenden, mit Consent und gegen Anwendungen, die genau dafür gebaut wurden.

Vorkenntnisse in (KI-)Security sind nicht erforderlich. Etwas Erfahrung in der (Web-)Entwicklung ist von Vorteil.

1. **Hack Me If You Can:** Zum Einstieg spielen wir ein virtuelles Escape-the-Room-Spiel. Ihr löst Challenges in einer Webanwendung und lernt so die Denkweise von Angreifenden kennen.
2. **OWASP Top 10 für Web- und LLM-Anwendungen:** Eine LLM-gestützte Anwendung ist immer noch eine Webanwendung. Sie hat nur eine neue Komponente: einen Interpreter, der natürliche Sprache ausführt. Wir legen die OWASP Top 10 für LLM-Anwendungen (2026) neben die Web Top 10:2025 und schauen uns echte Vorfälle an (HashJack, EchoLeak, die von Replits Agent gelöschte Datenbank, vergiftete Modelle auf Hugging Face). Dabei sehen wir, warum 6 von 10 LLM-Risiken auf gute alte Zugriffskontrolle und Injection hinauslaufen.
3. **Eine verwundbare KI-Anwendung hacken:** Dann greifen wir gemeinsam MediClaim-Bot an. Das ist ein absichtlich verwundbarer Chatbot einer fiktiven Krankenzusatzversicherung, der auf einem kleinen lokalen Modell läuft. Ihr schlagt die Angriffe vor, wir probieren sie live aus: den Tarif per Chat überschreiben, Daten anderer Kund\*innen abgreifen, eine manipulierte Rechnung durchwinken lassen, die Erstattungsregeln vergiften. Zum Schluss sehen wir, wie man jeden Angriff behebt: nicht mit einem schlaueren Modell, sondern indem man Sicherheitsentscheidungen nicht dem LLM überlässt.

Bitte bringt euren (vollständig aufgeladenen) Laptop mit. Optional: Docker und Ollama, falls ihr MediClaim-Bot selbst laufen lassen wollt.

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
