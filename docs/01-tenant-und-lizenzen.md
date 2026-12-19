# 1. Testtenant und Lizenzen

> **Welche Frage beantwortet dieser Schritt?** Stufe 1 des [roten Fadens](../README.md#warum-der-rote-faden): *Wer bist du?* – Ohne Mandant, Benutzer und Gruppen gibt es keine Identität, die geprüft werden kann.

## Ziel

Ein eigener, vom Alltag getrennter Microsoft-365-Tenant, in dem Intune und Entra ID ausprobiert werden können, ohne etwas Produktives zu berühren.

## Zu klären und hier festzuhalten

Welche Testversion verfügbar ist und wie lange sie läuft, ändert sich. Vor dem Start bei Microsoft prüfen und hier eintragen:

| Frage | Antwort |
| --- | --- |
| Welche Testversion wurde genutzt? | Microsoft 365 Business Premium, kostenlose Testversion (max. 25 Lizenzen), angelegt am 29.11.2026 |
| Enthalten sind Intune und Entra ID mit Conditional Access? | Ja: Business Premium enthält Intune (Plan 1) und Entra ID P1. Im Intune Admin Center geprüft: MDM-Autorität „Microsoft Intune“, 25 Intune-Lizenzen |
| Laufzeit und Ablaufdatum | 30 Tage, Ablauf 28.12.2026; ohne Kündigung automatische Umstellung auf ein kostenpflichtiges Abonnement am 29.12.2026 |
| Was passiert nach Ablauf mit den Daten? | Im Admin Center vor Ablauf prüfen; bis dahin alle Ergebnisse in diesem Repository dokumentieren. Option: „Enddatum der Testversion verlängern“ vor dem 28.12.2026 nutzen |

Hinweis: Conditional Access setzt eine passende Entra-ID-Lizenz voraus. Welche Lizenzen im Testtenant enthalten sind, im Admin-Center unter den Lizenzen nachsehen.

## Grundeinrichtung

1. Tenant anlegen, Administratorkonto sichern und mit MFA schützen.
2. Ein zweites Administratorkonto als Notfallzugang anlegen, das später von Conditional-Access-Regeln ausgenommen wird. Das Kennwort sicher aufbewahren.
3. Testbenutzer anlegen, zum Beispiel `test.user1` und `test.user2`, und einer Gruppe `Lab-Benutzer` zuweisen.
4. Lizenzen (Intune, Entra ID) den Testbenutzern zuweisen.

## Umsetzung (29.11.2026)

| Konto/Objekt | Rolle | Lizenz | Absicherung |
| --- | --- | --- | --- |
| Admin-Konto | Globaler Administrator (Konto aus der Registrierung) | Business Premium | MFA mit Microsoft Authenticator |
| Notfallkonto `notfall-admin` | Globaler Administrator | nicht erforderlich | MFA mit Microsoft Authenticator (zweiter Eintrag), Kennwort getrennt verwahrt |
| Testbenutzer 1 | Benutzer ohne Adminrechte | Business Premium | Standard |
| Testbenutzer 2 `test.user2` | Benutzer ohne Adminrechte | Business Premium | Standard |
| Gruppe `Lab-Benutzer` | Sicherheitsgruppe, zugewiesene Mitgliedschaft | – | Mitglieder: nur die beiden Testbenutzer |

Bewusste Trennung: Admin- und Notfallkonto sind **nicht** Mitglied von `Lab-Benutzer`. Richtlinien und Conditional-Access-Regeln werden später nur dieser Gruppe zugewiesen, damit sich Administratoren beim Testen nicht aussperren.

## Hintergrund: Entra ID, Kennwort und MFA

**Entra ID** ist das zentrale Verzeichnis des Tenants: Benutzer, Gruppen, Geräte, Rollen und Lizenzen. Jede Anmeldung an Microsoft 365 und an die Admin-Portale läuft darüber.

| Baustein | Was es ist | Im Labor |
| --- | --- | --- |
| Benutzer | Identität mit Anmeldenamen | `test.user2`, `checkermax`, Admin-Konto, `notfall-admin` |
| Gruppen | Ziel für Lizenzen, Registrierung und Regeln | `Lab-Benutzer` |
| Rollen | Admin-Rechte | Admin-Konto ist Globaler Administrator |
| Lizenzen | was genutzt werden darf | Microsoft 365 Business Premium (enthält Entra ID P1 und Intune Plan 1) |

**MFA** verlangt zwei Nachweise aus verschiedenen Kategorien: Wissen (Kennwort, PIN), Besitz (Smartphone, Sicherheitsschlüssel), Sein (Fingerabdruck, Gesicht).

| Verfahren | Einschätzung |
| --- | --- |
| SMS, Anruf | besser als nichts, aber abfangbar |
| Microsoft Authenticator mit Zahlenabgleich | heutiger Standard, verhindert blindes Bestätigen („MFA-Fatigue“) |
| Windows Hello for Business, FIDO2, Passkeys | **phishing-resistent**, an Gerät oder Schlüssel gebunden |

MFA einschalten – drei Wege:

1. **Sicherheitsstandards** (Security Defaults): ein Schalter, MFA für alle, nicht steuerbar.
2. **Conditional Access**: MFA gezielt nach Benutzer, App und Situation ([04](04-conditional-access.md)). Schließt die Sicherheitsstandards aus.
3. **Pro-Benutzer-MFA**: veralteter Weg, nur noch in Bestandsumgebungen anzutreffen.

Nach der Anmeldung arbeiten Apps mit **Token** (zeitlich begrenzte Nachweise); auf Entra-Geräten sorgt das **Primary Refresh Token (PRT)** für Single Sign-on. Token sind zeitgebunden – eine falsche Systemuhr kann Anmeldungen scheitern lassen.

| | Active Directory (`DC01`, `lab.local`) | Entra ID |
| --- | --- | --- |
| Ort | eigener Server | Microsoft-Cloud |
| Protokolle | Kerberos, LDAP | OAuth 2.0, OpenID Connect, SAML |
| Gerätesteuerung | Gruppenrichtlinien | Intune |
| Brücke | Entra Connect mit Password-Hash-Synchronisation | |

## Spielwiese: Experimente

| Experiment | Was man lernt | Beobachtung |
| --- | --- | --- |
| `test.user2` richtet MFA mit dem Authenticator ein (Sicherheitsinformationen unter aka.ms/mysecurityinfo) | wie Anwender MFA einrichten – typischer Supportfall | |
| Methodenrichtlinie: SMS aus, Authenticator mit Zahlenabgleich | Stärke der Verfahren steuern | |
| Anmeldeprotokolle von `test.user2` lesen (Entra → Benutzer → Anmeldeprotokolle) | „Ich komme nicht rein“ untersuchen | |
| Kennwort zurücksetzen, Anmeldung blockieren und wieder erlauben, Sitzungen widerrufen | Alltag im 1st Level, z. B. bei verlorenem Handy | |
| Eigene, schmale Rolle statt Globaler Administrator (z. B. Intune-Administrator) | Prinzip der minimalen Rechte, später PIM | |
| Sicherheitsstandards prüfen (Entra → Übersicht → Eigenschaften → Sicherheitsstandards verwalten) | Voraussetzung für Conditional Access | |
| Entra Connect auf `DC01`, Benutzer aus `lab.local` synchronisieren | hybride Identität, Password-Hash-Synchronisation | |

## Prüfungsbezug (MD-102)

- Benutzer, Gruppen (zugewiesen und dynamisch), Lizenzzuweisung über Gruppen
- Admin-Rollen und Prinzip der minimalen Rechte
- MFA-Methoden, Sicherheitsstandards, Conditional Access
- Hybride Identität mit Entra Connect

## Gesprächsstory

_Vorschlag, nach den Experimenten anpassen:_ Identität ist die erste Verteidigungslinie. Ein Kennwort allein reicht nicht – deshalb MFA, möglichst phishing-resistent mit Windows Hello oder FIDO2, gesteuert über Conditional Access statt pauschal, und mit einem ausgenommenen Notfallkonto, damit man sich nicht aussperrt.

## Notizen

- 29.11.2026: Bei der Bestellung verlangt Microsoft eine Zahlungsmethode und eine Steuerangabe; als Privatperson „I am not a Tax registered entity“ gewählt.
- 29.11.2026: Der Link „Wiederkehrende Abrechnung bearbeiten“ führt bei der Testversion direkt in den Dialog „Abonnement kündigen“. Eine Kündigung kann das Abonnement sofort beenden und die Daten löschen – deshalb **nicht** sofort gekündigt, sondern Kündigung kurz vor Ablauf (26.12.2026) eingeplant. Vorher Ergebnisse hier dokumentieren.
- 29.11.2026: Die Telefon-/SMS-Methode wurde für das Notfallkonto nicht angeboten (Sicherheitsstandards des Tenants). Stattdessen zweiter Eintrag in der Authenticator-App. In einer echten Umgebung würde man das Notfallkonto mit einem separaten FIDO2-Sicherheitsschlüssel absichern, der getrennt aufbewahrt wird – Admin- und Notfallzugang hängen sonst am selben Gerät.
- 29.11.2026: Anmeldung mit einem Geschäftskonto über die Seite „Microsoft-Konto“ (privat) schlägt fehl („kein Microsoft-Konto gefunden“). Richtig: Anmeldung über mysignins.microsoft.com oder microsoft365.com.
- 29.11.2026: Im Admin Center erscheint beim Überfahren eines Benutzers ein Schlüsselsymbol – das ist „Kennwort zurücksetzen“, kein Hinweis auf eine Adminrolle. Rollen unter Benutzer → Rollen prüfen.
- 16.12.2026: Verlängerung der Testversion im Admin Center **nicht möglich**: „Das Enddatum der Testversion kann für dieses Abonnement nicht verlängert werden“ (Abrechnungskonto vom Typ MCA, unter Abrechnung → Ihre Produkte).
- 16.12.2026: „Wiederkehrende Abrechnung bearbeiten“ führt auch beim MCA-Konto direkt in den Dialog „Abonnement kündigen“, ohne Angabe, ob die Kündigung sofort oder zum Laufzeitende wirkt. Der Dialog zeigt „Wird verlängert 29. Dezember 2026“, also automatische kostenpflichtige Verlängerung ohne Eingreifen. Nicht bestätigt („Abonnement beibehalten“).
- Entscheidung bis 26./27.12.2026: (a) weitermachen → Lizenzanzahl vorher von 25 auf 1–2 reduzieren; oder (b) aufhören → kündigen und im Januar 2027 einen neuen Testtenant anlegen. Vorher alle Einstellungen per Screenshot sichern.
