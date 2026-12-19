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

## Notizen

- 29.11.2026: Bei der Bestellung verlangt Microsoft eine Zahlungsmethode und eine Steuerangabe; als Privatperson „I am not a Tax registered entity“ gewählt.
- 29.11.2026: Der Link „Wiederkehrende Abrechnung bearbeiten“ führt bei der Testversion direkt in den Dialog „Abonnement kündigen“. Eine Kündigung kann das Abonnement sofort beenden und die Daten löschen – deshalb **nicht** sofort gekündigt, sondern Kündigung kurz vor Ablauf (26.12.2026) eingeplant. Vorher Ergebnisse hier dokumentieren.
- 29.11.2026: Die Telefon-/SMS-Methode wurde für das Notfallkonto nicht angeboten (Sicherheitsstandards des Tenants). Stattdessen zweiter Eintrag in der Authenticator-App. In einer echten Umgebung würde man das Notfallkonto mit einem separaten FIDO2-Sicherheitsschlüssel absichern, der getrennt aufbewahrt wird – Admin- und Notfallzugang hängen sonst am selben Gerät.
- 29.11.2026: Anmeldung mit einem Geschäftskonto über die Seite „Microsoft-Konto“ (privat) schlägt fehl („kein Microsoft-Konto gefunden“). Richtig: Anmeldung über mysignins.microsoft.com oder microsoft365.com.
- 29.11.2026: Im Admin Center erscheint beim Überfahren eines Benutzers ein Schlüsselsymbol – das ist „Kennwort zurücksetzen“, kein Hinweis auf eine Adminrolle. Rollen unter Benutzer → Rollen prüfen.
- 16.12.2026: Verlängerung der Testversion im Admin Center **nicht möglich**: „Das Enddatum der Testversion kann für dieses Abonnement nicht verlängert werden“ (Abrechnungskonto vom Typ MCA, unter Abrechnung → Ihre Produkte).
- 16.12.2026: „Wiederkehrende Abrechnung bearbeiten“ führt auch beim MCA-Konto direkt in den Dialog „Abonnement kündigen“, ohne Angabe, ob die Kündigung sofort oder zum Laufzeitende wirkt. Der Dialog zeigt „Wird verlängert 29. Dezember 2026“, also automatische kostenpflichtige Verlängerung ohne Eingreifen. Nicht bestätigt („Abonnement beibehalten“).
- Entscheidung bis 26./27.12.2026: (a) weitermachen → Lizenzanzahl vorher von 25 auf 1–2 reduzieren; oder (b) aufhören → kündigen und im Januar 2027 einen neuen Testtenant anlegen. Vorher alle Einstellungen per Screenshot sichern.
