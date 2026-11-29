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

(folgt nach dem Lauf von `pnpm gates` auf dem Commit dieser Scheibe)
