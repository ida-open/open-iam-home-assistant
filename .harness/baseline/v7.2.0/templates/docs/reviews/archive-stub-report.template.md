# <Überschrift des Reports, unverändert>

> **Template-Hinweis.** Vorlage für den gekürzten Stub, der beim Archivieren an
> der Stelle eines Review-Reports liegen bleibt (`docs/reviews/<datei>.md`) —
> **nur dann**, wenn nach dem Lauf noch ein Verweis auf diese Datei bleibt, aus
> einer Datei, die selbst nicht archiviert wird: ein verbleibender Slice, eine
> ADR, ein anderer Report. Ohne bleibenden Verweis legt die Operation keinen Stub
> an; der Report liegt dann nur im Archiv. Kopiere, ersetze Platzhalter, lösche
> diesen Block. Für Slice und Welle-Plan gelten `archive-stub-slice.template.md`
> und `archive-stub-wave.template.md`.

Regeln dieses Artefakts: Baseline-Regelwerk `modul-06-roadmap.md`
§Wellen-Closure-Prozedur (Modul 6), Schritt 4. **Der Stub trägt keine
Abschnittsüberschriften** — daran ist die Kürzung form-prüfbar. Was an einem
Abschnittsanker des Reports hing, ist damit nicht erreichbar: Ein Verweis mit
Anker (`#…`) auf einen Abschnitt des Reports bricht, auch wenn die Datei da ist.
Die Zitier-Form des Stubs ist die der Slice-Vorlage: Kennung, nicht Adresse.

<!-- BEDIENHINWEIS — keine Norm; faellt beim Kopieren weg (README.md
§Verwendung, Schritt 5) und darf deshalb nichts Tragendes halten.

Der Stub traegt drei Dinge und sonst nichts: Ueberschrift, Archiv-Zeiger und
Zustand. Befunde, Verdikt und Eingangs-Kontext gehen ins Archiv. In einem Repo
ohne Wellen heisst das Archiv `done/slice-<Kennung>-archive.zip`.
-->

> **ARCHIVIERT** — Volltext:
> `unzip -p done/<wave-id>/archive.zip docs/reviews/<datei>.md`

**Slice:** <slice-Kennung>
**Archiviert mit:** <wave-id> · **Geschlossen:** <JJJJ-MM-TT>
