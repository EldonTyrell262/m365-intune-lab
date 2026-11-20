# 3. Konformitätsrichtlinie und Konfigurationsprofil

## Ziel

Zwei Dinge unterscheiden und zeigen:

- **Konformitätsrichtlinie:** legt fest, wann ein Gerät als „konform“ gilt (Bewertung des Zustands).
- **Konfigurationsprofil:** stellt Einstellungen auf dem Gerät ein (Durchsetzung).

## Konformitätsrichtlinie für Windows

Vorschlag für den Anfang, jeweils mit Begründung zu dokumentieren:

| Einstellung | Zweck | Status |
| --- | --- | --- |
| BitLocker-Verschlüsselung erforderlich | Schutz bei Diebstahl | offen |
| Secure Boot erforderlich | Schutz vor manipuliertem Start | offen |
| Microsoft Defender Antischadsoftware aktiv | Basisschutz | offen |
| Mindest-Betriebssystemversion | Gerät nicht veraltet | offen |

Die Richtlinie der Gruppe `Lab-Benutzer` zuweisen. Das Ergebnis im Gerätestatus prüfen: konform oder nicht konform, und warum.

## Test: Gerät absichtlich nicht konform machen

1. Eine Einstellung bewusst verletzen, zum Beispiel BitLocker nicht aktivieren.
2. Beobachten, wie schnell Intune das Gerät als nicht konform meldet.
3. Einstellung beheben und beobachten, wann das Gerät wieder als konform gilt.

Dieser Test ist die Grundlage für die Regel in [04](04-conditional-access.md).

## Konfigurationsprofil

Ein einfaches Profil, das sichtbar etwas auf `client01` verändert, zum Beispiel:

- Bildschirmsperre nach einer festgelegten Zeit
- Eine Startseite im Browser oder eine ähnliche harmlose Einstellung

Pro Profil dokumentieren, wie es zugewiesen wurde und wie der Erfolg auf dem Gerät geprüft wurde.

## Dokumentation je Einstellung

Für jede Einstellung die Vorlage [vorlage-einstellung.md](vorlage-einstellung.md) verwenden.

## Notizen

_Hier eigene Beobachtungen, Probleme und Lösungen festhalten._
