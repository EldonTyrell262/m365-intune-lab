# 1. Testtenant und Lizenzen

## Ziel

Ein eigener, vom Alltag getrennter Microsoft-365-Tenant, in dem Intune und Entra ID ausprobiert werden können, ohne etwas Produktives zu berühren.

## Zu klären und hier festzuhalten

Welche Testversion verfügbar ist und wie lange sie läuft, ändert sich. Vor dem Start bei Microsoft prüfen und hier eintragen:

| Frage | Antwort |
| --- | --- |
| Welche Testversion wurde genutzt? | Microsoft 365 Business Premium, kostenlose Testversion (max. 25 Lizenzen), angelegt am 29.11.2026 |
| Enthalten sind Intune und Entra ID mit Conditional Access? | _eintragen_ |
| Laufzeit und Ablaufdatum | 30 Tage, Ablauf 28.12.2026; ohne Kündigung automatische Umstellung auf ein kostenpflichtiges Abonnement am 29.12.2026 |
| Was passiert nach Ablauf mit den Daten? | _eintragen_ |

Hinweis: Conditional Access setzt eine passende Entra-ID-Lizenz voraus. Welche Lizenzen im Testtenant enthalten sind, im Admin-Center unter den Lizenzen nachsehen.

## Grundeinrichtung

1. Tenant anlegen, Administratorkonto sichern und mit MFA schützen.
2. Ein zweites Administratorkonto als Notfallzugang anlegen, das später von Conditional-Access-Regeln ausgenommen wird. Das Kennwort sicher aufbewahren.
3. Testbenutzer anlegen, zum Beispiel `test.user1` und `test.user2`, und einer Gruppe `Lab-Benutzer` zuweisen.
4. Lizenzen (Intune, Entra ID) den Testbenutzern zuweisen.

## Notizen

- 29.11.2026: Bei der Bestellung verlangt Microsoft eine Zahlungsmethode und eine Steuerangabe; als Privatperson „I am not a Tax registered entity“ gewählt.
- 29.11.2026: Der Link „Wiederkehrende Abrechnung bearbeiten“ führt bei der Testversion direkt in den Dialog „Abonnement kündigen“. Eine Kündigung kann das Abonnement sofort beenden und die Daten löschen – deshalb **nicht** sofort gekündigt, sondern Kündigung kurz vor Ablauf (26.12.2026) eingeplant. Vorher Ergebnisse hier dokumentieren.
