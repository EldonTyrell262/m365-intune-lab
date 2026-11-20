# 1. Testtenant und Lizenzen

## Ziel

Ein eigener, vom Alltag getrennter Microsoft-365-Tenant, in dem Intune und Entra ID ausprobiert werden können, ohne etwas Produktives zu berühren.

## Zu klären und hier festzuhalten

Welche Testversion verfügbar ist und wie lange sie läuft, ändert sich. Vor dem Start bei Microsoft prüfen und hier eintragen:

| Frage | Antwort |
| --- | --- |
| Welche Testversion wurde genutzt? | _eintragen_ |
| Enthalten sind Intune und Entra ID mit Conditional Access? | _eintragen_ |
| Laufzeit und Ablaufdatum | _eintragen_ |
| Was passiert nach Ablauf mit den Daten? | _eintragen_ |

Hinweis: Conditional Access setzt eine passende Entra-ID-Lizenz voraus. Welche Lizenzen im Testtenant enthalten sind, im Admin-Center unter den Lizenzen nachsehen.

## Grundeinrichtung

1. Tenant anlegen, Administratorkonto sichern und mit MFA schützen.
2. Ein zweites Administratorkonto als Notfallzugang anlegen, das später von Conditional-Access-Regeln ausgenommen wird. Das Kennwort sicher aufbewahren.
3. Testbenutzer anlegen, zum Beispiel `test.user1` und `test.user2`, und einer Gruppe `Lab-Benutzer` zuweisen.
4. Lizenzen (Intune, Entra ID) den Testbenutzern zuweisen.

## Notizen

_Hier eigene Beobachtungen, Probleme und Lösungen festhalten._
