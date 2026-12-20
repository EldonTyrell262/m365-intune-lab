# 2. Windows-11-Gerät einbinden

> **Welche Frage beantwortet dieser Schritt?** Stufe 2 des [roten Fadens](../README.md#warum-der-rote-faden): *Ist das Gerät bekannt?* – Nur ein in Intune registriertes Gerät kann später bewertet und gesteuert werden.

## Ziel

Ein Windows-11-Gerät ist in Entra ID eingebunden und in Intune registriert, sodass Richtlinien auf das Gerät wirken. Dabei sollen die Wege, Voraussetzungen und typischen Fehler der Geräteeinbindung verstanden werden – nicht nur der eine Klickweg.

## Entscheidung: neues Gerät `client02` statt `client01`

`client01` ist seit dem 12.12.2026 Mitglied der lokalen Domäne `lab.local` (siehe [06](06-domaene-und-gpo-softwareverteilung.md)). Ein reiner **Entra-Join** ist nur bei Geräten ohne AD-Domänenmitgliedschaft möglich; für `client01` wäre ein **Hybrid-Join** mit Entra Connect nötig – ein eigenes, späteres Teilprojekt.

Deshalb wird für Schritt 2 eine neue VM `client02` (Windows 11 Pro) angelegt und **cloud-only** in Entra ID eingebunden. `client01` bleibt in der Domäne für den Vergleich GPO ↔ Intune.

| Gerät | Jointyp | Verwaltung |
| --- | --- | --- |
| `client01` | AD-Domäne `lab.local` | Gruppenrichtlinien |
| `client02` | Microsoft Entra joined | Intune (MDM) |

## Voraussetzungen

- Windows 11 **Pro** oder höher (Home kann keinem Entra-Mandanten beitreten).
- Gen-2-VM mit vTPM und Secure Boot (für BitLocker und Gerätekonformität).
- Testbenutzer mit Lizenz (Business Premium enthält Intune Plan 1 und Entra ID P1), Mitglied der Gruppe `Lab-Benutzer`.
- **Entra Admin Center** → Identität → Geräte → Übersicht → Geräteeinstellungen: „Benutzer können Geräte mit Microsoft Entra ID verknüpfen“ = Alle bzw. Ausgewählt (`Lab-Benutzer`).
- **Intune Admin Center** → Geräte → Registrierung → Windows → Automatische Registrierung: MDM-Benutzerbereich = Einige → `Lab-Benutzer`; MAM-Benutzerbereich = Keine.

## Ausgangswerte im Portal (16.12.2026)

**Entra Admin Center** → Entra ID → Geräte → Geräteeinstellungen:

| Einstellung | Wert | Bemerkung |
| --- | --- | --- |
| Benutzer können Geräte mit Microsoft Entra verknüpfen | Alle | Experiment später: „Keine“ bzw. „Ausgewählt“ ohne den Testbenutzer |
| Benutzer können ihre Geräte bei Microsoft Entra registrieren | Alle (ausgegraut) | wird über Intune gesteuert |
| MFA zum Registrieren oder Beitreten erforderlich | Nein | Microsoft empfiehlt, MFA stattdessen per Conditional Access zu verlangen (→ Schritt 5) |
| Maximale Anzahl von Geräten pro Benutzer | 50 | Experiment: auf 1 setzen, zweites Gerät einbinden |
| Rolle „Globaler Administrator“ als lokaler Administrator beim Entra-Beitritt (Vorschau) | Ja | erklärt die SIDs in `net localgroup Administratoren` |

**Intune Admin Center** → Geräte → Registrierung → Windows → Automatische Registrierung:

| Einstellung | Vorher | Nachher |
| --- | --- | --- |
| MDM-Benutzerbereich | Einige, **keine Gruppe ausgewählt** | Einige → `Lab-Benutzer` (1 Gruppe) |
| MDM-Registrierung beim Hinzufügen eines Arbeits- oder Schulkontos deaktivieren | Nein | Nein (relevant für das BYOD-Experiment) |
| WIP-Benutzerbereich (früher MAM) | Keine | Keine; WIP wird nicht mehr weiterentwickelt |

Beobachtung: „Einige“ ohne ausgewählte Gruppe wirkt wie „Keine“ – niemand fällt in den MDM-Bereich. Ein Gerät wäre zwar in Entra ID eingebunden, aber nicht automatisch in Intune registriert worden. Vor dem Einbinden immer prüfen, ob die Zielgruppe tatsächlich ausgewählt ist.

## VM anlegen (Host, PowerShell als Administrator)

```powershell
$vm   = "client02"
$pfad = "D:\Hyper-V"
$iso  = "D:\ISO\Windows11\<Windows-11-ISO>.iso"

New-VM -Name $vm -Generation 2 -MemoryStartupBytes 4GB -Path $pfad `
  -NewVHDPath "$pfad\$vm\$vm.vhdx" -NewVHDSizeBytes 64GB -SwitchName "LabSwitch"
Set-VMProcessor -VMName $vm -Count 2
Set-VMMemory -VMName $vm -DynamicMemoryEnabled $false
Set-VMKeyProtector -VMName $vm -NewLocalKeyProtector
Enable-VMTPM -VMName $vm
Add-VMDvdDrive -VMName $vm -Path $iso
Set-VMFirmware -VMName $vm -FirstBootDevice (Get-VMDvdDrive -VMName $vm)
Set-VM -Name $vm -AutomaticCheckpointsEnabled $false
Start-VM -Name $vm
```

Beobachtung (16.12.2026): Nach `Enable-VMTPM` lässt sich die Secure-Boot-Vorlage nicht mehr ändern („Die ID-Eigenschaft der Vorlage für sicheres Starten konnte nach der Initialisierung des virtuellen TPMs nicht geändert werden“). Das vTPM ist an die Startkonfiguration gebunden. Bei Gen-2-VMs ist `MicrosoftWindows` ohnehin die Standardvorlage – prüfen mit `Get-VMFirmware client02 | Select SecureBoot, SecureBootTemplate`.

## Grundweg: Einbinden in der Ersteinrichtung (OOBE)

1. Region und Tastatur wählen, dann **„Für Arbeit oder Schule einrichten“**.
2. Mit `test.user2@<tenant>.onmicrosoft.com` anmelden.
3. Die Ersteinrichtung bindet das Gerät in Entra ID ein und registriert es automatisch in Intune.

## Prüfen

| Prüfung | Erwartung | Ergebnis (16.12.2026, 2. Durchlauf) |
| --- | --- | --- |
| `dsregcmd /status` auf `client02` | `AzureAdJoined : YES`, `DomainJoined : NO`, `MdmUrl` zeigt auf Intune | erfüllt: `MdmUrl`, `MdmTouUrl` und `MdmComplianceUrl` gesetzt; `TpmProtected : YES`, `DeviceAuthStatus : SUCCESS` |
| Gerät in Entra ID sichtbar | Jointyp „Microsoft Entra joined“ | erfüllt: 1 Gerät, Besitzer test user2, MDM und Verwaltung „Microsoft Intune“, Konform „Ja“, registriert 22:01 |
| Gerät in Intune sichtbar (Geräte → Windows) | Besitzer `test.user2`, verwaltet durch Intune | erfüllt: `CLIENT02`, verwaltet von Intune, Eigentum „Unternehmen“, Compliance „Konform“ (noch ohne Richtlinie!), letzter Check-in 22:05 |
| Lokale Administratoren (`net localgroup Administratoren`) | Einbindender Benutzer + Entra-Rollen als SIDs | _eintragen_ |

## Spielwiese: Experimente

Vor jedem Experiment einen Prüfpunkt anlegen: `Checkpoint-VM -Name client02 -SnapshotName "<Name>"`.

### Kaputt machen

| Experiment | Erwartung | Beobachtung | Erklärung |
| --- | --- | --- | --- |
| Einbinden mit einem lizenzierten Benutzer, der **nicht** in `Lab-Benutzer` ist | Gerät in Entra, aber nicht in Intune (außerhalb MDM-Benutzerbereich) | | |
| MDM-Benutzerbereich auf **Keine** stellen, dann einbinden | Entra-Join gelingt, keine MDM-Registrierung | | |
| Entra-Join im Portal auf **Keine** stellen | Fehlermeldung in der OOBE bzw. in den Einstellungen | | |
| Geräte-Registrierungsbeschränkung: max. 1 Gerät pro Benutzer, zweites Gerät einbinden | Registrierung wird abgelehnt | | |
| Einbinden mit dem Admin-Konto | Admin wird Besitzer und lokaler Administrator – warum unerwünscht? | | |
| (ungeplant) MDM-Benutzerbereich „Einige“, aber keine Gruppe ausgewählt | Keine Intune-Registrierung | 1. Durchlauf (Beitritt ca. 21:34): `AzureAdJoined : YES`, aber `MdmUrl` **leer** – in Entra eingebunden, nicht in Intune. Die Gruppe wurde erst um ca. 21:47 gesetzt. Nach Zurücksetzen auf den Prüfpunkt „OOBE vor Einbindung“ und erneutem Beitritt (ca. 22:01): `MdmUrl` gesetzt | „Einige“ braucht mindestens eine Gruppe; ohne Gruppe ist niemand im MDM-Bereich. Die Einbindung in Entra und die Registrierung in Intune sind zwei getrennte Vorgänge |
| (ungeplant) Windows-Hello-PIN in der Ersteinrichtung | PIN wird eingerichtet | „Ihre PIN konnte nicht eingerichtet werden“, Fehlercode `0x80090010` (NTE_PERM, Zugriff verweigert durch den Kryptografieanbieter); „Vorerst überspringen“, Anmeldung per Kennwort; `NgcSet : NO` | offen – `Get-Tpm` am 19.12. unauffällig (Present/Ready/Enabled `True`, LockedOut `False`), das vTPM scheidet als direkte Ursache also eher aus. Nächster Versuch: PIN jetzt mit Intune-Registrierung über Einstellungen → Konten → Anmeldeoptionen einrichten; Ereignisanzeige → Microsoft → Windows → HelloForBusiness prüfen |
| (Beobachtung) erneuter Beitritt nach Zurücksetzen der VM | neue Geräte-ID | **dieselbe DeviceId** wie beim 1. Beitritt, aber neues Gerätezertifikat und neuer Schlüsselcontainer; in Entra nur **ein** Geräteobjekt (registriert 22:01, Aktivität 21:34) | Entra hat das bestehende Geräteobjekt weiterverwendet; vor dem Zurücksetzen prüfen, ob das alte Objekt gelöscht wurde |
| (ungeplant) DHCP-Server `DC01` ausgeschaltet | Keine Adresse vom DHCP | `169.254.137.170` (APIPA), kein Gateway, DNS nur `fec0:0:0:ffff::1–3`; OOBE: „Nicht identifiziertes Netzwerk – Kein Internet“; `ping 10.10.10.1`: „Allgemeiner Fehler“ | Ohne DHCP-Antwort vergibt sich Windows selbst eine Adresse aus 169.254.0.0/16, ohne Gateway und DNS. Nach `Start-VM DC01` und `ipconfig /renew`: Lease `10.10.10.101`, Gateway `10.10.10.1`, DNS-Suffix `lab.local` |

### Unter die Haube

| Wo | Was man sieht | Beobachtung |
| --- | --- | --- |
| `dsregcmd /status` | Gerätestatus, Mandant, SSO-Status (PRT) | |
| Ereignisanzeige → Anwendungs- und Dienstprotokolle → Microsoft → Windows → DeviceManagement-Enterprise-Diagnostics-Provider → Admin | MDM-Registrierung Schritt für Schritt | |
| Registry `HKLM\SOFTWARE\Microsoft\Enrollments` | Gespeicherte Registrierung | |
| Einstellungen → Konten → Auf Arbeits- oder Schulkonto zugreifen → Info → „Bericht exportieren“ | MDM-Diagnosebericht (HTML) | |
| Intune → Gerät → Synchronisieren, dann auf dem Gerät „Synchronisieren“ | Wie schnell kommen Richtlinien an? | |

### Varianten und Gegenprobe

| Experiment | Beobachtung |
| --- | --- |
| Gerät trennen bzw. in Intune „Zurückziehen“, dann über **Einstellungen → Konten** neu einbinden | |
| **Entra-registriert** (Arbeitskonto hinzufügen, BYOD) vs. **Entra-joined** vs. **Hybrid-joined** (später mit `client01`) – Vergleichstabelle | |
| Autopilot-Vorstufe: Hardware-Hash mit `Get-WindowsAutopilotInfo` auslesen und in Intune importieren | |
| Gerät per Intune umbenennen (Gerätename statt `DESKTOP-xxxx`) | |

## Prüfungsbezug (MD-102)

- Jointypen: Entra registriert, Entra joined, Hybrid joined
- Automatische Registrierung, MDM- und MAM-Benutzerbereich
- Geräte-Registrierungsbeschränkungen (Plattform, Anzahl pro Benutzer)
- Gerätebereinigungsregeln, Zurückziehen vs. Zurücksetzen
- Lokale Administratoren auf Entra-Geräten

## Optional: Windows Autopilot

Autopilot automatisiert die Einrichtung neuer Geräte über die Cloud statt per Image (vgl. PXE in [07](07-pxe-wds-windows-pe.md)). Mit einer VM lässt sich der Hardware-Hash auslesen und importieren; was dabei geht und was nicht, hier festhalten.

## Gesprächsstory

_Nach Abschluss eintragen: Ausgangslage – Problem – Ursache – Lösung – Gelernt._

## Notizen

- 20.12.2026: `winver` auf `client02` zeigt „Windows 11 Business“, Version 26H2 (Build 26300.9457). Installiert war Windows 11 Pro – durch den Entra-Beitritt mit einem Business-Premium-Benutzer wurde das Upgrade per Aktivierung durch Abonnement automatisch freigeschaltet.

- 16.12.2026: Entscheidung für `client02` (cloud-only), weil `client01` Mitglied von `lab.local` ist.
- 16.12.2026: Erster ISO-Pfad falsch → VM startete ohne DVD (vermutlich PXE ins Windows PE von DC01). Lösung: `Stop-VM -TurnOff`, `Add-VMDvdDrive` mit richtigem Pfad, `Set-VMFirmware -FirstBootDevice (Get-VMDvdDrive …)`.
- 16.12.2026: In der Ersteinrichtung öffnet **Shift+F10** eine Eingabeaufforderung – nützlich zur Netzwerkdiagnose (`ipconfig /all`, `ping`, `nslookup`).
- 16.12.2026: client02 bekam `169.254.x.x` (APIPA). Ursache: `DC01` (DHCP) war ausgeschaltet. Nach dem Start von DC01 Lease `10.10.10.101` mit Gateway `10.10.10.1`. Lehre: DC01 vor allen Clients starten, die DHCP brauchen.
- 16.12.2026: Prüfpunkt „OOBE vor Einbindung“ geplant, damit die Experimente zum Kaputtmachen ohne Neuinstallation wiederholbar sind (`Restore-VMCheckpoint`).
