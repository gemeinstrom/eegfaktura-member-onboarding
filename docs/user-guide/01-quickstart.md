# Schnelleinstieg

Diese Seite ist für EEG-Admins, die das Mitglieder-Onboarding zum ersten Mal einrichten. Sie zeigt den kürzesten Weg vom ersten Login bis zum ersten aktiven Mitglied. Jeder Schritt verweist auf das Kapitel mit den Details.

Für eine EEG, die neue Mitglieder über das Formular erfassen und nach eegFaktura übernehmen will, reichen die Schritte unten. Die Einstellungen bieten viel mehr. Das meiste davon brauchst du am Anfang nicht, siehe [Was du am Anfang nicht brauchst](#was-du-am-anfang-nicht-brauchst).

## Bevor du startest

- **Dein eegFaktura-Zugang:** Du meldest dich mit demselben Benutzernamen und Passwort an wie in eegFaktura. Der Zugang muss deiner EEG zugeordnet sein; einen eigenen Zugang für das Onboarding brauchst du nicht. Siehe [Anmeldung](03-admin-login.md#voraussetzungen).
- **Deine EEG in eegFaktura:** Name, Adresse, Creditor-ID, Kontakt-E-Mail und Logo pflegst du in eegFaktura. Das Onboarding übernimmt diese Werte von dort.

## 1. Anmelden

Öffne die Admin-Oberfläche und melde dich an. Du landest in der Antragsübersicht, die am Anfang leer ist.

Details: [Anmeldung in der Admin-Oberfläche](03-admin-login.md)

## 2. Stammdaten aus eegFaktura übernehmen

Öffne **Einstellungen**. Im Tab **Allgemein** klickst du bei den Stammdaten auf **Aus eegFaktura aktualisieren**. Ohne diesen Schritt lässt sich die Plattform nicht buchen, weil die Angaben im Vertrag stehen. Prüfe danach vor allem zwei Werte:

- **Creditor-ID:** Sie steht auf dem SEPA-Mandat, das deine Mitglieder bekommen.
- **Kontakt-E-Mail:** An diese Adresse geht die Benachrichtigung bei jedem neuen Antrag.

Stimmt etwas nicht, korrigierst du es in eegFaktura und aktualisierst hier noch einmal.

Details: [Stammdaten](06-admin-settings.md#stammdaten)

## 3. Plattform buchen

Die ersten 5 Mitglieder sind kostenlos, danach zahlst du je aktiviertem Mitglied; eine Grundgebühr gibt es nicht. Siehe [Kosten und Editionen](09-costs.md).

Ganz oben in den Einstellungen steht, ob deine EEG die Plattform gebucht hat. Klicke dort auf **Plattform buchen** und bestätige AGB und AVV. Deine EEG ist damit sofort freigeschaltet, und du bekommst eine Willkommens-Mail. Ohne Buchung lässt sich die Registrierung in Schritt 5 nicht einschalten.

Details: [Vertrag & Onboarding-Status](06-admin-settings.md#vertrag-onboarding-status-plattform-buchen)

## 4. Formular einrichten

Im Tab **Formular**:

- **Einleitungstext:** ein paar Sätze zur Begrüßung, zum Beispiel was das Mitglied bereithalten soll (Zählpunktnummer, IBAN). Bleibt das Feld leer, erscheint ein Standardtext.
- **Formular-Felder:** Die Voreinstellung passt für die meisten EEGs. Du kannst Telefon, Geburtsdatum und Teilnahmefaktor ein- oder ausblenden.
- **Rechtsdokumente:** Hinterlege die Dokumente, denen neue Mitglieder zustimmen sollen, zum Beispiel Statuten, ALB und Informationsblatt, jeweils als Link. Hat deine EEG eine eigene Datenschutzerklärung, lege sie als Dokument an und schalte die Standard-Datenschutzerklärung aus.

Details: [Tab „Formular“](06-admin-settings.md#tab-formular)

## 5. Registrierung einschalten und testen

Schalte im Tab **Allgemein** den Schalter **Mitgliederregistrierung aktiv** ein. Der Registrierungslink deiner EEG lautet:

```
https://member-onboarding.eegfaktura.at/register/<RC-Nummer deiner EEG>
```

Bevor du den Link verteilst, füll das Formular einmal selbst aus, mit deiner eigenen E-Mail-Adresse. So siehst du, was deine Mitglieder sehen und welche Mails sie bekommen. Den Testantrag lehnst du danach ab und nimmst dabei den Haken bei der E-Mail an den Beitrittswerber weg.

Danach kannst du den Link verteilen, zum Beispiel auf eurer Website oder per E-Mail.

Den fertigen Link findest du auch direkt unter dem Schalter, mit einem Knopf zum Kopieren.

Details: [Mitgliederregistrierung aktiv](06-admin-settings.md#mitgliederregistrierung-aktiv), [Was das Mitglied im Formular sieht](02-member-registration.md)

## 6. Anträge prüfen

Neue Anträge erscheinen in der Antragsübersicht, und an die Kontakt-E-Mail geht eine Benachrichtigung. Öffne den Antrag und wähle in den Status-Aktionen:

1. **In Bearbeitung nehmen**
2. dann je nach Ergebnis:
    - **Genehmigen**, wenn alles stimmt,
    - **Informationen anfordern**, wenn etwas fehlt. Das Mitglied bekommt eine Mail mit deiner Rückfrage und ergänzt seine Angaben.
    - **Ablehnen**, mit Begründung.

Details: [Anträge verwalten](04-admin-applications.md), [Statusverwaltung](05-admin-status.md#status-andern)

## 7. Nach eegFaktura importieren

Im genehmigten Antrag klickst du auf **In eegFaktura importieren**. Im Dialog wählst du die Tarife für Mitglied und Zählpunkte und übernimmst die vorgeschlagene Mitgliedsnummer oder änderst sie. Mitglied, Zählpunkte und Bankverbindung landen damit in eegFaktura, ohne dass du etwas abtippen musst.

Danach bestätigst du das Mitglied wie gewohnt in eegFaktura.

Details: [Import in eegFaktura](05-admin-status.md#import-in-eegfaktura)

## 8. Mitglied aktivieren

Nach dem Import steht der Antrag auf **Bereit zur Aktivierung**. Sobald das Mitglied in eegFaktura aktiv ist, hast du zwei Möglichkeiten:

- In der Antragsübersicht **Aktivierung im Core prüfen** klicken („Core“ ist eegFaktura). Das prüft alle wartenden Anträge auf einmal.
- Im einzelnen Antrag **Als aktiv markieren** klicken.

Das Mitglied bekommt dann die Beitrittsbestätigung mit PDF. Damit ist der Antrag abgeschlossen.

Wird ein Mitglied lange nicht aktiv, fehlt meist seine Datenfreigabe im Online-Portal des Netzbetreibers. Dieser und andere Fälle stehen unter [Wenn etwas nicht klappt](08-troubleshooting.md).

Details: [Nach dem Import](05-admin-status.md#post-import-stati)

## Was du am Anfang nicht brauchst

Für den Ablauf oben reicht die Edition **Standard**. Weitere Einstellungen werden erst wichtig, wenn deine EEG etwas Bestimmtes braucht. Die meisten davon gehören zur Edition **Pro** (unten mit *(Pro)* markiert); in Standard siehst du sie ausgegraut. Die Edition steht oben auf der Einstellungsseite, dort kannst du sie auch wechseln, siehe [Editionen Standard und Pro](06-admin-settings.md#editionen-standard-und-pro).

| Wenn deine EEG … | dann sieh dir an |
|---|---|
| Genossenschaftsanteile verlangt | [Genossenschaftsanteile](06-admin-settings.md#genossenschaftsanteile) *(Pro)* |
| die Beitrittserklärung vom Mitglied unterschreiben lassen will | [Beitrittserklärung vom Mitglied unterschreiben lassen](06-admin-settings.md#beitrittserklarung-vom-mitglied-unterschreiben-lassen) *(Pro)* |
| jeden Beitritt vom Vorstand genehmigen lässt | [Beitrittserklärung vom Vorstand genehmigen lassen](06-admin-settings.md#beitrittserklarung-vom-vorstand-genehmigen-lassen) *(Pro)* |
| Firmenlastschrift (B2B) für Unternehmen braucht | [SEPA-Mandat](06-admin-settings.md#sepa-mandat) *(Pro)* |
| Anträge erst nach Bestätigung der E-Mail-Adresse prüfen will | [E-Mail-Bestätigung](06-admin-settings.md#e-mail-bestatigung) *(Pro)* |
| erst aktivieren will, wenn die Anmeldung beim Netzbetreiber abgeschlossen ist | [Aktivierungs-Kriterium](06-admin-settings.md#aktivierungs-kriterium) *(Pro)* |
| das Formular in eigenen Farben gestalten will | [Erscheinungsbild](06-admin-settings.md#erscheinungsbild-der-online-registrierung-pro) *(Pro)* |
| fragen will, ob das Mitglied auch an einer BEG teilnimmt | [Mehrfachteilnahme](06-admin-settings.md#mehrfachteilnahme) |
| Antragsdaten in eine Tabelle oder ein anderes System übernehmen will | [Datenweiterleitung](06-admin-settings.md#datenweiterleitung) *(Pro)* |

Welche Mails und PDFs dein Mitglied wann bekommt, steht in [E-Mails & PDFs](07-emails-and-pdfs.md).
