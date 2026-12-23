# Wenn etwas nicht klappt

Die häufigsten Fälle mit der kürzesten Lösung. Kommst du nicht weiter, wende dich an den Plattform-Betreiber; die Kontaktdaten stehen im [Impressum](https://member-onboarding.eegfaktura.at/impressum).

## Ein Mitglied hat keine Mail bekommen

1. Bitte das Mitglied, im Spam-Ordner nachzusehen.
2. Prüfe im Antrag die E-Mail-Adresse. Ist sie falsch, korrigiere sie über **Bearbeiten**.
3. Schick die Mail über **Erneut senden** noch einmal: Bestätigungs-Mail, Info-Anforderung oder SEPA-Mandat, je nach Status.

Die Beitrittsbestätigung lässt sich nicht erneut senden. Lade sie über **Herunterladen** herunter und schick sie selbst.

Bekommst **du** keine Mail zu neuen Anträgen, prüfe in den Einstellungen die Kontakt-E-Mail deiner EEG, siehe [Stammdaten](06-admin-settings.md#stammdaten).

## Ein Mitglied antwortet nicht auf meine Rückfrage

Schick die Rückfrage mit **Erneut senden → Info-Anforderung …** noch einmal. Den Text kannst du vorher anpassen.

- **Du hast die Angabe inzwischen selbst**, zum Beispiel vom Telefon: Trag sie über **Bearbeiten** ein und klicke **Erneut einreichen**. Danach geht es mit **In Bearbeitung nehmen** normal weiter.
- **Es kommt gar keine Antwort:** Klicke **Erneut einreichen**, dann **In Bearbeitung nehmen** und **Ablehnen**.

## Ein Mitglied hat seine E-Mail-Adresse nicht bestätigt

Verlangt deine EEG die Bestätigung, kannst du den Antrag bis dahin nur ablehnen. Schick den Link mit **Erneut senden → Bestätigungs-Link** noch einmal; zwischen zwei Sendungen müssen 5 Minuten liegen. Nach 30 Tagen ohne Bestätigung lehnt das System den Antrag automatisch ab.

## Der Import schlägt fehl

Der Antrag steht auf **Import fehlgeschlagen**. Die Meldung findest du im Antrag bei den Status-Aktionen unter „Letzter Import fehlgeschlagen“.

1. Lies die Meldung und korrigiere den Antrag bei Bedarf über **Bearbeiten**.
2. Klicke **Import erneut versuchen**. War eegFaktura nur kurz nicht erreichbar, reicht das.

Lässt sich der Import gar nicht starten, kann das zwei Gründe haben:

- **Deine EEG hat den neuen AGB und AVV noch nicht zugestimmt** (Sperre ab 1. Jänner 2027). Im Antrag steht dann **Jetzt bestätigen**, siehe [Neue AGB und AVV bestätigen](06-admin-settings.md#neue-agb-und-avv-bestatigen).
- **Eine Rechnung ist überfällig**, siehe [Kosten und Editionen](09-costs.md#wenn-eine-rechnung-offen-bleibt).

## Im Antrag steht ein oranger Hinweis zum Import

Der Import ist mittendrin abgebrochen. Sieh **zuerst in eegFaktura nach**, ob das Mitglied angelegt wurde. Danach wählst du **Als importiert markieren** oder **Import-Lock räumen (Retry)**, siehe [Hängengebliebener Import](05-admin-status.md#hangengebliebener-import).

## Ich habe irrtümlich aktiviert

Klicke im Antrag auf **Aktivierung zurücksetzen** und gib einen Grund an. Der Antrag steht dann wieder auf **Bereit zur Aktivierung**. Die Beitrittsbestätigung ist schon beim Mitglied; bei der nächsten Aktivierung geht sie noch einmal raus. Gib dem Mitglied am besten kurz Bescheid.

Details: [Aktivierung zurücksetzen](05-admin-status.md#aktivierung-zurucksetzen-activated-ready_for_activation)

## Ein Mitglied zieht zurück oder wurde falsch importiert

- **Noch nicht importiert:** Lehne den Antrag ab, das geht auch noch nach dem Genehmigen.
- **Schon importiert:** Lösche das Mitglied zuerst in eegFaktura. Klicke danach im Antrag auf **Import zurücksetzen**, wenn du neu importieren willst, oder auf **Auf Prüfung zurücksetzen**, wenn du den Antrag ablehnen willst.
- **Schon aktiviert:** Setze vorher die Aktivierung zurück.

Lässt sich das Mitglied in eegFaktura nicht löschen, überschreibe es dort mit den richtigen Daten.

## Der Antrag ist bei der falschen EEG gelandet

Betreust du beide EEGs, ordnest du den Antrag bis zum Genehmigen selbst um, siehe [Antrag einer anderen EEG zuordnen](05-admin-status.md#eeg-umzuordnen). Sonst lehne ihn ab und schick dem Mitglied den richtigen Link.

## Das Mitglied bleibt auf „Bereit zur Aktivierung“

Meist fehlt die Datenfreigabe: Das Mitglied muss im Online-Portal seines Netzbetreibers zustimmen, dass die EEG seine Energiedaten bekommt. Klicke in der Antragsübersicht auf **Aktivierung im Core prüfen** („Core“ ist eegFaktura). Wartet noch ein Zählpunkt, zeigt die Liste „Datenfreigabe ausständig“ das Mitglied. In der Edition Pro schickst du von dort gleich eine [Erinnerung](04-admin-applications.md#erinnerung-zur-datenfreigabe).

Prüfe außerdem, ob du das Mitglied in eegFaktura schon bestätigt hast.

## Ein Unternehmen soll per Firmenlastschrift zahlen

Beim Einreichen gilt für alle die Basislastschrift. Willst du auf Firmenlastschrift (B2B) umstellen, hast du zwei Wege, siehe [B2B-Vorbereitung mitsenden](04-admin-applications.md#b2b-vorbereitung-mitsenden) und [SEPA-Mandat](06-admin-settings.md#sepa-mandat). In beiden Fällen muss das Mitglied das Firmenlastschrift-Mandat seiner Hausbank vorlegen.

## Die Bankverbindung hat sich geändert

Ändere sie in eegFaktura. Klicke dann im aktivierten Antrag auf **Stammdaten abgleichen** und danach auf **Erneut senden → SEPA-Mandat**. Das Mitglied muss das neue Mandat unterschreiben, bevor du vom neuen Konto einziehst.

## Ein Mitglied findet seine Zählpunktnummer nicht

Sie steht auf der Stromrechnung und im Kundenportal des Netzbetreibers, beginnt mit `AT` und hat 33 Stellen. Die kürzere Nummer am Gerät selbst ist die Zählernummer, sie passt hier nicht. Eine PV-Anlage hat für die Einspeisung einen eigenen Zählpunkt.

## „Plattform buchen“ ist ausgegraut

Übernimm zuerst die Stammdaten: **Einstellungen → Allgemein → Aus eegFaktura aktualisieren**. EEG-Name, Adresse und Kontakt-E-Mail müssen gefüllt sein. Fehlt etwas, trag es in eegFaktura nach.

## Ich sehe meine EEG nicht

Dein eegFaktura-Zugang ist dieser EEG nicht zugeordnet, siehe [Anmeldung](03-admin-login.md#voraussetzungen).
