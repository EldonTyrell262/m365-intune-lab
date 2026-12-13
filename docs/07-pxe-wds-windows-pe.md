# 07 – Netzwerk-Boot (PXE) mit DHCP, WDS und Windows PE

Stand: 13.12.2026 · Vorstufe zu Punkt 8a (PXE mit MECM)

## Ziel

Eine leere Gen-2-VM startet über das Netzwerk, bekommt per DHCP eine Adresse, lädt per TFTP ein Windows PE und landet in dessen Eingabeaufforderung. Danach wird ein Windows-Image von Hand aufgespielt, um die Schritte einer Tasksequenz zu verstehen.

## Die PXE-Kette

1. Netzwerk-Boot im UEFI der VM → DHCP-Anfrage
2. DHCP vergibt die Adresse und nennt Boot-Server und Startdatei
3. Download der Startdatei (`wdsmgfw.efi`) und des Boot-Images per TFTP
4. Windows PE startet → Partitionierung, Image, Startdateien (später: Tasksequenz)

In getrennten VLANs muss auf dem Router bzw. Layer-3-Switch ein DHCP-Relay gesetzt werden (bei Cisco `ip helper-address`). Im Labor liegen Client und Server im selben Netz.

## Umsetzung auf DC01

```powershell
# DHCP
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerInDC -DnsName DC01.lab.local -IPAddress 10.10.10.10
Add-DhcpServerv4Scope -Name "Lab-PXE" -StartRange 10.10.10.100 -EndRange 10.10.10.150 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 10.10.10.0 -Router 10.10.10.1 -DnsServer 10.10.10.10 -DnsDomain lab.local
Set-DhcpServerv4OptionValue -ScopeId 10.10.10.0 -OptionId 66 -Value "10.10.10.10"
Set-DhcpServerv4OptionValue -ScopeId 10.10.10.0 -OptionId 67 -Value "boot\x64\wdsmgfw.efi"

# WDS
Install-WindowsFeature WDS -IncludeManagementTools
wdsutil /Initialize-Server /RemInst:"C:\RemoteInstall"
wdsutil /Set-Server /AnswerClients:All
wdsutil /Set-Server /UseDhcpPorts:No /DhcpOption60:Yes
wdsutil /Set-Server /PxePromptPolicy /Known:NoPrompt /New:NoPrompt
```

Boot-Image: Windows PE aus dem Windows ADK mit WinPE-Add-On (`copype amd64 C:\WinPE_amd64`), weil WDS die `boot.wim` aktueller Installationsmedien nicht mehr unterstützt.

```powershell
Import-WdsBootImage -Path C:\WinPE_amd64\media\sources\boot.wim -NewImageName "WinPE Lab"
```

Test-VM auf dem Host:

```powershell
New-VM -Name PXE01 -Generation 2 -MemoryStartupBytes 2GB -NewVHDPath D:\Hyper-V\PXE01\PXE01.vhdx -NewVHDSizeBytes 40GB -SwitchName "LabSwitch"
Set-VMFirmware PXE01 -FirstBootDevice (Get-VMNetworkAdapter PXE01) -EnableSecureBoot Off
```

## Ergebnis

PXE01 startet über das Netzwerk ins Windows PE (`X:\windows\system32>`), DHCP-Lease 10.10.10.100 auf DC01 sichtbar.

## Fehlersuche (Lernpunkte)

| Symptom | Ursache und Lösung |
| --- | --- |
| `Get-WdsBootImage`: „keine weiteren Endpunkte verfügbar“ (0x6D9) | WDS-Dienst lief nicht → `Start-Service WDSServer` |
| Boot-Image mehrfach vorhanden | Mehrfach importiert; `Remove-WdsBootImage` nach Name entfernt alle gleichnamigen → einmal neu importieren |
| „Start PXE over IPv4“, dann „A boot image was not found“ | DHCP funktionierte (Lease vorhanden). Die UEFI-Startdatei `wdsmgfw.efi` fehlte in `C:\RemoteInstall\Boot\x64` → aus `C:\Windows\System32\RemInst\boot\x64` kopiert, WDS neu gestartet |
| Einfügen im Windows PE nicht möglich | Hyper-V: Zwischenablage → „Text aus Zwischenablage eingeben“; vorher `wpeutil SetKeyboardLayout 0407:00000407` |

## Image von Hand aufspielen

```
net use Z: \\10.10.10.10\Softwarepakete$
diskpart /s Z:\uefi.txt
dism /Apply-Image /ImageFile:Z:\install.wim /Index:2 /ApplyDir:W:\
bcdboot W:\Windows /s S: /f UEFI
```

`uefi.txt` legt EFI-Partition (FAT32), MSR und Windows-Partition (NTFS) an.

Ergebnis (13.12.2026): install.wim (Windows Server 2025 Standard, Desktopdarstellung, Index 2) per robocopy in die Freigabe kopiert, im Windows PE aufgespielt, mit `bcdboot` startfähig gemacht. Nach Umstellen der Bootreihenfolge (`Set-VMFirmware -FirstBootDevice` auf die Festplatte) startet PXE01 von der eigenen Platte in die Windows-Ersteinrichtung. Nächster Schritt: dieselben Schritte als Tasksequenz automatisieren (MDT bzw. MECM, Punkt 8a).

## NVMe-Bezug

Windows PE braucht für den Zugriff auf die Festplatte den passenden Speichertreiber. Hyper-V stellt SCSI bereit, den Treiber bringt Windows PE mit. Bei echten Geräten mit NVMe hinter Intel VMD/RST muss der Treiber per `dism /Add-Driver` ins Boot-Image eingebunden werden, sonst findet die Installation keine Festplatte.
