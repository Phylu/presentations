# Pwn Basics: Break a LLM app and find out it's still just a web app (40C3)

Workshop for the 40th Chaos Communication Congress (40C3, "Model Citizens"), Hamburg, December 2026.

It builds on the 39C3 workshop "Pwn Basics" ([`presentations/2025_39C3`](../2025_39C3)).

- Slides: [40C3_HackYourAIApp.md](40C3_HackYourAIApp.md) (rendered: [40C3_HackYourAIApp.html](40C3_HackYourAIApp.html)), theme: [`themes/40c3.css`](../../themes/40c3.css)
- Vulnerable lab app: MediClaim-Bot (participants register their own account and attack it themselves)
- Attack 3 invoices: [assets/attack3-control-invoice.pdf](assets/attack3-control-invoice.pdf), [assets/attack3-malicious-invoice.pdf](assets/attack3-malicious-invoice.pdf)

Render the slides with:

```bash
npx @marp-team/marp-cli presentations/2026_40C3/40C3_HackYourAIApp.md --no-stdin --theme-set themes/40c3.css -o presentations/2026_40C3/40C3_HackYourAIApp.html
```

## Official event description

Published in the [40C3 hub](https://events.ccc.de/congress/2026/hub/en/event/pwn-basics-break-a-llm-app-and-find-out-its-still-just-a-web-app/) ([Deutsch](https://events.ccc.de/congress/2026/hub/de/event/pwn-basics-break-a-llm-app-and-find-out-its-still-just-a-web-app/)).

- **When:** Day 1 (27 December 2026), 20:00–21:25
- **Where:** SoS Lecture A1.b
- **Speaker:** Dr. Affe
- **Format:** Self-organized Session, in English, not recorded
- **Tags:** ai, hacking, llm, llm-hacking, owasp, workshops

### English

Hands-on beginners' workshop: crack a virtual escape room, learn how the OWASP Top 10 for LLM applications map onto classic web vulnerabilities. Then we hack a vulnerable AI chatbot. Prompt injection, data leaks, poisoned invoices. No security background needed. Web development experience is beneficial. Bring a charged laptop!

### Deutsch

Praxisnaher Einsteiger-Workshop: Knackt einen virtuellen Escape Room, lernt, wie die OWASP Top 10 für LLM-Anwendungen mit klassischen Web-Schwachstellen zusammenhängen. Dann hacken wir einen verwundbaren KI-Chatbot. Prompt Injection, Datenlecks, vergiftete Rechnungen. Keine Security-Vorkenntnisse nötig. Erfahrung in Web Entwicklung sinnvoll. Bringt einen geladenen Laptop mit!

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
