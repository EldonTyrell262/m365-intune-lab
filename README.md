# M365-Intune-Lab: Geräteverwaltung mit Intune und Entra ID

Ein Lernprojekt, in dem ich in einem Microsoft-365-Testtenant einen Windows-11-Arbeitsplatz einbinde, über Intune verwalte und mit Richtlinien absichere. Es dient zugleich als praktische Vorbereitung auf die Prüfung **MD-102 (Microsoft 365 Certified: Endpoint Administrator Associate)**.

## Was dieses Projekt zeigen soll

- Einbinden eines Windows-11-Geräts in Entra ID und Intune
- Konformitätsrichtlinien (Gerätekonformität) und Konfigurationsprofile
- Conditional Access mit Multi-Faktor-Authentifizierung, abhängig vom Gerätezustand
- Nachvollziehbare Dokumentation jeder Einstellung: Ziel, Umsetzung, Test, Ergebnis
- Standardisierung der Gerätekonfiguration als Grundlage einer MDM-Strategie

## Warum? Der rote Faden

Das ganze Labor beantwortet eine einzige Frage, die jede IT-Abteilung täglich beantworten muss:

> **„Darf diese Person von diesem Gerät aus jetzt auf unsere Daten zugreifen?“**

Früher hieß die Antwort: Wer im Gebäude am Firmen-PC sitzt, darf rein. Heute wird mobil, von zu Hause und mit verschiedenen Geräten gearbeitet. Deshalb wird nach dem Prinzip **Zero Trust** jede Anfrage in vier Stufen geprüft – nichts wird automatisch vertraut.

Bild dafür: der Einlass in ein Museumsdepot. Der Pförtner prüft den Ausweis, ob der Werkzeugkoffer registriert ist, ob der Koffer in Ordnung ist – und entscheidet dann.

| Frage | Bild | Technik | Schritt im Labor |
| --- | --- | --- | --- |
| 1. Wer bist du? | Dienstausweis | Anmeldung mit Kennwort und MFA, geprüft von **Entra ID** | [01](docs/01-tenant-und-lizenzen.md) Tenant, Benutzer, Gruppen |
| 2. Ist das Gerät bekannt? | Werkzeugkoffer registriert | Gerät in **Intune** registriert | [02](docs/02-geraet-einbinden.md) Gerät einbinden |
| 3. Ist das Gerät sicher? | Koffer verschlossen, nichts Verbotenes drin | **Gerätekonformität**: BitLocker, Virenschutz, Firewall, aktuelles System | [03](docs/03-konformitaet-und-konfiguration.md) Konformität |
| 4. Darf der Zugriff erfolgen? | Pförtner entscheidet anhand von 1–3 | **Conditional Access** erlaubt oder sperrt Mail, Teams, SharePoint | [04](docs/04-conditional-access.md) Conditional Access und MFA |

```mermaid
flowchart TD
    A[Person meldet sich an] --> B{1. Wer bist du?<br/>Entra ID: Kennwort und MFA}
    B -->|ja| C{2. Ist das Gerät bekannt?<br/>Intune: registriert}
    C -->|ja| D{3. Ist das Gerät sicher?<br/>Konformität}
    D -->|ja| E{4. Zugriff erlauben?<br/>Conditional Access}
    E -->|ja| F[Mail, Teams, SharePoint]
    B -->|nein| X[Zugriff verweigert]
    C -->|nein| X
    D -->|nein| X
    E -->|nein| X
```

Jede Stufe baut auf der vorherigen auf: Eine Regel „nur sichere Geräte dürfen an die Mails“ (Stufe 4) ist nur so gut wie die Prüfung, ob ein Gerät sicher ist (Stufe 3) – und die setzt voraus, dass das Gerät überhaupt bekannt ist (Stufe 2).

Die übrigen Teile ergänzen dieses Bild: Domäne und Gruppenrichtlinien ([06](docs/06-domaene-und-gpo-softwareverteilung.md)) sind der klassische Weg zum selben Ziel, PXE ([07](docs/07-pxe-wds-windows-pe.md)) bringt neue Geräte überhaupt erst in einen definierten Zustand.

## Umgebung

| Baustein | Beschreibung |
| --- | --- |
| Tenant | Microsoft-365-Testtenant mit Intune und Entra ID (Art und Laufzeit: siehe [docs/01-tenant-und-lizenzen.md](docs/01-tenant-und-lizenzen.md)) |
| Geräte | `client01`, Windows-11-VM unter Hyper-V, Mitglied der Domäne `lab.local`, derselbe Client wie im Projekt [xdr-homelab](https://github.com/EldonTyrell262/xdr-homelab); `client02`, Windows 11 Pro, nur in Entra ID eingebunden (cloud-only) |
| Benutzer | Zwei bis drei Testkonten und eine Testgruppe |
| Lokale Domäne | `DC01` (Windows Server 2025, AD DS, DNS, DHCP, WDS) mit Domäne `lab.local`; `client01` ist Mitglied (seit 12.12.2026) |

## Arbeitsweise

Jeder Schritt wird nicht nur nach Anleitung umgesetzt, sondern auf mehreren Ebenen untersucht: Grundweg, Varianten, bewusst kaputt machen und reparieren, unter die Haube schauen (Logs, Registry, Befehle), Gegenprobe mit der klassischen Lösung (AD/GPO), Prüfungsbezug MD-102 und eine kurze „Gesprächsstory“. Die Vorlage dafür steht in [docs/vorlage-einstellung.md](docs/vorlage-einstellung.md).

## Bezug zu typischen Anforderungen (IT-Support und IT-Sicherheit)

Das Labor ist an Anforderungen ausgerichtet, wie sie in Stellen für 1st/2nd Level Support und IT-Sicherheit in Forschungseinrichtungen und im öffentlichen Dienst üblich sind.

| Anforderung | Umsetzung im Labor | Stand |
| --- | --- | --- |
| Geräteverwaltung mit Intune und Entra ID | Windows-11-Gerät `client02` eingebunden und registriert ([02](docs/02-geraet-einbinden.md)) | erledigt |
| Gerätekonformität, Conditional Access, MFA | Konformitätsrichtlinie erstellt und am Gerät ausgewertet ([03](docs/03-konformitaet-und-konfiguration.md)); Conditional Access mit MFA folgt | teilweise |
| Hybride Identität (AD + Entra ID) | Entra Connect mit Password-Hash-Synchronisation, Hybrid-Join von `client01` aus `lab.local` | geplant |
| Mobilgeräte (iOS, Android) | iPhone als persönliches Gerät (BYOD) über das Unternehmensportal; Android Enterprise in der Theorie | geplant |
| Endpoint-Sicherheit, XDR | Microsoft Defender for Business (in Business Premium enthalten) im Vergleich zu Wazuh/Sophos aus [xdr-homelab](https://github.com/EldonTyrell262/xdr-homelab) | geplant |
| Microsoft-365-Administration | Postfach-Ordnerrechte per PowerShell (`Add-MailboxFolderPermission`), Gruppen und Freigaben | geplant |
| Windows-11-Bereitstellung | PXE mit WDS und Windows PE, Softwareverteilung per GPO ([06](docs/06-domaene-und-gpo-softwareverteilung.md), [07](docs/07-pxe-wds-windows-pe.md)) | erledigt |
| Ticketsystem, Sicherheitsvorfälle | Zammad: VM `zammad01` und Integrationsskript vorbereitet; automatische Tickets aus Wazuh-Alarmen noch nicht getestet ([xdr-homelab](https://github.com/EldonTyrell262/xdr-homelab)) | in Arbeit |
| Automatisierung (PowerShell, Bash) | Bereitstellungs- und Prüfskripte in beiden Laboren | laufend |
| Netzwerk (VLANs, Client-Netze) | Labornetz mit NAT, Fehlersuche bei VLAN- und VPN-Problemen; VLAN-Segmentierung mit Firewall-VM geplant | teilweise |

## Stand und Zeitplan

Gestartet am 29.11.2026 mit Schritt 1 (Testtenant). Schwerpunkt der Umsetzung ist Januar bis März 2027. Stand dieser Tabelle: 23.12.2026.

| Zeitraum | Ziel | Status |
| --- | --- | --- |
| 29.11.2026 | Schritt 1: Testtenant anlegen (Microsoft 365 Business Premium, Testversion 30 Tage), Admin- und Notfallkonto, Testkonten, Gruppe `Lab-Benutzer`, Lizenzen | erledigt (29.11.) |
| 12./13.12.2026 | Lokale Domäne `lab.local`, Softwareverteilung per GPO, PXE mit DHCP, WDS und Windows PE, Image von Hand aufgespielt ([06](docs/06-domaene-und-gpo-softwareverteilung.md), [07](docs/07-pxe-wds-windows-pe.md)) | erledigt (13.12.) |
| 16.12.2026 | Schritt 2: neue VM `client02` (Windows 11 Pro, cloud-only) in Entra ID einbinden und in Intune registrieren, mit Spielwiese ([02](docs/02-geraet-einbinden.md)) | eingebunden und registriert (16.12.); Experimente offen |
| 19./20.12.2026 | Schritt 3: Konformitätsrichtlinie `CP-Win-Basis` erstellt und ausgewertet ([03](docs/03-konformitaet-und-konfiguration.md)) | Runden 1 und 2 erledigt; weitere Experimente offen |
| offen | Conditional Access und MFA (Schritt 5); Entra Connect und Hybrid-Join `client01`; iPhone als BYOD; Defender for Business an `client02` | geplant, im neuen Testtenant |
| 28.12.2026 | Ende der Testversion (gekündigt); Fortsetzung mit einem neuen Testtenant, Konfiguration vorher dokumentieren | Hinweis |
| Januar 2027 | Neuer Testtenant; Schritte 2–3 dort wiederholen (Geräteeinbindung, Konformitätsrichtlinie) | geplant |
| Februar 2027 | Schritte 4–5: Konfigurationsprofil, Conditional Access mit MFA (erst Berichtsmodus, dann aktiv) | geplant |
| März 2027 | Schritt 6: Fazit; MD-102-Lernpfad abschließen und Prüfungstermin planen | geplant |

## Inhalt

| Dokument | Thema |
| --- | --- |
| [docs/01-tenant-und-lizenzen.md](docs/01-tenant-und-lizenzen.md) | Testtenant, Lizenzen, Grundeinrichtung |
| [docs/02-geraet-einbinden.md](docs/02-geraet-einbinden.md) | Windows 11 in Entra ID und Intune registrieren |
| [docs/03-konformitaet-und-konfiguration.md](docs/03-konformitaet-und-konfiguration.md) | Konformitätsrichtlinie und Konfigurationsprofil |
| [docs/04-conditional-access.md](docs/04-conditional-access.md) | Conditional Access und MFA |
| [docs/05-md-102-lernnotizen.md](docs/05-md-102-lernnotizen.md) | Lernstand zur Prüfung MD-102 |
| [docs/06-domaene-und-gpo-softwareverteilung.md](docs/06-domaene-und-gpo-softwareverteilung.md) | Domäne lab.local, Softwareverteilung per Gruppenrichtlinie |
| [docs/07-pxe-wds-windows-pe.md](docs/07-pxe-wds-windows-pe.md) | Netzwerk-Boot mit DHCP, WDS und Windows PE |
| [docs/vorlage-einstellung.md](docs/vorlage-einstellung.md) | Vorlage zur Dokumentation einer einzelnen Einstellung |

## Fortschritt

- [x] 1. Testtenant einrichten und Testkonten anlegen ([docs/01-tenant-und-lizenzen.md](docs/01-tenant-und-lizenzen.md))
- [x] 2. Windows-11-Client in Entra ID einbinden und in Intune registrieren ([docs/02-geraet-einbinden.md](docs/02-geraet-einbinden.md))
- [x] 3. Konformitätsrichtlinie erstellen und testen ([docs/03-konformitaet-und-konfiguration.md](docs/03-konformitaet-und-konfiguration.md)) – Vertiefung (BitLocker durchsetzen) offen
- [ ] 4. Konfigurationsprofil erstellen und testen
- [ ] 5. Conditional-Access-Regel mit MFA im Berichtsmodus testen, dann aktivieren
- [ ] 6. Fazit und offene Punkte

### Geplante Erweiterungen (2027)

Orientiert an typischen Stellenprofilen für Client-Administration (Windows/Android, MECM und Intune):

- [ ] 7. Softwareverteilung mit Intune: Win32-App paketieren und verteilen, Treiber- und Update-Ringe
- [ ] 8. Microsoft Configuration Manager (MECM/SCCM) im Hyper-V-Labor: Testinstallation, Softwareverteilung, Co-Management mit Intune
  - [ ] 8a. Betriebssystembereitstellung per **PXE**: Verteilungspunkt mit PXE, DHCP-Optionen, Windows PE, Tasksequenz; neue Gen-2-VM per Netzwerk-Boot mit Windows 11 betanken – Vorstufe mit WDS umgesetzt ([docs/07](docs/07-pxe-wds-windows-pe.md))
  - [ ] 8b. Vergleich mit **Windows Autopilot** (Bereitstellung über die Cloud statt PXE)
- [ ] 9. Android Enterprise in Intune: Testgerät registrieren, Konfigurations- und Compliance-Profile
- [ ] 10. Gruppenrichtlinien (GPO) und Intune-Konfigurationsprofile vergleichen und dokumentieren – GPO-Seite begonnen ([docs/06](docs/06-domaene-und-gpo-softwareverteilung.md))
- [ ] 11. Abschluss mit der Zertifizierung MD-102 (Endpoint Administrator)
- [ ] 12. Rollen und Rechte nach Least Privilege: RBAC in Entra ID und Intune, Privileged Identity Management (benötigt Entra ID P2 – ggf. eigene Testversion)
- [ ] 13. Zertifikatsdienste (AD CS) im Hyper-V-Labor: interne CA, Zertifikatvorlagen, Verteilung per GPO bzw. Intune
- [ ] 14. Zero-Trust-Grundsätze im Lab zusammenführen: Identität (MFA/Conditional Access), Gerät (Compliance), Rechte (PIM), Erkennung (EDR, siehe [xdr-homelab](https://github.com/EldonTyrell262/xdr-homelab))

## Grenzen dieses Labs

Das Lab bildet Windows 11 und eine kleine lokale Domäne ab. **macOS, Android und iOS** lassen sich in einer Hyper-V-Umgebung nicht sinnvoll nachbilden und sind hier nicht enthalten. Alle Ergebnisse stammen aus einem Testtenant und nicht aus einer Produktivumgebung.

## Sicherheitshinweis

Es gehören keine Zugangsdaten, Tenant-IDs, echten Domänennamen oder Screenshots mit persönlichen Daten in dieses Repository. Screenshots vor dem Hochladen prüfen und bei Bedarf schwärzen.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
