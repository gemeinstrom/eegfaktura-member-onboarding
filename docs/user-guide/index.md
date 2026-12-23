# eegFaktura Mitglieder-Onboarding — Überblick

Mit dem Mitglieder-Onboarding melden sich neue Mitglieder deiner Energiegemeinschaft über ein Webformular an. Du prüfst den Antrag, klärst Rückfragen und übernimmst die Daten mit einem Klick nach eegFaktura.

**Wo willst du hin?**

| Du willst … | Seite |
|---|---|
| als Mitglied einer Energiegemeinschaft beitreten | [Für Mitglieder: Anmeldung ausfüllen](02-member-registration.md) |
| das Onboarding für deine EEG einrichten | [Schnelleinstieg](01-quickstart.md) in acht Schritten |
| Anträge bearbeiten | [Anträge verwalten](04-admin-applications.md) und [Statusverwaltung](05-admin-status.md) |
| wissen, was es kostet | [Kosten und Editionen](09-costs.md) |
| ein Problem lösen | [Wenn etwas nicht klappt](08-troubleshooting.md) |

## Was dir das Onboarding abnimmt

- **Vollständige Angaben von Anfang an.** Pflichtfelder, IBAN, UID und Zählpunktnummer prüft schon das Formular, nicht erst der Import.
- **Kein Abtippen.** Stammdaten, Zählpunkte und Bankverbindung landen mit einem Klick in eegFaktura.
- **Mails und Dokumente inklusive.** Eingangsbestätigung, Rückfragen, SEPA-Mandat und Beitrittsbestätigung verschickt das System.
- **Nachvollziehbar.** Jeder Schritt steht mit Zeitpunkt und Benutzer im Verlauf des Antrags.

## So läuft eine Anmeldung ab

```mermaid
sequenceDiagram
    autonumber
    participant M as Mitglied
    participant E as Du (EEG-Admin)
    participant F as eegFaktura
    M->>E: Formular ausfüllen und absenden
    E-->>M: Eingangsbestätigung per E-Mail
    Note over E: Antrag prüfen<br/>bei Bedarf Informationen anfordern<br/>Antrag genehmigen
    E->>F: Importieren (mit Mitgliedsnummer)
    Note over F: Mitglied bestätigen,<br/>Anmeldung beim Netzbetreiber
    M->>F: Datenfreigabe im Portal des Netzbetreibers
    E->>M: Aktivieren: Beitrittsbestätigung per E-Mail
```

Die **Mitgliedsnummer** wird erst beim Import vergeben. Das Onboarding schlägt die nächste freie Nummer vor; du kannst sie übernehmen oder ändern.

## Antragsstatus im Überblick {#antragsstatus-im-uberblick}

Der normale Weg: **Eingereicht → In Bearbeitung → Genehmigt → Bereit zur Aktivierung → Aktiviert**

| Status | Bedeutung |
|--------|-----------|
| **Entwurf** | Vom Mitglied begonnen, noch nicht eingereicht |
| **Eingereicht** | Wartet auf deine Prüfung (oder auf die Bestätigung der E-Mail-Adresse, wenn deine EEG sie verlangt) |
| **E-Mail bestätigt** | Das Mitglied hat den Bestätigungslink angeklickt; der Antrag wartet auf deine Prüfung |
| **In Bearbeitung** | Du prüfst den Antrag |
| **Info benötigt** | Du hast Informationen angefordert; das Mitglied ist am Zug |
| **Genehmigt** | Bereit für den Import |
| **Abgelehnt** | Antrag abgelehnt |
| **Importiert** | Nach eegFaktura übernommen. Dauert nur einen Moment, der Antrag wechselt von selbst weiter |
| **Import fehlgeschlagen** | Der Import kann wiederholt werden |
| **Bereit zur Aktivierung** | Das Mitglied ist in eegFaktura angelegt, aber noch nicht aktiv |
| **Aktiviert** | Aktives Mitglied, der Antrag ist abgeschlossen |

Welche Schritte wann möglich sind und wie du einen Schritt zurücknimmst, steht in der [Statusverwaltung](05-admin-status.md).

## Was nach der Übernahme gilt

Das Onboarding begleitet die Aufnahme bis zur Übergabe an eegFaktura. Danach pflegst du das Mitglied in eegFaktura: Adresse, Bankverbindung, Tarif und Auswertungen gehören dorthin.

Brauchst du die Antragsdaten auch in einer Tabelle oder einem anderen System, hilft die [Datenweiterleitung](06-admin-settings.md#datenweiterleitung) *(Pro)* als Excel- oder CSV-Datei.
