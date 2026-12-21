# Mitglieder-Registrierung (öffentliches Formular)

Diese Anleitung richtet sich an **neue EEG-Mitglieder**, die sich über das Online-Formular anmelden möchten.

## Schritt 1: Registrierungslink öffnen

Jede EEG hat einen eigenen Registrierungslink in der Form:

```
https://member-onboarding.eegfaktura.at/register/RC123456
```

Der Hostname `member-onboarding.eegfaktura.at` ist für alle EEGs gleich — die EEG wird über den **RC-Code** am Ende der URL (hier `RC123456`) identifiziert. Diesen Link erhältst du von deinem EEG-Betreiber (z. B. per E-Mail oder auf der Website der EEG).

![Startseite Registrierungsformular](images/register-form-start.png)

> **Hinweis:** Jede EEG kann ihre Registrierungsseite mit eigenem **Logo**, eigenen **Farben** und Schriftart gestalten. Weicht das Aussehen vom Standard ab, ist das kein Fehler — deine EEG hat ihr eigenes Erscheinungsbild hinterlegt. Erscheint ganz oben ein farbiges Banner wie **„TESTUMGEBUNG"**, befindest du dich nicht auf dem produktiven System; Eingaben dort sind nur zu Testzwecken.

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

Je nach Mitgliedstyp werden unterschiedliche Felder angezeigt (z. B. Firmenname statt Vorname/Nachname). Die umsatzsteuerliche Einstufung wird nicht im Dropdown erfragt, sondern bei **Unternehmen** und **Verein** über eine eigene Checkbox (siehe unten).

### USt-Pflicht bei Unternehmen und Verein

Bei **Unternehmen** und **Verein** erscheint nach der Typ-Auswahl eine Checkbox:

> ☐ Das Unternehmen ist umsatzsteuerpflichtig (Regelbesteuerung)
>   (bei Verein analog: „Der Verein ist umsatzsteuerpflichtig …")

- **Kein Häkchen** = Kleinunternehmerregelung nach § 6 Abs 1 Z 27 UStG (USt-befreit). Das UID-Feld wird nicht angezeigt — auch wenn dein Unternehmen zufällig eine UID besitzt, wird sie für die Gutschriften der EEG nicht benötigt.
- **Häkchen gesetzt** = Regelbesteuerung. Das UID-Feld erscheint und ist Pflicht — die UID-Nummer wird auf den Einspeisegutschriften der EEG ausgewiesen.

Bei **Gemeinde / öffentliche Körperschaft** gibt es diese pauschale Checkbox bewusst nicht — dort wird die umsatzsteuerliche Einordnung pro Zählpunkt entschieden (Hoheitsbereich vs. Betrieb gewerblicher Art).

## Schritt 3: Persönliche Daten eingeben

![Persönliche Daten](images/register-form-personendaten.png)

Fülle alle Pflichtfelder aus (mit * markiert):

- **Vorname / Nachname** (bei Privatpersonen und Landwirten)
- **Firmenname** (bei Unternehmen, Gemeinden, Vereinen)
- **E-Mail-Adresse** — hieran erhältst du die Einreichungsbestätigung
- **Telefon** (optional, sofern von deiner EEG aktiviert)

**Ansprechperson (nur Organisationen):** Bei Unternehmen, Vereinen und Gemeinden kannst du — sofern deine EEG das aktiviert hat — über die Checkbox **„Ansprechperson angeben"** zusätzliche Felder für Name, E-Mail und Telefon der zuständigen Kontaktperson einblenden.

Direkt darunter erscheint die Adress-Sektion (Wohn-/Rechnungsadresse):

![Adresse Rechnungsadresse](images/register-form-adresse.png)

## Schritt 4: Genossenschaftsanteile (nur bei aktivierten EEGs)

![Genossenschaftsanteile](images/register-form-genossenschaft.png)

Wenn deine EEG als Genossenschaft organisiert ist und in den Einstellungen die Anteils-Erfassung aktiviert hat, erscheint ein zusätzlicher Block **„Genossenschaftsanteile"** im Formular:

- **Pflichtanteil je Standort** — der von der EEG festgelegte Mindestwert (z.B. „1 Anteil"). Reiner Hinweistext, kann nicht geändert werden.
- **Anzahl Anteile gesamt** — Eingabefeld, vorbefüllt mit dem Pflichtwert. Du kannst den Wert nach oben überschreiben (mehr Anteile freiwillig zeichnen), aber nicht darunter.
- **Genossenschaftsanteilswert** und **Gesamtbetrag** werden live berechnet und unterhalb angezeigt (z.B. „€ 100,00 × 3 = € 300,00").

Wenn deine EEG dieses Feature nicht aktiviert hat, ist der Block ausgeblendet und du kannst diesen Schritt überspringen.

## Schritt 5: Bankverbindung eingeben

![Bankverbindung](images/register-form-bankverbindung.png)

Gib deine IBAN und den **Kontowortlaut** an (der Name, wie er exakt auf dem Konto- bzw. Bankauszug steht — bei abweichender Schreibweise weist die Bank die Lastschrift zurück). Mit dem Setzen des Häkchens bei **SEPA-Lastschriftmandat** erteilst du der EEG die Erlaubnis, Beiträge einzuziehen.

> **Hinweis:** IBANs aus allen SEPA-Ländern werden akzeptiert (AT, DE, CH, etc.).

**Abweichende Rechnungs-E-Mail (nur Organisationen):** Hat deine EEG das Feld aktiviert, kannst du als Unternehmen, Verein oder Gemeinde über die Checkbox **„Abweichende Rechnungs-E-Mail"** eine separate Adresse angeben, an die Rechnungen/Gutschriften gehen sollen.

## Schritt 6: Zählpunkte angeben

![Zählpunkt-Eingabe](images/register-form-metering-points.png)

Gib mindestens einen Zählpunkt an. Pro Zählpunkt-Eintrag erscheinen die Felder in zwei Zeilen — zuerst **Richtung** und **Teilnahmefaktor** in einer Zeile, darunter die volle **Zählpunktnummer**. Das ist Absicht: die Richtung bestimmt die Eingabe-Mask der Zählpunktnummer (siehe unten).

!!! warning "Derzeit nur in der Test-Umgebung"
    Die Fünfergruppen in der Zählpunktnummer (siehe unten) sind noch nicht in der Produktiv-Umgebung verfügbar; dort steht die 20-stellige Zählpunktnummer noch in einem Block.

- **Richtung** — Verbraucher (Strom wird bezogen) oder Erzeuger (Strom wird eingespeist)
- **Teilnahmefaktor** — prozentualer Anteil der Teilnahme an der EEG (Standard: 100 %)
- **Zählpunktnummer** — 33-stellige Nummer im Format `AT...` (steht auf deiner Stromrechnung). Damit du sie leichter abgleichen kannst, ist sie im Feld in Gruppen geteilt: Ländercode, Netzbetreiber, Postleitzahl und danach die 20-stellige Zählpunktnummer in Fünfergruppen, zum Beispiel `AT 003100 00000 00000 00000 00990 02210`. Die Leerzeichen tippst du nicht selbst. Die letzten 20 Stellen können Großbuchstaben und Ziffern enthalten.
  - **Prefix-Vorbelegung**: Wenn deine EEG einen Zählpunkt-Prefix für die gewählte Richtung konfiguriert hat, ist dieser bereits eingetragen und kann nicht überschrieben werden — du tippst nur die individuellen letzten Stellen.
  - **Auto-Pad**: Wenn du das Eingabefeld verlässt und weniger Stellen als nötig eingetippt hast, werden fehlende Stellen automatisch mit führenden Nullen zwischen Prefix und deiner Eingabe ergänzt.
  - **Richtungs-Wechsel** löscht das Zählpunkt-Feld, damit der korrekte Prefix für die neue Richtung greifen kann.
- **Erzeugungsform** *(nur bei Erzeuger-Zählpunkten)* — Auswahl PV / Wasser / Wind / Biomasse, Default PV
- **Batteriespeicher vorhanden** *(nur bei PV-Erzeugern)* — Master-Checkbox: nach dem Aktivieren erscheinen die drei Speicher-Felder gemeinsam:
  - **Größe Batterie (kWh)** *(sofern die EEG das Feld konfiguriert hat)*
  - **Hersteller Wechselrichter** *(sofern die EEG das Feld konfiguriert hat)*
  - **Speichersteuerung im Sinne der EEG vorstellbar?** *(sofern die EEG das Feld konfiguriert hat)* — Ja-/Nein-Häkchen: die EEG könnte deinen Heimspeicher gemeinsam mit anderen Speichern der Mitglieder so steuern, dass die Erzeugung innerhalb der Gemeinschaft optimal genutzt wird. Eine konkrete Steuerung wird separat abgestimmt; das Häkchen ist nur deine grundsätzliche Bereitschaft.
- **Verbrauch Vorjahr / Verbrauch Prognose (kWh)** *(nur bei Verbraucher-Zählpunkten)*
- **Einspeise-Prognose (kWh/Jahr)** *(nur bei Erzeuger-Zählpunkten)*
- **PV-Leistung (kWp)** und **WR-Leistung (kW)** *(nur bei PV-Erzeugern, sofern die EEG die Felder konfiguriert hat)* — installierte Spitzenleistung der Anlage und Leistung des Wechselrichters
- **PV-Leistung (kWp)** *(nur bei Erzeuger-Zählpunkten mit Erzeugungsform PV)*
- **Einspeiselimit** *(nur bei PV-Erzeugern)* — Checkbox „Einspeiselimit vorhanden". Bei Ja erscheint ein Eingabefeld für den maximalen Einspeisewert in kW. Hintergrund: manche Netzanschlüsse sind leistungstechnisch beschränkt, sodass nur ein Teil der erzeugten PV-Leistung tatsächlich ins Netz eingespeist werden darf.
- **Abweichende Adresse** *(optional)* — Checkbox einblendet vier Adressfelder, wenn der Zählpunkt nicht an deiner Wohnadresse liegt. Alle vier Felder müssen ausgefüllt werden, sobald die Checkbox aktiviert ist.

**Am Handy** ist das Feld zu schmal für die ganze Zählpunktnummer. Darunter steht sie deshalb noch einmal vollständig in kleiner Schrift, damit du sie mit der Stromrechnung vergleichen kannst. Hat deine EEG einen Prefix vorbelegt, steht er dort schon vor deiner Eingabe.

Über **Zählpunkt hinzufügen** kannst du bis zu 10 Zählpunkte angeben.

Solange erst ein Zählpunkt eingetragen ist, erinnert ein Hinweis daran: „Weitere Zählpunkte? Unten hinzufügen und bei „Richtung“ Verbraucher oder Erzeuger korrekt wählen.“ Hast du zum Beispiel eine PV-Anlage, trägst du den Bezug als **Verbraucher** und die Einspeisung als zweiten Zählpunkt als **Erzeuger** ein.

### Teilnahme an einer weiteren Energiegemeinschaft (nur bei aktivierten EEGs)

Hat deine EEG die Frage zur Mehrfachteilnahme eingeschaltet, erscheint direkt nach den Zählpunkten ein eigener Abschnitt. Deine EEG erklärt dort, an welcher weiteren Energiegemeinschaft (z. B. einer Bürgerenergiegemeinschaft) du zusätzlich teilnehmen kannst. Wähle **Ja** oder **Nein** — am Anfang ist nichts ausgewählt, und ohne Auswahl lässt sich der Antrag nicht einreichen. Auf dem Handy stehen die beiden Optionen untereinander.

![Frage zur Mehrfachteilnahme im Beitrittsformular](images/register-form-mehrfachteilnahme.png)

Stellt deine EEG eine Rückfrage zu deinem Antrag, ist deine bisherige Antwort beim Bearbeiten über den Link aus der Mail schon ausgewählt. Du kannst sie dort ändern.

## Schritt 7: Weitere Angaben *(typabhängig)*

Nach der Zählpunkt-Eingabe erscheint — sofern deine EEG die zugehörigen Felder konfiguriert hat — der Block „Weitere Angaben". Welche Felder dort sichtbar sind, hängt vom Typ deiner Zählpunkte ab:

- **Aktiv am (Beitrittsdatum)** — gewünschtes Beitritts-/Aktivierungsdatum, sofern von deiner EEG abgefragt.
- **Verbraucher-Zählpunkt vorhanden:** „Personen im Haushalt", „Wärmepumpe vorhanden", „E-Auto vorhanden" (+ optional „Anzahl E-Fahrzeuge" und „Jahres-Kilometer", falls E-Auto = Ja), „Warmwasser elektrisch (Boiler)"
- Bei reinen Erzeuger-Anträgen werden diese Verbraucher-Felder ausgeblendet.

> **Hinweis:** Die früheren Felder „Verbrauch Vorjahr/Prognose", „Einspeisung Prognose" und „PV-Leistung (kWp)" werden jetzt **pro Zählpunkt** abgefragt — direkt im jeweiligen Zählpunkt-Block des Formulars, nicht mehr hier im allgemeinen Abschnitt. Bei mehreren Verbraucher- oder Erzeuger-Zählpunkten gibt es entsprechend mehrere Eingaben.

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

Nach der Einreichung erhältst du eine **Bestätigungs-E-Mail** mit deiner Antragsnummer (Format `<RC>-<Jahr>-<NNNN>`, z. B. `RC123456-2026-0001`). Die E-Mail enthält zusätzlich:

* eine PDF-Zusammenfassung deiner Angaben,
* eine Identifikations-Fußzeile mit deiner EEG, damit du die Mail eindeutig zuordnen kannst,
* eine **Reply-To**-Adresse, über die du direkt mit deiner EEG in Kontakt treten kannst (Antworten gehen nicht an ein „noreply"-Postfach).

## Schritt 9: E-Mail-Adresse bestätigen (nur bei aktivierten EEGs)

Wenn deine EEG das Feature **„E-Mail-Bestätigung erforderlich"** aktiviert hat, enthält deine Bestätigungs-Mail zusätzlich einen gelben Hinweisblock mit einem Button **„E-Mail-Adresse bestätigen"**. Der Link ist 30 Tage gültig. Erst nach dem Klick wird dein Antrag von der EEG bearbeitet.

In diesem Fall zeigt die Erfolgsmeldung direkt nach dem Einreichen den Hinweis **„Bitte prüfe jetzt dein E-Mail-Postfach und bestätige deine E-Mail-Adresse über den zugesandten Link."** statt der Standard-Meldung „wird nun von unserem Team geprüft".

Ist das Feature in deiner EEG deaktiviert, entfällt dieser Schritt — der Antrag geht direkt in die Bearbeitung.

## Was passiert nach der Einreichung?

Dein Antrag wird nun vom EEG-Betreiber geprüft. Mögliche nächste Schritte:

- **Rückfragen:** Der EEG-Betreiber kann dich um Ergänzungen bitten. Du erhältst eine E-Mail mit den Rückfragen und einem Button **„Antrag online bearbeiten"**. Über diesen Link öffnest du deinen Antrag mit allen bisherigen Angaben bereits vorausgefüllt, korrigierst die gewünschten Stellen und sendest ihn erneut ab — es entsteht kein neuer Antrag. Nach dem Absenden geht dein Antrag wieder in die Prüfung. (Der Link funktioniert nur, solange dein Antrag in Bearbeitung ist; sobald er geprüft/genehmigt wurde, ist er nicht mehr über diesen Link änderbar.)
- **Genehmigung:** Dein Antrag wird genehmigt und in eegFaktura importiert.
- **Ablehnung:** In Ausnahmefällen kann ein Antrag abgelehnt werden.
