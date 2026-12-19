# 4. Conditional Access und MFA

> **Welche Frage beantwortet dieser Schritt?** Stufe 4 des [roten Fadens](../README.md#warum-der-rote-faden): *Darf der Zugriff erfolgen?* – Hier fließen Identität (MFA) und Gerätezustand (Konformität) zu einer Entscheidung zusammen.

## Ziel

Der Zugriff auf Microsoft-365-Dienste hängt von Bedingungen ab: Der Benutzer muss sich per MFA ausweisen, und das Gerät soll konform sein.

## Wichtig vor dem Start

- **Notfallkonto ausnehmen:** Das in [01](01-tenant-und-lizenzen.md) angelegte Notfallkonto von der Regel ausnehmen. Sonst kann man sich bei einem Fehler selbst aussperren.
- **Sicherheitsstandards:** Sind im Tenant die Sicherheitsstandards von Entra ID aktiv, schließen sie sich mit eigenen Conditional-Access-Regeln aus. Prüfen und notieren, was im Testtenant gilt.
- **Erst Berichtsmodus:** Neue Regeln zuerst im Berichtsmodus laufen lassen und die Anmeldeprotokolle auswerten, dann aktivieren.

## Regel 1: MFA für Testbenutzer

| Feld | Vorschlag |
| --- | --- |
| Benutzer | Gruppe `Lab-Benutzer`, Notfallkonto ausgenommen |
| Zielressourcen | Alle Cloud-Apps oder nur Microsoft 365 (Entscheidung begründen) |
| Zugriffssteuerung | Multi-Faktor-Authentifizierung erforderlich |
| Status | zuerst Nur Bericht, dann Ein |

## Regel 2: Konformes Gerät erforderlich

| Feld | Vorschlag |
| --- | --- |
| Benutzer | Gruppe `Lab-Benutzer`, Notfallkonto ausgenommen |
| Zielressourcen | Microsoft 365 |
| Zugriffssteuerung | Gerät muss als konform markiert sein |
| Status | zuerst Nur Bericht, dann Ein |

## Tests

| Szenario | Erwartung | Ergebnis |
| --- | --- | --- |
| Anmeldung am konformen `client01` | Zugriff, MFA wird abgefragt | _eintragen_ |
| Anmeldung am Gerät, das absichtlich nicht konform gemacht wurde | Zugriff wird verweigert | _eintragen_ |
| Anmeldeprotokoll prüfen | Regel und Entscheidung nachvollziehbar | _eintragen_ |

## Notizen

_Hier eigene Beobachtungen, Probleme und Lösungen festhalten._
