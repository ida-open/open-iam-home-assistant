# Lastenheft — Open IAM Home Assistant Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-20

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md`.
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung.
-->

## 1. Zweck und Geltungsbereich

Open IAM Home Assistant Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Provisionierung
von Benutzerkonten und Gruppenzuordnungen in Home Assistant. Open IAM bestimmt Sollzustand, Freigaben,
Übernahme und Verifikation. Der Adapter setzt ausschließlich die freigegebene Zielvorgabe um und
implementiert den öffentlichen Zielvertrag (`ProvisioningTarget`); keine eigene Runtime, keine
eigene Datenbank, keine Änderungen am Kern.

Der Adapter adressiert Home Assistant **als Provisionierungsziel** über die WebSocket-API
(`/api/websocket`, interne Befehle `config/auth/*`, Version gepinnt). Home Assistant kann in
derselben Installation zusätzlich als OIDC-Relying-Party über den generischen OIDC-Adapter des
Frameworks angebunden sein; Anmeldung, MFA und Single Sign-on sind Aufgabe des Identity Providers
(z. B. Keycloak, Authentik, Zitadel) und **nicht** Gegenstand dieses Lastenhefts.

Bezugsgrundlage: <https://github.com/ida-open/open-iam> (SPEC-137, SPEC-138, SPEC-139, SPEC-140,
SPEC-141, SPEC-150, SPEC-156, ADR-0018; LH-FA-46 Bestandsaufnahme der Zielsysteme und verwaiste
Konten).

**Geltungsbereich im Ziel:**

- Eine Home-Assistant-**Instanz** je Zielbindung.
- Eine Home-Assistant-Instanz ist kein Open-IAM-Mandant. Die Mandanten der Open-IAM-Installation
  gehören zu deren Datenhaltung; welchen ein Auftrag meint, trägt der Aufruf.
- Physisches Löschen ist nicht vorgesehen. Konten werden deaktiviert oder als verwaist gemeldet.

## 2. Stakeholder

| Stakeholder                  | Erwartung                               |
| ---------------------------- | --------------------------------------- |
| Maintainer                   | Unabhängige Releases                    |
| IAM-Betreiber                | Sichere, überprüfbare Provisionierung   |
| Home-Assistant-Administrator | Delegierte Rechte und geschützte Konten |
| Sicherheitsverantwortliche   | Keine unkontrollierte Rechtevergabe     |
| Bewohner / Endbenutzer       | Funktionierender Zugang ohne Ausfall    |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `LH-FA-<NN>`. Jede Anforderung trägt drei
Pfade — Happy · Boundary · Negative — plus Out-of-Scope. Eine Anforderung,
deren Bedarf ersatzlos entfällt, wird nicht gelöscht, sondern trägt den
Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben.
-->

### LH-FA-01 — Einbindung als Provisionierungsziel

**Beschreibung:** Der Adapter implementiert den öffentlichen Zielvertrag ohne Änderungen am Kern.

**Akzeptanzkriterien:**

- **Happy Path:** Given kompatible Komposition, when ein Ziel registriert wird, then ist der
  Zieltyp `home-assistant` verfügbar.
- **Boundary:** Given mehrere Zielbindungen auf verschiedene Home-Assistant-Instanzen, when
  Aufträge ausgeführt werden, then bleiben WebSocket-Verbindungen und Bestände getrennt.
- **Negative:** Given inkompatible Home-Assistant-Version oder unverfügbare `config/auth/*`-Befehle,
  when die Bindung geprüft wird, then wird der Adapter nicht freigegeben.

**Out-of-Scope:** Kernänderungen; ein OIDC-/SSO-Verbund über dieses Artefakt.

### LH-FA-02 — Betreiberbindung, Instanz und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte
technische Rechte. Die Zielbindung nennt Instanz-Adresse (WebSocket-Endpunkt) und technische
Identität. Die technische Identität ist ein dedizierter Home-Assistant-Benutzer mit
Administrator-Rolle und einem Langzeit-Token; ein совместно genutzter menschlicher
Admin-Account ist unzulässig. Zugangsdaten ausschließlich über den Secret-Port, nie aus
Quelltext oder Repository.

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Bindung, when ein Auftrag ausgeführt wird, then wird nur die
  gebundene Home-Assistant-Instanz angesprochen.
- **Boundary:** Given ein Wechsel der Instanz-Adresse im Ziel, when derselbe Auftrag erneut läuft,
  then bleibt die Zuordnung über die stabile Kennung erhalten.
- **Negative:** Given ungültigen, abgelaufenen oder widerrufenen Token, when ein Schreiben verlangt
  wird, then werden keine Änderungen durchgeführt; die WebSocket-Verbindung wird nicht
  wiederverwendet.

**Out-of-Scope:** Verwaltung der Home-Assistant-Administratoren; Einrichtung der Instanz, Add-ons
und Integrationen.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Objektarten, Attribute und Zuordnungen werden vor Ausführung
abgelehnt. Abbildbare Felder sind ausschließlich Anzeigename (`name`), Benutzergruppe
(`group_ids`, Systemgruppen Administratoren / Benutzer), Aktiv-Zustand (`is_active`) und das
Kennzeichen `local_only` (Zugriff nur aus dem lokalen Netz).

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Benutzerabbildung, when `checkMapping` aufgerufen wird, then wird
  sie ohne Netzwerk geprüft.
- **Boundary:** Given ein Grenzfall, when der Vertrag ausgeführt wird, then bleiben fehlende
  optionale Felder unverändert.
- **Negative:** Given ein Schutzfall, when er erkannt wird, then erzeugen gesperrte Felder
  (Passwort, MFA-Geräte, Langzeit-Tokens, Person-Verknüpfung, Dashboard-Ansichten) Verstöße mit
  Feldpfad.

**Out-of-Scope:** beliebige WebSocket-Befehle; Konfiguration von Integrationen, Szenen,
Automatisierungen und Dashboards.

### LH-FA-04 — Istzustand und Kontenidentifikation

**Beschreibung:** Konten werden eindeutig identifiziert; Namenswiederverwendung darf keine fremden
Konten übernehmen. Stabile Kennung ist die Home-Assistant-`user_id` (UUID); der Anzeigename ist
Abgleichsmerkmal, nicht Identität (Home Assistant lokale Konten haben keinen separaten
Benutzernamen).

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes Konto, when `readState` aufgerufen wird, then werden Kennungen,
  Zustand und Differenzen geliefert.
- **Boundary:** Given umbenanntes Konto (geänderter Anzeigename), when der Vorab-Abgleich läuft,
  then wird es über die stabile Kennung erkannt.
- **Negative:** Given mehrdeutige Treffer im Vorab-Abgleich, when geschrieben werden soll, then
  findet kein Schreiben statt.

**Out-of-Scope:** automatische Übernahmeentscheidung.

### LH-FA-05 — Kontenanlage und Attributpflege

**Beschreibung:** Der Adapter legt Benutzer gemäß Auftrag als Schattenkonto an (`config/auth/create`
mit `name`, optional `group_ids` und optional `local_only`) und setzt erlaubte Attribute. Der
Befehl nimmt kein Passwort an: das Schattenkonto erhält keine lokalen Anmeldeinformationen, eine
lokale Anmeldung ist damit konstruktiv unmöglich; die Anmeldung erfolgt regulär über den Identity
Provider.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Anlageauftrag, when `apply` ausgeführt wird, then entsteht
  genau das verlangte Konto in der gebundenen Instanz.
- **Boundary:** Given erneuter Auftrag für dasselbe Konto, when er erneut ausgeführt wird, then
  entsteht kein zweites Konto.
- **Negative:** Given fehlender Eigentumsnachweis, when ein fremdes Konto betroffen wäre, then
  verhindert der Adapter die Änderung.

**Out-of-Scope:** Vergabe lokaler Anmeldeinformationen (über `config/auth/create` nicht möglich),
Passwortvergabe, MFA-Geräteverwaltung, Ausgabe von
Langzeit-Tokens, Person-Verknüpfungen; die technische Identität des Adapters richtet die
Einrichtung der Zielumgebung ein.

### LH-FA-06 — Aktivierung und Deaktivierung

**Beschreibung:** Der Adapter setzt den verlangten Kontenzustand über `config/auth/update` um
(Feld `is_active`). Das Ziel widerruft bei Deaktivierung serverseitig sämtliche Refresh-Tokens des
Kontos, einschließlich der Langzeit-Tokens, und schließt deren WebSocket-Verbindungen; der
Lebenszyklus (Eintritt, Sperre, Austritt) bleibt Sache von Open IAM.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes aktives Konto, when `DISABLED` verlangt wird, then wird es
  deaktiviert.
- **Boundary:** Given bereits deaktiviertes Konto, when derselbe Auftrag wiederholt wird, then
  erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Given das letzte aktive Administratorkonto der Instanz, when es deaktiviert werden
  soll, then wird der Auftrag abgewiesen. Given ein Owner-Konto oder ein systemerstelltes Konto,
  when es geändert oder deaktiviert werden soll, then weist das Ziel serverseitig ab
  (`cannot_deactivate_owner`, `cannot_delete_owner`, `cannot_modify_system_generated`), und der
  Adapter bildet die Ablehnung als Vertragsfehler ab, ohne sie als Erfolg zu melden.

**Out-of-Scope:** physisches Löschen; Wiederanmeldung des Kontos ohne neuen Auftrag; Übernahme
serverseitiger Owner-Sonderrechte in die Adapterlogik.

### LH-FA-07 — Gruppenzuordnungen

**Beschreibung:** Direkte Benutzerzuordnungen zu bestehenden freigegebenen Systemgruppen werden
abgeglichen. Home Assistant kennt nur die Systemgruppen *Administratoren* und *Benutzer*; ein
feingranulares Berechtigungsmodell existiert nicht und wird nicht simuliert.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Systemgruppe, when eine Zuordnung verlangt wird, then wird die
  direkte Mitgliedschaft hergestellt.
- **Boundary:** Given nicht verwaltete Konten, when der Abgleich läuft, then bleiben sie
  unverändert.
- **Negative:** Given eine Erweiterung der Gruppenzuordnung auf nicht freigegebene Gruppen oder
  die Zuweisung von Administratorrechten ohne Freigabe, when sie verlangt wird, then wird der
  Auftrag abgewiesen.

**Out-of-Scope:** Anlage und Pflege eigener Gruppen; Verschachtelung; Rechteableitung aus
Dashboards oder Bereichen (Areas/Zonen).

### LH-FA-08 — Bestandsaufnahme

**Beschreibung:** Konten im vereinbarten Geltungsbereich werden vollständig und ohne Schreibzugriff
aufgezählt (`config/auth/list`); verwaiste Konten sind erkennbar.

**Akzeptanzkriterien:**

- **Happy Path:** Given mehrere Konten, when `listAccounts` aufgerufen wird, then werden alle Konten
  gemäß Seitenvertrag geliefert.
- **Boundary:** Given leerer Bestand, when er aufgezählt wird, then wird er von einem Fehler
  unterschieden.
- **Negative:** Given ein infolge versagter Verbindung unvollständiges Suchergebnis, when es erkannt
  wird, then wird es nicht als vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung von Geräten, Entitäten, Integrationen, Dashboards und Tokens
anderer Benutzer.

### LH-FA-09 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt respektiert die Freigabe und Sperren der ApplySession.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Auftrag, when ein Schreibschritt ansteht, then wird die
  Sitzung vor dem Schreiben geprüft.
- **Boundary:** Given STOP nach Teilerfolg, when die Sitzung unterbrochen wird, then werden keine
  weiteren Änderungen ausgeführt.
- **Negative:** Given unbekannter Ausgang (etwa Verbindungsabbruch nach dem Senden), when er
  eintritt, then führt er nicht zu blindem Wiederholen; der Zustand wird vor erneutem Schreiben
  neu gelesen.

**Out-of-Scope:** eigene Auftragswarteschlange.

### LH-FA-10 — Fehler und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte Konten und Gruppen bleiben
unberührt. WebSocket-Fehlercodes und Home-Assistant-Fehlermeldungen werden auf die Fehlercodes des
Vertrags abgebildet, ohne Secrets oder interne Angaben weiterzugeben. Das letzte verbleibende
Administratorkonto und die technische Identität des Adapters sind geschützte Konten.

**Akzeptanzkriterien:**

- **Happy Path:** Given WebSocket-Fehler, when eine Antwort ausgewertet wird, then wird ein
  bereinigter Vertragsfehler geliefert.
- **Boundary:** Given Teilerfolg eines Auftrags, when er gemeldet wird, then wird er nicht als
  vollständiger Erfolg gemeldet.
- **Negative:** Given Timeout nach dem Schreiben, when es eintritt, then wird es als unbekannter
  Ausgang behandelt.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik.

### LH-FA-11 — Ownership und Fremdheitserkennung

**Beschreibung:** Da Home Assistant kein freies Attribut- oder Metadatenfeld an Benutzern bietet,
führt der Adapter die Eigentumsmerkmale (verwaltete `user_id`s) ausschließlich in der
Open-IAM-Datenhaltung. Namensgleichheit begründet keine Übernahme; maßgeblich ist allein die in
Open IAM geführte stabile Kennung.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes Konto, when es angelegt wird, then ist seine Kennung in der
  Open-IAM-Zuordnung registriert.
- **Boundary:** Given ein Konto gleichen Namens ohne geführte Kennung, when der Vorab-Abgleich
  läuft, then wird es als fremd behandelt.
- **Negative:** Given eine widersprüchliche oder fehlende Zuordnung, when geschrieben werden soll,
  then führt das Schreiben nicht zur Übernahme.

**Out-of-Scope:** Ablage von Metadaten im Ziel; Heuristiken über Namensräume.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Sicherheit

**Anforderung:** TLS (WSS) mit Hostprüfung; delegierte Rechte, keine globalen
Admin-Zugangsdaten im Repository.

**Nachweis:** Negativtests für Zertifikat, fremde Gegenstelle und geschützte Objekte.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten WebSocket-Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Bestände; Ratenlimits der Zielinstanz
respektieren.

**Nachweis:** Grenztests; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Ziel-Port-Contract-Testkit (`open-iam-testing`) verwenden.

**Nachweis:** Alle anwendbaren TGT-CT-Fälle der Vertrags- und Isolationsfälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbare Home-Assistant-Testinstanz mit synthetischen Konten; Anlage,
Sperre, Gruppen und Wiederholung gegen die echte Instanz prüfen, analog `make keycloak-e2e-embedded`.
Der Lauf weist den serverseitigen Widerruf aller Refresh- und Langzeit-Tokens bei Deaktivierung
nach.

**Nachweis:** E2E-Lauf gegen gepinntes Home-Assistant-Container-Image (Home Assistant Container).

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Rechte, unterstützte Home-Assistant-Version, WebSocket-Befehle, Grenzen
und Wiederanlauf dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-QA-07 — Redaction und Bedrohungsregister

**Anforderung:** Kein Secret, Token oder interne Fehlermeldung des Ziels in Logs, Audit oder
Berichten; Eintrag im Bedrohungsregister der Provisionierungsziele mit den Risiken von
Langzeit-Tokens, WebSocket-Zugang und fehlender Ziel-Metadaten (Ownership nur modellseitig).

**Nachweis:** Log- und Auditprüfung; Register-Sicht.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung.

**Nachweis:** Abhängigkeitsprüfung.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen; Home-Assistant-Testimage separat
betreiben.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten und Testimages.

### LH-RB-03 — Schnittstelle

**Anforderung:** Dokumentierte Home-Assistant-WebSocket-API (`/api/websocket`, Befehle
`config/auth/create|update|delete|list`) als Kandidat; Anlage ohne Passwortparameter
(`name`, `group_ids`, `local_only`), Zustand über `is_active`; Authentisierung der technischen
Identität mit einem Langzeit-Token; Zugangsdaten ausschließlich über den Secret-Port. Die
Befehls- und Versionsbasis vor Freigabe gegen eine reale Instanz bestätigen.

**Nachweis:** API-Vertrag und unterstützte Home-Assistant-Version vor Freigabe bestätigen.

### LH-RB-04 — Rechte im Ziel

**Anforderung:** Die technische Identität erhält nur die für `config/auth/*` benötigten Rechte
(Administrator-Rolle); die Positivliste für Konten und Gruppen ist Bestandteil der Zielbindung.
Eine Vergabe von Administratorrechten an Endbenutzer nur über ausdrückliche Freigabe.

**Nachweis:** Prüfung der wirksamen Rechte gegen die Positivliste; Negativtest mit überhöhten
Rechten.

### LH-RB-05 — Abgrenzung OIDC-Anbindung

**Anforderung:** Nutzt die Komposition einen OIDC-Connector (hass-oidc-auth, hass-openid) gegen
dieselbe Instanz, obliegt die Anmeldung dem Identity Provider. Dieser Adapter verwaltet nur lokale
Schattenkonten und Gruppen; beide Wege dürfen dasselbe Konto nicht widersprüchlich führen.
Automatisch beim OIDC-Login erzeugte Konten sind kein Eigentum des Adapters.

**Nachweis:** Doppelführung im Test abgewiesen; Auto-Anlage im Ziel beim E2E-Lauf dokumentiert.

## 5. Globale Out-of-Scope-Punkte

Anmeldung, MFA und Single Sign-on (IdP-Rolle; obliegt dem Identity Provider), Passwortvergabe an
Menschen, Provisionierung von Langzeit-Tokens und MFA-Geräten, Verwaltung von Personen-Profilen,
Dashboards, Geräten, Entitäten, Integrationen, Add-ons, Szenen und Automatisierungen, feingranulare
Berechtigungen (existieren in Home Assistant nicht), Auditing auf Home-Assistant-Seite,
Benutzeroberflächen, physisches Löschen, Quelladapter.

## 6. Glossar

- **Home Assistant:** Open-Source-Plattform für Heimautomatisierung mit lokalem
  Benutzermanagement.
- **ProvisioningTarget:** Öffentlicher Driven Port von Open IAM.
- **user_id:** Stabile UUID eines Home-Assistant-Benutzerkontos.
- **Systemgruppe:** In Home Assistant fest verdrahtete Gruppe (Administratoren oder Benutzer).
- **Schattenkonto:** Lokales Home-Assistant-Konto, dessen Anmeldung über den Identity Provider
  läuft und das der Adapter nur verwaltet.
- **Langzeit-Token:** In Home Assistant pro Benutzer erzeugter API-Token (ein Refresh-Token mit
langer Laufzeit); nicht provisionierbar, bei Deaktivierung des Kontos serverseitig ungültig.
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Zuordnungen.

## 7. Historie

<!--
Ab Status `Accepted` ist jede Änderung an diesem Dokument eine Vertragsänderung;
sie entsteht nur aus einem Change Request. Fußabdruck pro angenommenem CR:
Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis“.
-->