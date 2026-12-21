# Open IAM Authentik Adapter

**Sprache:** [English](README.md)

## Was ist Open IAM Authentik Adapter?

Der Open IAM Authentik Adapter soll eine unabhängig veröffentlichbare
Bibliothek zur Provisionierung von Identitäten, Gruppen und Rollen in Authentik
über dessen dokumentierte REST-API werden. Open IAM bestimmt Sollzustand,
Freigaben, Übernahme und Verifikation; der Adapter soll den öffentlichen
Zielvertrag `ProvisioningTarget` implementieren, ohne eigene Runtime, eigene
Datenbank oder Änderungen am Open-IAM-Kern. Je Zielbindung werden eine
Authentik-Instanz und ein Brand adressiert; Anmeldung, MFA und Single Sign-on
bleiben Aufgabe von Authentik und sind nicht Gegenstand dieses Adapters.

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

## Warum Open IAM Authentik Adapter?

Der generische SCIM-2.0-Connector des Open-IAM-Kerns deckt bei Authentik
bereits Identitäten und Gruppen ab. Dieser Adapter soll die Erweiterung für
Rollen und Attribute über die dokumentierte REST-API liefern, ohne Flows,
Policies oder Provider zu verwalten. Eine Doppelbindung desselben Ziels für
dieselbe Objektart ist ausgeschlossen.

## Kerngedanke

Open IAM bleibt führend für Sollzustand, Freigaben und Lebenszyklus; der
Adapter setzt ausschließlich die freigegebene Zielvorgabe um. Verwaltete
Benutzer, Gruppen und Rollen werden über einen festen Schlüssel im JSON-Feld
`attributes` gekennzeichnet; die stabile Authentik-Benutzer-PK identifiziert
Konten, sodass Namensgleichheit allein nicht zur Übernahme fremder Konten führt.

## Was macht es vertrauenswürdig?

- **Prozess:** [`AGENTS.md`](AGENTS.md) (Hard Rules), [`harness/README.md`](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien); die technischen und architektonischen Sichten liegen in [`spec/specification.md`](spec/specification.md) und [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (Baseline-Integrität), `make environment-check` (Host-Werkzeuge), `make docs-check-host` (Doku-Referenzen) und `make gates` (Gesamtlauf); die Targets und ihre Voraussetzungen zeigt `make help`.
- **Auditierbarkeit:** Entscheidungen in `docs/plan/adr/`, Planung in `docs/plan/planning/`.
