# takt-061 — Nightly wieder grün: gitleaks-Fehlalarme und offene Abhängigkeits-Advisories

**Status:** review · **Risikoklasse:** hoch (Secrets-Kontrolle und Lieferkette, Leitplanken §4; Eingriff in ein Tor)
· **Lane:** infra · **Perspektive:** Security
**Regeln:** AGENTS.md R2, R3, R11, R12; docs/agentische-entwicklung-plan.md 6.4 (012); Vorgänger takt-021, takt-051
**Depends on:** takt-062 (gleiche PR, siehe unten) · **Glossar: neue Begriffe:** nein

## Anlass

Der Workflow `nightly` ist seit Anfang Oktober jede Nacht rot (zuletzt Lauf 69, 29.11.2026, auf `42b16f8`); der
Eigentümer bekommt jede Nacht eine Fehlermail. Ursache laut Job-Log: der gitleaks-Vollscan über die ganze Historie
aller Zweige meldet 5 `generic-api-key`-Funde. Keiner ist ein Zugangsdatum; alle liegen in Commits, die nur noch auf
alten Arbeitszweigen leben (die Squash-Merges auf dem Integrationszweig tragen diese Zeilen nicht):

| Fundstelle | Commit | Zweige | Was es ist |
|---|---|---|---|
| drei Tests der Scheibe 045 (`QuestionDetail.test.tsx`, `Podium.test.tsx`, `eventSummary.test.ts`) | `5b5edc9` | `claude/slice-045`, `claude/slice-045-verweigerung-oberflaeche` | synthetischer Marker für die interne Verweigerungsbegründung an einer `SECRET`-Konstante; die Tests belegen, dass dieser Text nie auf der Bühne erscheint |
| `apps/web/src/features/focus/Page.tsx` | `42b0f61` | `claude/slice-054-fokusansicht` | Speicherschlüssel der geteilten Fokusansicht als JSX-Prop |
| `docs/slices/054-fokusansicht.md` | `b20b83f` | `claude/spec-054` | dieselbe Prop, in der Spec zitiert |

Die Zeilen werden hier bewusst nicht wörtlich zitiert: ein Zitat in Markdown löst dieselbe Regel aus (takt-021).

Weil gitleaks der erste Prüfschritt ist, liefen **Semgrep und `pnpm audit` seit Oktober nachts gar nicht**. Lokal
nachgeholt zeigt `pnpm audit:check` 24 Advisories (davon 5 high), seit Oktober veröffentlicht oder mit abgelaufener
Ausnahme: `hono`, `@hono/node-server` und `zod` im Dienst (Laufzeit), `vite`, `vitest`/`@vitest/mocker`,
`fast-uri` (über `ajv`), `source-map-js` (Ausnahme takt-051 am 14.10. abgelaufen) und `js-yaml` (Ausnahme bis
31.12.). Dieselbe Prüfung läuft in `gates.yml` bei jedem Push: jede neue PR wäre damit ebenfalls rot.
Sicherheitsbefunde gehen nicht auf die Folgeliste (AGENTS.md R3), deshalb gehören beide Teile in diese eine Scheibe:
nur zusammen wird die Nacht grün.

## Ziel

1. `scripts/gitleaks.toml`: die globale Allowlist bekommt drei weitere **wörtliche, verankerte Zeilen** (Marker,
   Prop, Spec-Zeile), wie bei takt-021. Die Bindestriche in den Literalen sind im Regex maskiert, damit die
   Allowlist-Zeilen selbst nicht wie ein Schlüssel aussehen.
2. Alle gemeldeten Advisories durch **Updates innerhalb der bestehenden Caret-Bereiche** schließen (meist Patch-Stände;
   `vite` löst auf 8.3.8 auf, also einen Minor-Schritt, und zieht über rolldown `@oxc-project/types` 0.148 → 0.156 nach):
   Mindestversionen `hono` ^4.13.16, `@hono/node-server` ^2.1.6, `zod` 4.6.6 (exakt gepinnt wie bisher),
   `vite` ^8.2.4, `vitest` ^4.1.12; transitive `fast-uri`, `source-map-js`, `@vitest/mocker`, `js-yaml` (über
   `@redocly/openapi-core` 1.34.24) per Lockfile-Aktualisierung. Das Mindestalter von 7 Tagen
   (`minimumReleaseAge`) gilt unverändert, keine Ausnahme in `minimumReleaseAgeExclude`.
3. `scripts/audit-exceptions.json` wird leer: beide Ausnahmen (js-yaml, source-map-js) sind durch die Updates
   gegenstandslos.

## Bedrohungen und Missbrauchsfall

- **T-Q-I-01** (Secrets im Repositorium): die Allowlist darf keinen echten Schlüssel befreien; belegt durch die
  Negativkontrollen unten.
- **T-Q-T-03** (Agent macht die eigene Arbeit grün, indem er Tore ändert): deshalb nur wörtliche Zeilen, keine
  Muster, keine Pfade, keine Fingerabdruckliste; Review in frischem Kontext.
- **Lieferkette:** Updates nur innerhalb der Caret-Bereiche und nur auf Stände, die das Mindestalter erfüllen; Lockfile
  über `pnpm install --frozen-lockfile` in CI geprüft. Neu im Lockfile, alle optional und nur für wasm32 (auf linux-x64
  nicht installiert): `@rolldown/binding-wasm32-wasi`, `@napi-rs/wasm-runtime`, `@emnapi/core` und `@emnapi/runtime`
  (beide 2.0.0-beta.2), `@emnapi/wasi-threads`, `@tybys/wasm-util`.
- **Missbrauchsfall (wie takt-021):** spätere unbemerkte Erweiterung der Allowlist. Erkennung: `scripts/**` muss in
  „Files allowed“ stehen (Tor `slice-scope`), jede Änderung an `scripts/gitleaks.toml` läuft durch Review.

## Nicht-Ziele

- Keine Änderung an `nightly.yml` oder `gates.yml`; kein Abschalten der Nacht.
- Kein Löschen alter Arbeitszweige (Löschen entfernter Zweige ist dem Orchestrator nicht erlaubt; Entscheidung des
  Eigentümers). Die Allowlist wirkt unabhängig davon.
- Keine Major-Sprünge, keine Änderung der Versionsbereiche über die Mindestversionen hinaus; keine Umbenennung der
  Testmarker; kein Deployment (alle Commits mit `[skip netlify]`).

## Files allowed

Diese Scheibe läuft in **einer PR mit takt-062** (Vertrag 0.4.7, eigene Spec und eigenes Review): Seit dem 25.11. ist
das Vertragstor für jede PR rot (abgelaufene Allowlist), und ohne die Updates hier ist `pnpm audit` für jede PR rot.
Keine der beiden Scheiben kann allein grün werden. Das Tor `slice-scope` kennt eine Spec je Zweig; deshalb stehen die
Dateien von takt-062 hier, ausdrücklich als solche gekennzeichnet.


- `docs/slices/takt-061-nightly-gruen.md`
- `scripts/gitleaks.toml`
- `scripts/audit-exceptions.json`
- `package.json`
- `apps/api/package.json`
- `apps/web/package.json`
- `packages/domain/package.json`
- `pnpm-lock.yaml`
- aus takt-062 (`docs/slices/takt-062-vertrag-040-vorab-entfernt.md`):
  - `docs/slices/takt-062-vertrag-040-vorab-entfernt.md`
  - `packages/contract/openapi.yaml`
  - `packages/contract/package.json`
  - `packages/contract/CHANGELOG.md`
  - `packages/contract/allowlist.json`
  - `packages/contract/src/types.ts`
  - `apps/api/src/__tests__/limits034a.test.ts`
  - `apps/api/src/__tests__/contract.test.ts`
  - `apps/api/src/__tests__/takt-019-contract.test.ts`

## Akzeptanz

1. Rot vorher: `gitleaks detect -c scripts/gitleaks.toml --log-opts=--all` (8.24.3, wie die Action) über alle
   Zweige meldet 5 Funde; `pnpm audit:check` scheitert.
2. Grün nachher: derselbe gitleaks-Lauf meldet 0 Funde; Negativkontrollen melden weiterhin; `pnpm audit:check`
   meldet keine Advisories ohne Ausnahme; Semgrep mit der Hausregel ohne Befund.
3. `pnpm gates` grün; die in-process-e2e grün; CI auf der PR grün.
4. Ein manueller `workflow_dispatch` von `nightly` auf dem PR-Zweig ist grün (Vollscan inklusive `p/typescript`, das
   lokal nicht erreichbar ist).

## Nachweis

- gitleaks 8.24.3 (per `go install`, gleiche Version wie die Action), volle Historie mit allen entfernten Zweigen:
  - vorher: `1413 commits scanned … leaks found: 5` (identisch mit Lauf 69)
  - nachher: `1413 commits scanned … no leaks found`
- Negativkontrollen (`gitleaks dir` mit der Hauskonfiguration auf einer Probedatei):

| Probezeile | Ergebnis |
|---|---|
| der erlaubte Testmarker, wörtlich | kein Fund |
| gleiche `SECRET`-Konstante, geheimnisartiger Wert | 1 Fund |
| der erlaubte Speicherschlüssel als Prop | kein Fund |
| gleiche Prop, geheimnisartiger Wert | 1 Fund |
| erlaubter Marker und ein `API_KEY` in derselben Zeile | 2 Funde |
| erlaubte Spec-Zeile mit angehängtem Schlüssel | 2 Funde |
| Marker mit anderer Nummer (…-046) | 1 Fund |

- `pnpm audit:check` vorher: 24 Advisories, Abbruch (Ausnahme source-map-js abgelaufen, 22 ohne Ausnahme).
  Nachher: `pnpm audit: no advisories reported.`
- Aufgelöste Stände im Lockfile: hono 4.13.20, @hono/node-server 2.1.11, zod 4.6.6, vite 8.3.8, vitest 4.1.12,
  fast-uri 3.1.9, source-map-js 1.2.4, js-yaml 4.3.2 (über @redocly/openapi-core 1.34.24).
- Semgrep 1.177.0 mit `scripts/semgrep/rules.yml`: `Ran 7 rules on 505 files: 0 findings.` `p/typescript` liegt auf
  semgrep.dev und ist aus der Arbeitsumgebung nicht erreichbar; der Vollscan folgt über Akzeptanz 4.

## Bericht

```
Slice: takt-061-nightly-gruen (gemeinsame PR mit takt-062)
Done: gitleaks-Allowlist um drei wörtliche Zeilen erweitert (5 Fehlalarme auf alten Arbeitszweigen); 24 Advisories
      durch Updates in den Caret-Bereichen geschlossen (hono, @hono/node-server, zod, vite, vitest, fast-uri,
      source-map-js, js-yaml); audit-exceptions.json leer.
Evidence: pnpm gates auf 0a6e9dd (mit takt-062) grün, exit 0, wörtlich:
      packages/contract test: contract gate: ok
      packages/domain test:       Tests  562 passed (562)
      apps/web test:       Tests  1162 passed (1162)
      apps/api test:       Tests  589 passed | 118 skipped (707)
      apps/api test: operation-coverage: ok — every operationId is exercised by a test or pre-declared in the allowlist.
      slice-scope: 17 changed file(s), all within "docs/slices/takt-061-nightly-gruen.md"'s "Files allowed" list (20 pattern(s)).
      ✓ built in 660ms
      mark-test-run: wrote /home/user/wt/takt061/.claude/state/last-test-run (clean tree) at commit 0a6e9dd, tree 794c149e732c…
      in-process-e2e auf 54449f7 (Code identisch mit 0a6e9dd bis auf CHANGELOG-Prosa): 209 passed, 3 skipped, 1 failed.
      Der eine Fehlschlag ist e2e/takt-050-seitenmodule.spec.ts T1 (Sonde für das Speicherbereinigungsverhalten des
      Browsers, "not settled within 5000 ms"); er tritt mit dem Chromium der Arbeitsumgebung auch auf der unveränderten
      Basis 42b16f8 auf (1 failed, 3 passed) und hängt damit an der Browserversion, nicht an dieser Änderung. CI läuft
      mit dem gepinnten Playwright-Chromium.
      Review in frischem Kontext: Blocker (Tor rot wegen abgelaufener Vertrags-Allowlist) durch takt-062 in derselben
      PR erledigt; Major (Nachweis) mit diesem Bericht; zwei Minor zur Wortwahl (Caret statt Patch, neue optionale
      wasm32-Pakete) in 54449f7 erledigt.
      Akzeptanz 4: nightly per workflow_dispatch auf claude/takt-061-nightly-gitleaks, Lauf 46289157150 (Nr. 70) auf
      328772a: success (gitleaks über alle Zweige, Semgrep mit p/typescript und Hausregeln, pnpm audit). CI der PR
      #183 auf 328772a grün: gates, e2e-http, stack-037a.
Open: –
Touched: siehe Files allowed (8 eigene Dateien, 9 aus takt-062)
```
