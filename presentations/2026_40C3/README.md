# Pwn Basics – Hacking Web Applications for Beginners (40C3)

Workshop for the 40th Chaos Communication Congress (40C3, "Model Citizens"), Hamburg, December 2026.

- Slides: [40C3_WebSec.md](40C3_WebSec.md) (rendered: [40C3_WebSec.html](40C3_WebSec.html)), theme: [`themes/40c3.css`](../../themes/40c3.css)
- Vulnerable app: https://github.com/Phylu/vulnerable-click-game

Render the slides with:

```bash
npx @marp-team/marp-cli presentations/2026_40C3/40C3_WebSec.md --theme-set themes/40c3.css --allow-local-files -o presentations/2026_40C3/40C3_WebSec.html
```

## Hub back-office submission

### Title

Pwn Basics – Hacking Web Applications for Beginners

### Subtitle

Be a bad model citizen: break a web app, then learn how to fix it

### Abstract (short, English)

A hands-on beginners' workshop on web application security: crack a virtual escape room, get to know the final OWASP Top 10:2025, and hack a deliberately vulnerable web app yourself. No security background needed. Bring a charged laptop!

### Description (English)

A model citizen follows the rules. A hacker tests them. In this beginners' workshop we take the hacker's side, with consent and against applications built to be broken.

No prior knowledge of web application security is needed. Some (web) development experience helps.

1. **Hack Me If You Can:** We start with a virtual escape room. You solve challenges in a web application and learn to think like an attacker.
2. **OWASP Top 10:2025:** A short tour of the final OWASP Top 10:2025, the most critical web application security risks. It covers what changed since 2021, including the new categories *Software Supply Chain Failures* and *Mishandling of Exceptional Conditions*, with real-world examples and concrete do's for developers. We also take a quick look at the OWASP Top 10 for LLM applications.
3. **Hack a vulnerable web app:** Then you use what you learned against a deliberately vulnerable click game (https://github.com/Phylu/vulnerable-click-game). You see how SQL injection, cross-site scripting and friends work, and how easy they are to prevent.

Please bring your (fully charged) laptop with a web browser. Optional: a Go toolchain, so you can run the vulnerable app locally if the Congress Wi-Fi acts up.

### Kurzbeschreibung (Deutsch)

Ein praxisnaher Einsteiger-Workshop zu Web-Application-Security: Knackt einen virtuellen Escape Room, lernt die finalen OWASP Top 10:2025 kennen und hackt selbst eine absichtlich verwundbare Webanwendung. Keine Security-Vorkenntnisse nötig. Bringt einen geladenen Laptop mit!

### Beschreibung (Deutsch)

Ein Model Citizen hält sich an die Regeln. Eine Hackerin testet sie. In diesem Einsteiger-Workshop wechseln wir auf die Seite der Angreifenden, mit Consent und gegen Anwendungen, die genau dafür gebaut wurden.

Vorkenntnisse in Web-Application-Security sind nicht erforderlich. Etwas Erfahrung in der (Web-)Entwicklung ist von Vorteil.

1. **Hack Me If You Can:** Zum Einstieg spielen wir ein virtuelles Escape-the-Room-Spiel. Ihr löst Challenges in einer Webanwendung und lernt so die Denkweise von Angreifenden kennen.
2. **OWASP Top 10:2025:** Eine kurze Einführung in die finalen OWASP Top 10:2025, die kritischsten Sicherheitsrisiken für Webanwendungen. Wir schauen uns an, was sich seit 2021 geändert hat, inklusive der neuen Kategorien *Software Supply Chain Failures* und *Mishandling of Exceptional Conditions*, mit Beispielen aus der Praxis und konkreten Do's für Entwickler\*innen. Dazu gibt es einen kurzen Blick auf die OWASP Top 10 für LLM-Anwendungen.
3. **Eine verwundbare Webanwendung hacken:** Zum Schluss setzt ihr das Gelernte gegen ein absichtlich verwundbares Klickspiel ein (https://github.com/Phylu/vulnerable-click-game). Ihr seht, wie SQL Injection, Cross-Site Scripting und Co. funktionieren und wie einfach sie sich verhindern lassen.

Bitte bringt euren (vollständig aufgeladenen) Laptop mit Webbrowser mit. Optional: eine Go-Umgebung, um die verwundbare Anwendung lokal laufen zu lassen, falls das Congress-WLAN streikt.

## Changes compared to the 39C3 workshop

- OWASP Top 10:2025 **Release Candidate → final release** (mapping graphic updated, A09 renamed to *Security Logging & Alerting Failures*, links now point to top10.owasp.org; content is CC BY-SA 4.0)
- Real-world examples per category brought back from the DPS workshop (DoD header, Luca, SolarWinds, Marriott, personal experiences), plus Shai-Hulud for A03 and verbose errors for A10
- New fallback slide to run the vulnerable click game locally (`go run .`)
- Typos fixed (`alogrithms`, `Cros-Site`, `poised`, broken code fence and CTA link)
- New 40C3 theme based on the official 40C3 style guide (Jersey 10 / Hack, `#031202` / `#DFEED5` / `#75B54B`, 40C3 logos)

## 40C3 theme cheat sheet

| Class | Use |
|---|---|
| `lead` | Title / closing slide with the "MODEL_ CITIZENS" logo |
| `chapter` | Section divider on a green background |
| `cta` | One big link (e.g. the challenge URL) |
| `small` | Denser text for content-heavy slides |
| `invert` | Light mode (`#DFEED5` background) |
| `pink` / `pink-bg` | Pink accent / full pink background ("On Zero Days We Wear Pink") |

`##` renders as a boxed Jersey 10 subheading and `###` as an underlined Hack Bold sub-subheading, as the style guide specifies.

Style guide: https://events.ccc.de/congress/2026/infos/styleguide/. Design assets are CC0. Fonts: Jersey 10 (OFL) and Hack (MIT/Bitstream Vera), loaded from events.ccc.de.
