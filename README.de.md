# Open IAM Home Assistant Adapter

**Sprache:** [English](README.md)

## Was ist Open IAM Home Assistant Adapter?

Der Open IAM Home Assistant Adapter soll eine unabhängig veröffentlichbare
Bibliothek zur Provisionierung von Benutzerkonten und Gruppenzuordnungen in
Home Assistant über dessen WebSocket-API (`/api/websocket`) werden. Open IAM
bestimmt Sollzustand, Freigaben, Übernahme und Verifikation; der Adapter soll
den öffentlichen Zielvertrag `ProvisioningTarget` implementieren, ohne eigene
Runtime, eigene Datenbank oder Änderungen am Open-IAM-Kern. Anmeldung, MFA und
Single Sign-on bleiben Aufgabe des Identity Providers und sind nicht Gegenstand
dieses Adapters.

## Was kann ich heute tun?

Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.

Aktueller Stand: Das Lastenheft ist als Draft vorhanden; Adapter-Code,
ausgefüllte Technik- und Architektursichten sowie ADRs fehlen noch. Vorhanden
sind die Harness-Kommandos:

- `make help` listet die vorhandenen Make-Targets.
- `make baseline-verify` prüft die vendored Baseline `v7.2.0` netzlos auf
  Integrität und Vollständigkeit.
- `make environment-check` prüft die deklarierten Host-Werkzeuge gegen
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` prüft Doku-Referenzen, sobald `d-check` durch
  `make dcheck-fetch` bereitgestellt wurde.

## Warum Open IAM Home Assistant Adapter?

Home Assistant kann über einen OIDC-Connector an einen Identity Provider
angebunden werden; diese Anbindung übernimmt die Anmeldung, nicht die
kontrollierte Verwaltung lokaler Schattenkonten. Dieser Adapter soll genau
diese Lücke schließen: Benutzerkonten und die freigegebenen Systemgruppen
*Administratoren* und *Benutzer* provisionieren, ohne ein feingranulares
Berechtigungsmodell zu simulieren. Automatisch beim OIDC-Login erzeugte Konten
gelten nicht als Eigentum des Adapters.

## Kerngedanke

Open IAM bleibt führend für Sollzustand, Freigaben und Lebenszyklus; der
Adapter setzt ausschließlich die freigegebene Zielvorgabe um. Die
Eigentumszuordnung über die stabile Home-Assistant-`user_id` liegt
ausschließlich in Open IAM — Namensgleichheit allein führt nicht zur Übernahme
fremder Konten.

## Was macht es vertrauenswürdig?

- **Prozess:** [`AGENTS.md`](AGENTS.md) (Hard Rules), [`harness/README.md`](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien); die technischen und architektonischen Sichten liegen in [`spec/specification.md`](spec/specification.md) und [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (Baseline-Integrität), `make environment-check` (Host-Werkzeuge), `make docs-check-host` (Doku-Referenzen) und `make gates` (Gesamtlauf); die Targets und ihre Voraussetzungen zeigt `make help`.
- **Auditierbarkeit:** Entscheidungen in `docs/plan/adr/`, Planung in `docs/plan/planning/`.
