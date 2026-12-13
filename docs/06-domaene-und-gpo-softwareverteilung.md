# 06 – Domäne lab.local und Softwareverteilung per Gruppenrichtlinie

Stand: 13.12.2026 · Umgebung: Hyper-V, internes Netz `LabSwitch` (10.10.10.0/24, NAT über den Host)

## Ziel

Eine lokale Active-Directory-Domäne als Grundlage für die geplanten Punkte 8 (MECM, PXE) und 10 (Vergleich GPO und Intune) aufbauen und Software zentral an eine Gruppe von Rechnern verteilen, so wie man es für einen Schulungsraum tun würde.

## Aufbau

| System | Rolle | Adresse |
| --- | --- | --- |
| `DC01` | Windows Server 2025 (Evaluation), AD DS, DNS, später DHCP und WDS | 10.10.10.10 (fest) |
| `client01` | Windows 11, Mitglied der Domäne `lab.local` | 10.10.10.50 (fest) |

## Umsetzung

### Domänencontroller

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.10.10 -PrefixLength 24 -DefaultGateway 10.10.10.1
Rename-Computer -NewName DC01 -Restart
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
$dsrm = Read-Host "DSRM-Kennwort" -AsSecureString
Install-ADDSForest -DomainName lab.local -DomainNetbiosName LAB -InstallDns -SafeModeAdministratorPassword $dsrm -Force
Add-DnsServerForwarder -IPAddress 1.1.1.1, 9.9.9.9
```

### Client in die Domäne

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.10
Add-Computer -DomainName lab.local -Restart
nltest /sc_verify:lab.local
```

### Softwareverteilung per GPO

```powershell
New-Item C:\Softwarepakete -ItemType Directory
New-SmbShare -Name "Softwarepakete$" -Path C:\Softwarepakete -ReadAccess "Authentifizierte Benutzer"
New-ADOrganizationalUnit -Name "Schulungsraum-Test" -Path "DC=lab,DC=local"
Get-ADComputer CLIENT01 | Move-ADObject -TargetPath "OU=Schulungsraum-Test,DC=lab,DC=local"
New-GPLink -Name "ChromeStandalone" -Target "OU=Schulungsraum-Test,DC=lab,DC=local"
```

In der GPO: Computerkonfiguration → Richtlinien → Softwareeinstellungen → Softwareinstallation → Paket über den **UNC-Pfad** `\\DC01\Softwarepakete$\…` hinzufügen, Methode **Zugewiesen**. Zusätzlich „Beim Neustart des Computers und bei der Anmeldung immer auf das Netzwerk warten“ aktiviert.

## Test und Ergebnis

| Test | Ergebnis |
| --- | --- |
| `gpresult /r /scope computer` auf `client01` | `ChromeStandalone` unter „Angewendete Gruppenrichtlinienobjekte“ |
| Neustart von `client01` | Google Chrome (Enterprise-MSI) automatisch installiert |

## Fehlersuche (Lernpunkte)

| Problem | Ursache und Lösung |
| --- | --- |
| `Install-ADDSForest` bricht bei der Kennwortabfrage ab | Deutsche Kennwortabfrage verschluckt die Bestätigung → Kennwort per `Read-Host -AsSecureString` übergeben |
| 7-Zip-MSI lässt sich nicht in die GPO aufnehmen, Ereignisse 103/107 („Installationspaket konnte nicht geöffnet werden“, 1619) | Paket von der Softwareinstallation nicht lesbar; mit einem sauberen Enterprise-MSI (Chrome) funktionierte es |
| GPO wird nicht angewendet, `gpresult` zeigt nur die Default Domain Policy | GPO war nicht mit der OU verknüpft → `New-GPLink` |
| Befehle versehentlich im falschen Fenster ausgeführt | Vor wichtigen Befehlen `hostname` prüfen; alter Name über Ereignis-ID 6011 wiedergefunden |

## Fazit

Die GPO-Softwareinstallation ist einfach und überall vorhanden, meldet aber kaum zurück, ob sie auf allen Rechnern erfolgreich war, und installiert nur beim Neustart. Für viele hundert Clients braucht man ein Werkzeug mit Berichten und Wiederholung (MECM, Intune). Das ist Thema der Punkte 7, 8 und 10.
