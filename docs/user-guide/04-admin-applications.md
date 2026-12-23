# Anträge verwalten

## Antragsübersicht

Nach der Anmeldung siehst du die **Antragsübersicht** mit allen eingereichten Anträgen deiner EEG(s).

![Antragsübersicht](images/admin-applications-list.png)

### Aktionen über der Liste {#toolbar-aktionen}

Rechts oben in der Übersicht stehen dir zwei Aktionen zur Verfügung:

- **„Aktivierung im Core prüfen"** — sieht für alle Anträge im Status „Bereit zur Aktivierung" in eegFaktura nach („Core“ ist eegFaktura), ob das Mitglied schon aktiv ist. Wenn ja, wechselt der Antrag auf **„Aktiviert"**, und das Mitglied bekommt die Beitrittsbestätigung mit PDF. Eine Meldung nennt das Ergebnis (z. B. „3 von 5 auf Aktiviert gesetzt"). Ob das Mitglied selbst oder mindestens einer seiner Zählpunkte aktiv sein muss, legst du beim [Aktivierungs-Kriterium](06-admin-settings.md#aktivierungs-kriterium) *(Pro)* fest.
- **„Alle Entwürfe löschen"** — erscheint nur, wenn Entwürfe existieren; löscht unwiderruflich alle nicht eingereichten Anträge deiner EEG(s).

Nach „Aktivierung im Core prüfen" kann sich die Liste **„Datenfreigabe ausständig"** öffnen, siehe [unten](#erinnerung-zur-datenfreigabe).

Die Tabelle zeigt:
- **Referenz** — Referenznummer, die eindeutige Kennung des Antrags
- **Name** — Mitgliedsname oder Firmenname
- **E-Mail** — Kontaktadresse des Mitglieds
- **EEG** — Kurzform der zugehörigen EEG (z. B. `EEG-Test`). Fährst du mit der Maus darüber, erscheint die RC-Nummer. Solange die Kurzform noch nicht aus eegFaktura übernommen wurde, zeigt die Spalte die RC-Nummer. Sortiert wird nach der RC-Nummer.
- **Status** — aktueller Bearbeitungsstand
- **Eingereicht am** — Datum der Einreichung

Die Mitgliedsnummer ist nicht in der Liste, sondern erst in der Detailansicht eines Antrags sichtbar (sie wird erst beim Import vergeben und kann alphanumerisch sein, z. B. `A005`).

## Anträge filtern

![Filter-Panel](images/admin-filter-panel.png)

Über das **Filterpanel** kannst du die Anträge gezielt einschränken:

| Filter | Beschreibung |
|--------|-------------|
| **Status** | Nur Anträge mit einem bestimmten Status anzeigen (Entwurf, Eingereicht, E-Mail bestätigt, In Bearbeitung, Info benötigt, Genehmigt, Abgelehnt, Importiert, Import fehlgeschlagen, **Bereit zur Aktivierung**, **Aktiviert**) |
| **Name** | Teilsuche über Vorname, Nachname und Firmenname (z. B. findet „Must" sowohl „Max Mustermann" als auch eine Firma „Musterbetrieb GmbH") |
| **E-Mail** | Teilsuche in der E-Mail-Adresse |
| **EEG** | Nur Anträge einer bestimmten EEG anzeigen (erscheint nur bei Admins mit mehreren EEGs). Die Liste zeigt Kurzform und RC-Nummer (z. B. `EEG-Test • RC0001`). |
| **Eingereicht ab / bis** | Zeitraum der Einreichung (Datumsbereich) |

## Massenaktionen

![Mehrere Anträge selektiert, Aktionsleiste sichtbar](images/admin-bulk-actions.png)

Über die Checkbox am Zeilenanfang kannst du mehrere Anträge gleichzeitig auswählen. Sobald mindestens ein Antrag selektiert ist, erscheint eine Aktionsleiste:

| Aktion | Wirkung |
|---|---|
| **In Bearbeitung** | Setzt alle ausgewählten Anträge auf „In Bearbeitung“. Anträge, bei denen das nicht möglich ist, werden übersprungen. |
| **Genehmigen** | Setzt alle ausgewählten Anträge, bei denen das möglich ist, auf „Genehmigt“. |
| **Ablehnen** | Lehnt alle ausgewählten Anträge ab, bei denen das möglich ist. Eine Begründung wird abgefragt und am Antrag protokolliert. **Jedes betroffene Mitglied bekommt die Ablehnungs-Mail mit dieser Begründung;** abwählen kannst du das nur beim Ablehnen im einzelnen Antrag. |
| **Datenweiterleitung** | *(Pro)* Startet einen Datenexport für die ausgewählten Anträge. Alle müssen zur selben EEG gehören (siehe Einstellungen → [Datenweiterleitung](06-admin-settings.md#datenweiterleitung)). |
| **Auswahl aufheben** | Setzt die Auswahl zurück. |

Nach der Aktion steht über der Liste, wie viele Anträge verarbeitet und wie viele übersprungen wurden (z. B. weil sie schon im Zielstatus waren). Pro Aktion sind höchstens 50 Anträge möglich.

## Sortieren

Klicke auf eine Spaltenüberschrift, um die Liste nach dieser Spalte zu sortieren:

* Erster Klick → absteigend (Pfeil ↓), bei Datumsspalten also die neuesten zuerst
* Jeder weitere Klick wechselt zwischen aufsteigend (Pfeil ↑) und absteigend

Die aktuelle Sortierung wird im Link in der Adressleiste mitgeführt, sodass du sortierte Ansichten teilen oder als Lesezeichen speichern kannst.

## Antrag öffnen

Klicke auf eine Zeile in der Tabelle, um die **Detailansicht** des Antrags zu öffnen.

## Detailansicht

![Antragsdetail oben](images/admin-application-detail-1.png)

![Antragsdetail unten](images/admin-application-detail-2.png)

**Edition:** Neben dem Status steht, mit welcher Edition das Mitglied abgerechnet wird. Nach der Aktivierung heißt das Kennzeichen **„Abgerechnet als Standard“** bzw. **„Abgerechnet als Pro“** — das ist die Edition, die bei der Aktivierung galt. Vorher steht dort **„Aktuelle Edition der EEG: …“**; festgehalten wird sie erst bei der Aktivierung. Siehe [Editionen Standard und Pro](06-admin-settings.md#editionen-standard-und-pro).

Oben rechts stehen die Aktionen zum Antrag, teils als eigener Knopf, teils in den Menüs **Herunterladen**, **Nach eegFaktura hochladen** und **Erneut senden**. Was du siehst, hängt vom Status ab:

| Aktion | Wo | Wann verfügbar |
|--------|---------------------|----------------|
| **Excel** | Herunterladen | ab Status *Genehmigt* |
| **Beitrittsbestätigung** | Herunterladen | ab Status *Genehmigt* |
| **Beitrittserklärung** | Herunterladen | ab dem Einreichen, auch ohne Vorstands-Genehmigung |
| **SEPA-Mandat** | Herunterladen | bei Anträgen mit Lastschrift (Einzugsart Core oder B2B) |
| **SEPA-Mandat / Beitrittsbestätigung / Beitrittserklärung** | Nach eegFaktura hochladen | Ab Status *Importiert* (gleiche Dokumente wie unter „Herunterladen"; die Beitrittserklärung nur bei Status *Aktiviert* und mit Vorstands-Genehmigung), siehe [unten](#dokumente-nach-eegfaktura-hochladen) |
| **Bestätigungs-Mail** *(oder „Bestätigungs-Link", solange deine EEG auf die Bestätigung der E-Mail-Adresse wartet)* | Erneut senden | jederzeit |
| **Info-Anforderung** | Erneut senden | Status *Info benötigt* |
| **Erinnerung Datenfreigabe** | Erneut senden | Status *Bereit zur Aktivierung* oder *Aktiviert*, siehe [unten](#erinnerung-zur-datenfreigabe) |
| **SEPA-Mandat** | Erneut senden | Status *Aktiviert* |
| **Stammdaten abgleichen** | eigener Knopf | Status *Aktiviert* (holt die Daten aus eegFaktura) |
| **Datenweiterleitung** *(Pro)* | eigener Knopf | jederzeit |
| **Löschen** | eigener Knopf | Status *Entwurf* oder *Abgelehnt* |
| **Bearbeiten** | eigener Knopf | Status *Eingereicht* / *In Bearbeitung* / *Info benötigt* / *Genehmigt* / *Import fehlgeschlagen* |
| **Import zurücksetzen**, **Auf Prüfung zurücksetzen** | Status-Aktionen | Status *Importiert* oder *Bereit zur Aktivierung*, siehe [Statusverwaltung](05-admin-status.md#import-zurucksetzen-imported-ready_for_activation-approved) |
| **Aktivierung zurücksetzen** | Status-Aktionen | Status *Aktiviert*, siehe [Statusverwaltung](05-admin-status.md#aktivierung-zurucksetzen-activated-ready_for_activation) |

**Info-Anforderung erneut senden:** Reagiert ein Mitglied nicht auf deine Rückfrage, öffnet **Erneut senden → Info-Anforderung …** einen Dialog mit dem Text deiner letzten Rückfrage. Du kannst ihn unverändert abschicken oder vorher anpassen; das Mitglied bekommt dieselbe Mail wie beim ersten Mal, samt Link zum Bearbeiten des Antrags. Der gesendete Text gilt danach als letzte Rückfrage und steht so in der Antragsansicht. Jeder Versand steht im Verlauf des Antrags („Info-Anforderung erneut gesendet“, bei geändertem Text mit dem neuen Text).

![Dialog „Info-Anforderung erneut senden“ mit dem Text der letzten Rückfrage](images/admin-resend-needs-info.png)

Die Detailansicht zeigt alle Angaben des Mitglieds:

- **Statusaktionen** — verfügbare Aktionen je nach aktuellem Status
- **Mitgliedsdaten** — Mitgliedstyp, Name, Geburtsdatum, Kontakt, Adresse
- **Zusatzangaben** — Beitrittsdatum, Personen im Haushalt, Wärmepumpe, E-Auto (inkl. Anzahl + Jahres-km), Warmwasser elektrisch. Die Karte erscheint nur, wenn die EEG mindestens eines dieser Felder im Mitglieder-Formular aktiviert hat und das Mitglied einen Wert eingetragen hat.

![Zusatzangaben-Karte mit Beitrittsdatum, Personen im Haushalt, Wärmepumpe etc.](images/admin-application-zusatzangaben.png)
- **Bankverbindung** — IBAN, Kontoinhaber, SEPA-Mandat, Einzugsart und „B2B-Vorbereitung" (Ja/Nein, siehe [unten](#b2b-vorbereitung-mitsenden))
- **Einwilligungen** — Datenschutz und Richtigkeitsbestätigung
- **Antragsdaten** — Referenznummer, RC-Nummer, Mitgliedsnummer (nach erfolgreichem Import), Zeitstempel
- **Zählpunkte** — alle angegebenen Zählpunkte mit Richtung und Teilnahmefaktor
- **Admin-Notiz** — interne Notizen (nur für Admins sichtbar)
- **Statusverlauf** — chronologische Historie aller Statusänderungen
- **Dokumente in eegFaktura** — welche PDFs nach eegFaktura hochgeladen wurden (siehe nächster Abschnitt)

### Mehrfachteilnahme

Hat die EEG die Frage zur Mehrfachteilnahme eingeschaltet (siehe [Einstellungen](06-admin-settings.md#mehrfachteilnahme)), zeigen die Mitgliedsdaten die Zeile **Mehrfachteilnahme: Ja**, **Nein** oder **keine Angabe**. „Keine Angabe" steht bei älteren Anträgen und bei Anträgen über die externe API ohne Antwort. Ist die Frage ausgeschaltet, erscheint die Zeile nur, wenn der Antrag eine Antwort hat.

![Mitgliedsdaten mit der Zeile Mehrfachteilnahme](images/admin-application-multi-participation.png)

Im Dialog **Bearbeiten** setzt du den Wert auf Ja, Nein oder „keine Angabe" — auch dann, wenn die Frage inzwischen ausgeschaltet ist. Wie alle anderen Angaben im Antrag lässt sich die Antwort bearbeiten, solange der Antrag noch nicht importiert ist. So korrigierst du die Antwort, wenn sich das Mitglied umentschieden hat. Das Speichern anderer Änderungen lässt die Antwort unverändert.

### Zusatzinformation

Hat der Antrag eine Zusatzinformation, zeigt die Detailansicht sie als eigenen Abschnitt **Zusatzinformation** über der Admin-Notiz, mit allen Zeilenumbrüchen. Anders als die Admin-Notiz ist sie für das Mitglied bestimmt: Sie steht auf Beitrittsbestätigung und Beitrittserklärung, in der Eingangsbestätigung, in der Mail „Neuer Antrag“ und im Daten-Export. Nach eegFaktura wird sie nicht übertragen.

![Abschnitt Zusatzinformation in der Antragsansicht](images/admin-application-additional-information.png)


## Erinnerung zur Datenfreigabe

Bevor ein Zählpunkt Energie mit der EEG austauscht, muss das Mitglied im Online-Portal seines Netzbetreibers der Datenfreigabe für die EEG zustimmen. Vergisst es das, steht der Zählpunkt in eegFaktura auf „wartet auf Zustimmung". An diese Mitglieder kannst du eine Erinnerung schicken.

**Nach „Aktivierung im Core prüfen":** Warten bei Anträgen in *Bereit zur Aktivierung* oder *Aktiviert* noch Zählpunkte auf die Zustimmung, öffnet sich der Dialog **„Datenfreigabe ausständig"**. Er zeigt je Antrag das Mitglied, die betroffenen Zählpunkte und wie oft schon erinnert wurde. Alle Anträge, die jetzt erinnert werden dürfen, sind vorausgewählt. **„Erinnerung senden"** verschickt die Mail an die ausgewählten Mitglieder; danach steht bei jedem Antrag, ob sie rausging oder warum nicht.

![Dialog „Datenfreigabe ausständig“: ein Antrag ausgewählt, zwei gesperrt mit Grund, darunter der Abschnitt „Nur in eegFaktura (ohne Antrag)“](images/admin-consent-reminder-list.png)

**Edition Pro:** Das Senden der Erinnerung ist eine Pro-Funktion. In Standard erscheint der Dialog „Datenfreigabe ausständig“ trotzdem, damit du siehst, wer noch zustimmen muss — die Anträge sind aber nicht auswählbar („Erinnerung senden nur in der Edition Pro“), und im Antrag ist der Menü-Eintrag ausgegraut und mit **Pro** gekennzeichnet.

**Aus dem Antrag:** **Erneut senden → Erinnerung Datenfreigabe** schickt die Erinnerung an dieses eine Mitglied, wenn eegFaktura noch wartende Zählpunkte meldet.

### Mitglieder, die nur in eegFaktura angelegt sind

Hast du Mitglieder direkt in eegFaktura angelegt, gibt es für sie keinen Antrag im Onboarding. In der Edition **Pro** zeigt der Dialog „Datenfreigabe ausständig“ sie in einem eigenen Abschnitt **„Nur in eegFaktura (ohne Antrag)“**: mit Name, Mitgliedsnummer, den wartenden Zählpunkten und wie oft schon erinnert wurde. Du wählst sie wie die Anträge aus; **„Erinnerung senden“** verschickt alles in einem Schritt. Der Dialog öffnet auch, wenn nur in diesem Abschnitt jemand wartet.

- Die Mail geht an die E-Mail-Adresse, die in eegFaktura beim Mitglied steht. Fehlt sie, ist die Zeile nicht auswählbar.
- Text und Aufbau sind dieselben wie bei Anträgen. Mitglieder, die in eegFaktura als Unternehmen geführt sind (das gilt oft auch für Vereine und Gemeinden), werden mit „Sie“ angeschrieben, alle anderen mit „du“. Unten steht die Mitgliedsnummer statt der Antragsnummer.
- Es entsteht kein Antrag und keine Aktivierung, die Erinnerung kostet nichts extra.
- Hier erscheint auch, wer zwar einen Antrag hat, der aber nicht mit dem Mitglied in eegFaktura verknüpft ist (zum Beispiel nach dem Abgleich oder einer manuellen Aktivierung), oder wessen Antrag nicht in *Bereit zur Aktivierung* oder *Aktiviert* steht.
- In der Edition Standard erscheint der Abschnitt nicht.
- Kann die Liste für eine EEG ohne Anträge in *Bereit zur Aktivierung* nicht geladen werden (zum Beispiel weil eegFaktura nicht erreichbar ist), nennt eine Warnung die RC-Nummer. Hat die EEG solche Anträge, erscheint die allgemeine Warnung der Aktivierungs-Prüfung. Prüfe in beiden Fällen später erneut.

**Zusätzliche Zählpunkte bei Anträgen:** Legst du einem Mitglied mit Antrag später direkt in eegFaktura einen weiteren Zählpunkt an, nennt die Erinnerung zum Antrag ihn mit, sobald er auf die Zustimmung wartet. Sind mehrere Anträge mit dem Mitglied verknüpft, nennt ihn die Erinnerung zum ältesten Antrag. Er folgt dann dessen Grenzen: Ist dieser Antrag schon 3-mal erinnert, wird der zusätzliche Zählpunkt nicht mehr erinnert.

Grenzen, damit niemand zu oft angeschrieben wird:

- die erste Erinnerung frühestens 7 Tage nach dem Import; für Zählpunkte, die nur in eegFaktura angelegt sind, 7 Tage nachdem der Netzbetreiber die Anfrage bestätigt hat (es reicht, wenn ein wartender Zählpunkt so weit ist),
- danach mindestens 7 Tage Abstand,
- höchstens 3 Erinnerungen pro Antrag bzw. Mitglied.

Wartet bei einem Mitglied nichts mehr, beginnt die Zählung beim nächsten „Aktivierung im Core prüfen“ neu. Wartet später wieder ein Zählpunkt, sind erneut bis zu 3 Erinnerungen möglich; der Abstand von 7 Tagen zur letzten bleibt. Die Zeile zeigt dann „Erinnert: 0/3“ mit dem Datum der letzten Erinnerung. Ausnahme: Wechselt ein Mitglied zwischen dem Abschnitt „Nur in eegFaktura“ und einem Antrag (etwa weil sein Antrag importiert oder zur Prüfung zurückgesetzt wird), zählen die beiden getrennt, und der Abstand gilt nicht über den Wechsel hinweg.

Gesperrte Anträge sind im Dialog nicht auswählbar, im Menü ist der Eintrag ausgegraut — jeweils mit dem Grund („wieder ab …", „bereits 3-mal erinnert"). Ob die Wartezeit nach dem Import schon um ist, prüft das Onboarding beim Senden; im Menü des Antrags ist der Eintrag deshalb nur wegen Anzahl oder Abstand ausgegraut. Vor jedem Versand fragt das Onboarding eegFaktura erneut ab: Hat das Mitglied inzwischen zugestimmt, geht keine Mail raus. Jede Erinnerung steht im Verlauf des Antrags („Erinnerung Datenfreigabe gesendet (1/3): …"), Anzahl und Datum der letzten im Antrag unter den Import-Angaben. Setzt du den Import oder den Antrag auf Prüfung zurück, beginnt die Zählung neu — auch beim einfachen Wechsel aus „Bereit zur Aktivierung“ zurück in die Prüfung.

Den Text der Mail legst du in den Einstellungen fest, siehe [Erinnerung zur Datenfreigabe](06-admin-settings.md#erinnerung-zur-datenfreigabe).

Ganz automatisch, ohne Klick, geht es nicht: Ob die Zustimmung schon da ist, weiß nur eegFaktura, und das Onboarding darf dort nur mit deiner Anmeldung nachsehen.

## Dokumente nach eegFaktura hochladen

Du kannst SEPA-Mandat, Beitrittsbestätigung und Beitrittserklärung direkt beim Mitglied in eegFaktura ablegen — dort erscheinen sie unter den Dokumenten des Mitglieds als Vertrag. Hochgeladen wird genau das PDF, das du auch über **Herunterladen ▾** bekommst. Die Beitrittserklärung lässt sich allerdings nur bei Status *Aktiviert* und eingeschalteter Vorstands-Genehmigung hochladen.

![Menü „Nach eegFaktura hochladen“](images/admin-eegfaktura-upload-menu.png)

Das geht erst, wenn das Mitglied in eegFaktura existiert, also ab Status *Importiert* (auch *Bereit zur Aktivierung* und *Aktiviert*). Vorher ist das Menü **Nach eegFaktura hochladen ▾** nicht sichtbar.

Das Hochladen ist eine Pro-Funktion. In Standard ist der Knopf sichtbar, aber ausgegraut und mit **Pro** gekennzeichnet; der Bereich **Dokumente in eegFaktura** bleibt lesbar.

1. Menü **Nach eegFaktura hochladen ▾** öffnen und das Dokument wählen.
2. Der Bestätigungsdialog nennt das Mitglied in eegFaktura, z. B. „Hochladen an Mitglied A015 · Max Mustermann in eegFaktura?". Prüfe den Namen — vor allem nach einer manuellen Aktivierung ohne Import, bei der das Mitglied über die eingetragene Mitgliedsnummer gesucht wird. Kann das Mitglied nicht gefunden werden, zeigt der Dialog den Grund und bietet kein Hochladen an.
3. **Hochladen** klicken. Während der Upload läuft, ist das Menü gesperrt. Danach erscheint eine Erfolgs- oder Fehlermeldung.

Wurde das Dokument schon einmal hochgeladen, fragt ein zweiter Dialog **Erneut hochladen?** nach und nennt das Datum des letzten Uploads. Bestätigst du, liegt das Dokument danach zweimal in eegFaktura; eine überzählige Kopie kannst du dort löschen.

Der Bereich **Dokumente in eegFaktura** listet jeden Versuch mit Dokument, Zeitpunkt, Ergebnis (*hochgeladen* oder *fehlgeschlagen* mit Grund, z. B. „eegFaktura nicht erreichbar"), Auslöser und Admin. Fehlgeschlagene Uploads werden nicht automatisch wiederholt — lade das Dokument später einfach erneut hoch.

![Bereich „Dokumente in eegFaktura“ mit Upload-Protokoll](images/admin-eegfaktura-uploads.png)

Hochgeladen wird immer die **unsignierte** Beitrittserklärung. Die vom Vorstand unterschriebene Fassung musst du weiterhin selbst in eegFaktura beim Mitglied ergänzen.

**Automatisch bei Aktivierung:** Sind in den EEG-Einstellungen Dokumente für den automatischen Upload eingeschaltet, lädt das System sie nach der Aktivierung im Hintergrund hoch. Diese Einträge erscheinen im Bereich **Dokumente in eegFaktura** mit Auslöser **automatisch**; als Admin steht dort, wer die Aktivierung ausgelöst hat. Ein Fehlschlag steht dort als *fehlgeschlagen* — lade das Dokument dann manuell nach. Bereits erfolgreich hochgeladene Dokumente lädt die Automatik nicht erneut hoch. Ändert sich das Mitglied in eegFaktura zwischen Bestätigungsdialog und Upload, bricht der Upload mit „Das Zielmitglied hat sich geändert — bitte erneut versuchen." ab und der Dialog fragt mit dem aktuellen Mitglied erneut.

## Antrag bearbeiten

Als Admin kannst du folgende Felder direkt korrigieren:

- Persönliche Daten und Adresse
- IBAN und Kontoinhaber
- Zählpunkte
- **Zusatzangaben** — Beitrittsdatum, Personen im Haushalt, Wärmepumpe, Warmwasser elektrisch, E-Auto (inkl. Anzahl + Jahres-km), Genossenschaftsanteile, Netzbetreiber-Vollmacht. Es werden nur die Felder angezeigt, die in den EEG-Einstellungen unter „Formular-Felder" auf „Optional", „Pflichtfeld" oder „Admin-Vorgabe" stehen. Ein Feld auf „Ausblenden" erscheint weder im Beitrittsformular noch im Dialog **Bearbeiten**. Willst du es nur selbst pflegen, setze es in den Einstellungen auf „Admin-Vorgabe". Schaltest du „E-Auto“ aus, werden Anzahl und Jahres-Kilometer gelöscht. Bei der Netzbetreiber-Vollmacht bleibt der Zeitpunkt der ersten Zustimmung gespeichert, auch wenn du das Häkchen später entfernst.
- Admin-Notiz (interne Anmerkungen)

Klicke auf **Bearbeiten**, nimm die Änderungen vor und speichere.

### Zusatzinformation bearbeiten

Im Dialog **Bearbeiten** gibt es über der Admin-Notiz immer das mehrzeilige Feld **Zusatzinformation** (höchstens 2000 Zeichen), auch wenn das Feld im Beitrittsformular ausgeblendet ist. Dort hältst du individuelle Absprachen mit dem Mitglied fest, zum Beispiel: „Teilnahmefaktor 50 % im ersten Jahr. Depot: 500 €, Rückzahlung bei Austritt.“ Speichern ohne Änderung lässt den Text stehen; leerst du das Feld, wird die Zusatzinformation entfernt.

Änderst du den Text bei einem eingereichten Antrag (neu, geändert oder geleert), bekommt das Mitglied die E-Mail **„Zusatzinformation zu deinem Antrag geändert“** (bei Unternehmen und Gemeinden „Ihrem Antrag“) mit dem neuen Text bzw. dem Hinweis, dass sie entfernt wurde. Die Kontaktadresse der EEG bekommt eine Kopie. Speichern ohne Textänderung löst keine Mail aus. Verlangt deine EEG die Bestätigung der E-Mail-Adresse und hat das Mitglied sie noch nicht bestätigt, wird der Text gespeichert, aber keine Mail verschickt. Kann die Mail nicht versendet werden, bleibt die Änderung trotzdem gespeichert, und du siehst die Meldung **„Mitglied nicht informiert“** — informiere das Mitglied dann bitte selbst. Wie alle Angaben lässt sich der Text im Dialog **Bearbeiten** in den Status Eingereicht, In Bearbeitung, Info benötigt, Genehmigt und Import fehlgeschlagen ändern; nach dem Import nicht mehr.

Wurde die Mail zurückgehalten, weil das Mitglied seine E-Mail-Adresse noch nicht bestätigt hat, sagt dir ein Hinweis nach dem Speichern das.

![Dialog „Bearbeiten“ mit den Zusatzangaben zwischen Adresse und Zählpunkten](images/admin-edit-zusatzangaben.png)

### Abweichende Adresse eines Zählpunkts

Liegt eine Anlage nicht an der Adresse des Mitglieds, setzt du beim Zählpunkt die Option **Abweichende Adresse für diesen Zählpunkt** und trägst Straße, Hausnummer, PLZ und Ort ein. Das geht bei bestehenden und bei neu hinzugefügten Zählpunkten. Hat das Mitglied im Beitrittsformular schon eine abweichende Adresse angegeben, ist die Option beim Öffnen an und die Felder sind befüllt. Ist die Option an, sind alle vier Felder Pflicht — fehlt eines, speichert der Dialog nicht und markiert die leeren Felder. Schaltest du die Option aus, wird die Adresse beim Speichern entfernt und der Zählpunkt übernimmt wieder die Adresse des Mitglieds. Beispiel: Max Mustermann wohnt in der Musterstraße 1, seine PV-Anlage steht am Anlagenweg 7 in Musterdorf.

![Zählpunkt mit abweichender Adresse im Dialog Bearbeiten](images/admin-edit-meter-address.png)

### Anlagenname eines Zählpunkts

Jeder Zählpunkt hat im Dialog **Bearbeiten** das Feld **Anlagenname**, zum Beispiel „Hauptanlage“ oder „Nebengebäude“. Das Feld ist immer da, auch wenn es im Beitrittsformular ausgeblendet ist. Der Anlagenname wird beim Import als Anlagenbezeichnung nach eegFaktura übernommen.

> **Hinweis:** Änderungen an Antragsdaten werden im Statusverlauf nicht automatisch protokolliert. Nutze die Admin-Notiz für wichtige Vermerke.

> **Hinweis:** Das Speichern der Admin-Notiz aktualisiert ausschließlich das Notizfeld — andere Antragsdaten (Mitgliedstyp, Zählpunkte, Teilnahmefaktor, …) werden dabei nicht überschrieben.

## B2B-Vorbereitung mitsenden

Soll ein Unternehmen, ein Verein oder eine Gemeinde später per Firmenlastschrift (B2B) zahlen, schaltest du im Dialog **Bearbeiten** bei der Einzugsart „Core" den Schalter **„Mitglied für Umstellung auf B2B vorbereiten"** ein. Das Mitglied bekommt dann zwei Mandate: das für die Basislastschrift, mit der du sofort einziehen kannst, und das Firmenlastschrift-Mandat, das es seiner Hausbank vorlegt. In eegFaktura wird das Mitglied mit Basislastschrift angelegt. Sobald die Bank das Firmenlastschrift-Mandat bestätigt hat, stellst du den SEPA-Typ in eegFaktura auf B2B um.

![Schalter „Mitglied für Umstellung auf B2B vorbereiten“](images/admin-edit-b2b-prep.png)

> **Wichtig:** Schalte in den Einstellungen am besten auch *„SEPA-Mandat erst beim Import senden"* ein *(Pro)*. Sonst geht das Basis-Mandat schon beim Einreichen raus, und das Firmenlastschrift-Mandat bekommt das Mitglied erst, wenn du nach der Aktivierung **Erneut senden → SEPA-Mandat** klickst.

Ob die Vorbereitung eingeschaltet ist, steht im Antrag unter „B2B-Vorbereitung: Ja / Nein". In der Antragsliste siehst du das nicht.

## Entwürfe löschen

Hat jemand einen Antrag begonnen, aber nie eingereicht, steht er als „Entwurf“ in der Liste. Mit **Alle Entwürfe löschen** räumst du sie weg. Hast du nach einer EEG gefiltert, werden nur deren Entwürfe gelöscht, sonst die aller deiner EEGs.

## E-Mail erneut senden

Hat ein Mitglied die Eingangsbestätigung nicht bekommen, bitte es zuerst, im Spam-Ordner nachzusehen. Prüfe im Antrag die E-Mail-Adresse und korrigiere sie bei Bedarf über **Bearbeiten**. Danach schickst du die Mail über **Erneut senden → Bestätigungs-Mail** noch einmal.

## Antrag einer anderen EEG zuordnen {#eeg-umzuordnen}

Ist ein Antrag bei der falschen EEG gelandet und betreust du beide, verschiebst du ihn bis zum Genehmigen selbst. Das Mitglied muss nichts neu ausfüllen. So geht es: [Antrag einer anderen EEG zuordnen](05-admin-status.md#eeg-umzuordnen).
