# Einstellungen

Unter **Einstellungen** legst du fest, wie das Onboarding für deine EEG arbeitet. Für den Start reicht der [Schnelleinstieg](01-quickstart.md); hier schlägst du die Einzelheiten nach.

| Tab | Inhalt |
|---|---|
| [Allgemein](#tab-allgemein) | Mitgliederregistrierung aktiv, EEG-Stammdaten aus eegFaktura, Erscheinungsbild der Online-Registrierung *(Pro)* |
| [Formular](#tab-formular) | Einleitungstext, Formular-Felder, Mehrfachteilnahme, Zählpunkt-Prefixes und Genossenschaftsanteile *(Pro)*, Rechtsdokumente mit dem Datenschutz-Schalter |
| [Antrag & Dokumente](#tab-antrag-dokumente-pro) *(Pro)* | E-Mail-Bestätigung, SEPA-Mandat, Beitrittsdokumente |
| [Aktivierung](#tab-aktivierung-pro) *(Pro)* | Aktivierungs-Kriterium, Dokumente nach eegFaktura hochladen, Erinnerung zur Datenfreigabe |
| [Daten & Schnittstellen](#tab-daten-schnittstellen) | Datenweiterleitung und Externe API *(Pro)*, Konfiguration Import / Export |
| [Rechnungen](#tab-rechnungen) | Was die Plattform deiner EEG verrechnet |

Beim Öffnen der Seite ist **Allgemein** aktiv. Über den Tabs steht die Karte [Vertrag & Onboarding-Status](#vertrag-onboarding-status-plattform-buchen).

## EEG auswählen

Betreust du mehrere EEGs, erscheint oben rechts ein Auswahlfeld. Alle Einstellungen beziehen sich auf die gewählte EEG.

Die Liste zeigt Kurzform und RC-Nummer, zum Beispiel `EEG-Test • RC0001`. Die Kurzform kommt aus eegFaktura. Steht dort keine oder hast du die Stammdaten noch nie übernommen, siehst du nur die RC-Nummer.

## Editionen Standard und Pro

Jede EEG nutzt eine von zwei Editionen. Rechts neben der EEG-Auswahl steht die Edition der gewählten EEG und ein Knopf zum Wechseln.

- **Standard** ist der einfache Ablauf: Mitglieder registrieren sich über das Formular, du prüfst den Antrag und importierst ihn nach eegFaktura. Einstellen kannst du Stammdaten, Einleitungstext, Mehrfachteilnahme, Rechtsdokumente, Import / Export und diese Formularfelder: Telefon, Geburtsdatum, Teilnahmefaktor, Bankname, Beitrittsdatum, Rechnungs-E-Mail, Anlagenname, Anlagennummer, Trafo, Netzbetreiber-Vollmacht und Kontaktperson (Name, E-Mail, Telefon).
- **Pro** umfasst alles darüber hinaus: eigenes Erscheinungsbild, Zählpunkt-Prefixes, Genossenschaftsanteile, die übrigen Formularfelder, die Tabs **Antrag & Dokumente** und **Aktivierung**, Datenweiterleitung, externe API sowie im Antrag **Nach eegFaktura hochladen** und **Erinnerung Datenfreigabe**.

In Standard sind Pro-Funktionen sichtbar, aber ausgegraut und mit **Pro** gekennzeichnet. In diesem Handbuch steht bei ihnen **„(Pro)“** in der Überschrift.

Preise und eine Entscheidungshilfe findest du unter [Kosten und Editionen](09-costs.md). Welche Edition bei der Aktivierung eines Mitglieds galt, zeigt der Antrag. Wechseln kannst du selbst; auch der Plattform-Betreiber kann das.

### Auf Pro wechseln

Klicke **Auf Pro wechseln**. Der Dialog nennt die Preise beider Editionen; ist kein Preis hinterlegt, steht dort „laut Vertrag“. Du bestätigst, dass du deine EEG vertreten darfst, und kannst alle Pro-Funktionen sofort nutzen. Der Pro-Preis gilt für Mitglieder, die ab jetzt erstmals aktiviert werden.

### Auf Standard wechseln

Der Wechsel auf Standard ist **nicht rückgängig zu machen**. Der Dialog listet vorher auf, was bei deiner EEG zurückgesetzt oder gelöscht wird:

- Alle Pro-Einstellungen gehen auf ihren Standardwert zurück, eigene Farben werden verworfen.
- Formularfelder außerhalb der Standard-Liste werden ausgeblendet.
- Der Schlüssel der externen API wird widerrufen. Ein eigenes Formular auf eurer Website kann dann keine Anträge mehr einreichen.
- Die Konfigurationen der Datenweiterleitung werden gelöscht, wartende Läufe abgebrochen. Lade fertige Dateien vorher herunter.

Auch laufende Anträge können betroffen sein; der Dialog nennt sie:

- **Bestätigung der E-Mail-Adresse offen:** Die Bestätigung entfällt, du kannst den Antrag direkt prüfen. Automatisch abgelehnt wird er nicht mehr. Schon verschickte Bestätigungslinks funktionieren weiter.
- **Warten auf die Aktivierung:** Hattest du „mindestens ein Zählpunkt aktiv“ eingestellt, gilt ab der nächsten Prüfung wieder das Standard-Kriterium.
- **Andere offene Anträge** laufen mit den Standard-Einstellungen weiter. Zum Beispiel entsteht beim Import kein SEPA-Mandat mehr.

!!! warning "Derzeit nur in der Test-Umgebung"
    In der Produktiv-Umgebung werden Anträge ohne bestätigte E-Mail-Adresse auch nach dem Wechsel auf Standard noch nach 30 Tagen abgelehnt.

Setze das Häkchen **Ich verstehe, dass das nicht rückgängig zu machen ist** und bestätige. Schon aktivierte Mitglieder behalten ihre Edition. Wechselst du später wieder auf Pro, richtest du die Pro-Funktionen neu ein.

## Automatischer Abgleich mit eegFaktura

Wenn du dich anmeldest, prüft das System **einmal pro Tag und EEG** im Hintergrund, ob deine offenen Anträge schon als Mitglieder in eegFaktura existieren. So bleibt kein Antrag liegen, wenn du ein Mitglied von Hand in eegFaktura angelegt hast.

- **Treffer:** IBAN **und** E-Mail-Adresse stimmen überein. Andere Daten werden nicht verglichen.
- **Was passiert:** Der Antrag übernimmt die Mitgliedsnummer aus eegFaktura, falls er noch keine hat. Im Verlauf steht dann **„In eegFaktura erfasst (automatischer Abgleich)"**. Du musst nichts tun.
- **Was nicht passiert:** Eine vorhandene Mitgliedsnummer wird nie überschrieben. Gehört die Nummer schon zu einem anderen Antrag (z. B. zwei Familienmitglieder mit gleicher IBAN und E-Mail), wird der zweite Antrag verknüpft, bekommt aber keine Nummer.

## Speichern {#speichern-auto-speichern-tab-wechsel-schutz}

Das meiste speichert sich von selbst. Nur längere Texte haben einen eigenen Knopf:

| Bereich | Speichern-Verhalten |
|---|---|
| **Einstellungen** — alle Schalter und Felder in den Tabs Allgemein, Antrag & Dokumente und Aktivierung sowie Zählpunkt-Prefixes, Genossenschaftsanteile und der Datenschutz-Schalter im Tab Formular | **Automatisch**, kurz nachdem du etwas geändert hast. Oben steht „Speichert…" bzw. „Gespeichert". Verlangt ein Schalter weitere Angaben, wird erst gespeichert, wenn sie da sind (siehe unten). |
| **Einleitungstext** (Tab Formular) | Mit dem Knopf **„Speichern"**. Zur Sicherheit speichert das System außerdem 30 Sekunden nach der letzten Änderung von selbst. |
| **Formular-Felder** (Tab Formular) | **Automatisch.** Oben in der Karte steht „Speichert…" bzw. „Gespeichert". |
| **Mehrfachteilnahme** (Tab Formular), **Erinnerung zur Datenfreigabe** (Tab Aktivierung) | Nur mit dem Knopf **„Speichern"**. |
| **Liste der Rechtsdokumente, Externe API, Datenweiterleitung, Import/Export** | Jede Aktion (Hinzufügen, Bearbeiten, Löschen, Schlüssel-Generieren …) wird **sofort** gespeichert. |

**Wenn noch eine Angabe fehlt**

Zwei Schalter verlangen weitere Angaben:

- **Genossenschaftsanteile erfassen** → benötigt „Pflichtanteile je Standort" + „Anteilswert in Euro"
- **SEPA-Feld für ausgewählte Mitgliedstypen auf optional setzen** → benötigt mindestens einen ausgewählten Mitgliedstyp

Fehlen sie, erscheint direkt unter dem Schalter ein gelber Hinweis:

> **Änderungen werden gespeichert, sobald die folgenden Pflichtfelder ausgefüllt sind:**
> - Anteilswert in Euro (aktuell leer)

Weil alle Einstellungen gemeinsam gespeichert werden, blockiert eine fehlende Angabe auch Änderungen in anderen Tabs. Unter der Status-Anzeige steht dann, in welchem Tab sie fehlt. Sobald du sie einträgst, wird gespeichert.

**Schaltest du einen Schalter aus**, werden die Angaben dazu gelöscht. Schaltest du ihn später wieder ein, gibst du sie neu ein.

**Schutz vor Datenverlust:** Wechselst du den Tab, die EEG oder die Edition, werden offene Änderungen zuerst gespeichert. Geht das nicht oder fehlt noch ein Klick auf **Speichern**, fragt die Seite nach: „Hier bleiben“ oder „Verwerfen und … wechseln“. „Verwerfen“ setzt alle genannten Bereiche zurück. Ein oranger Punkt am Tab zeigt ungespeicherte Änderungen; schließt du die Seite, warnt dich der Browser.

## Vertrag & Onboarding-Status (Plattform buchen)

Über den Tabs steht eine Zeile mit dem Vertragsstatus deiner EEG, zum Beispiel „Plattform noch nicht gebucht" oder „Plattform gebucht & aktiviert". Die Buchung ist die Voraussetzung dafür, die Mitgliederregistrierung einzuschalten.

![Karte „Vertrag & Onboarding-Status“ vor der Buchung](images/admin-settings-contract.png)

Was es kostet, steht unter [Kosten und Editionen](09-costs.md).

- **Zuerst Stammdaten übernehmen:** Der Knopf **Plattform buchen** ist erst bedienbar, wenn du im Tab Allgemein auf **Aus eegFaktura aktualisieren** geklickt hast und EEG-Name, Adresse und Kontakt-E-Mail gefüllt sind.
- **Plattform buchen:** Mit der Bestätigung von **AGB** und **AVV** (Auftragsverarbeitungsvertrag) buchst du die Plattform. Mit **Anmeldung absenden** schließt du die Buchung ab; sie schaltet deine EEG **sofort frei**. Du erhältst direkt eine Willkommens-Mail mit dem Beleg.

Das Formular verlinkt AGB, AVV und Preisblatt und zeigt die Preise beider Editionen. Du bestätigst außerdem die Edition deiner EEG (wechseln kannst du vorher oben auf der Seite) und dass du deine EEG vertreten darfst. Buchen kannst du nur für EEGs, die zu deinem Login gehören.

**Nach der Buchung** zeigt die Karte, welcher Fassung deine EEG wann und durch wen zugestimmt hat. **Beleg (PDF)** lädt die Bestätigung herunter.

**Warum zuerst buchen?** Der AVV regelt, wie die Daten deiner Mitglieder verarbeitet werden. Erst wenn er vorliegt, dürfen über das Formular personenbezogene Daten erfasst werden.

### Neue AGB und AVV bestätigen

Gibt es eine neue Fassung von AGB und AVV, erscheint nach dem Anmelden ein Dialog. Er fasst die wichtigsten Änderungen zusammen und listet deine EEGs, die noch nicht zugestimmt haben.

1. Setze oben einmal die drei Bestätigungen (AGB, AVV, Vertretungsbefugnis). Sie gelten für alle EEGs darunter.
2. Bestätige je EEG die Edition und klicke **Zustimmen**. Ist der Knopf grau, steht daneben, was fehlt. Du kannst auch nur für einen Teil deiner EEGs zustimmen.
3. Du bekommst den Beleg per E-Mail, ebenso die Kontaktadresse der EEG. Er steht auch auf der Karte unter **Beleg (PDF)**.

**Später** schließt den Dialog. Ein gelber Streifen erinnert dich weiter; **Jetzt ansehen** öffnet den Dialog wieder.

**EEGs ohne Buchung** stehen gesammelt in der Zeile „Noch nicht gebucht“. Ein Klick auf den Namen führt zur Buchung, dort stimmst du der neuen Fassung gleich mit zu. Ist ihr Anmeldeformular ausgeschaltet, erinnert der Streifen nicht an sie.

**Ohne Zustimmung gilt ab 1. Jänner 2027:**

| | Gebuchte EEG | EEG ohne Buchung |
|---|---|---|
| **Anmeldeformular** | nimmt weiter Anträge an | nimmt keine Anträge an |
| **Anträge ansehen, bearbeiten, exportieren, löschen** | möglich | möglich |
| **Anträge prüfen, übernehmen, aktivieren** | gesperrt | gesperrt |

Im Antrag steht dann statt der Status-Buttons ein Hinweis mit **Jetzt bestätigen**. Die Aktivierungs-Prüfung lässt gesperrte EEGs aus und nennt sie in einer Meldung; die Liste „Datenfreigabe ausständig“ bekommst du trotzdem. Sobald du zustimmst, geht alles sofort wieder. Stimmst du bis 31. März 2027 nicht zu, endet der Vertrag.

---

## Tab „Allgemein“

Öffentliche Registrierung ein- und ausschalten, EEG-Stammdaten aus eegFaktura und das Erscheinungsbild der Online-Registrierung.

![Tab Allgemein](images/admin-settings-eeg.png)

### Mitgliederregistrierung aktiv

![Mitgliederregistrierung aktiv](images/admin-settings-eeg-registration.png)

Der Schalter ganz oben steuert, ob der öffentliche Registrierungslink für deine EEG aktiv ist.

- **Aktiv**: Interessenten können sich über den Registrierungslink anmelden.
- **Inaktiv**: Besucher des Registrierungslinks erhalten eine Fehlermeldung. Bestehende Anträge sind davon nicht betroffen.

Unter dem Schalter steht der Registrierungslink deiner EEG. Mit **Kopieren** übernimmst du ihn in die Zwischenablage, zum Beispiel für eure Website oder eine E-Mail an Interessenten. Der Link steht auch da, wenn die Registrierung ausgeschaltet ist; Besucher sehen dann die Fehlermeldung.

**Erst Plattform buchen:** Der Schalter lässt sich nur einschalten, wenn deine EEG die Plattform gebucht hat (AGB + AVV, siehe oben). Vorher ist er **ausgegraut**; das Info-Symbol daneben erklärt, warum. Neue EEGs starten mit ausgeschalteter Registrierung. Schalte sie erst ein, wenn deine Einstellungen passen.

### Stammdaten

Neun Werte werden direkt aus eegFaktura übernommen und lassen sich hier nicht ändern (kleines Schloss-Symbol). Stimmt etwas nicht, korrigiere es in eegFaktura und klicke hier auf **Aus eegFaktura aktualisieren**.

| Feld | Verwendung im Onboarding |
|---|---|
| **Gemeinschafts-ID** | Excel-Export (Spalte B), eegFaktura-Import |
| **EEG-Name** | Antrags-PDF, Willkommens- und Bestätigungs-Mail, SEPA-Mandat (Langform aus eegFaktura) |
| **EEG-Kurzform** | Anzeige in den Auswahllisten und in der Antragsliste (z. B. `EEG-Test`). Ist sie leer, steht dort die RC-Nummer. |
| **Straße, Hausnummer, PLZ, Ort** | SEPA-Mandat, Adressblock im Anschreiben |
| **Creditor-ID** | SEPA-Mandat (Pflichtfeld für gültige Lastschrift) |
| **Kontakt-E-Mail** | Empfänger-Adresse für die Admin-Benachrichtigung bei jedem neuen Antrag |
| **Logo** | Erscheint oben rechts auf Beitrittsbestätigung und SEPA-Mandat. Max 256 KB, PNG/JPEG/GIF. Bei größeren Logos in eegFaktura erscheint nach dem Aktualisieren ein oranger Hinweis unter der Logo-Vorschau („Logo überschreitet 256 KB"). |

**Die Anzeige oben auf der Karte:**

- **Grün — „Synchron mit eegFaktura · Stand: DD.MM. HH:MM"**: alles in Ordnung.
- **Orange — „Stammdaten weichen von eegFaktura ab."**: in eegFaktura hat sich etwas geändert. **„Details anzeigen ▾"** zeigt die Unterschiede, **„Aus eegFaktura aktualisieren"** übernimmt sie.
- **Grau — „eegFaktura ist gerade nicht erreichbar"**: vorübergehender Ausfall. Es gilt weiter der zuletzt übernommene Stand.

**Beim ersten Mal** sind die Felder leer. Klicke einmal auf „Aus eegFaktura aktualisieren".

### Erscheinungsbild der Online-Registrierung *(Pro)*

> Pro-Funktion: in Standard ausgegraut.

![Erscheinungsbild der Online-Registrierung](images/admin-settings-eeg-brand.png)

Die öffentliche Mitglied-werden-Seite (`/register/<RC-Nummer>`) kannst du an die Farben deiner EEG anpassen. Am schnellsten geht es mit einer der 22 **Vorlagen**; danach änderst du bei Bedarf einzelne Farben.

#### Vorlage wählen

Wähle oben eine Vorlage. Sie füllt alle acht Farben und die Schriftart aus und überschreibt dabei, was bisher eingestellt war. Danach kannst du jedes Feld noch anpassen. Es gibt helle und dunkle Vorlagen; bei allen ist die Schrift gut lesbar.

#### Acht Farbfelder, Schriftart und Ecken

| Feld | Wirkt auf |
|---|---|
| **Hauptfarbe** | Knöpfe, Strich im Kopf |
| **Text auf Hauptfarbe** | Schrift auf Knöpfen |
| **Akzent** | Hervorhebungen |
| **Text auf Akzent** | Schrift auf Akzent-Flächen |
| **Hintergrund** | Seiten-Hintergrund |
| **Text** | Standard-Textfarbe |
| **Karten-Hintergrund** | Formularkarten und Boxen |
| **Text auf Karten** | Schrift in Formularen |

Klicke auf das farbige Quadrat, um eine Farbe auszuwählen, oder gib den Farbcode ein (z. B. `#1c3a28`). Rahmen und Zwischentöne berechnet das System selbst.

Die **Schriftart**-Auswahl steht direkt darunter: Sans-Serif (Standard Inter), Serif (Georgia), Monospace (SF Mono) oder System-UI (die Schrift des Geräts).

Daneben wählst du die **Ecken**: Eckig (Standard), Leicht, Mittel oder Deutlich. Die Rundung gilt für Karten, Eingabefelder, Auswahllisten, Knöpfe und Hinweise auf der Mitglied-werden-Seite; Kontrollkästchen bleiben fast eckig. Lädst du danach eine Vorlage, bleibt die gewählte Rundung erhalten. Änderst du nur Schriftart oder Ecken und keine Farbe, bleiben die Farben der Vorlage unverändert.

![Auswahl Schriftart und Ecken](images/admin-settings-eeg-brand-font-radius.png)

#### Live-Vorschau und Kontrast-Check

Die **Live-Vorschau** zeigt sofort, wie das Formular aussehen wird. Daneben prüft das System, ob die Schrift auf Hauptfarbe, Akzent und Hintergrund gut lesbar ist. Ist der Kontrast zu gering (unter 4,5:1), wird nicht gespeichert, und du siehst, welche beiden Farben nicht zusammenpassen.

#### Kopf und Fuß der Seite

Außer den Farben zeigt die Mitglied-werden-Seite:

- **EEG-Logo**: das Logo aus eegFaktura, rechts im Kopf. Ohne Logo bleibt das Blitz-Symbol.
- **EEG-Name**: links im Kopf, statt des Schriftzugs „eegFaktura".
- **Fuß**: „Powered by eegFaktura".

#### Wo deine Farben nicht erscheinen

Die Seite, auf der das Mitglied seine E-Mail-Adresse bestätigt, die Verwaltung und die E-Mails behalten das Standard-Aussehen.

#### Beispiel

Die Muster-EEG wählt die Vorlage **Green (shadcn, Hell)** und ändert nur die **Hauptfarbe** auf ihr dunkleres Grün `#1c3a28` und **Text auf Hauptfarbe** auf Weiß `#ffffff`. Die Kontrast-Prüfung ist zufrieden, die Änderungen werden automatisch gespeichert. Beim nächsten Laden zeigt das Formular die neuen Farben.

---

## Tab „Formular“

Alles, was das Beitrittsformular betrifft: Einleitungstext, Felder, Mehrfachteilnahme, Zählpunkt-Prefixes, Genossenschaftsanteile und Rechtsdokumente.

### Einleitungstext

![Einleitungstext](images/admin-settings-intro.png)

Der Einleitungstext steht über dem Formular. Begrüße damit neue Mitglieder oder sag ihnen, was sie bereithalten sollen.

Unterstützte Formatierungen: **Fett**, *Kursiv*, Listen und Links. Wenn das Feld leer bleibt, wird ein Standardtext angezeigt.

Klicke auf **Speichern**, um den Text zu übernehmen.

### Formular-Felder & Zählpunktfelder

![Formular-Felder](images/admin-settings-fields.png)

Hier legst du fest, welche optionalen Felder im Registrierungsformular angezeigt werden.

> In Standard kannst du die Felder der [Standard-Liste](#editionen-standard-und-pro) einstellen. Die übrigen stehen ausgegraut darunter und bleiben im Formular ausgeblendet.

Für jedes Feld stehen vier Zustände zur Verfügung:

| Zustand | Beschreibung |
|---------|--------------|
| **Ausblenden** | Das Feld ist im Registrierungsformular nicht sichtbar. |
| **Optional** | Das Feld wird angezeigt, muss aber nicht ausgefüllt werden. |
| **Pflichtfeld** | Das Feld muss vom Mitglied ausgefüllt werden. |
| **Admin-Vorgabe** | Das Mitglied sieht das Feld nicht. Du trägst den Wert im Antrag über **Bearbeiten** ein. |

#### Kennzeichen neben den Feldern {#typabhangige-sichtbarkeit-badges}

Ein farbiges Kennzeichen zeigt, **wann** das Feld im Formular erscheint. Das gilt auch für Pflichtfelder: Ein Pflichtfeld mit `Verbraucher` wird nur verlangt, wenn es einen Verbraucher-Zählpunkt gibt. Stehen mehrere Kennzeichen da, müssen alle zutreffen.

| Kennzeichen | Das Feld erscheint nur … |
|---|---|
| `Verbraucher` | bei einem Verbraucher-Zählpunkt |
| `Einspeisung` | bei einem Erzeuger-Zählpunkt |
| `PV` | bei der Erzeugungsform PV |
| `Privat/Landwirt` | bei Privatpersonen und Landwirten |
| `Org-Typen` | bei Unternehmen, Vereinen und Gemeinden |
| `+E-Auto` | wenn das Mitglied „E-Auto vorhanden“ mit Ja beantwortet |
| `+Speicher` | nach dem Häkchen „Batteriespeicher vorhanden“ |
| `+Ansprechperson`, `+Rechnungs-E-Mail`, `+Vollmacht` | nach dem jeweiligen Häkchen im Formular |

Das **Info-Symbol** daneben erklärt die Bedingung in Worten.

#### Antragsteller-Felder

![Antragsteller-Felder](images/admin-settings-fields-applicant.png)

Felder, die einmal pro Antrag erfasst werden.

#### Zählpunkt-Felder

![Zählpunkt-Felder](images/admin-settings-fields-metering.png)

Felder, die pro Zählpunkt im Mitgliedsformular erscheinen — bei mehreren Zählpunkten entsprechend mehrfach.

#### Spezielle konfigurierbare Felder

Alle Felder dieser Liste außer dem Teilnahmefaktor sind anfangs ausgeblendet.

- **Netzbetreiber-Vollmacht:** Das Mitglied erlaubt der EEG, in seinem Namen mit dem Netzbetreiber zu handeln. Der Text ist vorgegeben. Bei `Pflichtfeld` lässt sich der Antrag ohne das Häkchen nicht einreichen. Frag vorher bei deinem Netzbetreiber nach, ob er eine Vollmacht braucht:
    - **Netz OÖ** verlangt sie, wenn die EEG für das Mitglied handelt. Stell das Feld auf `Pflichtfeld` oder `Optional`.
    - **Salzburg Netz** arbeitet nicht mit Vollmachten, sondern mit Kundennummer und Vertragskontonummer. Lass das Feld auf `Ausblenden`. Die Vertragskontonummer fragt das Formular nicht ab.
- **Netzbetreiber Kundennummer, Inventarnummer eines Zählers** *(Pro)*: erscheinen nur, wenn das Mitglied die Vollmacht erteilt.
- **Größe Batterie, Hersteller Wechselrichter** *(Pro)*: Angaben zum Speicher einer PV-Anlage.
- **Speichersteuerung im Sinne der EEG vorstellbar?** *(Pro)*: Das Mitglied ist einverstanden, dass die EEG seinen Speicher gemeinsam mit anderen steuert. Auch als `Pflichtfeld` wird nur gefragt, wer einen Speicher hat.
- **Verbrauch Vorjahr, Verbrauch Prognose** *(Pro)*: je Verbraucher-Zählpunkt.
- **Einspeise-Prognose** *(Pro)*: pro Jahr, je Erzeuger-Zählpunkt.
- **PV-Leistung (kWp)** *(Pro)*: installierte Spitzenleistung je PV-Zählpunkt.
- **Einspeiselimit (kW)** *(Pro)*: wenn der Netzanschluss begrenzt ist. Das Mitglied wählt Ja oder Nein und gibt bei Ja den Wert ein.
- **Bankname:** Die IBAN reicht meist. Blende das Feld nur ein, wenn du den Namen der Bank brauchst.
- **Teilnahmefaktor (%):** mit 100 % vorbelegt und anfangs `Optional`, das Mitglied kann ihn also ändern. Bei `Ausblenden` oder `Admin-Vorgabe` gelten 100 %. Beitrittsbestätigung, Mail und Excel-Export zeigen ihn immer.

#### Zusatzinformation

Mit dem Feld **Zusatzinformation** *(Pro)* können Mitglieder individuelle Absprachen eintragen, etwa zu Teilnahmefaktor, Depot oder Besicherung. Anfangs ist es ausgeblendet.

![So erscheint das Feld Zusatzinformation im Beitrittsformular](images/register-form-zusatzinformation.png)

- **Optional** oder **Pflichtfeld:** Direkt vor den Einwilligungen steht ein Textfeld mit höchstens 2000 Zeichen.
- **Ausblenden** oder **Admin-Vorgabe:** Das Feld erscheint nicht im Formular. Über **Bearbeiten** im Antrag kannst du den Text trotzdem immer eintragen.

Ist der Text ausgefüllt, steht er auf Beitrittsbestätigung und Beitrittserklärung, in den Mails zum Antrag und im Daten-Export. Nach eegFaktura wird er nicht übertragen. Anträge über die externe API kennen das Feld nicht.

### Mehrfachteilnahme

Arbeitet deine EEG mit einer Bürgerenergiegemeinschaft (BEG) oder einer anderen Energiegemeinschaft zusammen? Dann frag neue Mitglieder gleich beim Beitritt, ob sie auch dort teilnehmen möchten. Das geht in beiden Editionen.

![Bereich Mehrfachteilnahme](images/admin-settings-mehrfachteilnahme.png)

- **Schalter** „Frage zur Mehrfachteilnahme im Beitrittsformular anzeigen": anfangs aus. Ist er an, muss das Mitglied nach den Zählpunkten **Ja** oder **Nein** wählen.
- **Überschrift:** höchstens 200 Zeichen, darf leer bleiben.
- **Erklärungstext:** Platz für eine Beschreibung der Partner-Gemeinschaft und einen Link zu ihr.
- **Frage:** höchstens 300 Zeichen, Pflicht bei eingeschaltetem Schalter.

Überschrift und Frage sind neutral vorbelegt. Passe sie an, z. B. „Möchtest du zusätzlich bei der Muster-BEG teilnehmen?", und klicke auf **Speichern**; dieser Bereich speichert nicht automatisch.

Die Antwort steht im [Antrag](04-admin-applications.md#mehrfachteilnahme), in den Mails zum neuen Antrag, auf Beitrittsbestätigung und Beitrittserklärung sowie im Daten-Export (Spalte **Mehrfachteilnahme**). Nach eegFaktura wird sie **nicht** übertragen: Mitglieder mit Ja legst du in der zweiten Gemeinschaft selbst an.

Schaltest du die Frage aus, bleiben gespeicherte Antworten erhalten. Ältere Anträge ohne Antwort zeigen „keine Angabe".

### Weitere Formular-Optionen *(Pro)*

> Pro-Funktion: in Standard ausgegraut.

#### Zählpunkt-Prefixes

![Zählpunkt-Prefixes](images/admin-settings-eeg-mp-prefix.png)

Eine Zählpunktnummer hat 33 Stellen. Beginnen die Nummern in deiner EEG meist gleich (gleicher Netzbetreiber, gleiche Postleitzahl), gibst du den Anfang hier vor. Das Mitglied tippt dann nur noch den Rest.

- **Verbraucher-Prefix**: Anfang für Verbraucher-Zählpunkte.
- **Einspeisungs-Prefix**: Anfang für Einspeise-Zählpunkte.
- Du kannst auch nur eines von beiden vorgeben. Bei der anderen Richtung tippt das Mitglied alle Stellen nach „AT" selbst.

**Format**: `AT`, danach Ziffern (Stellen 3–13), ab Stelle 14 auch Großbuchstaben, höchstens 33 Stellen. Leerzeichen, Punkte und Bindestriche entfernt das System. Die **Vorschau** unter dem Feld zeigt, wie viele Stellen das Mitglied noch eintippt.

Im Formular ist der Anfang fest eingetragen. Fehlende Stellen füllt das System mit Nullen auf: Aus `12345` wird `[Prefix]000000000012345`.

!!! warning "Nur vorgeben, wenn der Anfang für alle passt"
    Ein Zählpunkt mit einem anderen Anfang wird beim Absenden abgelehnt.

#### Genossenschaftsanteile

![Genossenschaftsanteile](images/admin-settings-eeg-cooperative.png)

Nur relevant für EEGs, deren Rechtsträger eine Genossenschaft ist:

- **Genossenschaftsanteile erfassen**: Das Formular bekommt einen eigenen Block, in dem das Mitglied die Anzahl seiner Anteile einträgt und den Gesamtbetrag sieht.
- **Pflichtanteile je Standort**: So viele Anteile muss ein Mitglied mindestens zeichnen. Mehr ist möglich.
- **Genossenschaftsanteilswert**: Preis pro Anteil in Euro.

Änderungen gelten für neue Anträge. Liegt ein bestehender Antrag unter einem später erhöhten Pflichtanteil, zeigt er einen orangen Hinweis. Die Anteile stehen im Antrag und auf der Beitrittsbestätigung, nach eegFaktura werden sie **nicht** übertragen.

### Rechtsdokumente

![Rechtsdokumente](images/admin-settings-legal.png)

Hier hinterlegst du Dokumente deiner EEG, z. B. Satzung oder Nutzungsbedingungen. Die Eingangsbestätigung an das Mitglied führt jedes mit Link und Vermerk auf. Für jedes Dokument wählst du:

| Modus | Anzeige im Formular | Was wird protokolliert |
|---|---|---|
| **Mitglied muss zustimmen** | Häkchen im Formular. Ohne Häkchen kann der Antrag nicht abgesendet werden. | „Zugestimmt am …" mit Zeitstempel im Antrag und im Beitrittsbestätigungs-PDF. |
| **Nur zur Information** | Das Dokument erscheint als Link im Block „Zur Information", kein Häkchen. | „Kenntnis genommen am …" mit Zeitstempel — die Kenntnisnahme erfolgt implizit mit dem Absenden des Antrags. |

Ein freiwilliges Häkchen gibt es nicht.

#### Standard-Datenschutzerklärung anzeigen

Der Schalter **Standard-Datenschutzerklärung im Registrierungsformular anzeigen** ist anfangs an. Den Text legt der Plattform-Betreiber für alle EEGs fest. Schalte ihn nur aus, wenn du eine eigene Datenschutzerklärung als Dokument hinterlegt hast.

Die Standard-Datenschutzerklärung sagt den Mitgliedern, dass Anträge gespeichert bleiben, bis deine EEG sie löscht. Lösche abgelehnte Anträge deshalb, sobald du sie nicht mehr brauchst.

#### Dokument hinzufügen

![Dokument hinzufügen — Dialog](images/admin-settings-legal-add.png)

1. Klicke auf **Dokument hinzufügen**.
2. Gib einen Titel und die URL des Dokuments ein.
3. Wähle **„Mitglied muss zustimmen"** oder **„Nur zur Information"**.
4. Klicke auf **Speichern**.

> **Tipp: Links mit Versionsnummer verwenden.** Gespeichert wird nur der Link, nicht das Dokument. Lade eine geänderte Fassung deshalb unter einem **neuen** Link hoch (z. B. `…/alb-2026-10.pdf`), statt die Datei zu ersetzen. So bleibt nachvollziehbar, welche Fassung ein Mitglied bestätigt hat.

> **Beispiel Lieferbedingungen (ALB) und Informationsblatt:** Seit 1. 10. 2026 müssen beide neuen Mitgliedern nachweislich vor Vertragsabschluss zur Verfügung stehen (§ 69 Abs 1 Z 2 ElWG; ob das für deine EEG gilt, hängt u. a. von der Anlagengröße ab). Lege dafür zwei Dokumente mit **„Mitglied muss zustimmen"** an, und ein weiteres, falls eure AGB ein eigenes Dokument sind.

#### Dokument bearbeiten oder löschen

Mit **Bearbeiten** und **Löschen** änderst oder entfernst du Einträge, mit den Pfeilen die Reihenfolge.

---

## Tab „Antrag & Dokumente“ *(Pro)*

> Alle Einstellungen dieses Tabs sind Pro-Funktionen; in Standard sind sie ausgegraut.

Was beim und nach dem Absenden eines Antrags passiert: E-Mail-Bestätigung, SEPA-Mandat und die Beitrittsdokumente.

### E-Mail-Bestätigung

![E-Mail-Adresse bestätigen](images/admin-settings-eeg-email-confirm.png)

Ist der Schalter an, bekommt das neue Mitglied in der Eingangsbestätigung einen Knopf „E-Mail-Adresse bestätigen". Erst nach dem Klick wechselt der Antrag auf **„E-Mail bestätigt"** und du kannst ihn bearbeiten. Bis dahin steht er auf „Eingereicht" und zeigt eine Warnung.

Das lohnt sich, wenn du oft Spam-Anträge oder Tippfehler in der E-Mail-Adresse hast. Teste es mit einem eigenen Antrag.

Kommt die Mail nicht an, schickst du im Antrag mit **Erneut senden → Bestätigungs-Link** einen neuen Link; der alte wird ungültig. Nach 30 Tagen ohne Bestätigung wird der Antrag automatisch abgelehnt.

Schaltest du die Einstellung aus, werden unbestätigte Anträge nicht mehr automatisch abgelehnt, und du prüfst sie wie alle anderen. Schaltest du sie wieder ein, gilt die ursprüngliche Frist erneut: Was seit mehr als 30 Tagen unbestätigt ist, wird dann innerhalb eines Tages abgelehnt. Dasselbe gilt, wenn du so einen Antrag einer EEG zuordnest, die die Bestätigung verlangt. Ausgenommen sind Anträge, die du gerade in Bearbeitung hast.

!!! warning "Derzeit nur in der Test-Umgebung"
    In der Produktiv-Umgebung werden unbestätigte Anträge auch nach dem Ausschalten noch nach 30 Tagen abgelehnt.

### SEPA-Mandat

![SEPA-Lastschriftmandat](images/admin-settings-eeg-sepa.png)

Das System erzeugt für jedes SEPA-Mitglied automatisch ein Mandat-PDF. Zwei Schalter entscheiden, wie das PDF aussieht und wann es verschickt wird.

**Was immer gilt:**

- Im Mitglieder-Formular steht das Häkchen für die Lastschrift direkt unter den Kontodaten. Es ist Pflicht, außer du stellst es für einzelne Mitgliedstypen auf [optional](#sepa-feld-fur-ausgewahlte-mitgliedstypen-auf-optional-setzen).
- Das SEPA-Mandat-PDF wird automatisch erzeugt (sofern die EEG-Stammdaten — Name, Adresse, Creditor-ID — vollständig sind).
- Die Bankverbindung ist im Formular immer Pflicht.

#### Unterschrift und Zeitpunkt {#welche-toggle-kombination-ergibt-was}

- **Im CORE-Mandat den elektronischen Audit-Trail nutzen (statt manueller Unterschrift)** — entscheidet, ob auf dem Mandat für die Basislastschrift (CORE) die elektronische Zustimmung mit Datum und Uhrzeit steht (Audit-Trail) oder ein Unterschriftenfeld.
- **SEPA-Mandat erst beim Import senden (Mandatsreferenz = Mitgliedsnummer)** — entscheidet, ob das Mandat sofort mit der Eingangsbestätigung rausgeht (ohne Mandatsreferenz, die trägst du später von Hand ein) oder erst beim Import (Mandatsreferenz = Mitgliedsnummer).

Drei gültige Kombinationen:

| Audit-Trail | Erst beim Import | Was passiert |
|---|---|---|
| **aus** *(Standard)* | **aus** *(Standard)* | Das Mandat kommt sofort mit der Eingangsbestätigung und hat ein Unterschriftenfeld. Das Mitglied unterschreibt und schickt es zurück. Die Mandatsreferenz trägst du von Hand ein. |
| **aus** | **an** | Das Mandat kommt beim Import und hat ein Unterschriftenfeld. Das Mitglied unterschreibt und schickt es zurück. Mandatsreferenz = Mitgliedsnummer. |
| **an** | **an** *(automatisch gesetzt)* | Das Mandat kommt beim Import, mit der elektronischen Zustimmung. Das Mitglied muss nichts zurückschicken. Mandatsreferenz = Mitgliedsnummer. Du bekommst eine Kopie zur Ablage per E-Mail. |

Schaltest du den Audit-Trail ein, gilt „erst beim Import" automatisch mit: Vorher gibt es noch keine Mitgliedsnummer, das Mandat wäre unvollständig.

**Fehlende Stammdaten:** Fehlen Name, Adresse oder Creditor-ID deiner EEG, erscheint eine gelbe Warnung. Solange sie fehlen, wird kein Mandat erzeugt.

**Eigene Mandatsreferenz:** Willst du statt der Mitgliedsnummer eine eigene Referenz verwenden, trag sie im Antrag über **Bearbeiten** im Feld **Mandatsreferenz** ein. Sie hat Vorrang und geht beim Import nach eegFaktura mit. Auf einem Mandat, das schon mit der Eingangsbestätigung verschickt wird, steht sie nicht.

#### B2B-Firmenlastschrift

Mandate für die Firmenlastschrift (B2B, für Unternehmen, Gemeinden und Vereine) kommen **immer** erst beim Import, mit der Mitgliedsnummer als Mandatsreferenz. Dafür gibt es einen eigenen Schalter:

- **Im B2B-Mandat den elektronischen Audit-Trail nutzen (statt manueller Unterschrift)** — wirkt unabhängig vom Schalter für die Basislastschrift.

Auch hier bekommst du die Kopie zur Ablage per E-Mail.

**So steht die elektronische Zustimmung auf dem Mandat:**

> *Der Kunde hat der Musterstadt EEG am 21.05.2026 um 11:50 Uhr auf elektronischem Weg seine Zustimmung zum SEPA-Lastschriftmandat erteilt. Seine E-Mail-Adresse wurde verifiziert.*

- **Datum und Uhrzeit** sind der Moment, in dem das Mitglied das Formular abgesendet hat.
- **Der letzte Satz** steht nur da, wenn das Mitglied seine Adresse vor dem Erzeugen des Mandats über den Bestätigungslink bestätigt hat. Im Mandat aus der Eingangsbestätigung fehlt er deshalb immer.
- **Die IP-Adresse** wird gespeichert, steht aber nicht im PDF. Fehlt sie bei einem älteren Antrag, hat das Mandat trotz Audit-Trail ein Unterschriftenfeld.

#### Von Basislastschrift auf Firmenlastschrift {#firmenlastschrift-b2b-und-vorbereitungs-toggle}

Eine Firmenlastschrift funktioniert erst, wenn das Mitglied das Mandat bei seiner Hausbank hinterlegt hat. Bis dahin lehnt die Bank jeden Einzug ab. Im Antrag hast du über **Bearbeiten** zwei Wege:

| | Weg 1: gleich Firmenlastschrift | Weg 2: zuerst Basislastschrift |
|---|---|---|
| **Einstellung im Antrag** | Einzugsart *Firmenlastschrift (B2B)* | Einzugsart *Basislastschrift (CORE)* und Schalter **„Mitglied für Umstellung auf B2B vorbereiten"** |
| **Mandate an das Mitglied** | Firmenlastschrift | beide |
| **Einziehen kannst du** | erst nach der Bestätigung der Bank | sofort |
| **Danach** | nichts mehr zu tun | SEPA-Typ in eegFaktura auf B2B umstellen |

Eine Basislastschrift kann das Mitglied acht Wochen lang zurückbuchen lassen, eine Firmenlastschrift nicht. Bei Weg 2 erinnert dich ein gelber Hinweis in den Mails an die Umstellung in eegFaktura.

**Beispiel (Weg 2):** Die Musterbetrieb GmbH bekommt beim Import beide Mandate in einer Mail. Du ziehst sofort per Basislastschrift ein. Drei Wochen später bestätigt die Hausbank das Firmenlastschrift-Mandat, und du stellst den SEPA-Typ in eegFaktura um.

#### SEPA-Feld für ausgewählte Mitgliedstypen auf optional setzen

Nicht jede EEG verlangt von allen Mitgliedern eine Lastschrift. Mit diesem Schalter machst du das Häkchen für ausgewählte Mitgliedstypen freiwillig, zum Beispiel für Vereine, die lieber überweisen.

- **An:** Du wählst, für welche Mitgliedstypen die Lastschrift freiwillig ist. Setzt das Mitglied das Häkchen nicht, steht im Antrag „Kein SEPA", und es wird kein Mandat erzeugt.
- **Aus (Standard):** Alle Mitglieder müssen der Lastschrift zustimmen.

**IBAN und Kontowortlaut bleiben Pflicht**, weil eegFaktura für jedes Mitglied eine Bankverbindung verlangt.

Damit du solche Fälle nicht übersiehst, steht im Antrag über der Bankverbindung ein blauer Hinweis „Kein SEPA-Lastschriftmandat erteilt", und auch die Mails an deine EEG weisen darauf hin. Die Bezahlung vereinbarst du dann direkt mit dem Mitglied.

Der Schalter wirkt nur auf neue Anmeldungen über das Formular. Bei einem bestehenden Antrag änderst du die Einzugsart über **Bearbeiten**.

### Beitrittsdokumente

#### Beitrittserklärung vom Mitglied unterschreiben lassen

Für EEGs, die eine schriftliche Beitrittserklärung brauchen, z. B. Genossenschaften. Das Mitglied unterschreibt sie (händisch oder mit ID Austria) und schickt sie an die EEG zurück.

Ist der Schalter an, bekommt die Beitrittserklärung eine Unterschriftszeile für das Mitglied (bei Organisationen: zeichnungsberechtigte Person). Sie geht als eigenes PDF in derselben Mail wie das SEPA-Mandat hinaus:

| Einstellung „SEPA-Mandat erst beim Import“ | Mitglied mit SEPA-Mandat | Mitglied ohne SEPA-Mandat |
|---|---|---|
| aus | Eingangsbestätigung (direkt nach dem Absenden) | Eingangsbestätigung |
| an | Mail beim Import (mit Mitgliedsnummer) | Eingangsbestätigung |

**Mit Vorstands-Genehmigung** hat die Beitrittserklärung zwei Unterschriftszeilen: zuerst das Mitglied, dann der Vorstand. Der Vorstand unterschreibt das Exemplar, das vom Mitglied zurückgekommen ist.

**Nicht automatisch verschickt** wird die Beitrittserklärung in diesen Fällen. Hol sie im Antrag über **Herunterladen** und schick sie selbst:

- Der Antrag wurde eingereicht, bevor du den Schalter eingeschaltet hast, und die passende Mail ist schon draußen.
- Du aktivierst ohne Import oder markierst den Antrag als manuell importiert.
- Du stellst den Antrag vor dem Import auf „kein SEPA“ um, obwohl das Mandat erst beim Import kommen sollte, oder das Mandat kann beim Import nicht erzeugt werden.
- Du willst sie nach dem Import noch einmal schicken. Die Mail beim Import lässt sich nicht erneut senden.

**Halte die EEG-Stammdaten vollständig.** Fehlt etwa die Creditor-ID, kommt die Beitrittserklärung bei der Basislastschrift schon mit der Eingangsbestätigung. Ergänzt du die Daten vor dem Import, bekommt das Mitglied sie ein zweites Mal.

Das unterschriebene Exemplar legst du selbst in eegFaktura ab. Automatisch hochgeladen wird die Beitrittserklärung nur mit Vorstands-Genehmigung, und dann ohne Unterschrift.

##### Vertragstext der Beitrittserklärung

Hier trägst du eigene Vereinbarungen ein, z. B. Preise, Geltung der Satzung, Geschäftsanteil oder Mitgliedsbeitrag. Der Text erscheint als Abschnitt **Vereinbarungen** auf jeder Beitrittserklärung und Beitrittsbestätigung, auch ohne den Schalter oben. Absprachen mit einzelnen Mitgliedern gehören in die [Zusatzinformation](#zusatzinformation).

- Reiner Text mit Absätzen, höchstens 5.000 Zeichen. Leer heißt: kein Abschnitt.
- Zeichen wie ≥, ✓ oder Emojis kann das PDF nicht darstellen. Am Feld steht dann, was du ersetzen musst (z. B. „mind.“ statt „≥“).
- Änderst du den Text, zeigen neue Downloads den aktuellen Stand. Schon verschickte PDFs bleiben, wie sie sind.

#### Beitrittserklärung vom Vorstand genehmigen lassen

Für EEGs, deren Statuten einen Beschluss über die Aufnahme verlangen.

**Schalter an:** Beim Aktivieren geht eine Beitrittserklärung mit Unterschriftszeile für den Vorstand an die Kontakt-E-Mail der EEG. Der Vorstand unterschreibt sie und schickt sie selbst an das Mitglied. Vom Onboarding bekommt das Mitglied keine Beitrittsbestätigung.

**Schalter aus (Standard):** Das Mitglied bekommt die Beitrittsbestätigung automatisch als PDF.

**Voraussetzung:** In den Stammdaten muss eine Kontakt-E-Mail stehen. Fehlt sie, lässt sich der Antrag nicht aktivieren, und du siehst eine Fehlermeldung.

**Beitrittserklärung herunterladen:** Im Antrag über **Herunterladen → Beitrittserklärung**, jederzeit und auch ohne diesen Schalter.

#### Beitrittsbestätigung an die EEG senden

Für EEGs, die die Bestätigung selbst überreichen und etwa eine persönliche Nachricht ergänzen wollen.

**Schalter an:** Beim Aktivieren geht die Beitrittsbestätigung nur an die Kontakt-E-Mail der EEG. Du leitest sie an das Mitglied weiter; **das Mitglied bekommt vom System nichts**.

**Schalter aus (Standard):** Das Mitglied bekommt die Beitrittsbestätigung direkt, die Kontaktadresse der EEG eine Kopie.

**Voraussetzung:** eine Kontakt-E-Mail in den Stammdaten. Fehlt sie, ist der Schalter gesperrt. Trag sie in eegFaktura ein und klicke im Tab **Allgemein** auf „Aus eegFaktura aktualisieren".

Ist die Vorstands-Genehmigung eingeschaltet, hat dieser Schalter keine Wirkung. Dann geht nur die Beitrittserklärung an die EEG.

---

## Tab „Aktivierung“ *(Pro)*

> Alle Einstellungen dieses Tabs sind Pro-Funktionen; in Standard sind sie ausgegraut. Ohne Pro gilt das Aktivierungs-Kriterium „Mitglied wurde laut eegFaktura in die EEG aufgenommen“, es wird nichts automatisch hochgeladen, und Erinnerungen zur Datenfreigabe lassen sich nicht senden.

Wann ein Mitglied als aktiviert gilt, welche Dokumente dabei nach eegFaktura gehen, und der Text der Erinnerung zur Datenfreigabe.

### Aktivierung

#### Aktivierungs-Kriterium

![Aktivierungs-Kriterium](images/admin-settings-eeg-activation.png)

Steuert, wann ein Antrag von **„Bereit zur Aktivierung"** auf **„Aktiviert"** wechselt. Dabei bekommt das Mitglied automatisch die Beitrittsbestätigung mit PDF (und der EEG-Kontakt eine Kopie).

Zwei Optionen:

- **Variante A — „Mitglied wurde laut eegFaktura in die EEG aufgenommen"** (Standard):
  Das Mitglied ist in eegFaktura aktiv. Empfohlen für EEGs, die die formale Aufnahme erst nach Abschluss der Netzbetreiber-Anmeldung sehen wollen.

- **Variante B — „Für die Mitgliedschaft im EEG ist mindestens ein Zählpunkt aktiv"**:
  Mindestens ein Zählpunkt des Mitglieds ist beim Netzbetreiber fertig angemeldet. Damit aktivierst du Mitglieder, sobald der erste Zählpunkt angemeldet ist, ohne auf die Aufnahme des Teilnehmers in eegFaktura zu warten.

Das Kriterium gilt, wenn du in der Antragsübersicht auf **„Aktivierung im Core prüfen"** klickst. Mit **Als aktiv markieren** im Antrag aktivierst du unabhängig davon.

#### Dokumente bei Aktivierung automatisch nach eegFaktura hochladen

Mit drei Schaltern legst du fest, welche Dokumente beim Wechsel auf „Aktiviert" automatisch beim Mitglied in eegFaktura abgelegt werden — jedes Dokument einzeln:

- **SEPA-Mandat automatisch hochladen**
- **Beitrittsbestätigung automatisch hochladen**
- **Beitrittserklärung (unsigniert) automatisch hochladen**

Alle drei sind anfangs **aus**. Hochgeladen wird nur, was es für den Antrag gibt; die Beitrittserklärung nur mit **Vorstands-Genehmigung**, und zwar **ohne Unterschrift**. Die unterschriebene Fassung legst du selbst in eegFaktura ab. Willst du dort nur diese haben, lass den dritten Schalter aus.

Der Upload läuft nach der Aktivierung im Hintergrund. Das Ergebnis steht im Antrag unter **Dokumente in eegFaktura**. Mit **Nach eegFaktura hochladen ▾** holst du einen fehlgeschlagenen Upload nach. Dasselbe Dokument wird beim selben Mitglied nicht zweimal automatisch hochgeladen.

**Nicht automatisch hochgeladen** wird,

- wenn du ohne Import aktivierst: Eine vertippte Mitgliedsnummer würde die Dokumente sonst dem falschen Mitglied zuordnen. Lade sie von Hand hoch; der Dialog zeigt dir vorher das Mitglied.
- wenn der Plattform-Vertrag deiner EEG ausgesetzt ist.
- wenn deine Anmeldung während einer langen Aktivierungs-Prüfung abläuft: Der Upload bricht dann für die übrigen Anträge ab. Prüfe unter **Dokumente in eegFaktura**, was fehlt.

### Erinnerung zur Datenfreigabe

Im Bereich **Erinnerung zur Datenfreigabe** legst du den Text der [Erinnerung zur Datenfreigabe](04-admin-applications.md#erinnerung-zur-datenfreigabe) fest. Er gilt für Antragsteller und für [Mitglieder, die nur in eegFaktura angelegt sind](04-admin-applications.md#mitglieder-die-nur-in-eegfaktura-angelegt-sind). Das Senden der Erinnerung ist eine Pro-Funktion.

![Einstellung „Erinnerung zur Datenfreigabe“ mit leerem Editor](images/admin-settings-consent-reminder.png)

- **Text der Erinnerung:** ersetzt den mittleren Absatz der Mail. Anrede, Liste der betroffenen Zählpunkte, Gruß und Kontakt deiner EEG stehen immer drin.
- **Leer lassen:** Dann steht dort ein Standardtext. Er bittet das Mitglied, im Online-Portal seines Netzbetreibers den Zugriff auf seine Energiedaten freizugeben.
- **Vorschau:** zeigt die Mail mit Beispieldaten, auch vor dem Speichern.
- **Speichern:** nur über den Knopf, nicht automatisch.

Firmen und Gemeinden bekommen die Mail in der Sie-Form, alle anderen in der Du-Form. Formuliere deinen Text deshalb am besten ohne direkte Anrede, z. B. „Bitte die Freigabe im Portal des Netzbetreibers erteilen …“.

![Vorschau der Erinnerung mit dem Standardtext](images/admin-settings-consent-reminder-preview.png)

Tipp: Habt ihr in eegFaktura die Mail zur Freigabe-Aufforderung angepasst, etwa mit einer Anleitung für euren Netzbetreiber, nimm Bezug darauf oder wiederhole die wichtigsten Schritte.

---

## Tab „Daten & Schnittstellen“

Daten an andere Systeme weitergeben, die externe Registrierungs-API und die Konfiguration als Datei sichern oder übertragen.

### Datenweiterleitung

> Pro-Funktion: in Standard sind die Konfigurationen ausgegraut und „Erneut ausführen“ gesperrt. Bisherige Läufe bleiben im Reiter **Jobs** sichtbar; ihre Dateien gibt es nur 24 Stunden lang.

![Datenweiterleitung](images/admin-settings-datenweiterleitung.png)

Übergib Antragsdaten als **Excel- oder CSV-Datei** an andere Systeme, zum Beispiel an eure Buchhaltung oder Mitgliederverwaltung. Du legst fest, welche Felder die Datei enthält, in welcher Reihenfolge und mit welchen Spaltenüberschriften.

#### Daten weiterleiten

Aus der **Antragsliste**:
1. Anträge ankreuzen
2. **Datenweiterleitung** klicken → Export-Konfiguration wählen → der Export läuft im Hintergrund

Aus dem **Antragsdetail**:
- Knopf **Datenweiterleitung** oben rechts, für diesen einen Antrag.

#### Welche Felder gibt es

- **Stammdaten und Zählpunkt-Daten:** was das Mitglied im Formular eingibt, z. B. Name, Adresse, IBAN.
- **Einstellbare Formularfelder**, z. B. Beitrittsdatum oder Wärmepumpe: haben nur einen Wert, wenn das Feld unter [Formular-Felder](#formular-felder-zahlpunktfelder) nicht ausgeblendet ist.
- **Zusammengesetzte Felder**, mit **„· automatisch"** gekennzeichnet: zum Beispiel **Name**, das bei Organisationen den Firmennamen liefert und sonst Vor- und Nachname.
- **Zeitpunkte**, die das System setzt: **Eingereicht am**, **Importiert am** und **Aktiviert am**.

> **Beitrittsdatum oder Aktiviert am?** Das Beitrittsdatum trägt das Mitglied im Formular ein. Ist die Spalte leer, ist das Feld wahrscheinlich ausgeblendet. Willst du wissen, seit wann ein Mitglied aktiv ist, nimm **Aktiviert am**.

#### Zeilen-Modus: pro Mitglied oder pro Zählpunkt

Der **Zeilen-Modus** im Editor bestimmt, wie Mitglieder mit mehreren Zählpunkten in der Datei stehen:

- **Eine Zeile pro Mitglied** (Standard): Mehrere Werte stehen in einer Zelle, getrennt durch einen senkrechten Strich, z. B. `3000 | 1500`. Nur hier gibt es Summen-Felder wie *Jahresverbrauch (Summe)* und die Spalte *Zählpunkte (Liste)*.
- **Eine Zeile pro Zählpunkt:** Jeder Zählpunkt hat eine eigene Zeile, die Mitgliedsdaten wiederholen sich. Beim Umschalten werden gewählte Summen-Spalten entfernt; ein Hinweis nennt sie.

Sortiert wird nach Mitgliedsnummer. Mitglieder ohne Nummer stehen am Ende.

#### Bisherige Läufe {#job-ubersicht}

![Datenweiterleitung Jobs](images/admin-settings-datenweiterleitung-jobs.png)

Der Reiter **Jobs** zeigt alle bisherigen Läufe (Status, Anzahl Anträge, Zeitpunkt, Ergebnisdatei). Die Ergebnisdatei kannst du **24 Stunden** lang herunterladen, danach steht der Lauf auf „Abgelaufen". Mit **Erneut ausführen** erzeugst du sie neu. Schlägt ein Lauf fehl, bekommt die Kontaktadresse deiner EEG eine E-Mail.

> **DSGVO-Hinweis:** Beim Hinzufügen sensibler Felder (IBAN, Geburtsdatum) zu einer Exportkonfiguration erscheint eine Warnung. Achte darauf, dass du diese Daten im anderen System verwenden darfst.

### Externe API

> Pro-Funktion: in Standard ausgegraut. Beim Wechsel auf Standard wird ein aktiver API-Schlüssel widerrufen.

![Externe API](images/admin-settings-api.png)

> Diesen Abschnitt brauchst du nur, wenn jemand für euch ein eigenes Formular programmiert, zum Beispiel für eure Website.

Über die externe API reicht ein eigenes Formular Anträge ein. Dafür braucht es einen API-Key. Den siehst du **nur einmal**, direkt nach **API-Key generieren**. Kopiere ihn sofort und behandle ihn wie ein Passwort: Er gehört auf den Server, nie in den Code, der im Browser läuft.

- **Neuen Key generieren** macht den bisherigen sofort ungültig. Eine laufende Anbindung funktioniert erst mit dem neuen Key wieder.
- **Key widerrufen** schaltet die Schnittstelle ab.

#### Nutzung der API

Die API kann genau eines: einen Antrag einreichen. Der Key bestimmt, für welche EEG.

**Beispiel-Aufruf** mit `curl`:

```bash
curl -X POST https://member-onboarding.eegfaktura.at/api/external/v1/applications \
  -H "Authorization: Bearer moak_dein32stelligerkeyhier...." \
  -H "Content-Type: application/json" \
  -d '{
    "memberType": "private",
    "firstname": "Max",
    "lastname": "Mustermann",
    "email": "max.mustermann@example.org",
    "residentStreet": "Musterstraße",
    "residentStreetNumber": "1",
    "residentZip": "8010",
    "residentCity": "Graz",
    "iban": "AT61 1904 3002 3457 3201",
    "accountHolder": "Max Mustermann",
    "privacyAccepted": true,
    "sepaMandateAccepted": true,
    "meteringPoints": [
      {
        "meteringPoint": "AT0010000000000000001000000000001",
        "direction": "CONSUMPTION",
        "participationFactor": 100
      }
    ]
  }'
```

Bei Erfolg antwortet die API mit Status `201`, der `id` und der `referenceNumber` des Antrags. Er steht dann auf „Eingereicht" und wird geprüft wie jeder andere.

- **Limits je Key:** 10 Anfragen pro 60 Sekunden und 200 Einreichungen pro Tag (UTC). Darüber antwortet die API mit `429` und dem Header `Retry-After`.
- **Pflichtfelder:** wie im öffentlichen Formular. Für `private` und `farmer` sind `firstname` und `lastname` Pflicht, für `company`, `municipality` und `association` ist es `companyName`.
- **IP-Adresse des Mitglieds:** Gib sie im Feld `submitterIp` mit (z. B. `"203.0.113.42"`), wenn du das elektronische SEPA-Mandat nutzt. Ohne sie hat das Mandat ein Unterschriftenfeld.

Die vollständige technische Beschreibung bekommst du auf Anfrage beim Plattform-Betreiber.

### Konfiguration Import / Export

![Konfiguration Import/Export](images/admin-settings-import-export.png)

Hier sicherst du die Einstellungen deiner EEG als Datei oder überträgst sie auf eine andere EEG. Das ist nützlich,

- um mehrere EEGs gleich einzustellen,
- um vor größeren Änderungen den jetzigen Stand zu sichern.

#### Export

![Export-Bereich](images/admin-settings-import-export-export.png)

Du exportierst einzelne Bereiche oder alles zusammen (**Komplett-Bundle**):

| Bereich | Inhalt |
|---|---|
| EEG-Einstellungen | Einleitungstext, Datenschutz-Schalter, E-Mail-Bestätigung, SEPA-Mandat, Zählpunkt-Prefixes, Genossenschaftsanteile, Beitrittsdokumente mit Vertragstext, Aktivierungs-Kriterium und Upload-Schalter, Erscheinungsbild, Mehrfachteilnahme, Text der Erinnerung. **Nicht enthalten:** Stammdaten aus eegFaktura und der Schalter „Mitgliederregistrierung aktiv" |
| Formular-Felder | Welche Felder ausgeblendet, optional, Pflicht oder Admin-Vorgabe sind |
| Rechtsdokumente | Alle Dokumente mit Titel, Link und Art der Zustimmung |
| Datenweiterleitungs-Konfig | Alle Export-Einstellungen |

Der Dateiname enthält RC-Nummer und Zeitpunkt.

#### Import mit Vorschau {#import-mit-diff-preview}

![Import-Bereich](images/admin-settings-import-export-import.png)

1. **Datei hochladen** — eine Datei aus dem Export (`.json`, höchstens 1 MB). Eine fehlerhafte Datei wird abgelehnt.
2. **Vorschau prüfen** — sie zeigt je Bereich, was dazukommt, sich ändert oder wegfällt.
3. **Bereiche auswählen** — nur ausgewählte werden übernommen.
4. **Apply** klicken — nach einer Rückfrage gelten alle ausgewählten Bereiche; bei einem Fehler wird nichts geändert. Rückgängig machen lässt sich das nicht. Exportiere deshalb vorher den jetzigen Stand.

**Import in eine EEG mit Standard:** Pro-Einstellungen aus der Datei werden nicht übernommen, sie bleiben auf dem Standardwert. Die Vorschau listet sie unter **„Pro – wird nicht übernommen“**. Die Edition der EEG ändert ein Import nie.

---

## Tab „Rechnungen“

### Deine Rechnungen {#plattform-abrechnungs-rechnungen}

Hier siehst du, was der Plattform-Betreiber deiner EEG je Quartal verrechnet. Was es kostet und wie abgerechnet wird, steht unter [Kosten und Editionen](09-costs.md).

![Tab Rechnungen](images/admin-settings-rechnungen.png)

> **Rechnung per E-Mail:** Solange die automatische Abrechnung für deine EEG noch nicht läuft, steht oben im Tab: *Die Rechnung für die Plattform-Nutzung bekommst du derzeit gesondert per E-Mail und zahlst sie per Überweisung.* Die Beträge im Tab rechnet die Plattform aus und stehen auf `Vorschau`; maßgeblich ist die Rechnung, die du per E-Mail bekommst.

> **Kostenlose Nutzung:** Hat deine EEG mit dem Plattform-Betreiber eine kostenlose Nutzung vereinbart, steht oben im Tab *Eure EEG nutzt die Plattform kostenlos.* statt der Kosten-Vorschau. Beim Wechsel auf Pro steht dann statt der Preise „kostenlos“.

#### Was du hier siehst

| Spalte | Bedeutung |
|---|---|
| **Quartal** | Z. B. Q1/2026 — das abgerechnete Kalenderquartal |
| **Status** | `Vorschau` (unverbindlich, noch nicht zahlungspflichtig), `Versandt`, `Bezahlt`, `Überfällig`, `Storniert` oder `Gutschrift` |
| **Brutto** | Endbetrag inkl. USt für dieses Quartal |
| **Versandt** | Wann die Rechnung an dich ging |
| **Bezahlt** | Wann deine Zahlung eingegangen ist |
| **Rechnungs-Nr.** | Nummer der Rechnung |

Die Liste ist nur zum Ansehen; die Rechnung selbst bekommst du per E-Mail. Ist noch nichts zu verrechnen, steht dort „Noch keine Rechnungen erzeugt". Die Karte oben zeigt, wie viele der 5 Gratis-Aktivierungen verbraucht sind.

#### So wird abgerechnet {#was-im-hintergrund-passiert}

Am Quartalsende zählt das System, wie viele Mitglieder zum ersten Mal aktiviert wurden, getrennt nach Standard und Pro. Kleine Beträge wandern ins nächste Quartal desselben Jahres. Mehr dazu und was bei offenen Rechnungen gesperrt wird, steht unter [Kosten und Editionen](09-costs.md#rechnung-und-zahlung).

**SEPA-Mandat:** Sobald die automatische Abrechnung startet, bekommst du per E-Mail ein vorbereitetes Lastschriftmandat. Ergänze Kontoinhaber, IBAN, Ort und Datum, lass es von einer zeichnungsberechtigten Person unterschreiben und schick es an die Adresse in der Mail zurück. Als Zahlungsempfänger steht dort der Zahlungsdienstleister Mollie, der im Auftrag des Plattform-Betreibers einzieht.

#### Fragen?

Bei Rückfragen zur Plattform-Abrechnung wende dich an den Plattform-Betreiber. Die E-Mail-Adresse findest du am Ende jeder Rechnungs-E-Mail.
