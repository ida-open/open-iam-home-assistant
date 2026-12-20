# Freigabe-Checkliste — <Welle oder Release>

> **Template-Hinweis.** Vorlage für die Produktionsfreigabe-Checkliste. Kopiere
> nach `<pfad>` — den Ort legt `harness/conventions.md` fest —, ersetze alle
> `<Platzhalter>` und lösche diesen Block. Regeln und Herleitung:
> Baseline-Regelwerk `modul-16-produktiver-betrieb.md` §Produktionsfreigabe-Checkliste.
> Ein Item ohne ausgefüllten **Beleg** ist nicht abgehakt, auch wenn es
> inhaltlich erfüllt wäre; die Beleg-Pflicht ist der Schutz gegen Bürokratie.
> Die Zeilen unten sind Muster: Ein Repo nennt je Phase, was bei ihm trägt.

**Freigabe für:** <Welle oder Release> · **Eintrag:** <Pfad der Closure-Notiz>

## Pflicht-Items — mindestens ein Item pro Phase, je mit Beleg

### Spec / Architektur

- [ ] <Alle abgeschlossenen Slices tragen ihre `LH-*`-Bezüge.>
      **Beleg:** <z. B. Pfad oder Befehl, der sie über `done/` zählt>
- [ ] <Jede Accepted-ADR ist referenziert oder superseded.>
      **Beleg:** <z. B. Befehl oder Lauf-Link>

### Planung

- [ ] <Jeder Carveout ist permanent gekennzeichnet oder hat Folge-Slice und Trigger.>
      **Beleg:** <Befehl oder Lauf-Link>

### Agenten

- [ ] <`AGENTS.md` beschreibt nur existierende Konventionen.>
      **Beleg:** <z. B. Lauf des Doku-Konsistenz-Agenten>

### Qualität

- [ ] <`make gates` ist grün auf frischem Klon **und** im CI mit identischem Image-Hash.>
      **Beleg:** <zwei Lauf-Links: Klon-Lauf, CI-Lauf>
- [ ] <Das Replay-Manifest hat mindestens drei Fälle, alle grün.>
      **Beleg:** <Link zum Manifest und zur Ausgabe>

### Betrieb

- [ ] <Ein Runbook für den wahrscheinlichsten Incident-Typ existiert, mit
      Entscheidungs-Triggern statt „Service neu starten".>
      **Beleg:** <Pfad zur Runbook-Datei>
- [ ] <Das Trace-Fixture dieser Welle ist archiviert.>
      **Beleg:** <Endpunkt oder Pfad zur JSONL-Datei>

## Incident-Klausel und Incident-Bereitschaft

**Incident-Klausel:** <Bedingung, unter der diese Freigabe bei einem Incident
automatisch entfällt.>

- [ ] <Das Bereitschafts-Dokument legt fest, wer in den ersten 15 Minuten welche der
      drei Optionen wählt: Rollback · Fix-Forward · Datenkorrektur.>
      **Beleg:** <Link zum Bereitschafts-Dokument>

## Bewusst NICHT in dieser Freigabe

<!-- Was nicht gefragt wird, steht hier — sonst wandert es schleichend in die
Pflicht. Je Punkt: wohin es delegiert ist. -->

- <Punkt> — <delegiert an … / geregelt in ADR-<NNNN>>
