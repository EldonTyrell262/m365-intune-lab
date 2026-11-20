# 2. Windows-11-Gerät einbinden

## Ziel

`client01` ist in Entra ID eingebunden und in Intune registriert, sodass Richtlinien auf das Gerät wirken.

## Voraussetzungen

- Windows-11-VM unter Hyper-V als Generation 2, mit aktiviertem virtuellem TPM und Secure Boot. Beides wird für Funktionen wie BitLocker und die Gerätekonformität gebraucht.
- Ein Testbenutzer mit Intune-Lizenz (siehe [01](01-tenant-und-lizenzen.md)).
- Die Automatische Registrierung in Intune für den Benutzerkreis ist im Admin-Center aktiviert (MDM-Benutzerbereich). Die genaue Stelle im Portal hier dokumentieren.

## Ablauf

1. Auf `client01` unter **Einstellungen → Konten → Auf Arbeits- oder Schulkonto zugreifen** das Gerät mit dem Testkonto in Entra ID einbinden.
2. Im Intune-Admin-Center unter **Geräte** prüfen, ob `client01` erscheint.
3. Gerätenamen, Betriebssystemversion und Verwaltungsstatus notieren.

## Prüfen

| Prüfung | Erwartung | Ergebnis |
| --- | --- | --- |
| Gerät in Entra ID sichtbar | ja | _eintragen_ |
| Gerät in Intune sichtbar | ja | _eintragen_ |
| Besitzer und Verwaltungsstatus | Testbenutzer, verwaltet | _eintragen_ |

## Optional: Windows Autopilot

Autopilot automatisiert die Einrichtung neuer Geräte. Für das Lab ist es ein Zusatz, wenn Zeit bleibt. Was dafür nötig ist und wie weit der Test mit einer VM geht, hier festhalten, sobald es ausprobiert wurde.

## Notizen

_Hier eigene Beobachtungen, Probleme und Lösungen festhalten._
