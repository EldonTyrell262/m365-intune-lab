# 3. Konformitätsrichtlinie und Konfigurationsprofil

> **Welche Frage beantwortet dieser Schritt?** Stufe 3 des [roten Fadens](../README.md#warum-der-rote-faden): *Ist das Gerät sicher?* – Die Konformität ist die Checkliste, auf die Conditional Access in Schritt 4 seine Entscheidung stützt.

## Ziel

Zwei Dinge unterscheiden, zeigen und durch Experimente verstehen:

- **Konformitätsrichtlinie:** legt fest, wann ein Gerät als „konform“ gilt (Bewertung des Zustands, nichts wird verändert).
- **Konfigurationsprofil:** stellt Einstellungen auf dem Gerät ein (Durchsetzung).

Merksatz: *Konformität misst, Konfiguration stellt ein.* Erst beides zusammen – plus Conditional Access in [04](04-conditional-access.md) – ergibt „Zugriff nur von sicheren Geräten“.

Testgerät: `client02` (Entra joined, in Intune registriert, siehe [02](02-geraet-einbinden.md)).

## Ablauf in Runden

Jede Runde: Erwartung aufschreiben → Änderung → auf `client02` synchronisieren (Einstellungen → Konten → Auf Arbeits- oder Schulkonto zugreifen → Info → Synchronisieren) → Uhrzeiten notieren → erklären.

### Runde 1: „Konform ohne Richtlinie“ – die Mandanteneinstellung

Intune Admin Center → Geräte → Konformität → **Konformitätsrichtlinien-Einstellungen**

| Einstellung | Ausgangswert | Neuer Wert |
| --- | --- | --- |
| Geräten ohne zugewiesene Konformitätsrichtlinie markieren als | Konform | Nicht konform |
| Gültigkeitszeitraum für Konformitätsstatus (Tage) | 30 | unverändert |

| Beobachtung | Uhrzeit / Ergebnis |
| --- | --- |
| Vorher (Geräte → Übersicht → Nicht konforme Geräte) | „Alle Geräte sind derzeit konform“ |
| Änderung gespeichert | ca. 01:10 (19.12.2026) |
| Synchronisierung auf `client02` angestoßen | „Letzter Synchronisierungsversuch“ 01:11:59 |
| `client02` → Gerätekonformität: „Default Device Compliance Policy“ „Nicht konform“ | zuletzt kontaktiert 01:25, sichtbar um 01:34; die Geräteliste zeigte um 01:27 noch „Konform“ |
| `client02` in Entra (Spalte „Konform“) „Nein“ | |
| Meldung auf dem Gerät? | |

Beobachtungen:

- Die deutsche Oberfläche nennt denselben Bereich mal „Kompatibilität“ (Menü), mal „Konformitätseinstellungen“ (Reiter) und „Kompatibilitätsstatus“ (Feld) – gemeint ist immer Compliance.
- Die integrierte Richtlinie heißt auch in der deutschen Oberfläche „Default Device Compliance Policy“ (Integrierte Gerätekonformitätsrichtlinie). Sie prüft u. a., ob überhaupt eine Konformitätsrichtlinie zugewiesen ist, ob das Gerät aktiv ist und ob ein registrierter Benutzer vorhanden ist.
- Die Umstellung wirkt nicht sofort: Erst nach dem nächsten Kontakt des Geräts (hier ca. 15 Minuten) wurde `client02` als nicht konform bewertet; Übersichtslisten ziehen verzögert nach.
- Auf der Info-Seite des Arbeitskontos zeigt `client02` den Verwaltungsserver `r.manage.microsoft.com/devicegatewayproxy/cimhandler.ashx` und bereits verwaltete Richtlinien „Security“ – noch ohne eigene Richtlinie.

Warum: Mit „Konform“ gilt jedes ungeprüfte Gerät als vertrauenswürdig – sobald Conditional Access „konformes Gerät“ verlangt, ist das eine Lücke. Microsoft empfiehlt „Nicht konform“.

### Runde 2: Erste Richtlinie „CP-Win-Basis“ – bewusst mit einer Hürde

Geräte → Konformität → Richtlinie erstellen → Windows 10 und höher. Zuweisung: `Lab-Benutzer`.

| Bereich | Einstellung | Wert | Zweck | Erwartung bei `client02` |
| --- | --- | --- | --- | --- |
| Geräteintegrität | BitLocker erforderlich | Erforderlich | Schutz bei Diebstahl | **nicht erfüllt** (noch keine Verschlüsselung) |
| Geräteintegrität | Sicherer Start erforderlich | Erforderlich | Schutz vor manipuliertem Start | erfüllt (Gen-2-VM, Secure Boot an) |
| Geräteeigenschaften | Mindestversion des Betriebssystems | `10.0.26100` | kein veraltetes System | erfüllt (`10.0.26300`) |
| Systemsicherheit | Firewall | Erforderlich | Basisschutz | erfüllt |
| Systemsicherheit | Trusted Platform Module (TPM) | Erforderlich | Schlüssel hardwaregebunden | erfüllt (vTPM) |
| Systemsicherheit | Antivirus / Antispyware | Erforderlich | Basisschutz | erfüllt (Defender) |
| Defender | Microsoft Defender-Antischadsoftware, Echtzeitschutz | Erforderlich | Basisschutz | erfüllt |
| Aktionen bei Nichtkonformität | Gerät als nicht konform markieren | sofort (0 Tage) | | |

Lokale Ausgangswerte auf `client02` vor Runde 2 (19.12.2026, 01:36):

| Befehl | Ergebnis | Erwartung für die Richtlinie |
| --- | --- | --- |
| `Get-BitLockerVolume -MountPoint C:` | `VolumeStatus: FullyEncrypted`, **`ProtectionStatus: Off`** | BitLocker vermutlich **nicht erfüllt**: Windows 11 hat per Geräteverschlüsselung automatisch verschlüsselt, der Schutz ist aber noch nicht aktiv („Wartet auf Aktivierung“, Schlüssel noch ungeschützt auf dem Datenträger) |
| `Confirm-SecureBootUEFI` | `True` | erfüllt |
| `Get-Tpm` | Present, Ready, Enabled: `True`; LockedOut: `False` | erfüllt |
| `Get-MpComputerStatus` | Antivirus `True`, Echtzeitschutz `True`, **Manipulationsschutz `False`** | erfüllt; Manipulationsschutz als späteres Experiment |
| `Get-NetFirewallProfile` | Domain, Private, Public: `True` | erfüllt |
| `w32tm /query /status` | „Der Dienst wurde nicht gestartet“ (0x80070426) | kein Fehler: w32time startet ohne Domäne nur bei Bedarf |
| `Get-Date` | 01:39:19, stimmt mit dem Host überein | Uhrzeit korrekt (wichtig für zeitgebundene Anmeldetoken) |
| `Start-Service w32time; w32tm /query /source` | `Local CMOS Clock` | offene Frage: erwartet war „VM IC Time Synchronization Provider“; auf dem Host prüfen mit `Get-VMIntegrationService -VMName client02` (Hyper-V-Befehle gibt es nur auf dem Host). Vergleich: `client01` in der Domäne holt die Zeit vom Domänencontroller |

Merksatz: *Verschlüsselt heißt nicht geschützt.*

| Beobachtung | Uhrzeit / Ergebnis |
| --- | --- |
| Richtlinie `CP-Win-Basis` erstellt und `Lab-Benutzer` zugewiesen | 19.12.2026, vor 02:16 (Einstellungen wie in der Tabelle oben; Kennwortbereich und „Verschlüsselung des Datenspeichers“ bewusst nicht konfiguriert) |
| `CLIENT02` → Gerätekonformität → `CP-Win-Basis` | 02:16: Richtlinie am Gerät sichtbar, aber „Keine Gerätekonformität gefunden“ – noch keine Einstellung ausgewertet |
| nach mehreren Synchronisierungen | 02:38: weiterhin keine Auswertung |
| Gerätestatus Einstellung für Einstellung | _beim nächsten Mal: nach Neustart von `client02` und erneuter Synchronisierung prüfen_ |
| Welche Einstellung ist „nicht konform“, welche „nicht anwendbar“ oder „ausstehend“? | _Vorhersage: alles erfüllt außer BitLocker (Schutz aus)_ |

Beobachtung: Zwischen „Richtlinie zugewiesen“ und „Einstellungen ausgewertet“ können deutlich mehr als 20 Minuten liegen. Die erste Synchronisierung holt die Richtlinie ab, erst eine weitere meldet die Ergebnisse. BitLocker und Sicherer Start hängen zusätzlich am Gerätestatusnachweis, der beim Systemstart entsteht – deshalb beim nächsten Mal zuerst neu starten.

### Runde 3: Reparieren – und warten lernen

1. BitLocker auf `client02` aktivieren (zunächst von Hand: `manage-bde -on C: -RecoveryPassword` in einer Administrator-Eingabeaufforderung, oder über die Einstellungen).
2. Synchronisieren – wird das Gerät sofort konform?
3. Neu starten und erneut synchronisieren.

Hintergrund: BitLocker und Sicherer Start werden über den **Gerätestatusnachweis** (Device Health Attestation) geprüft. Der Nachweis entsteht beim Start – deshalb ändert sich der Status oft erst nach einem Neustart.

| Beobachtung | Uhrzeit / Ergebnis |
| --- | --- |
| BitLocker aktiv (`manage-bde -status`) | |
| Status nach Synchronisieren ohne Neustart | |
| Status nach Neustart + Synchronisieren | |
| Wiederherstellungsschlüssel in Entra sichtbar (Gerät → BitLocker-Schlüssel)? | |

### Runde 4: Konfigurationsprofil statt Handarbeit

Dasselbe Ziel über Intune durchsetzen: Endpunktsicherheit → **Datenträgerverschlüsselung** → BitLocker-Richtlinie (stille Verschlüsselung, Schlüssel in Entra sichern). Dazu ein sichtbares Profil, z. B. Bildschirmsperre nach 5 Minuten (Einstellungskatalog).

| Beobachtung | Uhrzeit / Ergebnis |
| --- | --- |
| Profilstatus in Intune (Erfolgreich / Fehler / Ausstehend) | |
| Wirkung auf dem Gerät sichtbar? | |
| Wo sieht man es auf dem Gerät? (MDM-Bericht, Registry `HKLM\SOFTWARE\Microsoft\PolicyManager\current\device`) | |

## Spielwiese: weitere Experimente

Vor riskanten Experimenten Prüfpunkt anlegen: `Checkpoint-VM -Name client02 -SnapshotName "<Name>"`.

### Kaputt machen

| Experiment | Erwartung | Beobachtung | Erklärung |
| --- | --- | --- | --- |
| Firewall auf `client02` ausschalten (`Set-NetFirewallProfile -All -Enabled False`) | nach Sync nicht konform | | |
| Defender-Echtzeitschutz ausschalten | nicht konform – oder verhindert der Manipulationsschutz das? | | |
| Mindestversion über die installierte Version setzen (z. B. `10.0.99999`) | nicht konform, Hinweis zur Aktualisierung | | |
| Richtlinie zuweisen, aber Gerätebenutzer nicht in der Gruppe | „Keine Richtlinie zugewiesen“ → Mandanteneinstellung aus Runde 1 greift | | |
| Gültigkeitszeitraum: Gerät mehrere Tage ausgeschaltet lassen | nach Ablauf „nicht konform“ (nicht gemeldet) | | |

### Unter die Haube

| Wo | Was man sieht | Beobachtung |
| --- | --- | --- |
| Intune → Gerät → Gerätekonformität | Status je Richtlinie und je Einstellung | |
| Intune → Berichte → Gerätekonformität | Übersicht über alle Geräte | |
| `client02`: Info → „Bericht exportieren“ | MDM-Diagnosebericht mit angewendeten Richtlinien | |
| Ereignisanzeige → DeviceManagement-Enterprise-Diagnostics-Provider → Admin | Synchronisierung und Richtlinienverarbeitung | |
| `Get-BitLockerVolume`, `Confirm-SecureBootUEFI`, `Get-Tpm`, `Get-MpComputerStatus` | Werte, die Intune bewertet, lokal nachgeprüft | |

### Varianten und Gegenprobe

| Vergleich | Beobachtung |
| --- | --- |
| Konformitätsrichtlinie (misst) vs. Konfigurationsprofil (setzt) – gleiche Einstellung, unterschiedliche Wirkung | |
| Intune-Profil vs. Gruppenrichtlinie auf `client01` (z. B. Bildschirmsperre per GPO) – Wirkung, Zeitpunkt, Prüfung (`gpresult /r`) | |
| Einstellungskatalog vs. Vorlagen vs. Endpunktsicherheit – drei Wege zum selben Ziel | |

## Prüfungsbezug (MD-102)

- Konformitätsrichtlinien: Einstellungen, Aktionen bei Nichtkonformität, Gültigkeitszeitraum
- Mandantenweite Konformitätseinstellungen („Geräte ohne Richtlinie“)
- Gerätestatusnachweis (Device Health Attestation)
- Konfigurationsprofile: Einstellungskatalog, Vorlagen, Endpunktsicherheit
- BitLocker-Verwaltung und Wiederherstellungsschlüssel in Entra ID
- Zusammenspiel mit Conditional Access

## Gesprächsstory

_Nach Abschluss eintragen: Ausgangslage – Problem – Ursache – Lösung – Gelernt._

## Notizen

_Hier eigene Beobachtungen, Probleme und Lösungen festhalten._
