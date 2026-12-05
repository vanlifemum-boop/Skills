# Herkunft der übernommenen Skills

Ein Teil der Skills hier stammt aus fremden Repos. Diese Datei hält fest, woher, in welchem
Stand und was ich beim Übernehmen verändert habe. Lizenztexte liegen in
[`lizenzen/`](lizenzen/).

Eigenentwicklungen sind `media-skill`, `schulung`, `grill-me` und `kurzvideo` — die ersten drei tauchen hier nicht auf. `kurzvideo` steht unten, weil er Teile fremder Skills enthält.

| Quelle | Lizenz | übernommener Stand |
|---|---|---|
| [LOGIN-TB/claude-skills](https://github.com/LOGIN-TB/claude-skills) | MIT, © 2026 LOGIN | `ff74380` |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT, © 2025 Corey Haines | `7868cb9` |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | MIT, © 2025–2026 Cloudflare | `8bac420` |
| [bradautomates/claude-video](https://github.com/bradautomates/claude-video) | MIT, © 2026 Bradley Bonanno | `83da59f` |
| [mattpocock/skills](https://github.com/mattpocock/skills) | MIT, © 2026 Matt Pocock | `84fdeff` |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Apache-2.0, HeyGen | `d94708e` |
| [rediumvex/viral-hooks-skill](https://github.com/rediumvex/viral-hooks-skill) | MIT, © 2026 Roman Knox | `e26b339` |
| [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills) | Apache-2.0 | `950e8d9` |

Alle `SKILL.md` und `references/` sind **unverändert** übernommen — mit einer Ausnahme: ein Absatz in `hyperframes/SKILL.md` (siehe unten). Was ich weggelassen habe,
steht jeweils darunter.

---

## LOGIN-TB/claude-skills

`vermenschlichen` — Schreibregeln für deutsche Texte, die nicht nach KI klingen.

Der einzige Skill des Repos, vollständig übernommen.

## coreyhaines31/marketingskills

Zwölf von 49: `product-marketing`, `offers`, `lead-magnets`, `cro`, `customer-research`,
`content-strategy`, `emails`, `marketing-psychology`, `launch`, `site-architecture`,
`referrals`, `community-marketing`.

**Fang mit `product-marketing` an** — er legt `.agents/product-marketing.md` an, das alle
anderen lesen, statt dich jedes Mal dasselbe zu fragen.

Weggelassen: die `evals/`-Ordner (Testdaten des Autors für seine eigene Skill-Entwicklung)
und 37 Skills zu Bezahlwerbung, Vertriebsbetrieb und App-Store.

Ebenfalls weggelassen sind die englischen Entsprechungen zu Themen, die du schon auf Deutsch
abdeckst. Wo im Text ein Verweis darauf steht, ist bei uns Folgendes gemeint:

| Verweis im Text | bei uns |
|---|---|
| `pricing` | `preisstrategie` |
| `copywriting` | `werbetexten` |
| `copy-editing` | `korrekturlesen` |
| `social` | `social-media-inhalte` |
| `seo-audit` | `seo-audit` (deutsche Fassung) |

Es sind reine „siehe auch"-Hinweise, keine harten Abhängigkeiten. `customer-research`
verweist zusätzlich auf `ads`, `competitors`, `marketing-plan`, `prospecting`,
`churn-prevention` und `cold-email` — die gibt es hier gar nicht.

Mehrere dieser Skills verlinken relativ auf `../../tools/`. Deshalb liegen Registry und
Integrations-Doku des Quell-Repos unter [`../tools/`](../tools/) im Wurzelverzeichnis; ohne
sie zeigten die Links ins Leere. Die JS-Wrapper aus `tools/clis/` braucht die Auswahl nicht.

## cloudflare/security-audit-skill

`security-audit` — sucht ausnutzbare Sicherheitslücken in einer Codebasis, mit Blick auf
echte Auswirkung statt auf theoretische Bedenken. Der einzige Skill des Repos.

Nicht zu verwechseln mit dem eingebauten `/security-review`, das nur die offenen Änderungen
eines Branches prüft. Dieser hier nimmt sich das ganze Projekt vor.

## bradautomates/claude-video

`watch` — sieht sich ein Video an (URL oder Datei) und beantwortet Fragen dazu. Lädt per
`yt-dlp`, zieht Einzelbilder per `ffmpeg` und holt das Transkript aus den Untertiteln.

**Voraussetzungen:** `yt-dlp` und `ffmpeg`. Fehlen Untertitel, weicht der Skill auf Whisper
aus und braucht dafür `OPENAI_API_KEY`.

Das Quell-Repo enthält zusätzlich Hooks; der Skill braucht sie nicht, sie sind draußen.

## mattpocock/skills

Fünfzehn von 35: `writing-for-agents`, `research`, `handoff`, `wait-what`, `diagnosing-bugs`,
`resolving-merge-conflicts`, `git-guardrails-claude-code`, `to-questionnaire`, `prototype`,
`tdd`, `wizard`, `writing-fragments`, `writing-shape`, `writing-beats`,
`setup-pre-commit`.

`writing-for-agents` ist der nützlichste davon, wenn du weiter eigene Skills baust — er
beschreibt, wie man Anweisungen für Agenten schreibt.

`setup-pre-commit` installiert Husky, lint-staged und Prettier und hängt typecheck und
test in den Hook. Er erkennt den Paketmanager selbst (npm, pnpm, yarn, bun) und greift nur
in JS/TS-Projekten — in allem anderen hat er nichts zu tun.

### Das Schreib-Trio ist Beta

`writing-fragments`, `writing-shape` und `writing-beats` liegen im Quell-Repo unter
`in-progress/`. Der Autor nennt sie ausdrücklich Beta und behält sich vor, sie ohne
Vorwarnung zu ändern oder zu löschen. Deshalb sind sie hier **einkopiert** und nicht
verlinkt — verschwinden sie drüben, bleibt dir dieser Stand erhalten.

Sie greifen ineinander: `writing-fragments` sammelt im Gespräch Rohmaterial in eine
Markdown-Datei, ohne schon zu gliedern. `writing-shape` formt daraus Absatz für Absatz
einen Text. `writing-beats` ist die Alternative dazu — es baut denselben Stoff als Abfolge
von Beats, bei der du nach jedem Beat entscheidest, wohin es geht.

Sie sind auf Englisch und beschreiben einen Arbeitsablauf, keine Sprachregeln — Claude
schreibt damit trotzdem deutsche Texte. `vermenschlichen` bleibt zuständig für die Frage,
wie der fertige deutsche Satz klingt.

Weggelassen:

- **`deprecated/`** — vom Autor selbst als überholt markiert. Enthält nur noch eine README.
- **Skills, die sein eigenes Setup brauchen:** `setup-matt-pocock-skills`, `ask-matt`,
  `migrate-to-shoehorn`, `to-spec`, `to-tickets`, `implement`, `triage` und `wayfinder` setzen
  seinen Issue-Tracker oder seine Werkzeuge voraus.
- **Dopplungen mit dem, was du schon hast:** `grill-me`, `grilling` und `grill-with-docs`
  (du hast `grill-mich`), `code-review` (eingebaut), `teach` (du hast `learn`),
  `claude-handoff` (du hast `handoff`).
- **`scaffold-exercises`** — fest auf `pnpm ai-hero-cli` verdrahtet, das Kurswerkzeug des Autors.
- **Reine Software-Architektur:** `codebase-design`, `domain-modeling`,
  `improve-codebase-architecture` und `setup-ts-deep-modules`. Sie hängen an keinem fremden
  Setup und ließen sich jederzeit nachziehen — sie passen nur nicht zu dem, woran du
  gerade arbeitest.
- **`loop-me`** — du hast `grill-mich` und den eingebauten `/loop`.

Die drei Zuletztgenannten (`claude-handoff`, `setup-ts-deep-modules`, `loop-me`) liegen
ebenfalls unter `in-progress/`. Einzeln nachziehbar mit
`npx skills@latest add mattpocock/skills --skill=<name>`.

## heygen-com/hyperframes

Alle 21 Skills aus `skills/`: `hyperframes`, `hyperframes-core`, `hyperframes-animation`,
`hyperframes-keyframes`, `hyperframes-creative`, `hyperframes-audio`, `hyperframes-cli`,
`hyperframes-registry`, `hyperframes-studio`, `media-use`, `figma`, `general-video`,
`motion-graphics`, `slideshow`, `embedded-captions`, `talking-head-recut`, `music-to-video`,
`pr-to-video`, `product-launch-video`, `faceless-explainer`, `remotion-to-hyperframes`.

**Fang mit `hyperframes` an** — das ist der Einstieg für jede Video-Anfrage. Er fragt die
Absicht ab, schreibt `BRIEF.md` und leitet an den passenden Workflow weiter. Die Skills
verlinken sich gegenseitig relativ (`../hyperframes-animation/…`), deshalb sind alle
übernommen, inklusive `scripts/`, Schriften und Klang-Assets.

**Voraussetzungen:** Node.js mit `npx` (die Skills rufen `npx hyperframes …` auf) und
`ffmpeg` zum Rendern.

Weggelassen: nur `skills/python-encoding.test.mjs`, ein Repo-Test, der zu keinem Skill
gehört. Nicht übernommen sind außerdem die repo-internen Skills unter `.claude/skills/`
und die Registry-Blöcke unter `registry/` — die holt `hyperframes-registry` bei Bedarf per CLI.

---

## Einen Skill nachziehen oder aktualisieren

```bash
git clone --depth 1 https://github.com/<quelle>.git /tmp/quelle
cp -r /tmp/quelle/skills/<name> skills/
rm -rf skills/<name>/evals          # nur bei marketingskills nötig
bash skills/installieren.sh
```

Danach hier den neuen Stand vermerken, damit der nächste Abgleich weiß, worauf er aufsetzt.

## kurzvideo (eigener Skill aus drei Quellen)

Selbst zusammengestellt, angebunden an `hyperframes`. Enthält:

| Datei | Quelle | übernommen |
|---|---|---|
| `references/hooks-database.md` | rediumvex/viral-hooks-skill, `hooks-database.md` | unverändert |
| `references/platform-limits.md` | coreyhaines31/marketingskills `7f27586`, `skills/social/references/platform-limits.md` | unverändert |
| `references/strategie.md` | ebd., `social/SKILL.md` und `references/short-form-video.md` | auf Deutsch gekürzt; die dortige Hook-Sammlung fehlt bewusst, weil `hooks-database.md` sie abdeckt |
| `SKILL.md` Phase 1 | rediumvex/viral-hooks-skill, `SKILL.md` | Vorgehen sinngemäß |
| `SKILL.md` Phase 2–3 | aaron-he-zhu/aaron-marketing-skills, `social/craft/short-video-scripter/SKILL.md` | Halte-Abschnitte und Prüfung ohne Ton sinngemäß; ohne dessen Memory-, Claims- und ECHO-Infrastruktur |

Lizenztexte: `lizenzen/rediumvex.LICENSE`, `lizenzen/aaron-he-zhu.LICENSE`, `lizenzen/coreyhaines31.LICENSE`.

**Was er nicht doppelt:** Stimme (Kokoro), Untertitel und Lautheit liegen bei `media-use`,
Mischen bei `hyperframes-audio`, Animation bei `hyperframes-animation`/`-keyframes`, allgemeine
Ränder bei `hyperframes-studio`. `kurzvideo` verweist nur darauf. Neu sind die app-genauen
sicheren Bereiche, die strenger sind als die allgemeinen 80 %.

**Änderung an `hyperframes/SKILL.md`:** In § 2 steht vor „Resolve common ambiguities“ ein
Absatz, der bei Social-Kurzvideos zuerst `/kurzvideo` lädt. Er ist als „local addition, not
upstream“ markiert. Wer `npx hyperframes skills update hyperframes` laufen lässt oder neu aus
dem Quell-Repo kopiert, muss ihn wieder einsetzen.
