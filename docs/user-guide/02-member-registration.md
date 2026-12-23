# Für Mitglieder: Anmeldung ausfüllen

Du willst einer Energiegemeinschaft (EEG) beitreten? Diese Seite führt dich durch das Online-Formular.

!!! tip "Das brauchst du"
    - **Zählpunktnummer:** Sie steht auf deiner Stromrechnung und im Kundenportal deines Netzbetreibers, beginnt mit `AT` und hat 33 Stellen. Die kürzere Nummer am Gerät ist die Zählernummer, die passt hier nicht. Hast du eine PV-Anlage, hat die Einspeisung einen eigenen Zählpunkt.
    - **IBAN** des Kontos, über das abgerechnet wird
    - **UID-Nummer**, wenn du dich als umsatzsteuerpflichtiges Unternehmen oder als umsatzsteuerpflichtiger Verein anmeldest

    Einen Benutzer oder ein Passwort brauchst du nicht.

## Schritt 1: Registrierungslink öffnen

Jede EEG hat einen eigenen Registrierungslink in der Form:

```
https://member-onboarding.eegfaktura.at/register/RC123456
```

Den Link bekommst du von deiner EEG, zum Beispiel per E-Mail oder auf ihrer Website. Am Ende steht die Nummer der EEG (hier `RC123456`). Oben im Formular siehst du, für welche EEG du dich anmeldest.

![Startseite Registrierungsformular](images/register-form-start.png)

> **Hinweis:** Jede EEG kann ihre Registrierungsseite mit eigenem **Logo**, eigenen **Farben** und Schriftart gestalten. Weicht das Aussehen vom Standard ab, ist das kein Fehler — deine EEG hat ihr eigenes Erscheinungsbild hinterlegt. Erscheint ganz oben ein farbiges Banner wie **„TESTUMGEBUNG"**, bist du auf einer Testseite. Dort kannst du alles ausprobieren, aber keiner EEG beitreten.

## Schritt 2: Mitgliedstyp auswählen

![Mitgliedstyp-Auswahl](images/register-form-mitgliedstyp.png)

Wähle den zutreffenden Mitgliedstyp:

| Typ | Beschreibung |
|-----|-------------|
| **Privatperson** | Natürliche Person |
| **Pauschalierter Landwirt** | Land- und forstwirtschaftlicher Betrieb |
| **Unternehmen** | Einzelunternehmer, GmbH, AG, OG, KG etc. — sowohl regulär umsatzsteuerpflichtig als auch Kleinunternehmerregelung (§ 6 Abs 1 Z 27 UStG) |
| **Gemeinde / öffentliche Körperschaft** | Hoheitsbereich vs. Betrieb gewerblicher Art (BgA) |
| **Verein** | Eingetragener Verein — ideeller Bereich vs. wirtschaftliche Tätigkeit |

Je nach Mitgliedstyp werden unterschiedliche Felder angezeigt (z. B. Firmenname statt Vorname/Nachname). Ob du umsatzsteuerpflichtig bist, fragt das Formular bei **Unternehmen** und **Verein** mit einem eigenen Häkchen ab.

### USt-Pflicht bei Unternehmen und Verein

Bei **Unternehmen** und **Verein** erscheint nach der Typ-Auswahl ein Häkchen:

> ☐ Das Unternehmen ist umsatzsteuerpflichtig (Regelbesteuerung)
>   (bei Verein analog: „Der Verein ist umsatzsteuerpflichtig …")

- **Kein Häkchen** = Kleinunternehmerregelung nach § 6 Abs 1 Z 27 UStG (USt-befreit). Das UID-Feld wird nicht angezeigt — auch wenn dein Unternehmen zufällig eine UID besitzt, wird sie für die Gutschriften der EEG nicht benötigt.
- **Häkchen gesetzt** = Regelbesteuerung. Das UID-Feld erscheint und ist Pflicht — die UID-Nummer wird auf den Einspeisegutschriften der EEG ausgewiesen.

Bei **Gemeinde / öffentliche Körperschaft** gibt es dieses Häkchen nicht, weil sich die Umsatzsteuer dort nach dem einzelnen Zählpunkt richtet (Hoheitsbereich vs. Betrieb gewerblicher Art).

## Schritt 3: Persönliche Daten eingeben

![Persönliche Daten](images/register-form-personendaten.png)

Fülle alle Pflichtfelder aus (mit * markiert):

- **Vorname / Nachname** (bei Privatpersonen und Landwirten)
- **Firmenname** (bei Unternehmen, Gemeinden, Vereinen)
- **E-Mail-Adresse** — hieran erhältst du die Einreichungsbestätigung
- **Telefon** (optional, sofern von deiner EEG aktiviert)

**Ansprechperson (nur Organisationen):** Bei Unternehmen, Vereinen und Gemeinden kannst du — sofern deine EEG das aktiviert hat — mit dem Häkchen **„Ansprechperson angeben"** Name, E-Mail und Telefon einer Kontaktperson eintragen.

Direkt darunter trägst du deine Adresse ein:

![Adresse Rechnungsadresse](images/register-form-adresse.png)

## Schritt 4: Genossenschaftsanteile (nur bei aktivierten EEGs)

![Genossenschaftsanteile](images/register-form-genossenschaft.png)

Wenn deine EEG als Genossenschaft organisiert ist und in den Einstellungen die Anteils-Erfassung aktiviert hat, erscheint ein zusätzlicher Block **„Genossenschaftsanteile"** im Formular:

- **Pflichtanteil je Standort** — der von der EEG festgelegte Mindestwert (z.B. „1 Anteil"). Das ist ein Hinweis, du kannst ihn nicht ändern.
- **Anzahl Anteile gesamt** — Eingabefeld, vorbefüllt mit dem Pflichtwert. Du kannst den Wert nach oben überschreiben (mehr Anteile freiwillig zeichnen), aber nicht darunter.
- **Genossenschaftsanteilswert** und **Gesamtbetrag** stehen darunter und rechnen gleich mit (z.B. „€ 100,00 × 3 = € 300,00").

Siehst du diesen Block nicht, gibt es bei deiner EEG keine Anteile, und der Schritt entfällt.

## Schritt 5: Bankverbindung eingeben

![Bankverbindung](images/register-form-bankverbindung.png)

Gib deine IBAN und den **Kontowortlaut** an (der Name, wie er exakt auf dem Konto- bzw. Bankauszug steht — bei abweichender Schreibweise weist die Bank die Lastschrift zurück). Mit dem Häkchen darunter bestätigst du die Kontodaten und erlaubst der EEG, Beiträge einzuziehen. Je nach EEG ist dieses Häkchen freiwillig.

> **Hinweis:** IBANs aus allen SEPA-Ländern werden akzeptiert (AT, DE, CH, etc.).

**Abweichende Rechnungs-E-Mail (nur Organisationen):** Hat deine EEG das Feld aktiviert, kannst du als Unternehmen, Verein oder Gemeinde mit dem Häkchen **„Abweichende Rechnungs-E-Mail"** eine separate Adresse angeben, an die Rechnungen/Gutschriften gehen sollen.

## Schritt 6: Zählpunkte angeben

![Zählpunkt-Eingabe](images/register-form-metering-points.png)

Gib mindestens einen Zählpunkt an. Wähle zuerst die **Richtung**, danach trägst du die Zählpunktnummer ein.

- **Richtung** — Verbraucher (Strom wird bezogen) oder Erzeuger (Strom wird eingespeist)
- **Faktor** (Teilnahmefaktor) — prozentualer Anteil der Teilnahme an der EEG (Standard: 100 %)
- **Zählpunktnummer** — 33-stellige Nummer im Format `AT...` (steht auf deiner Stromrechnung und im Kundenportal deines Netzbetreibers). Damit du sie leichter abgleichen kannst, ist sie im Feld in Gruppen geteilt: Ländercode, Netzbetreiber, Postleitzahl und danach die 20-stellige Zählpunktnummer in Fünfergruppen, zum Beispiel `AT 003100 00000 00000 00000 00990 02210`. Die Leerzeichen tippst du nicht selbst. Die letzten 20 Stellen können Großbuchstaben und Ziffern enthalten.
  - **Anfang schon eingetragen?** Manche EEGs geben die ersten Stellen vor. Du tippst dann nur den Rest.
  - **Zu wenige Stellen?** Fehlende Stellen füllt das Formular mit Nullen auf, sobald du das Feld verlässt. Vergleiche die Nummer danach mit deiner Stromrechnung.
  - **Richtung geändert?** Dann ist das Feld wieder leer, und du trägst die Nummer neu ein.
- **Erzeugungsform** *(nur bei Erzeuger-Zählpunkten)* — PV, Wasser, Wind oder Biomasse; PV ist vorausgewählt
- **Batteriespeicher vorhanden** *(nur bei PV-Erzeugern)* — setzt du das Häkchen, erscheinen je nach EEG diese Felder:
  - **Größe Batterie (kWh)**
  - **Hersteller Wechselrichter**
  - **Speichersteuerung im Sinne der EEG vorstellbar?** — Ja-/Nein-Häkchen: die EEG könnte deinen Heimspeicher gemeinsam mit anderen Speichern der Mitglieder so steuern, dass die Erzeugung innerhalb der Gemeinschaft optimal genutzt wird. Eine konkrete Steuerung wird separat abgestimmt; das Häkchen ist nur deine grundsätzliche Bereitschaft.
- **Verbrauch Vorjahr / Verbrauch Prognose (kWh)** *(nur bei Verbraucher-Zählpunkten)*
- **Einspeise-Prognose (kWh/Jahr)** *(nur bei Erzeuger-Zählpunkten)*
- **PV-Leistung (kWp)** und **WR-Leistung (kW)** *(nur bei PV-Erzeugern, wenn deine EEG danach fragt)* — installierte Spitzenleistung der Anlage und Leistung des Wechselrichters
- **Einspeiselimit** *(nur bei PV-Erzeugern)* — Darf deine Anlage nur einen Teil ihrer Leistung ins Netz einspeisen, setze das Häkchen „Einspeiselimit vorhanden" und trage den Höchstwert in kW ein.
- **Abweichende Adresse** *(optional)* — das Häkchen blendet vier Adressfelder ein, wenn der Zählpunkt nicht an deiner Wohnadresse liegt. Alle vier Felder müssen ausgefüllt werden, sobald das Häkchen gesetzt ist.

**Am Handy** ist das Feld zu schmal für die ganze Zählpunktnummer. Darunter steht sie deshalb noch einmal vollständig, damit du sie mit der Stromrechnung vergleichen kannst. 

Über **Zählpunkt hinzufügen** kannst du bis zu 10 Zählpunkte angeben.

Solange erst ein Zählpunkt eingetragen ist, erinnert ein Hinweis daran: „Weitere Zählpunkte? Unten hinzufügen und bei „Richtung“ Verbraucher oder Erzeuger korrekt wählen.“ Hast du zum Beispiel eine PV-Anlage, trägst du den Bezug als **Verbraucher** und die Einspeisung als zweiten Zählpunkt als **Erzeuger** ein.

### Teilnahme an einer weiteren Energiegemeinschaft (nur bei aktivierten EEGs)

Hat deine EEG die Frage zur Mehrfachteilnahme eingeschaltet, erscheint direkt nach den Zählpunkten ein eigener Abschnitt. Deine EEG erklärt dort, an welcher weiteren Energiegemeinschaft (z. B. einer Bürgerenergiegemeinschaft) du zusätzlich teilnehmen kannst. Wähle **Ja** oder **Nein** — am Anfang ist nichts ausgewählt, und ohne Auswahl lässt sich der Antrag nicht einreichen. Auf dem Handy stehen die beiden Optionen untereinander.

![Frage zur Mehrfachteilnahme im Beitrittsformular](images/register-form-mehrfachteilnahme.png)

Stellt deine EEG eine Rückfrage zu deinem Antrag, ist deine bisherige Antwort beim Bearbeiten über den Link aus der Mail schon ausgewählt. Du kannst sie dort ändern.

## Schritt 7: Weitere Angaben *(typabhängig)*

Nach der Zählpunkt-Eingabe erscheint — wenn deine EEG danach fragt — der Block „Weitere Angaben". Welche Felder dort sichtbar sind, hängt vom Typ deiner Zählpunkte ab:

- **Aktiv am (Beitrittsdatum)** — gewünschtes Beitritts-/Aktivierungsdatum, sofern von deiner EEG abgefragt.
- **Verbraucher-Zählpunkt vorhanden:** „Personen im Haushalt", „Wärmepumpe vorhanden", „E-Auto vorhanden" (+ optional „Anzahl E-Fahrzeuge" und „Jahres-Kilometer", falls E-Auto = Ja), „Warmwasser elektrisch (Boiler)"
- Bei reinen Erzeuger-Anträgen werden diese Verbraucher-Felder ausgeblendet.

### Zusatzinformation (nur bei aktivierten EEGs)

Hat deine EEG das Feld eingeblendet, steht direkt vor den Einwilligungen ein Textfeld **Zusatzinformation**. Dort trägst du ein, was du mit deiner EEG vereinbart hast, zum Beispiel eine Depotzahlung. Du kannst mehrere Zeilen schreiben, höchstens 2000 Zeichen. Ist das Feld mit Stern (*) markiert, ist es Pflicht. Der Text erscheint in deiner Eingangsbestätigung und später auf deiner Beitrittsbestätigung.

![Feld Zusatzinformation im Beitrittsformular](images/register-form-zusatzinformation.png)

Stellt deine EEG eine Rückfrage, siehst du beim Bearbeiten über den Link aus der Mail den aktuellen Text — auch wenn ihn die EEG eingetragen hat — und kannst ihn ändern. Ändert die EEG den Text später, bekommst du eine E-Mail mit dem neuen Text.

## Schritt 8: Datenschutz und Einreichung

![Einwilligungen](images/register-form-einwilligungen.png)

- Stimme der **Datenschutzerklärung** zu
- Bestätige die **Richtigkeit deiner Angaben**
- Falls deine EEG zusätzliche Pflicht-Dokumente hinterlegt hat (z. B. Satzung), bestätige diese ebenfalls per Häkchen
- Falls deine EEG **Info-Dokumente** verlinkt hat (z. B. Mitgliederinfo, Hausordnung), werden diese nur zur Kenntnisnahme angezeigt — kein Häkchen, aber das Einreichen des Antrags gilt als Kenntnisnahme
- Falls deine EEG die **Netzbetreiber-Vollmacht** verlangt, lies den Volltext der Vollmacht und bestätige sie per Häkchen — damit ermächtigst du die EEG, in deinem Namen Abstimmungen mit dem Netzbetreiber durchzuführen. Stimmst du zu, kannst du optional noch deine **Netzbetreiber-Kundennummer** und die **Inventarnummer eines Zählers** angeben.
- Klicke auf **Antrag einreichen**

Nach der Einreichung erhältst du eine **Bestätigungs-E-Mail** mit deiner Antragsnummer (z. B. `RC123456-2026-0001`). Darin findest du außerdem:

* eine Übersicht deiner Angaben im Mailtext,
* je nach EEG das SEPA-Mandat und die Beitrittserklärung als PDF zum Unterschreiben.

Hast du eine Frage, antworte einfach auf die Mail. Deine Antwort geht direkt an deine EEG.

## Schritt 9: E-Mail-Adresse bestätigen (nur bei aktivierten EEGs)

Wenn deine EEG verlangt, dass du deine E-Mail-Adresse bestätigst, enthält deine Bestätigungs-Mail zusätzlich einen gelben Hinweisblock mit einem Button **„E-Mail-Adresse bestätigen"**. Der Link ist 30 Tage gültig. Erst nach dem Klick wird dein Antrag von der EEG bearbeitet.

In diesem Fall zeigt die Erfolgsmeldung direkt nach dem Einreichen den Hinweis **„Bitte prüfe jetzt dein E-Mail-Postfach und bestätige deine E-Mail-Adresse über den zugesandten Link."** statt der Standard-Meldung „wird nun von unserem Team geprüft".

Verlangt deine EEG das nicht, entfällt dieser Schritt — der Antrag geht direkt in die Bearbeitung.

## Wie es weitergeht {#was-passiert-nach-der-einreichung}

1. **Deine EEG prüft den Antrag.** Fehlt etwas, bekommst du eine E-Mail mit der Rückfrage und dem Knopf **„Antrag online bearbeiten"**. Er öffnet deinen Antrag mit allen bisherigen Angaben. Du korrigierst, was nötig ist, und sendest ihn erneut ab. Der Link funktioniert, bis du das getan hast.
2. **Du unterschreibst, was dir geschickt wird.** Hängt an einer Mail ein SEPA-Mandat oder eine Beitrittserklärung zum Unterschreiben, schick das Dokument unterschrieben an deine EEG zurück. Je nach EEG kommt es gleich nach dem Einreichen oder erst später.
3. **Du gibst deine Daten beim Netzbetreiber frei.** Nach der Aufnahme fragt dein Netzbetreiber, ob die EEG deine Energiedaten bekommen darf. Stimme in seinem Online-Portal zu; die Anleitung dazu bekommst du per E-Mail. **Ohne diese Freigabe nimmst du nicht am Energieaustausch teil.**
4. **Du bist dabei.** Zum Abschluss bekommst du eine Bestätigung per E-Mail, meist die Beitrittsbestätigung als PDF.

Kann deine EEG dich nicht aufnehmen, informiert sie dich in der Regel per E-Mail mit einer Begründung.

!!! question "Keine E-Mail bekommen?"
    Sieh zuerst im Spam-Ordner nach. Ist dort nichts, melde dich bei deiner EEG: Sie kann die Mail noch einmal schicken oder eine falsch geschriebene Adresse korrigieren. Schick das Formular nicht ein zweites Mal ab.
