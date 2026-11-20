# M365-Intune-Lab: Geräteverwaltung mit Intune und Entra ID

Ein Lernprojekt, in dem ich in einem Microsoft-365-Testtenant einen Windows-11-Arbeitsplatz einbinde, über Intune verwalte und mit Richtlinien absichere. Es dient zugleich als praktische Vorbereitung auf die Prüfung **MD-102 (Microsoft 365 Certified: Endpoint Administrator Associate)**.

## Was dieses Projekt zeigen soll

- Einbinden eines Windows-11-Geräts in Entra ID und Intune
- Konformitätsrichtlinien (Gerätekonformität) und Konfigurationsprofile
- Conditional Access mit Multi-Faktor-Authentifizierung, abhängig vom Gerätezustand
- Nachvollziehbare Dokumentation jeder Einstellung: Ziel, Umsetzung, Test, Ergebnis
- Standardisierung der Gerätekonfiguration als Grundlage einer MDM-Strategie

## Umgebung

| Baustein | Beschreibung |
| --- | --- |
| Tenant | Microsoft-365-Testtenant mit Intune und Entra ID (Art und Laufzeit: siehe [docs/01-tenant-und-lizenzen.md](docs/01-tenant-und-lizenzen.md)) |
| Gerät | `client01`, Windows-11-VM unter Hyper-V, derselbe Client wie im Projekt [xdr-homelab](https://github.com/EldonTyrell262/xdr-homelab) |
| Benutzer | Zwei bis drei Testkonten und eine Testgruppe |

## Inhalt

| Dokument | Thema |
| --- | --- |
| [docs/01-tenant-und-lizenzen.md](docs/01-tenant-und-lizenzen.md) | Testtenant, Lizenzen, Grundeinrichtung |
| [docs/02-geraet-einbinden.md](docs/02-geraet-einbinden.md) | Windows 11 in Entra ID und Intune registrieren |
| [docs/03-konformitaet-und-konfiguration.md](docs/03-konformitaet-und-konfiguration.md) | Konformitätsrichtlinie und Konfigurationsprofil |
| [docs/04-conditional-access.md](docs/04-conditional-access.md) | Conditional Access und MFA |
| [docs/05-md-102-lernnotizen.md](docs/05-md-102-lernnotizen.md) | Lernstand zur Prüfung MD-102 |
| [docs/vorlage-einstellung.md](docs/vorlage-einstellung.md) | Vorlage zur Dokumentation einer einzelnen Einstellung |

## Fortschritt

- [ ] 1. Testtenant einrichten und Testkonten anlegen
- [ ] 2. Windows-11-Client in Entra ID einbinden und in Intune registrieren
- [ ] 3. Konformitätsrichtlinie erstellen und testen
- [ ] 4. Konfigurationsprofil erstellen und testen
- [ ] 5. Conditional-Access-Regel mit MFA im Berichtsmodus testen, dann aktivieren
- [ ] 6. Fazit und offene Punkte

## Grenzen dieses Labs

Das Lab bildet Windows 11 ab. **macOS, Android und iOS** lassen sich in einer Hyper-V-Umgebung nicht sinnvoll nachbilden und sind hier nicht enthalten. Alle Ergebnisse stammen aus einem Testtenant und nicht aus einer Produktivumgebung.

## Sicherheitshinweis

Es gehören keine Zugangsdaten, Tenant-IDs, echten Domänennamen oder Screenshots mit persönlichen Daten in dieses Repository. Screenshots vor dem Hochladen prüfen und bei Bedarf schwärzen.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
