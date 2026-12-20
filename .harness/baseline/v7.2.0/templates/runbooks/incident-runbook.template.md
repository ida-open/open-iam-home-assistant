# Runbook — <Incident-Typ>

> **Template-Hinweis.** Vorlage für ein Incident-Runbook: eine Person, nachts,
> ohne den Autor zu kennen. Kopiere nach `<pfad>` — den Ort legt
> `harness/conventions.md` fest —, ersetze alle `<Platzhalter>` und lösche diesen
> Block. Regeln und Herleitung: Baseline-Regelwerk
> `modul-16-produktiver-betrieb.md` §Rollback-vs-Fix-Forward-Regeln und
> §Injection-Symptome und Telemetrie-Zuordnung (Mindesttelemetrie). Ein Runbook
> beschreibt **Entscheidungen unter Unsicherheit, mit Triggern**; sagt es nur
> „Service neu starten", ist es keines. Die Zeilen unten sind Muster: Ein Repo
> nennt, was bei ihm gilt.

**Gilt für:** <Incident-Typ, z. B. „Agent verändert produktive Daten falsch">

## Erste 15 Minuten

Wer wählt in dieser Zeit eine der drei Antwortoptionen — Rollback, Fix-Forward,
Datenkorrektur: <Rolle>.

1. <Schreibzugriff des betroffenen Agenten stoppen.>
2. <Trace des letzten Agentenlaufs sichern.>
3. <Betroffene Kennungen und Tool-Calls identifizieren.>
4. Entscheiden — nach der Tabelle unten, nicht nach Gefühl.
5. <Incident-Notiz mit Belegen anlegen.>

## Entscheidung — bedingte Regeln

Die Antwort steht **vor** dem Incident fest; wer sie im Incident wählt, wählt
unter Stress die teuerste Option.

| Wenn | dann | Voraussetzung |
|---|---|---|
| <Migration ist rückwärtskompatibel und der Rollback-Pfad ist getestet> | Rollback | <Beleg des Rollback-Tests> |
| <Fix ist klein, getestet, Rollback scheidet aus> | Fix-Forward | <Test-Abdeckung des Fix> |
| <Fehlerhafte Daten sind erzeugt, das Original liegt vor> | Datenkorrektur | <Original im Backup, Wiederherstellung geprobt> |

## Rollback ist falsch, wenn

- <eine nicht rückwärtskompatible Migration bereits produktiv lief,>
- <fehlerhafte Daten bereits an Folgesysteme verteilt wurden,>
- <der Rollback-Pfad nicht selbst getestet ist.>

## Mindesttelemetrie

Ohne mindestens eine dieser Spuren bleibt die Erkennung Glücksache:

- <Eingabe-Log mit Redaction,>
- <Tool-Call-Audit-Log,>
- <Output-vs-Eingabe-Konsistenzmarker.>

Ergänzend, falls das Repo sie führt: <Cache-Miss-Spike,
Tool-Allowlist-Reject-Zähler.>
