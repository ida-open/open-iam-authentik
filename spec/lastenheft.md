# Lastenheft — Open IAM Authentik Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-18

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

Open IAM Authentik Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Provisionierung
von Identitäten, Gruppen und Rollen in Authentik. Open IAM bestimmt Sollzustand, Freigaben,
Übernahme und Verifikation. Der Adapter setzt ausschließlich die freigegebene Zielvorgabe um und
implementiert den öffentlichen Zielvertrag (`ProvisioningTarget`); keine eigene Runtime, keine
eigene Datenbank, keine Änderungen am Kern.

Der Adapter adressiert Authentik **als Provisionierungsziel** über die dokumentierte REST-API
(authentik API, Version gepinnt). Authentik kann in derselben Installation zusätzlich als
Identity Provider über den generischen OIDC-Adapter des Frameworks dienen; Anmeldung, MFA und
Single Sign-on sind Aufgabe Authentiks und **nicht** Gegenstand dieses Lastenhefts.

Bezugsgrundlage: <https://github.com/ida-open/open-iam> (SPEC-137, SPEC-138, SPEC-139, SPEC-140,
SPEC-141, SPEC-150, SPEC-156, ADR-0018; LH-FA-46 Bestandsaufnahme der Zielsysteme und verwaiste
Konten).

**Geltungsbereich im Ziel:**

- Eine Authentik-**Instanz** je Zielbindung; mehrere Brands einer Instanz werden je Zielbindung
  einzeln gebunden.
- Ein Authentik-Brand ist kein Open-IAM-Mandant. Die Mandanten der
  Open-IAM-Installation gehören zu deren Datenhaltung; welchen ein Auftrag meint, trägt der
  Aufruf.
- Physisches Löschen ist nicht vorgesehen.

## 2. Stakeholder

| Stakeholder                | Erwartung                               |
| -------------------------- | --------------------------------------- |
| Maintainer                 | Unabhängige Releases                    |
| IAM-Betreiber              | Sichere, überprüfbare Provisionierung   |
| Authentik-Administrator    | Delegierte Rechte und geschützte Konten |
| Sicherheitsverantwortliche | Keine unkontrollierte Rechtevergabe     |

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
  Zieltyp `authentik` verfügbar.
- **Boundary:** Given mehrere Zielbindungen auf verschiedene Authentik-Instanzen oder -Brands,
  when Aufträge ausgeführt werden, then bleiben Sitzungen und Bestände getrennt.
- **Negative:** Given inkompatible Authentik-API-Version, when die Bindung geprüft wird, then
  wird der Adapter nicht freigegeben.

**Out-of-Scope:** Kernänderungen; ein Authentik-IdP-Verbund über dieses Artefakt.

### LH-FA-02 — Betreiberbindung, Instanz und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte
technische Rechte. Die Zielbindung nennt Instanz-Adresse, Brand und technische Identität; die
technische Identität ist ein dedizierter Service-Benutzer mit einem API-Token mit
geringstmöglicher Scoperechte-Kombination (Benutzer-, Gruppen- und Rollenverwaltung); ein Token
mit unbegrenzten Rechten ist unzulässig.

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Bindung, when ein Auftrag ausgeführt wird, then wird nur die
  gebundene Authentik-Instanz und der gebundene Brand angesprochen.
- **Boundary:** Given ein Wechsel des Brand im Ziel, when derselbe Auftrag erneut läuft, then
  bleibt die Zuordnung über die stabile Kennung erhalten.
- **Negative:** Given ungültigen oder abgelaufenen Token, when ein Schreiben verlangt wird, then
  werden keine Änderungen durchgeführt.

**Out-of-Scope:** Verwaltung der Authentik-Administratoren; Flows, Stages, Policies und
Outposts als Zielobjekte.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Objektarten, Attribute und Zuordnungen werden vor Ausführung
abgelehnt.

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Benutzerabbildung, when `checkMapping` aufgerufen wird, then wird
  sie ohne Netzwerk geprüft.
- **Boundary:** Given ein Grenzfall, when der Vertrag ausgeführt wird, then bleiben fehlende
  optionale Felder unverändert.
- **Negative:** Given ein Schutzfall, when er erkannt wird, then erzeugen gesperrte Felder
  (Passwort, MFA-Geräte, Token, Felder aus LDAP-, OAuth- oder SAML-Quellen) Verstöße mit
  Feldpfad.

**Out-of-Scope:** beliebige API-Endpunkte; Flows- und Stage-Definitionen; Property Mappings;
Expression Policies.

### LH-FA-04 — Istzustand und Kontenidentifikation

**Beschreibung:** Konten werden eindeutig identifiziert; Namenswiederverwendung darf keine
fremden Konten übernehmen. Stabile Kennung ist die Authentik-Benutzer-PK; `username` und E-Mail
sind Abgleichsmerkmale, nicht Identität.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes Konto, when `readState` aufgerufen wird, then werden
  Kennungen, Zustand und Differenzen geliefert.
- **Boundary:** Given umbenanntes Konto (geänderter `username`), when der Vorab-Abgleich läuft,
  then wird es über die stabile Kennung erkannt.
- **Negative:** Given mehrdeutige Treffer im Vorab-Abgleich, when geschrieben werden soll, then
  findet kein Schreiben statt.

**Out-of-Scope:** automatische Übernahmeentscheidung.

### LH-FA-05 — Kontenanlage und Attributpflege

**Beschreibung:** Der Adapter legt Benutzer gemäß Auftrag an und setzt erlaubte Attribute (Name,
`username`, E-Mail, `is_active`, Typ, Gruppenzugehörigkeiten; bei Dienstkonten Typ `service_account`).

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Anlageauftrag, when `apply` ausgeführt wird, then entsteht
  genau das verlangte Konto im gebundenen Brand.
- **Boundary:** Given erneuter Auftrag für dasselbe Konto, when er erneut ausgeführt wird, then
  entsteht kein zweites Konto.
- **Negative:** Given fehlender Eigentumsnachweis, when ein fremdes Konto betroffen wäre, then
  verhindert der Adapter die Änderung.

**Out-of-Scope:** Passwortvergabe, MFA-Geräte, Token-Ausgabe, Änderung von Feldern aus LDAP-,
OAuth- oder SAML-Quellen; die technische Identität des Adapters richtet die
Einrichtung der Zielumgebung ein.

### LH-FA-06 — Aktivierung und Deaktivierung

**Beschreibung:** Der Adapter setzt den verlangten Kontenzustand über `is_active` um; der
Lebenszyklus (Eintritt, Sperre, Austritt) bleibt Sache von Open IAM.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes aktives Konto, when `DISABLED` verlangt wird, then wird es
  deaktiviert.
- **Boundary:** Given bereits deaktiviertes Konto, when derselbe Auftrag wiederholt wird, then
  erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Given geschütztes Konto, when es nicht auf der Positivliste geführt wird, then
  wird es nicht geändert.

**Out-of-Scope:** physisches Löschen; sofortige Beendigung bestehender Sitzungen und Token.

### LH-FA-07 — Gruppenzuordnungen

**Beschreibung:** Direkte Benutzerzuordnungen zu bestehenden freigegebenen Gruppen werden
abgeglichen (Groups-API, Mitgliederverwaltung).

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Gruppe, when eine Zuordnung verlangt wird, then wird die
  direkte Mitgliedschaft hergestellt.
- **Boundary:** Given nicht verwaltete Gruppen, when der Abgleich läuft, then bleiben sie
  unverändert.
- **Negative:** Given privilegierte oder nicht freigegebene Gruppe (etwa interne
  Administrationsgruppen), when sie betroffen wäre, then wird sie nicht verändert.

**Out-of-Scope:** Anlage und Pflege von Gruppen selbst, soweit nicht freigegeben; Ableitung
indirekter Rechte aus verschachtelten Gruppen.

### LH-FA-08 — Rollen-Zuweisung

**Beschreibung:** Dem Benutzer freigegebene Rollen werden über die Roles-API gesetzt (Rollen ab
unterstützter Authentik-Version; Zuweisung an Gruppen oder Benutzer, Gruppen-Prioritäten
beachten). Rollen und zugeordnete Objekte stehen in der Positivliste.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Rolle, when die Zuweisung verlangt wird, then erhält das
  Konto genau diese Rolle.
- **Boundary:** Given bereits konforme Zuweisung, when derselbe Auftrag wiederholt wird, then
  erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Given Rolle außerhalb der Positivliste oder fremdes Anwendungsobjekt, when sie
  verlangt wird, then wird der Auftrag abgewiesen.

**Out-of-Scope:** Anlegen und Ändern von Anwendungen, Providern, Rollendefinitionen und deren
Berechtigungen im Ziel; Policy-Bindings.

### LH-FA-09 — Bestandsaufnahme

**Beschreibung:** Konten und Gruppen im vereinbarten Geltungsbereich werden vollständig und ohne
Schreibzugriff aufgezählt; verwaiste Konten sind erkennbar.

**Akzeptanzkriterien:**

- **Happy Path:** Given mehrere Konten, when `listAccounts` aufgerufen wird, then werden alle
  Konten gemäß Seitenvertrag geliefert (Authentik-Paginierung).
- **Boundary:** Given leerer Bestand, when er aufgezählt wird, then wird er von einem Fehler
  unterschieden.
- **Negative:** Given abgeschnittenes Suchergebnis, when es erkannt wird, then wird es nicht als
  vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung von Flows, Stages, Policies, Outposts und Providern.

### LH-FA-10 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt respektiert die Freigabe und Sperren der ApplySession.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Auftrag, when ein Schreibschritt ansteht, then wird die
  Sitzung vor dem Schreiben geprüft.
- **Boundary:** Given STOP nach Teilerfolg, when die Sitzung unterbrochen wird, then werden keine
  weiteren Änderungen ausgeführt.
- **Negative:** Given unbekannter Ausgang, when er eintritt, then führt er nicht zu blindem
  Wiederholen.

**Out-of-Scope:** eigene Auftragswarteschlange.

### LH-FA-11 — Fehler und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte Konten, Gruppen und
Rollen bleiben unberührt. HTTP-Statuscodes und Authentik-Fehlermeldungen werden auf die
Fehlercodes des Vertrags abgebildet, ohne Secrets oder interne Angaben weiterzugeben.

**Akzeptanzkriterien:**

- **Happy Path:** Given HTTP-Fehler, when eine Antwort ausgewertet wird, then wird ein bereinigter
  Vertragsfehler geliefert.
- **Boundary:** Given Teilerfolg eines Auftrags, when er gemeldet wird, then wird er nicht als
  vollständiger Erfolg gemeldet.
- **Negative:** Given Timeout nach dem Schreiben, when es eintritt, then wird es als unbekannter
  Ausgang behandelt.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik.

### LH-FA-12 — Attribute und Ownership-Kennzeichnung

**Beschreibung:** Der Adapter kennzeichnet von Open IAM verwaltete Objekte über das
JSON-`attributes`-Feld (Benutzer, Gruppen, Rollen), damit der Eigentumsnachweis (LH-FA-05) und der
Bestandsabgleich ohne Annahmen über Namensräume funktionieren. Der Schlüssel ist fest, die Werte
stammen aus dem Auftrag.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes Objekt, when es angelegt wird, then trägt es die
  Eigentums-Merkmale.
- **Boundary:** Given Objekt ohne Merkmale mit gleichem Namen, when der Vorab-Abgleich läuft,
  then wird es als fremd behandelt.
- **Negative:** Given widersprüchliche oder fremde Merkmale, when sie gelesen werden, then führt
  das Schreiben nicht zur Übernahme.

**Out-of-Scope:** beliebige, vom Kunden frei konfigurierbare Zusatzattribute im Ziel; von
Authentik selbst verwaltete Attribute (etwa aus Sources) bleiben unberührt.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Sicherheit

**Anforderung:** TLS mit Hostprüfung; delegierte Rechte, keine globalen Admin-Zugangsdaten.

**Nachweis:** Negativtests für Zertifikat, fremde Gegenstelle und geschützte Objekte.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Bestände.

**Nachweis:** Grenztests; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Ziel-Port-Contract-Testkit (`open-iam-testing`) verwenden.

**Nachweis:** Alle anwendbaren TGT-CT-Fälle der Vertrags- und Isolationsfälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbare Authentik-Testinstanz mit synthetischen Konten; Anlage, Sperre,
Gruppen, Rollen und Wiederholung gegen die echte Instanz prüfen, analog
`make keycloak-e2e-embedded`.

**Nachweis:** E2E-Lauf gegen gepinntes Authentik-Container-Image.

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Rechte, API-Versionen, Grenzen und Wiederanlauf dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-QA-07 — Redaction und Bedrohungsregister

**Anforderung:** Kein Secret, Token oder interne Fehlermeldung des Ziels in Logs, Audit oder
Berichten; Eintrag im Bedrohungsregister der Provisionierungsziele mit den Risiken von
API-Tokens, Brand-Grenzen und Attribut-Spoofing.

**Nachweis:** Log- und Auditprüfung; Register-Sicht.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung.

**Nachweis:** Abhängigkeitsprüfung.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen; Authentik-Testimage separat betreiben.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten und Testimages.

### LH-RB-03 — Schnittstelle

**Anforderung:** Dokumentierte Authentik-REST-API als Kandidat; Authentisierung der technischen
Identität mit API-Token über den Service-Benutzer; Zugangsdaten ausschließlich über den
Secret-Port, nie aus Quelltext oder Repository.

**Nachweis:** API-Vertrag und unterstützte Authentik-Version vor Freigabe bestätigen.

### LH-RB-04 — Rechte im Ziel

**Anforderung:** Die technische Identität erhält nur minimale Scoperechte für Benutzer-, Gruppen-
und Rollenverwaltung; die Positivliste für Rollen, Gruppen und Konten ist Bestandteil der
Zielbindung.

**Nachweis:** Prüfung der Scoperechte gegen die Positivliste; Negativtest mit überhöhten
Rechten.

### LH-RB-05 — Abgrenzung SCIM

**Anforderung:** Nutzt die Komposition den SCIM-2.0-Connector des Kern-Repos gegen Authentik
(SCIM-Interface einer Application), deckt dieser Identitäten und Gruppen ab. Dieser Adapter ist
die Erweiterung für Rollen und Attribute; beide Zielbindungen dürfen dasselbe Ziel nicht
gleichzeitig für dieselbe Objektart führen.

**Nachweis:** Doppelbindung im Test abgewiesen.

## 5. Globale Out-of-Scope-Punkte

Anmeldung, MFA und Single Sign-on in Authentik (IdP-Rolle; der generische OIDC-Adapter des
Frameworks prüft nur Token), Passwortvergabe, Verwaltung von Flows, Stages, Policies, Outposts,
Anwendungen, Providern und Sources, Brand-Verwaltung, Auditing auf Authentik-Seite,
Benutzeroberflächen, physisches Löschen, Quelladapter.

## 6. Glossar

- **Authentik:** Open-Source Identity Provider mit Benutzern, Gruppen und Rollen.
- **ProvisioningTarget:** Öffentlicher Driven Port von Open IAM.
- **Brand:** Authentik-Verwaltungseinheit für Kontext und Darstellung (Multi-Brand); kein
  Open-IAM-Mandant.
- **Rolle:** Authentik-Rolle, gebunden an Gruppen oder Anwendungen.
- **attributes:** JSON-Feld an Benutzern, Gruppen und Rollen für freie Merkmale.
- **API-Token:** Token eines Service-Benutzers mit gescopeten Berechtigungen.
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Zuordnungen.

## 7. Historie

<!--
Ab Status `Accepted` ist jede Änderung an diesem Dokument eine Vertragsänderung;
sie entsteht nur aus einem Change Request. Fußabdruck pro angenommenem CR:
Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis".
-->
