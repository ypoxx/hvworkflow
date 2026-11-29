# takt-062 — Vertrag 0.4.7: vorab erklärte 040-Operationen entfernt

**Status:** gebaut · **Risikoklasse:** mittel (Vertragsänderung; entfernt werden nur zwei Operationen, die nie gebaut
wurden; Leitplanken §4) · **Lane:** contract
**Regeln:** AGENTS.md R1, R2, R6, R12; ADR 0015 (Vertragsversionierung, Prüfung (d) des Vertragstors)
**Depends on:** – · **Glossar: neue Begriffe:** nein

## Anlass

Seit Vertrag 0.3.0 (Scheibe 023) stehen `createMeeting` (`POST /meetings`, Jahrgang anlegen/klonen) und
`freezeMeetingConfig` (`POST /meetings/{meetingId}/config-freeze`, Konfigurationsfreeze) als vorab erklärte
Operationen für Scheibe 040 im Vertrag. Gebaut wurden sie nie: keine Route im Dienst, kein Befehl im Kern, kein
Aufruf in der Oberfläche. Ihre Einträge in `packages/contract/allowlist.json` sind am 25.11.2026 abgelaufen. Seitdem
scheitert Prüfung (d) von `packages/contract/scripts/check.mjs` und damit `pnpm gates` auf jedem Zweig.

Der Eigentümer hat am 29.11.2026 (im Chat mit dem Orchestrator) entschieden, die beiden Operationen zu
**entfernen**, statt die Frist zu verlängern. Sie kommen mit Scheibe 040 als deren Vertragsschritt zurück, vor
deren Kerncode (AGENTS.md R6).

## Ziel

1. `packages/contract/openapi.yaml`: die Operation `post` unter `/meetings` (`createMeeting`) und der ganze Pfad
   `/meetings/{meetingId}/config-freeze` (`freezeMeetingConfig`) entfallen. `GET /meetings` (`listMeetings`) bleibt.
2. Schemas, auf die **nur** diese beiden Operationen verweisen, entfallen: `MeetingCreate` (Anfragekörper) und
   `ConfigFreeze` (Antwort). Jeder `$ref` wird geprüft; was anderswo gebraucht wird, bleibt (siehe Nicht-Ziele).
3. `info.version` und `packages/contract/package.json` auf 0.4.7; `CHANGELOG.md` bekommt den Abschnitt 0.4.7 mit
   „Removed“ und „Kept, on purpose“. Patch-Stufe, weil keine Implementierung und kein Client je an den Operationen
   hing.
4. `packages/contract/allowlist.json` wird `[]` (es gab nur diese zwei Einträge).
5. `packages/contract/src/types.ts` neu erzeugt mit `pnpm contract:types`.
6. `apps/api/src/__tests__/limits034a.test.ts`: die drei Zeilen der Längengrenzen-Tabelle für `createMeeting`
   entfallen (sie prüfen den Anfragekörper einer Operation, die der Vertrag nicht mehr kennt; der Validator fände
   kein Schema mehr).
7. Zwei Dienst-Tests, die Version und Umfang des Vertrags festschreiben, ziehen nach:
   `apps/api/src/__tests__/contract.test.ts` (Version 0.4.7) und `apps/api/src/__tests__/takt-019-contract.test.ts`
   (Version 0.4.7, 69 statt 71 Operationen, eine Zeile Verlauf im Kommentar). Sonst verweist nichts in `apps`,
   `packages` oder `scripts` auf die beiden `operationId`s oder die beiden Schemas (geprüft mit `grep -rnw`).

## Nicht-Ziele

- **Keine Änderung an Rechten:** `ROLE_PERMISSIONS` in `packages/domain` bleibt unverändert. Die
  `Permission`-Werte `admin.meetings.manage`, `admin.config.freeze` und `admin.override` bleiben im Vertrag; sie
  sind dort reine Bezeichner („deny by default“, bis eine Scheibe sie vergibt).
- **Bleibt im Vertrag:** `Meeting.clonedFromMeetingId`, `Meeting.configFrozenAt`, `Meeting.configHash` samt
  `dependentRequired`-Paar (optionale Felder eines bleibenden Schemas, Scheibe 040 füllt sie); `MeetingFormat`
  (von `Meeting` referenziert); die `Event.type`-Werte `MeetingCreated` (seit 025 projiziert, trägt den
  Seed-Jahrgang) und `ConfigFrozen` (geschlossenes Ereignisvokabular); Prosa zum Freeze (`ETagRequired`,
  R-ADM-03 in `Problem.ruleId` und an den Stammdaten-Schreiboperationen, Tag `admin`), weil sie die Regel der
  Scheibe 040 beschreibt.
- Keine Änderung an Kern, Dienst, Oberfläche, i18n, Skripten oder an Dokumenten außerhalb von
  `packages/contract` (Produktplan, Rechtekonzept, Spec 040 bleiben, wie sie sind).
- Keine Änderung an der Scheibe takt-061, die auf demselben Zweig liegt.
- Kein Deployment (`[skip netlify]`).

## Files allowed

- `docs/slices/takt-062-vertrag-040-vorab-entfernt.md`
- `packages/contract/openapi.yaml`
- `packages/contract/package.json`
- `packages/contract/CHANGELOG.md`
- `packages/contract/allowlist.json`
- `packages/contract/src/types.ts`
- `apps/api/src/__tests__/limits034a.test.ts`
- `apps/api/src/__tests__/contract.test.ts`
- `apps/api/src/__tests__/takt-019-contract.test.ts`

## Abnahme

1. Rot vorher: `pnpm gates` scheitert in Prüfung (d) des Vertragstors an den zwei abgelaufenen Einträgen.
2. Grün nachher: das Vertragstor meldet 0.4.7, die Allowlist ist leer, kein `operationId` und kein Schema verweist
   auf `createMeeting`, `freezeMeetingConfig`, `MeetingCreate` oder `ConfigFreeze`
   (`grep -rnw` über `apps`, `packages`, `scripts` ohne `node_modules` findet nur noch `CHANGELOG.md` und die
   Verlaufszeile im Kommentar von `takt-019-contract.test.ts`).
3. Das Operation-Coverage-Tor des Dienstes bleibt grün (jede verbleibende Operation ausgeübt, keine vorab erklärt).
4. `pnpm gates` grün auf dem Commit dieser Scheibe; der wörtliche Schluss steht im Bericht.

## Bericht

```
Slice: takt-062-vertrag-040-vorab-entfernt
Done: Vertrag 0.4.7: createMeeting (POST /meetings) und freezeMeetingConfig (POST /meetings/{meetingId}/config-freeze)
      entfernt, mit ihren nur dort genutzten Schemas MeetingCreate und ConfigFreeze; allowlist.json leer; CHANGELOG
      0.4.7; types.ts neu erzeugt; drei createMeeting-Zeilen aus limits034a entfernt; Version/Umfang in zwei
      Vertragstests nachgezogen (0.4.7, 69 Operationen). Rechte, Kern, Dienst, Oberfläche unverändert.
Kept: Meeting.clonedFromMeetingId/configFrozenAt/configHash, MeetingFormat, Permission-Werte admin.meetings.manage,
      admin.config.freeze, admin.override, Event.type MeetingCreated und ConfigFrozen, Freeze-Prosa (siehe Nicht-Ziele).
Evidence: pnpm gates auf 3fefd1d, Ausschnitt und Schluss wörtlich:
      packages/contract test: contract gate: packages/contract/openapi.yaml (info.version 0.4.7, 69 operations)
      packages/contract test:   ok    (a) info.version 0.4.7 = package.json version
      packages/contract test:   ok    (b) CHANGELOG.md has a section for 0.4.7
      packages/contract test:   ok    (c) openapi.yaml changed against merge base 42b16f8; version 0.4.6 -> 0.4.7
      packages/contract test:   ok    (d) allowlist.json well-formed, 0 pre-declared operation(s), none expired (today 2026-11-29)
      packages/contract test: contract gate: ok
      packages/domain test:       Tests  562 passed (562)
      apps/web test:       Tests  1162 passed (1162)
      apps/api test:       Tests  589 passed | 118 skipped (707)
      apps/api test: operation-coverage: 69 operations in the contract, 69 exercised by tests, 0 pre-declared in allowlist.json
      apps/api test: operation-coverage: ok — every operationId is exercised by a test or pre-declared in the allowlist.
      slice-scope: 9 file(s) outside "docs/slices/takt-061-nightly-gruen.md"'s "Files allowed" list:
        apps/api/src/__tests__/contract.test.ts
        apps/api/src/__tests__/limits034a.test.ts
        apps/api/src/__tests__/takt-019-contract.test.ts
        docs/slices/takt-062-vertrag-040-vorab-entfernt.md
        packages/contract/CHANGELOG.md
        packages/contract/allowlist.json
        packages/contract/openapi.yaml
        packages/contract/package.json
        packages/contract/src/types.ts
       ELIFECYCLE  Command failed with exit code 1.
      Ursache: der Zweig heißt claude/takt-061-nightly-gitleaks, slice-scope bindet daher an die Spec takt-061, deren
      Files allowed diese Scheibe nicht kennt. Keine Ursache in dieser Änderung; takt-061 bleibt laut Auftrag
      unberührt. Gegenprobe gegen die eigene Spec und die restlichen Gate-Schritte auf demselben Commit, wörtlich:
      node scripts/slice-scope.mjs --takt 062 --diff <die 9 Dateien von 3fefd1d>
      slice-scope: 9 changed file(s), all within "docs/slices/takt-062-vertrag-040-vorab-entfernt.md"'s "Files allowed" list (9 pattern(s)).
      Downgrade check: 33 spec(s) with a number 009-099, no unauthorised risk-class downgrade against docs/produktplan-beta.md.
      metrics-allowlist: 6 metrics, 1 report(s), all within the allowlist.
      plan-graph: ok.
      # pass 359
      # fail 0
      ✓ built in 651ms
      mark-test-run: wrote /home/user/wt/takt061/.claude/state/last-test-run (clean tree) at commit 3fefd1d, tree 2fdff58512fd…
Nachtrag (Orchestrator): aufgelöst durch Aufnahme der neun Dateien in die Files allowed von takt-061 (54449f7, gemeinsame
      PR, begründet in takt-061). pnpm gates auf 54449f7 grün (exit 0), wörtlich:
      packages/contract test: contract gate: ok
      packages/domain test:       Tests  562 passed (562)
      apps/web test:       Tests  1162 passed (1162)
      apps/api test:       Tests  589 passed | 118 skipped (707)
      apps/api test: operation-coverage: ok — every operationId is exercised by a test or pre-declared in the allowlist.
      slice-scope: 17 changed file(s), all within "docs/slices/takt-061-nightly-gruen.md"'s "Files allowed" list (20 pattern(s)).
      ✓ built in 786ms
      mark-test-run: wrote /home/user/wt/takt061/.claude/state/last-test-run (clean tree) at commit 54449f7, tree 2fdff58512fd…
      Review in frischem Kontext: kein Blocker, kein Major; zwei Minor (ADR-0015-Hinweis im CHANGELOG, dieser Nachweis)
      und ein Nit (040c/040d) im Nachgang erledigt.
Open: –
Touched: siehe Files allowed (9 Dateien, alle in 3fefd1d)
```
