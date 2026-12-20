# Admin-Einstellungen

Die Einstellungsseite ist über **Einstellungen** im Admin-Bereich erreichbar. Sie enthält alle EEG-spezifischen Konfigurationen, verteilt auf diese Tabs:

| Tab | Inhalt |
|---|---|
| [Allgemein](#tab-allgemein) | Mitgliederregistrierung aktiv, EEG-Stammdaten aus eegFaktura, Erscheinungsbild der Online-Registrierung *(Pro)* |
| [Formular](#tab-formular) | Einleitungstext, Formular-Felder, Mehrfachteilnahme, Zählpunkt-Prefixes und Genossenschaftsanteile *(Pro)*, Rechtsdokumente mit dem Datenschutz-Schalter |
| [Antrag & Dokumente](#tab-antrag-dokumente-pro) *(Pro)* | E-Mail-Bestätigung, SEPA-Mandat, Beitrittsdokumente |
| [Aktivierung](#tab-aktivierung-pro) *(Pro)* | Aktivierungs-Kriterium, Dokumente nach eegFaktura hochladen, Erinnerung zur Datenfreigabe |
| [Daten & Schnittstellen](#tab-daten-schnittstellen) | Datenweiterleitung und Externe API *(Pro)*, Konfiguration Import / Export |
| [Rechnungen](#tab-rechnungen) | Abrechnungs-Rechnungen der Plattform an deine EEG |

Beim Öffnen der Seite ist **Allgemein** aktiv. Über den Tabs steht die Karte [Vertrag & Onboarding-Status](#vertrag-onboarding-status-plattform-buchen).

## EEG auswählen

Wenn dein Account für mehrere EEGs zuständig ist, erscheint oben rechts ein Auswahlfeld. Alle Einstellungen beziehen sich auf die gewählte EEG.

Die Liste zeigt — sobald die EEG-Stammdaten mindestens einmal über den Knopf **Aus eegFaktura aktualisieren** (Tab Allgemein) synchronisiert wurden — die Kurzform der EEG aus eegFaktura zusammen mit der Referenznummer im Format `Kurzform • RC-Nummer` (Beispiel: `EEG-Test • RC0001`). EEGs, für die noch keine Kurzform in eegFaktura hinterlegt ist, erscheinen am Ende der Liste mit reiner Referenznummer.

Dasselbe Format findest du auch im **Antrags-Filterpanel** (Filter „EEG") und im **Reassign-Dialog** (Ziel-EEG beim Umordnen eines Antrags). In der Antragsliste selbst zeigt die Spalte „EEG" nur die Kurzform, mit der Referenznummer als Tooltip beim Überfahren.

## Editionen Standard und Pro

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

Jede EEG nutzt eine von zwei Editionen. Rechts neben der EEG-Auswahl steht die Edition der gewählten EEG und ein Knopf zum Wechseln.

- **Standard** ist der einfache Ablauf: Neue Mitglieder registrieren sich über das Formular, du prüfst den Antrag und importierst ihn nach eegFaktura. Dazu gehören die Registrierung, die Stammdaten, der Einleitungstext, die Mehrfachteilnahme, die Rechtsdokumente, Konfiguration Import / Export, die Rechnungen und diese Formularfelder: Telefon, Geburtsdatum, Teilnahmefaktor, Bankname, Beitrittsdatum, Rechnungs-E-Mail, Anlagenname, Anlagennummer, Trafo, Netzbetreiber-Vollmacht und Kontaktperson (Name, E-Mail, Telefon).
- **Pro** umfasst alles, was darüber hinausgeht: eigenes Erscheinungsbild, Zählpunkt-Prefixes, Genossenschaftsanteile, die übrigen Formularfelder (z. B. PV-Leistung, Wärmepumpe, Verbrauch Vorjahr), alle Einstellungen der Tabs **Antrag & Dokumente** und **Aktivierung**, die Datenweiterleitung, die externe API sowie im Antrag **Nach eegFaktura hochladen** und **Erinnerung Datenfreigabe**.

Du siehst in jeder Edition alle Tabs. In Standard sind die Pro-Funktionen ausgegraut und mit **Pro** gekennzeichnet; du kannst sie lesen, aber nicht ändern. In dieser Doku tragen Pro-Abschnitte **„(Pro)“** in der Überschrift.

Abgerechnet wird je aktiviertem Mitglied, die Preise stehen im Tab [Rechnungen](#tab-rechnungen). Bei der Aktivierung eines Mitglieds wird die dann gültige Edition festgehalten; der Antrag zeigt sie an. Wechseln kannst du die Edition deiner EEG selbst; der Plattform-Betreiber kann das ebenfalls.

### Auf Pro wechseln

Klicke **Auf Pro wechseln**. Der Dialog nennt die Preise je aktiviertem Mitglied für Standard und Pro; ist kein Preis hinterlegt, steht dort „laut Vertrag“. Weil sich damit der Preis ändert, bestätigst du zusätzlich, dass du deine EEG vertreten darfst. Nach dem Bestätigen sind alle Pro-Funktionen sofort bedienbar. Für Mitglieder, die ab jetzt erstmals aktiviert werden, gilt der Pro-Preis; bereits aktivierte behalten ihre Edition.

### Auf Standard wechseln

Der Wechsel auf Standard ist **nicht rückgängig zu machen**. Klicke **Auf Standard wechseln**. Der Dialog listet auf, was bei deiner EEG zurückgesetzt oder gelöscht wird — nur das, was tatsächlich eingeschaltet ist:

- alle Pro-Einstellungen gehen auf ihren Standardwert zurück, das Erscheinungsbild auf die Standard-Vorlage (eigene Farben werden verworfen),
- Formularfelder außerhalb der Standard-Liste werden ausgeblendet,
- der API-Schlüssel der externen API wird widerrufen — eine eigene Anbindung (z. B. ein Formular auf eurer Website) kann danach keine Anträge mehr einreichen,
- die Konfigurationen der Datenweiterleitung werden gelöscht, bisherige Läufe und ihre Dateien bleiben lesbar; wartende Läufe werden abgebrochen.

Darunter nennt der Dialog laufende Anträge, für die sich etwas ändert:

- Anträge, die noch auf die **Bestätigung der E-Mail-Adresse** warten: Die Bestätigung entfällt, du kannst sie direkt prüfen. Schon verschickte Bestätigungslinks funktionieren weiter.
- Anträge, die auf die **Aktivierung** warten, wenn das Aktivierungs-Kriterium „mindestens ein Zählpunkt aktiv“ eingestellt war: Ab der nächsten Aktivierungs-Prüfung gilt wieder das Standard-Kriterium.
- **Offene Anträge**, die von einer zurückgesetzten Einstellung abhängen (z. B. SEPA-Mandat erst beim Import, Genossenschaftsanteile, Vorstands-Genehmigung): Sie laufen mit den Standard-Einstellungen weiter, beim Import entsteht dann zum Beispiel kein SEPA-Mandat mehr.

Setze das Häkchen **Ich verstehe, dass das nicht rückgängig zu machen ist** und bestätige. Bereits aktivierte Mitglieder behalten ihre Edition. Wechselst du später wieder auf Pro, musst du die Pro-Funktionen neu einrichten.

Hast du ungespeicherte Änderungen, werden sie vor dem Wechsel gespeichert; geht das nicht, fragt die Seite wie beim Tab-Wechsel nach.

## Automatischer Abgleich mit eegFaktura

Sobald du dich als Admin anmeldest, prüft das Tool **einmal pro Tag und EEG** im Hintergrund, ob deine offenen Onboarding-Anträge bereits als Mitglieder im eegFaktura-Kernsystem existieren. Wird ein eindeutiger Treffer gefunden (gleiche **IBAN UND E-Mail-Adresse**), passiert Folgendes:

- Der Antrag wird im Onboarding mit der Mitgliedsnummer aus eegFaktura verknüpft (sofern diese im Onboarding noch leer ist).
- Im Antrags-Verlauf erscheint ein Eintrag: **„In eegFaktura erfasst (automatischer Abgleich)"**.

**Warum gibt es das?**
Auch wenn du Onboarding-Daten nicht über den Import-Button überträgst, sondern manuell in eegFaktura eintippst, soll der Status im Onboarding-Tool nicht „stehen bleiben". Der Abgleich schließt diese Lücke: jedes Mitglied, das du im Onboarding erfasst hast und das später (auf welchem Weg auch immer) in eegFaktura landet, wird automatisch als verknüpft markiert.

**Was wird abgefragt?**
Bei jedem Abgleich wird die Liste der aktiven Teilnehmer deiner EEG aus eegFaktura abgerufen. Verglichen werden nur **IBAN** und **E-Mail-Adresse**. Vor- und Nachname, Adresse oder weitere Daten werden nicht aus eegFaktura übernommen — nur die Mitgliedsnummer wird zur Verknüpfung gespeichert. Details zur Verarbeitung stehen in der Datenverarbeitungsvereinbarung (AVV) zwischen EEG und Plattform-Betreiber.

**Was wird nicht überschrieben?**
Wenn du einen Antrag bereits per Import-Button verarbeitet hast und die Mitgliedsnummer schon gesetzt ist, ändert der Abgleich daran nichts. Findet der Abgleich eine Übereinstimmung mit einem Mitglied, dessen Mitgliedsnummer im Onboarding aber bereits einem anderen Antrag gehört (z. B. weil Mitglieder in eurer Familie dieselbe IBAN und E-Mail teilen und einer davon schon per Import bearbeitet wurde), wird der zweite Antrag zwar als verknüpft markiert, behält aber **keine fremde** Mitgliedsnummer — keine Datenkollision möglich.

**Wenn dein Antrag im Verlauf den Hinweis „In eegFaktura erfasst" zeigt:** alles in Ordnung. Der Antrag wurde automatisch mit dem Bestand verknüpft, eure manuelle Bearbeitung in eegFaktura wird sichtbar.

## Speichern, Auto-Speichern, Tab-Wechsel-Schutz

Die Tabs bestehen aus mehreren Bereichen. Wie ein Bereich speichert, ist bewusst passend zur Bedienlogik gewählt:

| Bereich | Speichern-Verhalten |
|---|---|
| **Einstellungen** — alle Schalter und Felder in den Tabs Allgemein, Antrag & Dokumente und Aktivierung sowie Zählpunkt-Prefixes, Genossenschaftsanteile und der Datenschutz-Schalter im Tab Formular | **Auto-Speichern** mit Wartetext-Hinweis. Jede Änderung wird nach ca. einer halben Sekunde Tipp-Pause automatisch persistiert; oben im Tab bzw. über dem Block zeigt ein Status-Indikator „Speichert…" / „Gespeichert". Wenn ein Schalter eine Folge-Eingabe verlangt (z. B. Genossenschaftsanteile aktivieren, ohne Anteilswert anzugeben), wartet der Auto-Save freundlich, bis du fertig bist — direkt unter dem Schalter erscheint ein gelber Hinweis-Banner, der zeigt, was noch fehlt. |
| **Einleitungstext** (Tab Formular) | Expliziter **„Speichern"**-Button. Im Hintergrund läuft zusätzlich alle 30 Sekunden ein **Auto-Speichern als Sicherheitsnetz**, damit ein Browser-Crash dich nicht den ganzen Text kostet. |
| **Formular-Felder** (Tab Formular) | **Auto-Speichern.** Jede Toggle-Änderung wird automatisch persistiert; oben in der Karte zeigt ein Status-Indikator „Speichert…" / „Gespeichert". Es gibt keinen Speichern-Button mehr. |
| **Mehrfachteilnahme** (Tab Formular), **Erinnerung zur Datenfreigabe** (Tab Aktivierung) | Nur über den **„Speichern"**-Button, ohne Auto-Speichern. |
| **Liste der Rechtsdokumente, Externe API, Datenweiterleitung, Import/Export** | Jede Aktion (Hinzufügen, Bearbeiten, Löschen, Schlüssel-Generieren …) wird **sofort** persistiert. Kein Sammel-Save nötig. |

**Hinweis-Banner bei den Einstellungen — wann erscheint er?**

Zwei Schalter haben Pflicht-Folge-Eingaben:

- **Genossenschaftsanteile erfassen** → benötigt „Pflichtanteile je Standort" + „Anteilswert in Euro"
- **SEPA-Feld für ausgewählte Mitgliedstypen auf optional setzen** → benötigt mindestens einen ausgewählten Mitgliedstyp

Wenn du einen dieser Schalter einschaltest, ohne die Folge-Felder auszufüllen, erscheint direkt unter dem Schalter ein gelber Hinweis:

> **Änderungen werden gespeichert, sobald die folgenden Pflichtfelder ausgefüllt sind:**
> - Pflichtanteile je Standort (aktuell leer)
> - Anteilswert in Euro (aktuell leer)

Sobald du die fehlenden Werte einträgst, verschwindet der Banner und der Auto-Save speichert. Weil alle Einstellungen gemeinsam gespeichert werden, blockiert eine fehlende Angabe auch Änderungen in anderen Tabs. Dann steht unter der Status-Anzeige, in welchem Tab die Angabe fehlt (z. B. *„Speichern blockiert: Es fehlt eine Angabe im Tab „Antrag & Dokumente““*). Du bekommst keinen roten Fehler-Toast wie früher beim klassischen Save-Button — der Editor wartet einfach freundlich, bis dein Stand sauber konfigurierbar ist.

**Wenn du einen Schalter wieder ausschaltest**, blendet der Editor die Sub-Felder vollständig aus und setzt deren Werte zurück. Die DB-Spalten werden beim nächsten Auto-Save geleert. Wenn du den Schalter später erneut einschaltest, startest du sauber bei null.

**Schutz vor Datenverlust:** Wechselst du den Tab, die EEG oder die Edition, werden wartende Änderungen an den Einstellungen und Formular-Feldern sofort gespeichert — du musst die halbe Sekunde nicht abwarten. Ist danach noch etwas ungespeichert (Speichern blockiert oder fehlgeschlagen, oder ungespeicherte Änderungen in Einleitungstext, Mehrfachteilnahme oder Erinnerung), erscheint ein Confirm-Dialog („Hier bleiben" / „Verwerfen und Tab wechseln“ bzw. „… EEG wechseln“ / „… Edition wechseln“), der die betroffenen Bereiche nennt. „Verwerfen" setzt alle zurück. Der aktuelle Tab trägt bei ungespeicherten Änderungen außerdem ein orangenes Punkt-Symbol. Beim Schließen des Browser-Tabs oder beim Refresh warnt zusätzlich der Browser selbst.

## Vertrag & Onboarding-Status (Plattform buchen)

Ganz oben auf der Einstellungs-Seite steht die Karte **„Vertrag & Onboarding-Status"**. Sie zeigt, ob deine EEG die Plattform bereits gebucht hat, und ist die Voraussetzung dafür, die Mitgliederregistrierung scharfzuschalten.

![Karte „Vertrag & Onboarding-Status“ vor der Buchung](images/admin-settings-contract.png)

- **Plattform buchen:** Mit der Bestätigung von **AGB** und **AVV** (Auftragsverarbeitungsvertrag) buchst du die Plattform. Die Buchung schaltet deine EEG **sofort frei** — es ist keine separate manuelle Freischaltung mehr nötig. Du erhältst direkt eine Willkommens-Mail mit dem Beleg.
- **Status-Anzeige:** Die Karte zeigt den aktuellen Vertragsstatus (z. B. *noch nicht gebucht*, *aktiv* oder *ausgesetzt*).

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

**Was du bei der Buchung bestätigst:** Das Formular verlinkt AGB, AVV und das Preisblatt in der geltenden Fassung und zeigt die Preise beider Editionen. Du bestätigst die Edition, die deine EEG nutzt (wechseln kannst du vorher oben auf der Seite), akzeptierst AGB und AVV und bestätigst, dass du deine EEG vertreten darfst. Buchen kannst du nur für EEGs, die zu deinem Login gehören.

**Nach der Buchung** zeigt die Karte, welcher Fassung deine EEG wann und durch wen zugestimmt hat. **Beleg (PDF)** lädt die Bestätigung herunter.

### Neue AGB und AVV bestätigen

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

Gibt es eine neue Fassung von AGB und AVV, erscheint nach dem Anmelden ein Dialog. Er fasst die wichtigsten Änderungen zusammen, verlinkt AGB, AVV und Preisblatt und listet jede deiner EEGs, die noch nicht zugestimmt hat:

- **Gebuchte EEG:** Du siehst die Preise beider Editionen und bestätigst die Edition deiner EEG. Mit den drei Bestätigungen unten (AGB, AVV, Vertretungsbefugnis) stimmst du mit **Zustimmen** zu. Hast du mehrere EEGs, stimmst du für jede einzeln zu.
- **EEG ohne Buchung:** Der Dialog führt dich zur Buchung; dort stimmst du der neuen Fassung gleich mit zu.

**Später** schließt den Dialog. Ein gelber Streifen oben erinnert weiter daran; mit **Jetzt ansehen** öffnest du den Dialog wieder.

Ab dem 1. Jänner 2027 sind für eine EEG ohne Zustimmung keine Statusänderungen mehr möglich: Anträge kannst du ansehen, bearbeiten, exportieren und löschen, aber nicht mehr prüfen, übernehmen oder aktivieren. Das Anmeldeformular nimmt weiter Anträge an. Statt der Status-Buttons steht im Antrag ein Hinweis mit **Jetzt bestätigen**; der gelbe Streifen nennt die Sperre ebenfalls. Sobald du zustimmst, geht alles sofort wieder. Die Aktivierungs-Prüfung prüft die Anträge gesperrter EEGs nicht und nennt sie in einer Meldung; die Liste „Datenfreigabe ausständig“ bekommst du trotzdem.

Nach der Zustimmung bekommst du einen Beleg per E-Mail (an die Kontaktadresse der EEG und an dich). Er nennt die Fassungen samt Prüfsumme, die Edition und die Preise. Du kannst ihn jederzeit über **Beleg (PDF)** auf der Karte herunterladen.

> Hintergrund: Der AVV regelt die Verarbeitung der Mitglieder-Daten in deinem Auftrag. Erst wenn er vorliegt, dürfen über das öffentliche Formular personenbezogene Daten erfasst werden — deshalb hängt die Registrierung an der Buchung (siehe [Mitgliederregistrierung aktiv](#mitgliederregistrierung-aktiv)).

---

## Tab „Allgemein“

Öffentliche Registrierung ein- und ausschalten, EEG-Stammdaten aus eegFaktura und das Erscheinungsbild der Online-Registrierung.

![Tab Allgemein](images/admin-settings-eeg.png)

### Mitgliederregistrierung aktiv

![Mitgliederregistrierung aktiv](images/admin-settings-eeg-registration.png)

Der Toggle ganz oben steuert, ob der öffentliche Registrierungslink für deine EEG aktiv ist.

- **Aktiv**: Interessenten können sich über den Registrierungslink anmelden.
- **Inaktiv**: Besucher des Registrierungslinks erhalten eine Fehlermeldung. Bestehende Anträge sind davon nicht betroffen.

**Erst Plattform buchen:** Der Toggle lässt sich nur einschalten, wenn deine EEG die Plattform gebucht hat (AGB + AVV, siehe oben). Ist noch nicht gebucht, ist der Schalter **ausgegraut** mit dem Hinweis *„erst Plattform buchen"*. Neue EEGs starten standardmäßig als **inaktiv**. Aktiviere die Registrierung erst, wenn die Plattform gebucht und alle Einstellungen konfiguriert sind.

### Stammdaten

Neun Werte werden direkt aus eegFaktura übernommen und sind in der Onboarding-Oberfläche **schreibgeschützt** (kleines Schloss-Symbol). Änderungen erfolgen ausschließlich in eegFaktura selbst, danach hier per „Aus eegFaktura aktualisieren" synchronisieren.

| Feld | Verwendung im Onboarding |
|---|---|
| **Gemeinschafts-ID** | Excel-Export (Spalte B), eegFaktura-Import |
| **EEG-Name** | Antrags-PDF, Willkommens- und Bestätigungs-Mail, SEPA-Mandat (Langform aus eegFaktura) |
| **EEG-Kurzform** | Anzeigewert in den drei EEG-Auswahllisten (Stammdaten-Wechsler, Antrags-Filter, Ziel-EEG beim Umordnen) und in der Spalte „EEG" der Antragsliste. Wird beim Sync aus dem in eegFaktura hinterlegten Kurznamen übernommen (z. B. `EEG-Test`); leere Werte werden als „nicht gesetzt" behandelt und führen zum Fallback auf die Referenznummer. |
| **Straße, Hausnummer, PLZ, Ort** | SEPA-Mandat, Adressblock im Anschreiben |
| **Creditor-ID** | SEPA-Mandat (Pflichtfeld für gültige Lastschrift) |
| **Kontakt-E-Mail** | Empfänger-Adresse für die Admin-Benachrichtigung bei jedem neuen Antrag |
| **Logo** | Erscheint oben rechts auf Beitrittsbestätigung und SEPA-Mandat. Max 256 KB, PNG/JPEG/GIF. Bei größeren Logos in eegFaktura erscheint nach dem Sync ein orange-Hinweis unter der Logo-Vorschau („Logo überschreitet 256 KB"). |

**Stand-Anzeige am oberen Rand der Stammdaten-Card:**

- **Grün — „Synchron mit eegFaktura · Stand: DD.MM. HH:MM"**: die Daten stimmen mit eegFaktura überein, kein Handlungsbedarf.
- **Orange — „Stammdaten weichen ab"**: in eegFaktura wurden Daten geändert seit dem letzten Sync. Über **„Details anzeigen ▾"** sieht man eine Tabelle „Im Onboarding | In eegFaktura" je geändertem Feld. Mit **„Aus eegFaktura aktualisieren"** wird der lokale Stand überschrieben.
- **Grau — „eegFaktura nicht erreichbar"**: temporärer Ausfall des Core-Systems. Onboarding nutzt weiter den zuletzt gesyncten Stand.

**Erstmaliger Sync nach Inbetriebnahme:** klicke einmal „Aus eegFaktura aktualisieren", damit die Stammdaten in die Onboarding-Datenbank kopiert werden. Bis dahin sind die Felder leer und die Hinweis-Box weist dich darauf hin.

### Erscheinungsbild der Online-Registrierung *(Pro)*

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

> Pro-Funktion: in Standard ausgegraut.

![Erscheinungsbild der Online-Registrierung](images/admin-settings-eeg-brand.png)

Die öffentliche Mitglied-werden-Seite (`/register/<RC-Nummer>`) lässt sich pro EEG farblich an die eigene Marke anpassen. Der Editor liefert eine **Vorlagen-Listbox** mit 22 vorgefertigten Farb-Kombinationen als schnellen Einstieg und acht einzelne **Color-Picker**, mit denen du das Ergebnis punktgenau anpassen kannst.

#### Vorlage wählen

Die Listbox am oberen Rand des Editors enthält 22 Vorlagen aus drei etablierten Design-Systemen. Ein Klick lädt komplettes Farbschema und Schriftart in die Felder darunter — überschreibt also bisherige Einstellungen. Eigene Anpassungen, die du danach machst, bleiben erhalten.

| Set | Vorlagen |
|---|---|
| **shadcn/ui** | Red, Orange, Yellow, Green, Blue, Violet — jeweils in Hell und Dunkel |
| **IBM Carbon** | Blue, Teal, Magenta — jeweils in Hell und Dunkel |
| **Dark-Mode-Klassiker** | Teal (Standard), Leaf, Sun, Slatey |

Die shadcn-Themes sind auf das Card-auf-Background-Layout dieses Formulars zugeschnitten — anders als z. B. Material 3, das mit Elevation/Schatten arbeitet, trennt shadcn die Card-Schicht durch einen leicht verschobenen Hintergrund-Ton sichtbar vom Body. Die Dark-Mode-Klassiker sind die bisherigen vier Presets — sie sind als Vorlage weiterhin verfügbar, der frühere getrennte „Preset"-Tab ist entfallen.

Alle 22 Vorlagen sind auf WCAG-AA-konformen Kontrast in den drei kritischen Paaren (Hauptfarbe / Text-auf-Hauptfarbe, Akzent / Text-auf-Akzent, Text / Hintergrund) konstruiert und werden bei jedem Build automatisch gegen den Kontrast-Validator gegengeprüft.

#### Acht Farbfelder + Schriftart

| Feld | Wirkt auf |
|---|---|
| **Hauptfarbe** | Button-Hintergrund, Akzent-Strich im Kopf |
| **Text auf Hauptfarbe** | Schrift auf Buttons |
| **Akzent** | Highlights, Hover-Zustände |
| **Text auf Akzent** | Schrift auf Akzent-Flächen |
| **Hintergrund** | Seiten-Hintergrund |
| **Text** | Standard-Textfarbe |
| **Karten-Hintergrund** | Formularkarten und Boxen |
| **Text auf Karten** | Schrift in Formularen |

Jedes Feld lässt sich entweder über den Color-Picker (Klick auf das farbige Vorschau-Quadrat) oder per direkter HEX-Eingabe ändern. Weitere neun abgeleitete Werte (Rahmen, Focus-Ring, gedämpfte Töne) berechnet das System automatisch aus deinen acht Farben.

Die **Schriftart**-Auswahl steht direkt darunter: Sans-Serif (Standard Inter), Serif (Georgia), Monospace (SF Mono) oder System-UI (native Schrift des Endgeräts).

#### Live-Vorschau und Kontrast-Check

Eine **Live-Vorschau** unterhalb der Felder zeigt sofort, wie die Mitglied-werden-Seite aussehen wird, sobald du eine Farbe änderst. Daneben prüft ein **Kontrast-Panel** die drei kritischen WCAG-AA-Paare:

- Hauptfarbe gegen Text auf Hauptfarbe
- Akzent gegen Text auf Akzent
- Text gegen Hintergrund

Liegt ein Paar unter dem Mindest-Verhältnis 4,5:1, blockiert ein Sicherheitsfilter das Speichern — die Mitglied-werden-Seite würde sonst Texte zeigen, die schwer oder gar nicht lesbar sind. Du siehst direkt im Panel, welches Paar Probleme macht und welches Kontrast-Verhältnis aktuell erreicht wird. Die Live-Vorschau rendert weiter, damit du sehen kannst, was du gerade kombinierst.

#### Header und Footer

Zusätzlich zu den Farben werden auf der Mitglied-werden-Seite eingebunden:

- **EEG-Logo**: das aus eegFaktura synchronisierte Logo erscheint rechts im Kopf; links steht der EEG-Name aus der Stammdaten-Synchronisation. Ohne Logo bleibt das Standard-Blitz-Icon.
- **EEG-Name**: ersetzt im Kopf den Schriftzug „eegFaktura".
- **Footer**: zeigt dezent „Powered by eegFaktura", sobald die EEG ein eigenes Branding gesetzt hat.

#### Wo wirkt das Branding nicht?

- Die separate E-Mail-Bestätigungs-Seite (`/confirm-email`) zeigt weiter das Standard-Theme — sie erreicht das Mitglied über einen Link mit Token statt über eine RC-Nummer und kennt deshalb die EEG nicht.
- Der Admin-Bereich (`/admin/…`) bleibt einheitlich türkis.
- E-Mail-Templates sind heute nicht gebrandet.

#### Beispiel

Muster-EEG öffnet den Editor, wählt aus der Vorlagen-Listbox **Green (shadcn, Hell)**. Alle acht Felder + Schriftart werden gefüllt; Vorschau zeigt sofort die grüne Optik. Muster-EEG passt nur die **Hauptfarbe** auf ein dunkleres Markengrün `#1c3a28` an, „Text auf Hauptfarbe" wechselt automatisch dazu auf Weiß `#ffffff` — Kontrast-Panel meldet 12,4:1 ✓. Alle Änderungen werden automatisch gespeichert. Nach einem Reload der Mitglied-werden-Seite ist das neue Branding live.

---

## Tab „Formular“

Alles, was das Beitrittsformular betrifft: Einleitungstext, Felder, Mehrfachteilnahme, Zählpunkt-Prefixes, Genossenschaftsanteile und Rechtsdokumente.

### Einleitungstext

![Einleitungstext](images/admin-settings-intro.png)

Der Einleitungstext wird oberhalb des Registrierungsformulars angezeigt. Er kann genutzt werden, um Interessenten zu begrüßen oder Hinweise zur Registrierung zu geben.

Unterstützte Formatierungen: **Fett**, *Kursiv*, Listen und Links. Wenn das Feld leer bleibt, wird ein Standardtext angezeigt.

Klicke auf **Speichern**, um den Text zu übernehmen.

### Formular-Felder & Zählpunktfelder

![Formular-Felder](images/admin-settings-fields.png)

Hier legst du fest, welche optionalen Felder im Registrierungsformular angezeigt werden.

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

> **Standard und Pro:** In Standard kannst du die Felder der [Standard-Liste](#editionen-standard-und-pro) einstellen (Telefon, Geburtsdatum, Teilnahmefaktor, Bankname, Beitrittsdatum, Rechnungs-E-Mail, Anlagenname, Anlagennummer, Trafo, Netzbetreiber-Vollmacht, Kontaktperson). Alle übrigen Felder stehen darunter ausgegraut im Pro-Bereich und bleiben im Formular ausgeblendet. In Pro siehst du die volle Liste in der gewohnten Reihenfolge.

Für jedes Feld stehen vier Zustände zur Verfügung:

| Zustand | Beschreibung |
|---------|--------------|
| **Ausgeblendet** | Das Feld ist im Registrierungsformular nicht sichtbar. |
| **Optional** | Das Feld wird angezeigt, muss aber nicht ausgefüllt werden. |
| **Verpflichtend** | Das Feld muss vom Mitglied ausgefüllt werden. |
| **Admin-Vorgabe** | Das Feld wird **nicht** im Mitglieder-Formular angezeigt. Im Admin-Bereich kannst du es pro Antrag im **Bearbeiten**-Dialog eintragen — z. B. wenn du als EEG-Admin ein Feld führst, das das Mitglied nicht selbst pflegen soll, aber pro Antrag unterschiedlich sein kann. |

#### Typabhängige Sichtbarkeit (Badges)

Neben einigen Feldern stehen farbige **Badges**, die dir sofort zeigen, **unter welcher Bedingung** das Feld im Formular wirklich greift — auch wenn du es hier auf **Verpflichtend** stellst:

- **`[Verbraucher]`** *(blau)* — wird nur angezeigt, wenn der Zählpunkt CONSUMPTION ist bzw. der Antrag mindestens einen Verbraucher-Zählpunkt enthält (Application-Scope). Felder: Wärmepumpe, E-Auto, Anzahl E-Fahrzeuge, Jahres-Kilometer, Warmwasser elektrisch, Personen im Haushalt, Verbrauch Vorjahr, Verbrauch Prognose.
- **`[Einspeisung]`** *(amber)* — wird nur bei Erzeuger-Zählpunkten angezeigt. Felder: Einspeise-Prognose (alle Erzeugungsformen).
- **`[PV]`** *(orange, zusätzlich)* — gilt zusätzlich zu `[Einspeisung]` für Felder, die nur bei Erzeugungsform „PV" sinnvoll sind. Felder: Größe Batterie (kWh), Hersteller Wechselrichter, PV-Leistung (kWp), Einspeiselimit (kW).
- **`[+E-Auto]`** *(lila, zusätzlich)* — gilt zusätzlich zu `[Verbraucher]` für Felder, die nur greifen, wenn das Mitglied „E-Auto vorhanden" mit Ja beantwortet hat. Felder: Anzahl E-Fahrzeuge, Jahres-Kilometer.
- **`[+Speicher]`** *(grün, zusätzlich)* — gilt zusätzlich zu `[Einspeisung] [PV]` für Felder, die im Mitgliedsformular hinter dem Master-Toggle „Batteriespeicher vorhanden" gruppiert sind. Felder: Größe Batterie (kWh), Hersteller Wechselrichter, Speichersteuerung im Sinne der EEG vorstellbar?. Hinweis: Die Pflicht-Validierung der Speichersteuerungs-Frage greift zusätzlich nur dann, wenn das Mitglied tatsächlich Batterie-Daten gesetzt hat.

Neben jedem Feld mit Badge steht ein kleines **Info-Icon** — Klick/Hover zeigt die exakte Bedingung in Worten. Die Badges sind Single Source of Truth: ändert sich die Bedingung im Code, ändert sich auch die Badge ohne separate Pflege.

#### Antragsteller-Felder

![Antragsteller-Felder](images/admin-settings-fields-applicant.png)

Felder, die einmal pro Antrag erfasst werden. Badges zeigen typabhängige Sichtbarkeit (siehe oben).

#### Zählpunkt-Felder

![Zählpunkt-Felder](images/admin-settings-fields-metering.png)

Felder, die pro Zählpunkt im Mitgliedsformular erscheinen — bei mehreren Zählpunkten entsprechend mehrfach.

#### Spezielle konfigurierbare Felder

- **Netzbetreiber-Vollmacht** *(Application-Scope)* — das Mitglied erteilt der EEG die Vollmacht, in seinem Namen mit dem Netzbetreiber zu agieren (notwendig z. B. bei Netz OÖ). Der Volltext der Vollmacht ist **fest im Code** und kann hier nicht editiert werden — du steuerst lediglich, ob die Checkbox überhaupt erscheinen soll. Default: `Ausgeblendet`. Bei `Verpflichtend` muss das Mitglied das Häkchen aktiv setzen, sonst wird der Antrag nicht submitted.
  - **Praxis-Hinweis Netz OÖ** — wenn beim Online-Portal der Netz OÖ ein Onboarding-Schritt klemmt, geht ein Kontakt der EEG mit dem Netzbetreiber meist schneller als der des Mitglieds. Die Netz OÖ verlangt für ein solches Handeln im Mitglieds-Auftrag die unterschriebene Vollmacht — Toggle daher auf `Verpflichtend` oder zumindest `Optional`.
  - **Praxis-Hinweis Salzburg Netz** — kein Vollmachts-Workflow; Salzburg Netz arbeitet stattdessen mit **Kundennummer + Vertragskontonummer**, die das Mitglied selbst aus seinem Portal-/Rechnungs-Dokument heraussucht. In diesen Fällen bringt die Vollmacht keinen Mehrwert — Toggle kann auf `Ausgeblendet` bleiben. Die beiden Nummern sind heute nicht eigenständig im Formular abgefragt; sie kommen üblicherweise über die normale Netzbetreiber-Kommunikation des Mitglieds.
  - **Faustregel** — vor dem Aktivieren beim jeweiligen Netzbetreiber kurz nachfragen, ob er die Vollmacht akzeptiert bzw. überhaupt benötigt. Manche Netzbetreiber fordern statt der Vollmacht spezifische Mitglieds-Daten (Kunden-/Vertragsnummer, Zähler-Inventarnummer); diese können als konfigurierbare Felder hinterlegt werden (siehe [Netzbetreiber-Info-PDF](07-emails-and-pdfs.md)).
- **Größe Batterie (kWh) / Hersteller Wechselrichter** *(Zählpunkt-Scope)* — sammeln Speicher- und WR-Daten für PV-Erzeuger-Zählpunkte, um die EEG-Bewirtschaftung zu optimieren. Im Mitgliedsformular gruppiert hinter dem Master-Toggle „Batteriespeicher vorhanden". Default: `Ausgeblendet`.
- **Speichersteuerung im Sinne der EEG vorstellbar?** *(Zählpunkt-Scope, nur PV)* — Mitglied-Einverständnis, dass die EEG den Heimspeicher gemeinsam mit anderen Speichern der Mitglieder steuern darf. Sichtbar im Mitgliedsformular nur, wenn das Mitglied den Master-Toggle „Batteriespeicher vorhanden" aktiviert hat. Default: `Ausgeblendet`. Auf `Verpflichtend` setzen, wenn ohne Einverständnis kein Antrag möglich sein soll (greift jedoch nur, wenn das Mitglied tatsächlich einen Speicher angegeben hat — sonst wird die Frage gar nicht erst gestellt).
- **Verbrauch Vorjahr / Verbrauch Prognose** *(Zählpunkt-Scope)* — Energiewerte pro Verbraucher-Zählpunkt. Default: `Ausgeblendet`.
- **Einspeise-Prognose** *(Zählpunkt-Scope)* — jährliche Einspeise-Prognose pro Erzeuger-Zählpunkt (alle Erzeugungsformen). Default: `Ausgeblendet`.
- **PV-Leistung (kWp)** *(Zählpunkt-Scope, nur PV)* — installierte Spitzenleistung pro PV-Zählpunkt. Default: `Ausgeblendet`.
- **Einspeiselimit (kW)** *(Zählpunkt-Scope, nur PV)* — maximal zulässige Einspeiseleistung, wenn der Netzanschluss begrenzt ist. Mitglied wählt zuerst Ja/Nein und gibt bei Ja den Wert in kW ein. Default: `Ausgeblendet`.
- **Bankname** *(Application-Scope, ab 2026-05-18 konfigurierbar)* — bisher fix im Bankverbindungsblock angezeigt. Seit 2026-05-31 Default `Ausgeblendet` (zuvor `Optional`) — Bankname ist für die meisten EEGs nicht zentral, IBAN reicht. Auf `Optional` setzen wenn du das Feld im Mitgliederformular anzeigen willst; auf `Verpflichtend`, wenn der Bankname explizit gefordert ist (z. B. weil die EEG bei Auslandsüberweisungen die Bank kennen will). Bestehende EEGs mit explizitem Eintrag bleiben unverändert.
- **Teilnahmefaktor (%)** *(Zählpunkt-Scope, ab 2026-05-19 konfigurierbar)* — bisher fix sichtbar im Mitgliedsformular, vorbelegt mit 100 %. Default `Optional` (bewahrt heutiges Verhalten — Mitglied sieht das Feld und kann den Wert ändern). Bei `Ausgeblendet` oder `Admin-Vorgabe` ist das Feld im Formular weg und der Wert wird serverseitig automatisch auf **100 %** gesetzt. Bei `Verpflichtend` bleibt das Feld sichtbar und mit 100 % vorbelegt — der Default macht den Wert technisch nie leer, das Pflicht-Häkchen erinnert das Mitglied nur, hinzuschauen. **In allen Modi** zeigen Beitrittsbestätigungs-PDF, Mail und Excel-Export den Teilnahmefaktor unverändert — der Toggle steuert nur die Public-Form-Sichtbarkeit, nicht die Render-Pfade.

#### Zusatzinformation

Mit dem Feld **Zusatzinformation** *(Pro)* können neue Mitglieder im Beitrittsformular selbst einen Text zu individuellen Absprachen eintragen, etwa zu Teilnahmefaktor, Depot oder Besicherung. Standard ist **Ausgeblendet** — für deine EEG ändert sich nichts, bis du das Feld umstellst.

![So erscheint das Feld Zusatzinformation im Beitrittsformular](images/register-form-zusatzinformation.png)

- **Optional** oder **Verpflichtend:** Das Formular zeigt als letzten Abschnitt direkt vor den Einwilligungen ein mehrzeiliges Textfeld (höchstens 2000 Zeichen). Bei „Verpflichtend“ lässt sich der Antrag ohne Text nicht einreichen.
- **Ausgeblendet** oder **Admin-Vorgabe:** Das Feld erscheint nicht im Formular. Beide Zustände wirken hier gleich, denn im Dialog **Bearbeiten** eines Antrags kannst du die Zusatzinformation immer pflegen. Ein schon gespeicherter Text bleibt erhalten, auch wenn das Mitglied den Antrag nach einer Rückfrage korrigiert.

Ist der Text befüllt, erscheint er unabhängig von dieser Einstellung auf Beitrittsbestätigung und Beitrittserklärung, in den Mails zum Antrag und im Daten-Export (Spalte **Zusatzinformation**). Nach eegFaktura wird er nicht übertragen. Anträge über die externe API kennen das Feld nicht; dort gilt auch „Verpflichtend“ nicht.

### Mehrfachteilnahme

Viele EEGs arbeiten mit einer Bürgerenergiegemeinschaft (BEG) oder einer anderen Energiegemeinschaft zusammen. Im Bereich **Mehrfachteilnahme** kannst du neue Mitglieder beim Beitritt fragen, ob sie zusätzlich dort teilnehmen möchten. Der Bereich ist in beiden Editionen bedienbar (Standard und Pro).

![Bereich Mehrfachteilnahme](images/admin-settings-mehrfachteilnahme.png)

- **Schalter** „Frage zur Mehrfachteilnahme im Beitrittsformular anzeigen" — Standard ist aus. Ist er an, erscheint im Beitrittsformular direkt nach den Zählpunkten ein eigener Abschnitt, und das Mitglied muss **Ja** oder **Nein** wählen.
- **Überschrift** — einzeilig, höchstens 200 Zeichen. Darf leer bleiben; dann zeigt das Formular keine Überschrift.
- **Erklärungstext** — derselbe Editor wie beim Einleitungstext (Fett, Kursiv, Listen, Links). Hier ist Platz für die Beschreibung der Partner-Gemeinschaft, einen Link zu ihr und Hinweise, etwa zum Teilnahmefaktor. Links öffnen im Formular in einem neuen Tab.
- **Frage** — einzeilig, höchstens 300 Zeichen. Pflicht, solange der Schalter an ist.

Beim ersten Einschalten stehen in Überschrift und Frage neutrale Vorgabetexte („Teilnahme an einer weiteren Energiegemeinschaft" bzw. „Möchtest du zusätzlich an einer weiteren Energiegemeinschaft teilnehmen?"). Passe sie an deine Partner-Gemeinschaft an, z. B. „Möchtest du zusätzlich bei der Muster-BEG teilnehmen?". Klicke auf **Speichern** — dieser Bereich speichert nur über den Button, ohne Auto-Speichern. Ungespeicherte Änderungen zeigt das orange Punkt-Symbol am Tab **Formular**, und beim Tab- oder EEG-Wechsel fragt der Confirm-Dialog nach. Fehlt bei eingeschaltetem Schalter die Frage, wird nicht gespeichert und das Feld zeigt den Fehler.

Wo die Antwort danach steht:

- im Antrag (Detailansicht und Bearbeiten, siehe [Anträge verwalten](04-admin-applications.md#mehrfachteilnahme)),
- in der Mail „Neuer Antrag" an die EEG und in der Eingangsbestätigung an das Mitglied,
- in der Beitrittsbestätigung und der Beitrittserklärung (PDF),
- im Daten-Export und in der Datenweiterleitung als Spalte **Mehrfachteilnahme** (Ja, Nein oder leer).

Die Antwort wird **nicht** nach eegFaktura übertragen. Mitglieder, die Ja gewählt haben, legst du in der zweiten Gemeinschaft selbst an — zum Beispiel mit einem Werkzeug, das den Export liest.

Schaltest du die Frage später aus, bleiben bereits gespeicherte Antworten erhalten und sichtbar. Neue Anträge bekommen dann keine Antwort. Beim Einschalten bleiben ältere Anträge auf „keine Angabe".

### Weitere Formular-Optionen *(Pro)*

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

> Pro-Funktion: in Standard ausgegraut.

#### Zählpunkt-Prefixes

![Zählpunkt-Prefixes](images/admin-settings-eeg-mp-prefix.png)

Mitglieder müssen heute eine 33-stellige Zählpunktnummer eintippen. Wenn die Zählpunkte deiner EEG mehrheitlich vom selben Netzbetreiber + Postleitzahl-Bereich kommen, kannst du hier den festen Anfang vorgeben — das Mitglied tippt dann nur noch die individuellen letzten Stellen.

- **Verbraucher-Prefix**: Vorbelegung für Verbraucher-Zählpunkte (CONSUMPTION).
- **Einspeisungs-Prefix**: Vorbelegung für Einspeise-Zählpunkte (PRODUCTION).
- Beide sind unabhängig. Wenn nur eine Richtung konfiguriert ist, fällt die andere automatisch auf das reine „AT"-Pattern zurück (Mitglied tippt alle 31 Stellen nach „AT").

**Format**: muss mit `AT` beginnen, max 33 Stellen, danach Ziffern und Großbuchstaben (offizielle E-Control-Spec: Stellen 3–13 numerisch für Netzbetreibernummer + PLZ, Stellen 14–33 alphanumerisch für die Zählpunkt-Kennung). Whitespace, Punkte und Bindestriche werden beim Speichern automatisch entfernt — du kannst den Prefix also bequem mit Leerzeichen eintippen.

**Live-Vorschau** unter jedem Input zeigt, wie viele Stellen das Mitglied im Formular noch selbst eintippen muss („AT + 31 Stellen frei" bei leerem Feld, sonst „[Prefix] + N Stelle(n) vom Mitglied").

**Effekt im Mitgliedsformular**:
- Beim Wechsel der Zählpunkt-Richtung wird der passende Prefix automatisch in das Zählpunkt-Feld eingetragen.
- Der Prefix-Teil ist gelockt — das Mitglied kann ihn weder überschreiben noch backspacen.
- Beim Verlassen des Eingabefelds werden fehlende Stellen zwischen Prefix und Mitglieds-Eingabe mit führenden Nullen aufgefüllt (z. B. tippt das Mitglied `12345` und bekommt nach dem Klick weg `[Prefix]000000000012345`).
- Backend prüft beim Submit zusätzlich, dass jeder Zählpunkt mit dem konfigurierten Prefix der jeweiligen Richtung beginnt (defense-in-depth).

#### Genossenschaftsanteile

![Genossenschaftsanteile](images/admin-settings-eeg-cooperative.png)

Nur relevant für EEGs, deren Rechtsträger eine Genossenschaft ist:

- **Genossenschaftsanteile erfassen**: Wenn aktiv, sehen neue Mitglieder im Registrierungsformular einen eigenen Block „Genossenschaftsanteile" mit Eingabefeld für die Anzahl gezeichneter Anteile und Live-Berechnung des Gesamtbetrags.
- **Pflichtanteile je Standort**: Mindestanzahl, die ein Mitglied zeichnen muss (z.B. 1, 3). Das Eingabefeld im Formular ist mit diesem Wert vorbefüllt und akzeptiert keine kleineren Werte; das Mitglied kann freiwillig mehr zeichnen.
- **Genossenschaftsanteilswert**: Preis pro Anteil in Euro (z.B. 100,00). Wird im Formular als Live-Multiplikator verwendet und in der Beitrittsbestätigung als eigene Sektion „GENOSSENSCHAFTSANTEILE" mit Anzahl × Wert = Gesamtbetrag ausgewiesen.

Beide Wert-Felder sind nur sichtbar, wenn der Toggle aktiv ist. Änderungen wirken **prospektiv** — bestehende Anträge bleiben unverändert, auch wenn das Pflichtmaß später angehoben wird. Falls ein Antrag dadurch unter dem aktuellen Pflichtmaß liegt, zeigt das Antrags-Detail einen orangen Hinweis, der Antrag bleibt aber unverändert.

Die Anteilsinformation wird **nicht** an eegFaktura übertragen — sie ist reine Onboarding-Erfassung als Buchhaltungs-Beleg.

### Rechtsdokumente

![Rechtsdokumente](images/admin-settings-legal.png)

Hier verwaltest du EEG-spezifische Dokumente (z.B. Satzung, Nutzungsbedingungen). Jedes Dokument wird auf eine von zwei Arten behandelt. In der Eingangsbestätigung an das Mitglied erscheint jedes Dokument mit Link, der Adresse und dem passenden Vermerk:

| Modus | Anzeige im Formular | Was wird protokolliert |
|---|---|---|
| **Mitglied muss zustimmen** | Checkbox direkt im Formular. Ohne Häkchen kann der Antrag nicht abgesendet werden. | „Zugestimmt am …" mit Zeitstempel im Antrag und im Beitrittsbestätigungs-PDF. |
| **Nur zur Information** | Das Dokument erscheint als Link im Block „Zur Information", kein Häkchen. | „Kenntnis genommen am …" mit Zeitstempel — die Kenntnisnahme erfolgt implizit mit dem Absenden des Antrags. |

Die Auswahl ist binär — ein „optional anhakbar" gibt es nicht mehr.

#### Standard-Datenschutzerklärung anzeigen

Direkt über der Liste der Dokumente steht der Schalter **Standard-Datenschutzerklärung im Registrierungsformular anzeigen** (Standard: an). Schalte ihn aus, wenn deine EEG eine eigene Datenschutzerklärung als Dokument in der Liste darunter hinterlegt hat. Der Schalter wird wie die anderen Einstellungen automatisch gespeichert.

!!! warning "Derzeit nur in der Test-Umgebung"
    Dieser Text der Standard-Datenschutzerklärung ist noch nicht in der Produktiv-Umgebung verfügbar.

Die Standard-Datenschutzerklärung sagt den Mitgliedern, dass Anträge gespeichert bleiben, bis deine EEG sie löscht. Lösche abgelehnte Anträge deshalb, sobald du sie nicht mehr brauchst.

#### Dokument hinzufügen

![Dokument hinzufügen — Dialog](images/admin-settings-legal-add.png)

1. Klicke auf **Dokument hinzufügen**.
2. Gib einen Titel und die URL des Dokuments ein.
3. Wähle über den Schalter **„Mitglied muss zustimmen"** vs **„Nur zur Information"** — der Hinweistext unter dem Schalter erklärt das Verhalten.
4. Klicke auf **Hinzufügen**.

> **Tipp: Links mit Versionsnummer verwenden.** Gespeichert wird beim Absenden der Link zum Dokument, nicht das Dokument selbst. Verwende daher Links mit Versionsnummer oder Datum (z. B. `…/alb-2026-10.pdf`) und lade eine geänderte Fassung unter einem **neuen** Link hoch, statt die Datei unter derselben Adresse zu ersetzen. So bleibt nachvollziehbar, welche Fassung ein Mitglied bestätigt hat.
>
> **Beispiel ALB und Informationsblatt:** Seit 1. 10. 2026 müssen die Allgemeinen Lieferbedingungen und ein Informationsblatt neuen Mitgliedern nachweislich vor Vertragsabschluss zur Verfügung gestellt werden (§ 69 Abs 1 Z 2 ElWG — ob deine EEG darunter fällt, hängt u. a. von der Anlagengröße ab). Lege dafür einfach zwei eigene Dokumente mit **„Mitglied muss zustimmen"** an. Sind ALB und AGB bei euch getrennte Dokumente, legst du beide separat an. Die Eingangsbestätigung an das Mitglied führt jedes Dokument mit Link und sichtbarer Adresse auf — so ist die Übergabe auch im Postfach des Mitglieds dokumentiert.

#### Dokument bearbeiten oder löschen

Über die Symbole in der Dokumentenliste kannst du bestehende Einträge bearbeiten oder entfernen.

> **Hinweis:** Die zentrale Datenschutzerklärung (für alle EEGs gemeinsam) wird über die Servereinstellungen konfiguriert, nicht hier.

---

## Tab „Antrag & Dokumente“ *(Pro)*

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

> Alle Einstellungen dieses Tabs sind Pro-Funktionen; in Standard sind sie ausgegraut.

Was beim und nach dem Absenden eines Antrags passiert: E-Mail-Bestätigung, SEPA-Mandat und die Beitrittsdokumente.

### E-Mail-Bestätigung

![E-Mail-Adresse bestätigen](images/admin-settings-eeg-email-confirm.png)

- **E-Mail-Adresse bestätigen**: Wenn aktiv, erhält das neue Mitglied in der Bestätigungs-Mail einen Button „E-Mail-Adresse bestätigen". Erst nach dem Klick wechselt der Antrag in den Status **„E-Mail bestätigt"** und ist für deine Bearbeitung freigegeben. Solange die Bestätigung aussteht, siehst du den Antrag mit dem Status „Eingereicht" und einer Warnung in der Detail-Ansicht.

Empfehlung: aktivieren, wenn du regelmäßig Müll-Anträge oder Tippfehler bei der E-Mail-Adresse erlebst. Vor dem ersten Lauf prüfen, dass die SMTP-Konfiguration stabil ist — sonst können Mitglieder nicht klicken.

Falls eine Bestätigungs-Mail im Spam-Ordner landet: in der Antragsdetail-Seite über **„Bestätigungs-Link erneut senden"** kann der Link erneut versendet werden (mit neuem Token; alter Link wird ungültig). Anträge, die 30 Tage lang nicht bestätigt werden, werden automatisch abgelehnt.

### SEPA-Mandat

![SEPA-Lastschriftmandat](images/admin-settings-eeg-sepa.png)

Das System erzeugt für jedes SEPA-Mitglied automatisch ein Mandat-PDF. Die zwei Toggles unten entscheiden, wie das PDF aussieht und wann es verschickt wird.

**Was bleibt jetzt immer gleich:**

- Im Mitglieder-Formular ist die SEPA-Lastschriftmandats-Checkbox direkt unter den Konto-Eingabefeldern als Pflicht-Auswahl sichtbar — das Mitglied stimmt mit seiner Auswahl der Lastschrift zu.
- Das SEPA-Mandat-PDF wird automatisch erzeugt (sofern die EEG-Stammdaten — Name, Adresse, Creditor-ID — vollständig sind).
- Der Bankverbindungs-Block bleibt im Formular Pflicht, außer das Mitglied wird im Admin auf „Einzugsart = kein SEPA" gesetzt.

#### Welche Toggle-Kombination ergibt was?

Im Abschnitt SEPA-Mandat findest du zwei Toggles:

- **Im CORE-Mandat den elektronischen Audit-Trail nutzen (statt manueller Unterschrift)** — entscheidet, ob das CORE-Mandat-PDF (Basislastschrift, Privat) einen Audit-Trail-Block oder ein klassisches Unterschriftenfeld trägt.
- **SEPA-Mandat erst beim Import senden (Mandatsreferenz = Mitgliedsnummer)** — entscheidet, ob das PDF sofort mit der Bestätigungs-Mail rausgeht (mit Platzhalter „Mandatsreferenz wird von der EEG ausgefüllt" — die EEG trägt sie später händisch nach) oder erst beim Import (Mandatsreferenz = Mitgliedsnummer).

Drei gültige Kombinationen:

| CORE-Audit | Timing | Was passiert |
|---|---|---|
| **aus** *(Default)* | **aus** *(Default)* | PDF kommt sofort mit der Bestätigungs-Mail, hat ein Unterschriftenfeld. Mitglied unterschreibt und sendet zurück. Mandatsreferenz bleibt leer (Platzhalter „wird von der EEG ausgefüllt") — die EEG trägt sie händisch nach. |
| **aus** | **an** | PDF kommt erst beim Import, hat ein Unterschriftenfeld. Mitglied unterschreibt und sendet zurück. Mandatsreferenz = Mitgliedsnummer. Sinnvoll für digitale Signatur-Workflows. |
| **an** | **an** *(automatisch gesetzt)* | PDF kommt erst beim Import, mit Audit-Trail-Block. Mitglied muss nichts mehr zurücksenden. Mandatsreferenz = Mitgliedsnummer. EEG-Kontakt bekommt eine zusätzliche Ablage-Kopie per E-Mail. |

> **Auto-Kopplung:** Wenn du den CORE-Audit-Toggle einschaltest, wird der Timing-Toggle automatisch mit eingeschaltet und ausgeblendet — denn ein Audit-Trail-PDF, das beim Submit-Zeitpunkt rausgeht, hätte noch keine Mitgliedsnummer und wäre damit ein unvollständiges Mandat.

> **EEG-Kopie bei Audit-Trail:** Im Audit-Pfad muss das Mitglied nichts zurücksenden — der EEG würde sonst kein Beleg-Exemplar haben. Deshalb geht beim Import zusätzlich zur Mitglieder-Mail eine separate Mail mit derselben PDF-Kopie an die EEG-Kontakt-Adresse. Subject: „Ablage-Kopie: SEPA-Mandat — *Mitgliedsname*, Antrag *Referenznummer*". Diese Kopie ist nur ein Ablage-Beleg, kein Action-Item.

**Warn-Banner:** Wenn EEG-Stammdaten unvollständig sind (Name, Adresse, Creditor-ID), zeigt der Editor eine gelbe Warnung. Solange Pflichtfelder fehlen, wird kein PDF erzeugt.

**Mandatsreferenz manuell überschreiben:** Die Mitgliedsnummer-basierte Auto-Ableitung beim Import-Zeitpunkt ist nicht zwingend. Im Admin-Edit-Form jedes Antrags gibt es ein Eingabefeld **Mandatsreferenz** (z. B. für externe Kundennummern aus eurem Buchhaltungssystem). Ein dort eingetragener Wert hat **Vorrang** und wird beim Import in eegFaktura mit übernommen (analog zum Mandatsdatum). Bei Submit-Zeit-PDFs (Timing aus, Audit aus) bleibt das Feld im PDF leer mit Platzhalter — die EEG trägt die Referenz später beim Bearbeiten des Mandats händisch nach.

#### B2B-Firmenlastschrift

B2B-Mandate (`einzugsart=b2b`, für Unternehmen, Gemeinden, Vereine) werden **immer** erzeugt — unabhängig vom CORE-Toggle, weil das SEPA-Regelwerk eine schriftliche Mandats-Vereinbarung für Firmenlastschriften verlangt. Die Mandatsreferenz ist immer die Mitgliedsnummer; das PDF kommt erst beim Import.

Dafür gibt es einen separaten Toggle:

- **Im B2B-Mandat den elektronischen Audit-Trail nutzen (statt manueller Unterschrift)** — wirkt unabhängig vom CORE-Toggle, weil die Rechtsbewertung für Geschäftsleute (B2B) anders ausfallen kann als für Verbraucher (CORE).

Auch beim B2B-Audit-Pfad bekommt der EEG-Kontakt die Ablage-Kopie per E-Mail.

> **Beispiel-Wortlaut Audit-Trail-Block:**
> *Der Kunde hat der Musterstadt EEG am 21.05.2026 um 11:50 Uhr auf elektronischem Weg seine Zustimmung zum SEPA-Lastschriftmandat erteilt. Seine E-Mail-Adresse wurde verifiziert.*

> **Hinweis:** Die IP-Adresse steht nicht im PDF, wird aber weiterhin gespeichert.

Datum und Uhrzeit sind der Moment der Zustimmung, also das Absenden des Formulars. Der Satz „Seine E-Mail-Adresse wurde verifiziert.“ steht (CORE und B2B) nur, wenn das Mitglied seine Adresse danach über den Bestätigungslink tatsächlich bestätigt hat; sonst fehlt er — etwa bei Anträgen, die über die Schnittstelle kamen, oder bei Mitgliedern, die nie bestätigt haben. Das Mandat aus der Eingangsbestätigung entsteht vor dem Bestätigungsklick und hat den Satz deshalb nie; ein später erzeugtes Mandat (beim Import, erneut gesendet oder heruntergeladen) hat ihn, sobald das Mitglied bestätigt hat.

> Wenn der Audit-Trail aktiv ist, aber für einen einzelnen Antrag noch keine IP-Adresse gespeichert wurde (Altanträge aus der Zeit vor der elektronischen Erfassung), fällt das PDF automatisch auf die klassische Unterschriftslinie zurück. Es kommt also nie zu einem fehlerhaften Audit-Block ohne Datenbasis.

#### Firmenlastschrift (B2B) und Vorbereitungs-Toggle

Für die B2B-Firmenlastschrift gibt es zwei Wege, die der Admin im Antrags-Bearbeiten-Dialog wählen kann.

**Weg 1 — Einzugsart B2B direkt:**

Im Bearbeiten-Dialog wählt der Admin *Einzugsart = Firmenlastschrift (B2B)*. Der Antrag geht beim Import direkt mit SEPA-B2B in den eegFaktura-Core. Die erste Lastschrift kann nur ausgeführt werden, sobald das Mitglied das B2B-Mandat bei seiner Hausbank registriert hat — ohne diese Bank-Registrierung lehnt die Bank die Lastschrift ab. Vorteil: kein nachträglicher Eingriff im Core nötig.

**Weg 2 — Einzugsart CORE + Vorbereitungs-Toggle:**

Im Bearbeiten-Dialog wählt der Admin *Einzugsart = Basislastschrift (CORE)* und aktiviert zusätzlich den Schalter **„Mitglied für Umstellung auf B2B vorbereiten"** (nur sichtbar bei Einzugsart=CORE). Beim Import:

- Im Faktura-Core wird der Eintrag mit SEPA-Typ CORE angelegt → Lastschriften können sofort starten, die Klärungs-Phase mit der Bank überbrückt der CORE-Schutz (CORE-Lastschriften sind 8 Wochen lang rückbuchbar).
- Das Mitglied erhält **zwei PDFs** in der Mandat-Mail: das CORE-Mandat (zur Unterschrift und Rücksendung) und zusätzlich das B2B-Firmenlastschrift-Mandat (zum späteren Vorlegen bei der eigenen Bank).
- Die EEG-Kontaktperson und der Vorstand bekommen einen gelben Hinweis-Block in der jeweiligen Mail.

Sobald die Hausbank des Mitglieds die B2B-Registrierung bestätigt hat, geht der EEG-Admin in den Faktura-Core und stellt den SEPA-Typ dort manuell von CORE auf B2B um. Ab diesem Moment greift der B2B-Schutz (kein Rückbuchungsrecht).

> ⚠ **Hinweis B2B-Vorbereitung in der Mail (Weg 2):**
> *Für dieses Mitglied liegt eine B2B-Vorbereitung an. Das Konto ist im eegFaktura-Core als SEPA-CORE angelegt. Sobald die Hausbank des Mitglieds das B2B-Mandat bestätigt hat, stellen Sie den SEPA-Typ im Core manuell auf B2B um.*

**Beispiel — Musterbetrieb GmbH (Weg 2):** Der Antrag wurde mit Einzugsart B2B eingereicht; der Admin entscheidet sich beim Bearbeiten für *Einzugsart=CORE + Vorbereitungs-Toggle* (um sofort abbuchen zu können). Beim Import landet im Faktura-Core ein Eintrag mit SEPA-Typ CORE. Die Musterbetrieb GmbH bekommt CORE-Mandat **und** B2B-Mandat in einer Mail. Drei Wochen später meldet die Hausbank der Musterbetrieb GmbH die B2B-Registrierung — der EEG-Admin wechselt den SEPA-Typ im Faktura-Core manuell auf B2B. Bis dahin liefen die Lastschriften als CORE-Lastschrift mit normaler 8-Wochen-Rückbuchungsfrist.

**Bestand:** Ältere Anträge, die ursprünglich mit Einzugsart B2B erstellt wurden, wurden auf *Einzugsart=CORE + Vorbereitungs-Toggle=an* umgestellt — sie verhalten sich jetzt wie Weg 2. Laufende B2B-Lastschriften mit aktivem Mandat im Core wurden nicht angetastet.

#### SEPA-Feld für ausgewählte Mitgliedstypen auf optional setzen

Manche EEGs erzwingen SEPA-Lastschrift nicht für alle Mitglieder — typische Fälle sind Privatmitglieder, die per Dauerauftrag oder Überweisung zahlen möchten, oder Vereine mit eigener Buchhaltung, die nicht per Lastschrift gezogen werden wollen. Mit diesem Toggle kannst du das SEPA-Einwilligungs-Feld im Mitgliederformular für ausgewählte Mitgliedstypen **optional** statt verpflichtend machen.

**Toggle aktiv:** Darunter öffnet sich eine Liste mit fünf Checkboxen — *Privatperson*, *Pauschalierter Landwirt*, *Verein*, *Gemeinde / öffentliche Körperschaft*, *Unternehmen*. Du wählst, für welche Mitgliedstypen die SEPA-Einwilligung im Formular optional sein soll. Mitglieder dieser Typen können den Antrag dann auch ohne Häkchen bei der SEPA-Lastschriftermächtigung einreichen — in dem Fall wird die *Einzugsart* auf „Kein SEPA" gesetzt und es wird kein Mandat-PDF erzeugt.

**Toggle aus (Standard):** Verhalten wie bisher — alle Mitglieder müssen der SEPA-Lastschrift im Formular zustimmen.

**Auch Unternehmen sind wählbar:** Wenn ein Unternehmen die SEPA-Einwilligung weglässt, wird gar keine Lastschrift gezogen — das SEPA-B2B-Regelwerk (Firmenlastschrift mit unterschriebenem Mandat) greift dann nicht, weil es gar keine Lastschrift gibt. Die Abrechnung läuft manuell (Überweisung, Dauerauftrag). Wenn das Unternehmen aber per Lastschrift zahlen soll, bleibt das B2B-Mandat zwingend — dann darf es die Checkbox nicht weglassen.

**Wichtig — Bankdaten bleiben Pflicht:** IBAN und Kontowortlaut müssen im Formular auch dann ausgefüllt werden, wenn das Mitglied die SEPA-Einwilligung weglässt. Hintergrund: eegFaktura-Core verlangt Bankdaten für jedes Mitglied. Die EEG kann sie nach der Aktivierung für manuelle Zahlungsklärung nutzen (Überweisungsanforderung, späteres Mandat-Setup per Hand).

**Was passiert in den Folge-Mails?** Wenn ein Mitglied ohne SEPA-Mandat einreicht, bekommt die EEG in allen automatischen Info-Mails (Submit-Bestätigung, Aktivierungs-Mail, Beitrittserklärung an den Vorstand) einen gelben Hinweis-Banner:

> ⚠ **Kein SEPA-Lastschriftmandat erteilt** — die Bankdaten sind erfasst, aber kein Lastschriftauftrag aktiv. Die Abrechnung muss über einen alternativen Zahlungsweg (Überweisung, Dauerauftrag) direkt mit dem Mitglied vereinbart werden.

So fällt es im Postfach sofort auf, dass für diesen Antrag ein abweichender Abrechnungs-Ablauf nötig ist.

**Beispiel — Max Mustermann hakt die SEPA-Checkbox nicht an:** Im Antrags-Detail erscheint über der Bankverbindungs-Karte ein blauer Info-Streifen mit der Mitteilung „Kein SEPA-Lastschriftmandat erteilt — die Bankdaten sind erfasst, aber kein Lastschriftauftrag aktiv. Zahlungsmodalitäten direkt mit dem Mitglied vereinbaren." Die Bank-Informationen siehst du wie sonst auch, nur das Mandat-PDF entfällt.

**Bestehende Mitglieder umstellen:** Der Admin-Edit-Form für einen einzelnen Antrag erlaubt weiterhin manuell die *Einzugsart* zu ändern — das ist unabhängig von diesem Toggle. Der Toggle wirkt nur auf neue Submits über das öffentliche Formular.

### Beitrittsdokumente

#### Beitrittserklärung vom Mitglied unterschreiben lassen

Für EEGs, die eine schriftliche Beitrittserklärung des Mitglieds brauchen — z. B. Genossenschaften. Das Mitglied unterschreibt die Beitrittserklärung (händisch oder mit ID Austria) und schickt sie an die EEG zurück.

**Schalter aktiv:** Die Beitrittserklärung bekommt eine Unterschriftszeile für das Mitglied (bei Organisationen: zeichnungsberechtigte Person) und geht als **eigenes PDF in derselben Mail wie das SEPA-Mandat** an das Mitglied:

| Einstellung „SEPA-Mandat erst beim Import“ | Mitglied mit SEPA-Mandat | Mitglied ohne SEPA-Mandat |
|---|---|---|
| aus | Eingangsbestätigung (direkt nach dem Absenden) | Eingangsbestätigung |
| an | Mail beim Import (mit Mitgliedsnummer) | Eingangsbestätigung |

Fehlen in den EEG-Stammdaten Angaben für das SEPA-Mandat (z. B. die Gläubiger-ID), geht beim Import für ein SEPA-Basismandat keine Mandats-Mail raus — die Beitrittserklärung kommt dann gleich mit der Eingangsbestätigung. Bei Firmenlastschrift (B2B) wartet der Import ohnehin, bis die Stammdaten vollständig sind; dort kommt sie immer mit der Mail beim Import.

Die Mail sagt, welche Dokumente angehängt sind und dass das Mitglied sie unterschrieben zurückschicken soll. Sendest du die Eingangsbestätigung erneut, ist die Beitrittserklärung dabei, wenn sie laut Tabelle zur Eingangsbestätigung gehört. Die Mail beim Import lässt sich nicht erneut senden; dafür nimmst du **Herunterladen**. Bei der Mandats-Erneuerung nach einer Bankdaten-Änderung kommt sie nicht noch einmal mit.

**Mit Vorstands-Genehmigung:** Die Beitrittserklärung hat dann zwei Unterschriftszeilen: zuerst das Mitglied, dann der Vorstand. Der Vorstand zeichnet das vom Mitglied unterschriebene und zurückgeschickte Exemplar gegen; die Mail an den Vorstand beim Wechsel auf „Aktiviert“ sagt das und nennt die angehängte Beitrittserklärung nur zur Ansicht bzw. als Ersatz.

**Gut zu wissen:**

- Der Schalter wirkt nur für Mails, die ab dann verschickt werden. Bereits eingereichte Anträge bekommen nichts nachgeschickt; die Beitrittserklärung kannst du jederzeit im Antrag über **Herunterladen** holen.
- Steht „SEPA-Mandat erst beim Import“ auf an und stellst du einen Antrag vor dem Import auf „kein SEPA“ um, geht beim Import keine Mail raus. Lade die Beitrittserklärung dann über **Herunterladen** und schick sie selbst. Dasselbe gilt, wenn das SEPA-Mandat beim Import nicht erzeugt werden kann.
- Ergänzt du fehlende EEG-Stammdaten erst zwischen Einreichen und Import, bekommt ein Mitglied mit SEPA-Basismandat die Beitrittserklärung zweimal: mit der Eingangsbestätigung und mit der Mail beim Import.
- Aktivierst du einen Antrag ohne Import oder markierst ihn als manuell importiert, geht keine Mail beim Import raus — auch nicht die Beitrittserklärung. Lade sie dann über **Herunterladen** und schick sie selbst.
- Das SEPA-Mandat bleibt unverändert; es unterschreibt der Kontoinhaber.
- Nach eegFaktura hochgeladen wird die Beitrittserklärung weiterhin nur mit Vorstands-Genehmigung (siehe unten). Das unterschriebene Exemplar legst du selbst in eegFaktura ab.

##### Vertragstext der Beitrittserklärung

Im Textfeld darunter trägst du eure eigenen Vereinbarungen ein — z. B. Preise, Vollmacht, Geltung von Satzung und Bezugsvereinbarung, Geschäftsanteil und Mitgliedsbeitrag. Der Text erscheint als Abschnitt **Vereinbarungen** auf jeder Beitrittserklärung und Beitrittsbestätigung, auf der Beitrittserklärung direkt über der Unterschrift des Mitglieds. Er gilt für alle Mitglieder der EEG; Absprachen mit einzelnen Mitgliedern gehören in die [Zusatzinformation](#zusatzinformation) des Antrags.

- Reiner Text mit Zeilenumbrüchen und Absätzen, höchstens 5.000 Zeichen. Ein leeres Feld bedeutet: kein Abschnitt.
- Der Text funktioniert auch ohne den Schalter oben — dann steht er in Beitrittsbestätigung und Beitrittserklärung, nur ohne Unterschriftszeile für das Mitglied.
- Erlaubt sind die Zeichen, die das PDF darstellen kann: Umlaute, ß, €, „ “, ‚ ‘, –, …, • und Ähnliches. Zeichen wie ≥, ≤, ✓ oder Emojis werden nicht gespeichert; am Feld steht dann, welches Zeichen du ersetzen musst (z. B. „mind.“ statt „≥“).
- Änderst du den Text später, zeigen schon verschickte PDFs den alten Stand; ein neuer Download zeigt den aktuellen.

#### Beitrittserklärung vom Vorstand genehmigen lassen

Manche EEGs wollen die Beitrittsbestätigung nicht automatisch ans Mitglied versenden lassen, sondern stattdessen vom Vorstand formell genehmigen lassen — z. B. weil die Statuten einen Aufnahmebeschluss erfordern oder die EEG den Beitrittsprozess mit einer unterschriebenen Bestätigung dokumentieren will.

**Toggle aktiv:** Beim Wechsel auf Status „Aktiviert" entfällt die automatische Beitrittsbestätigungs-Mail an das Mitglied. Stattdessen geht eine Beitrittserklärung mit Vorstands-Signaturblock am Ende an die in den EEG-Stammdaten hinterlegte Kontakt-E-Mail. Der Vorstand unterschreibt das Dokument und leitet es per Hand an das Mitglied weiter. Das Mitglied wird zusätzlich über die reguläre eegFaktura-Aktivierungs-Mail über seinen Status informiert.

**Toggle aus (Standard):** Verhalten wie bisher — Mitglied bekommt automatisch die Beitrittsbestätigung als PDF-Anhang zur Aktivierungs-Mail.

**Vor der Aktivierung sicherstellen:** Wenn der Toggle aktiv ist, **muss** die EEG-Kontakt-Mail gepflegt sein. Fehlt sie, bricht der Aktivierungs-Übergang ab und der Antrag bleibt im vorherigen Status. Du siehst die Fehlermeldung direkt im Aktivierungs-Vorgang.

**Beitrittserklärung herunterladen:** Im Antrags-Detail findest du im Dropdown **Herunterladen** den Eintrag *Beitrittserklärung* — in jedem Status und auch ohne Vorstands-Genehmigungs-Workflow. Damit kannst du das PDF jederzeit neu erzeugen — z. B. wenn der Vorstand das Dokument verlegt hat.

#### Beitrittsbestätigung an die EEG senden

Standardmäßig bekommt das Mitglied beim Aktivieren die Beitrittsbestätigung als PDF automatisch per Mail. Manche EEGs wollen die Bestätigung aber lieber selbst überreichen — z. B. um eine persönliche Grußnachricht oder Zusatzinfos zu ergänzen. Genau dafür ist dieser Schalter da.

**Toggle aktiv:** Beim Wechsel auf Status „Aktiviert" geht **eine** Mail mit dem Beitrittsbestätigungs-PDF an die in den EEG-Stammdaten hinterlegte **Kontakt-E-Mail** — mit einem kurzen Vorspann „Anbei die Beitrittsbestätigung für … Bitte leite sie an das Mitglied weiter; du kannst eine persönliche Nachricht ergänzen." Der Vorstand leitet die Mail dann selbst (in seinem Mail-Programm) ans Mitglied weiter. Das **Mitglied bekommt vom System nichts** — keine separate Aktivierungs-Mail.

**Toggle aus (Standard):** Verhalten wie bisher — das Mitglied bekommt die Beitrittsbestätigung direkt als PDF-Anhang, die EEG-Kontaktperson eine Kopie.

**Nur mit hinterlegter Kontakt-E-Mail aktivierbar:** Der Schalter lässt sich nur einschalten, wenn in eegFaktura eine Kontakt-E-Mail hinterlegt **und** synchronisiert ist (sonst gäbe es keinen Empfänger zum Weiterleiten). Fehlt sie, ist der Toggle gesperrt und ein Hinweis weist dich darauf hin — pflege die Adresse zuerst in eegFaktura und klicke im Tab **Allgemein** „Aus eegFaktura aktualisieren".

> Dieser Schalter ist unabhängig vom **Vorstands-Genehmigungs-Workflow** weiter oben. Dort geht eine *Beitrittserklärung* (Dokument zum Unterschreiben) an die EEG; hier geht die fertige *Beitrittsbestätigung* zum Weiterleiten an die EEG. Beide lassen sich getrennt voneinander ein- und ausschalten.

---

## Tab „Aktivierung“ *(Pro)*

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

> Alle Einstellungen dieses Tabs sind Pro-Funktionen; in Standard sind sie ausgegraut. Ohne Pro gilt das Aktivierungs-Kriterium „Mitglied wurde laut eegFaktura in die EEG aufgenommen“, es wird nichts automatisch hochgeladen, und die Erinnerung zur Datenfreigabe nutzt den Standardtext.

Wann ein Mitglied als aktiviert gilt, welche Dokumente dabei nach eegFaktura gehen, und der Text der Erinnerung zur Datenfreigabe.

### Aktivierung

#### Aktivierungs-Kriterium

![Aktivierungs-Kriterium](images/admin-settings-eeg-activation.png)

Steuert, wann eine Anwendung von **„Bereit zur Aktivierung"** auf **„Aktiviert"** wechselt. Beim Übergang auf „Aktiviert" wird automatisch die volle Beitrittsbestätigungs-Mail mit PDF an das Mitglied versandt (und eine Kopie an den EEG-Contact).

Zwei Optionen:

- **Variante A — „Mitglied wurde laut eegFaktura in die EEG aufgenommen"** (Default, rückwärtskompatibel):
  Der Teilnehmer im eegFaktura-Core hat den Status `ACTIVE`. Klassisches Verhalten — empfohlen für EEGs, die die formale Aufnahme erst nach Abschluss der Netzbetreiber-Anmeldung sehen wollen.

- **Variante B — „Für die Mitgliedschaft im EEG ist mindestens ein Zählpunkt aktiv"**:
  Mindestens ein Zählpunkt im Core hat den `processState` ACTIVE — sprich die Online-Registrierung beim Netzbetreiber ist für diesen Zählpunkt abgeschlossen. Damit aktivierst du Mitglieder, sobald der erste Zählpunkt angemeldet ist, ohne auf die Aufnahme des Teilnehmers in eegFaktura zu warten.

Der Wechsel selbst wird in beiden Fällen entweder **per Antrag manuell** ausgelöst (Button „Als aktiv markieren") oder über den Batch-Button **„Aktivierung im Core prüfen"** in der Antragsübersicht — der nimmt das hier gewählte Kriterium dann automatisch für deine ganze EEG.

#### Dokumente bei Aktivierung automatisch nach eegFaktura hochladen

Mit drei Schaltern legst du fest, welche Dokumente beim Wechsel auf „Aktiviert" automatisch beim Mitglied in eegFaktura abgelegt werden — jedes Dokument einzeln:

- **SEPA-Mandat automatisch hochladen**
- **Beitrittsbestätigung automatisch hochladen**
- **Beitrittserklärung (unsigniert) automatisch hochladen**

Alle drei sind standardmäßig **aus**. Hochgeladen wird nur, was es für den Antrag auch gibt — ohne SEPA-Mandat (z. B. Mitglied ohne Lastschrift) fällt das SEPA-Mandat weg, die Beitrittserklärung gibt es nur mit **Vorstands-Genehmigung**. Das gilt, wenn du „Aktiviert" setzt und bei der Aktivierungs-Prüfung gegen eegFaktura. **Bei einer Aktivierung ohne Import wird nicht automatisch hochgeladen:** Dort wird das Mitglied nur über die eingetragene Mitgliedsnummer gefunden, und eine vertippte Nummer würde die Dokumente einem anderen Mitglied zuordnen. Lade sie bitte über **Nach eegFaktura hochladen ▾** hoch — der Dialog zeigt dir vorher das Mitglied zur Bestätigung.

**Wichtig bei Vorstands-Genehmigung:** Hochgeladen wird die **unsignierte** Beitrittserklärung. Die vom Vorstand unterschriebene Fassung musst du selbst in eegFaktura beim Mitglied ergänzen. Willst du in eegFaktura nur die signierte Fassung haben, lass diesen Schalter aus und schalte zum Beispiel nur das SEPA-Mandat ein.

Der Upload läuft im Hintergrund nach der Aktivierung, parallel zur Aktivierungs-Mail: Aktivierung und E-Mails warten nicht darauf, und ein Fehler macht die Aktivierung nicht rückgängig. Das Ergebnis siehst du im Antrag unter **Dokumente in eegFaktura** (Auslöser „automatisch"); einen fehlgeschlagenen Upload holst du dort mit **Nach eegFaktura hochladen ▾** nach. Ein Dokument, das schon einmal erfolgreich an dasselbe Mitglied hochgeladen wurde, wird nicht automatisch ein zweites Mal hochgeladen — auch nicht nach „Aktivierung zurücksetzen" und erneuter Aktivierung. Wurde der Antrag zurückgesetzt und an ein anderes Mitglied in eegFaktura neu importiert, geht das Dokument an das neue Mitglied.

Ist der Plattform-Vertrag der EEG ausgesetzt, wird nicht automatisch hochgeladen. Lehnt eegFaktura deine Anmeldung ab (z. B. weil sie während einer langen Aktivierungs-Prüfung abgelaufen ist), bricht der automatische Upload für die übrigen Anträge ab — prüfe dann unter **Dokumente in eegFaktura**, was fehlt, und lade es manuell nach.

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

Die Schalter sind Pro-Funktionen; in Standard sind sie ausgegraut.

### Erinnerung zur Datenfreigabe

Im Bereich **Erinnerung zur Datenfreigabe** legst du den Text der [Erinnerung zur Datenfreigabe](04-admin-applications.md#erinnerung-zur-datenfreigabe) fest.

![Einstellung „Erinnerung zur Datenfreigabe“ mit leerem Editor](images/admin-settings-consent-reminder.png)

- **Text der Erinnerung** — derselbe Editor wie beim Einleitungstext. Dein Text ersetzt den Standardabsatz der Mail. Anrede, die Liste der Zählpunkte, für die die Freigabe noch fehlt, der Hinweis „Falls du die Anleitung nicht mehr findest oder Fragen hast, antworte einfach auf diese E-Mail." sowie Gruß und Kontakt deiner EEG stehen immer in der Mail.
- **Leer lassen** — dann verwendet die Mail einen Standardtext: Das Mitglied soll der EEG im Online-Portal seines Netzbetreibers den Zugriff auf seine Energiedaten gewähren; die Anleitung dazu hat es bereits per E-Mail bekommen, und erst mit der Freigabe beginnt die Teilnahme.
- **Vorschau** — zeigt die Mail mit Beispieldaten und dem Text im Editor, auch ungespeichert.
- **Du oder Sie** — Firmen und Gemeinden bekommen wie bei allen Onboarding-Mails die Sie-Anrede, alle anderen die Du-Form. Dein Text gilt für beide; formuliere ihn deshalb am besten ohne direkte Anrede (z. B. „Bitte die Freigabe im Portal des Netzbetreibers erteilen …“).
- **Konfiguration importieren** — der Import übernimmt den Text aus der Datei; enthält die Datei keinen Text, gilt danach der Standardtext.
- **Speichern** — speichert nur über den Button, wie die Mehrfachteilnahme.

![Vorschau der Erinnerung mit dem Standardtext](images/admin-settings-consent-reminder-preview.png)

Tipp: Habt ihr in eegFaktura die Mail zur Freigabe-Aufforderung angepasst, etwa mit einer Anleitung für euren Netzbetreiber, nimm Bezug darauf oder wiederhole die wichtigsten Schritte.

---

## Tab „Daten & Schnittstellen“

Daten an andere Systeme weitergeben, die externe Registrierungs-API und die Konfiguration als Datei sichern oder übertragen.

### Datenweiterleitung

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

> Pro-Funktion: In Standard sind die Konfigurationen ausgegraut und „Erneut ausführen“ gesperrt. Bisherige Läufe bleiben im Reiter **Jobs** sichtbar, ihre Dateien kannst du weiter herunterladen.

![Datenweiterleitung](images/admin-settings-datenweiterleitung.png)

Asynchrone Weitergabe von Antragsdaten an externe Systeme. Aktuell verfügbar:

- **Excel/CSV-Export** — generiert eine Datei mit konfigurierbarem Feldsatz; pro-EEG anpassbar (welche Felder enthalten sind, in welcher Reihenfolge, mit welcher Spaltenüberschrift).
- Weitere Plugins (Zoho, HubSpot, …) lassen sich später als zusätzliche Implementierungen ergänzen — der Mechanismus dahinter ist generisch.

#### Daten weiterleiten

Aus der **Antragsliste**:
1. Mehrere Anträge per Checkbox auswählen
2. Bulk-Aktion **Datenweiterleitung** klicken → Plugin wählen → Job läuft im Hintergrund

Aus dem **Antragsdetail**:
- Schaltfläche **Datenweiterleitung** in der Aktionsleiste — leitet den einzelnen Antrag weiter.

#### Welche Felder gibt es

Die Spalten-Auswahl im Editor enthält drei Arten von Feldern:

- **Stammdaten und Zählpunkt-Daten** — werden vom Mitglied im Public-Form eingegeben (z. B. Name, Adresse, IBAN, Zählpunkt-Bezeichnung).
- **Form-Felder mit Sichtbarkeits-Schalter** — werden nur befüllt, wenn das EEG das Feld unter **Einstellungen → Formular-Felder** auf *Optional*, *Verpflichtend* oder *Admin-Vorgabe* gestellt hat. Steht das Feld auf *Ausgeblendet*, sieht das Mitglied es nicht im Formular und der Wert bleibt leer. Beispiele: Beitrittsdatum, Personen im Haushalt, Wärmepumpe, E-Auto-Details, Genossenschaftsanteile.
- **System-Zeitstempel** — werden automatisch vom System gesetzt, wenn der Antrag den entsprechenden Status erreicht. Diese Werte sind immer befüllt, sobald der Status durchlaufen wurde.
- **Zusammengesetzte Felder** — einzelne Felder sind **kein eigenes Datenfeld**, sondern werden zur Export-Zeit aus mehreren Werten gebildet. Das wichtigste ist **Name**: es liefert automatisch den *Firmennamen* bei Organisationen (Unternehmen, Verein, Gemeinde) und sonst *Vorname + Nachname*. So musst du nicht Vor- und Nachname getrennt wählen und im Zielsystem zusammensetzen. Im Editor sind solche Felder mit dem Zusatz **„· automatisch"** gekennzeichnet und zeigen beim Auswählen einen kurzen Erklär-Hinweis.

Die wichtigsten zeitbezogenen Felder im Vergleich:

| Feld | Quelle | Wann befüllt |
|---|---|---|
| **Beitrittsdatum** | Mitglied im Public-Form | Nur wenn das Feld unter *Formular-Felder* sichtbar ist *und* das Mitglied einen Wert einträgt |
| **Importiert am** | System | Sobald der Antrag in das Zielsystem übergeben wurde |
| **Aktiviert am** | System | Sobald der Antrag den Status *Aktiviert* erreicht |
| **Eingereicht am** | System | Sobald das Mitglied den Antrag abschickt |

> Wenn die Spalte **Beitrittsdatum** im Export leer bleibt, prüfe unter *Einstellungen → Formular-Felder*, ob das Feld auf *Ausgeblendet* steht. In dem Fall hat das Mitglied keinen Wert eintragen können. Wer als „Beitritt" eher das Datum der formellen Aktivierung im System meint, nimmt stattdessen **Aktiviert am**.

#### Zeilen-Modus: pro Mitglied oder pro Zählpunkt

Im Editor wählst du oben den **Zeilen-Modus**. Er bestimmt, wie Mitglieder mit mehreren Zählpunkten in der Datei dargestellt werden:

- **Eine Zeile pro Mitglied** (Standard) — jedes Mitglied ist genau eine Zeile. Zählpunkt-Felder (z. B. *Verbrauch Vorjahr*, *PV-Leistung*) zeigen **alle** Werte des Mitglieds in einer Zelle, getrennt mit einem senkrechten Strich `|` (Beispiel: `3000 | 1500`).
- **Eine Zeile pro Zählpunkt** — jeder Zählpunkt wird eine **eigene** Zeile. Die Mitgliedsdaten (Name, Mitgliedsnummer, Adresse …) werden in jeder Zeile dieses Mitglieds wiederholt. So bekommst du **einen Einzelwert pro Zählpunkt** in jeder Spalte. Ein Mitglied ohne Zählpunkt erscheint mit einer Zeile und leeren Zählpunkt-Spalten.

In **beiden** Modi kannst du dieselben Zählpunkt-Felder als Spalten wählen — nur die Darstellung unterscheidet sich. Die Summen-Felder (z. B. *Jahresverbrauch (Summe)*) und die *Zählpunkte (Liste)*-Spalte gibt es nur im Modus *Eine Zeile pro Mitglied*; wechselst du auf *Eine Zeile pro Zählpunkt*, werden bereits gewählte Summen-Spalten automatisch entfernt (ein kurzer Hinweis zeigt, welche).

> Die Zeilen werden nach **Mitgliedsnummer** sortiert; Mitglieder ohne Nummer stehen am Ende, alphabetisch nach Name. Im Zählpunkt-Modus sind die Zählpunkte eines Mitglieds nach Zählpunkt-Nummer geordnet — so bleibt die Datei über wiederholte Exporte vergleichbar.

> **Hinweis zum Trennzeichen:** Mehrfach-Werte in einer Zelle (z. B. die Zählpunkt-Liste oder mehrere Zählpunkt-Werte im Mitglieds-Modus) werden mit `|` getrennt. Falls du dich auf das frühere Komma verlassen hast, passe deine Weiterverarbeitung im Zielsystem entsprechend an.

#### Job-Übersicht

![Datenweiterleitung Jobs](images/admin-settings-datenweiterleitung-jobs.png)

Auf dieser Seite siehst du den Verlauf aller Jobs (Status, Anzahl Anträge, Zeitpunkt, Ergebnisdatei zum Download). Fehlerhafte Jobs erzeugen automatisch eine Benachrichtigungs-E-Mail an die EEG-Kontaktadresse.

> **DSGVO-Hinweis:** Beim Hinzufügen sensibler Felder (IBAN, Geburtsdatum) zu einer Exportkonfiguration zeigt die UI eine Warnung. Die Verantwortung für die rechtmäßige Weiterverarbeitung liegt beim Empfänger-System.

### Externe API

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

> Pro-Funktion: in Standard ausgegraut. Beim Wechsel auf Standard wird ein aktiver API-Schlüssel widerrufen.

![Externe API](images/admin-settings-api.png)

Dieser Abschnitt zeigt den API-Key für die externe Registrierungs-API. Der Key ermöglicht das Einreichen von Mitgliedsanträgen über eine eigene Integration (z.B. ein Formular auf deiner Website).

> **Sicherheitshinweis:** Der API-Key darf ausschließlich server-seitig verwendet werden — niemals direkt in Browser-seitigem Code. Behandle ihn wie ein Passwort.

Über **Neuen Key generieren** kannst du den bestehenden Key ungültig machen und einen neuen ausstellen.

#### Nutzung der API

Die externe API erlaubt einen einzigen Endpunkt: das **Einreichen eines Antrags** im Namen einer EEG. Der API-Key identifiziert die EEG; eine `rcNumber` im Request-Body ist nicht nötig.

**Authentifizierung** — der Key wird im `Authorization`-Header gesendet:

```
Authorization: Bearer moak_<dein-32-stelliger-key>
Content-Type: application/json
```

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
    "residentCountry": "AT",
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

Bei Erfolg antwortet die API mit Status `201` und der eindeutigen `id` plus `referenceNumber` des angelegten Antrags. Der Antrag landet direkt im Status „Eingereicht" und durchläuft danach denselben Prüfprozess wie ein Antrag aus dem öffentlichen Formular.

**Wichtige Limits:**

- Maximal **10 Anfragen pro 60 Sekunden** pro Key (Burst-Schutz).
- Maximal **200 Einreichungen pro Tag** pro Key (UTC-Reset um Mitternacht).
- Bei Überschreitung antwortet die API mit `429 Too Many Requests` und einem `Retry-After`-Header.

**Mitgliedstypen** und **Pflichtfelder** orientieren sich an der `field_config` der EEG — die gleichen Regeln wie im öffentlichen Formular. Für `private`/`farmer` sind `firstname` + `lastname` Pflicht, für `company`/`municipality`/`association` ist `companyName` Pflicht.

**Vollständige technische Referenz** (alle Felder, Validierungen, Fehler-Codes, Mitgliedstyp-Details): Die API-Spezifikation erhalten Integrations-Partner auf Anfrage beim Betreiber.

**Neu seit Juni 2026:** Du kannst im Request-Body das optionale Feld `submitterIp` mitgeben (z.B. `"submitterIp": "203.0.113.42"`). Wenn dein Backend die End-User-IP aus dem ursprünglichen Browser-Request kennt, speichert die Plattform sie als Audit-Trail der elektronischen Zustimmung. Hat die EEG das elektronische Mandat für den Mandatstyp (Basis- oder Firmenlastschrift) aktiviert, bekommt das SEPA-Mandat-PDF dann den Audit-Block statt der Unterschriftslinie. Ohne dieses Feld wird das PDF im klassischen Format mit Datum/Unterschriftsfeld erstellt.

### Konfiguration Import / Export

![Konfiguration Import/Export](images/admin-settings-import-export.png)

Sicherung und Übertragung der per-EEG-Konfiguration als versionierte JSON-Datei. Nützlich um:

- mehrere EEGs auf eine gemeinsame Grund-Konfiguration zu bringen,
- vor einem riskanten Apply den Ist-Zustand zu sichern,
- Konfigurations-Stände nachvollziehbar in Git zu halten.

#### Export

![Export-Bereich](images/admin-settings-import-export-export.png)

Vier Sektionen sind einzeln oder als **Komplett-Bundle** exportierbar:

| Sektion | Inhalt |
|---|---|
| EEG-Einstellungen | Stammdaten, SEPA-Mandat-Settings, Aktivierungsmodus, Mitgliedsnummern-Startwert, Einleitungstext |
| Formular-Felder | Sichtbarkeit/Pflicht/Admin-only-Status aller konfigurierbaren Felder |
| Rechtsdokumente | Liste aller hinterlegten Dokumente mit Titel, URL und Zustimmungsmodus |
| Datenweiterleitungs-Konfig | Plugin-Konfigurationen für die Datenweiterleitung |

Dateiname enthält RC-Nummer und Zeitstempel — manuelle Versionierung in Git oder einem Backup-System ist damit unproblematisch.

#### Import mit Diff-Preview

![Import-Bereich](images/admin-settings-import-export-import.png)

1. **Datei hochladen** (Drag-and-Drop oder Auswahldialog) — max 1 MB, nur `.json`. Die Datei wird serverseitig schemavalidiert; bei Fehlern wird der Upload abgelehnt.
2. **Diff-Preview** zeigt pro Sektion was sich ändert: hinzugefügt, modifiziert, entfernt oder unverändert.
3. **Sektionen aus-/abwählen** — nur ausgewählte werden tatsächlich angewendet.
4. **Apply** schreibt die Änderungen atomar (pro Sektion eine Transaktion). Apply ist **nicht** automatisch reversibel — daher der Hinweis oben, vorher die aktuelle Konfig zu exportieren.

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

**Import in eine EEG mit Standard:** Pro-Einstellungen aus der Datei werden nicht übernommen, sie bleiben auf dem Standardwert. Die Vorschau listet sie unter **„Pro – wird nicht übernommen“**. Die Edition der EEG ändert ein Import nie.

> **Tipp:** Apply läuft mit einer `pg_advisory_xact_lock` — parallele Konfig-Änderungen über mehrere Browser-Tabs werden serialisiert, niemand überschreibt sich gegenseitig.

---

## Tab „Rechnungen“

### Plattform-Abrechnungs-Rechnungen

In jeder EEG-Settings-Ansicht findest du einen Tab **„Rechnungen"**. Hier siehst du als EEG-Admin die quartalsweisen Abrechnungs-Rechnungen, die der Plattform-Betreiber an deine EEG ausgestellt hat.

![Tab Rechnungen](images/admin-settings-rechnungen.png)

!!! warning "Derzeit nur in der Test-Umgebung"
    Der Hinweis „Rechnung per E-Mail“ ist noch nicht in der Produktiv-Umgebung verfügbar.

> **Rechnung per E-Mail:** Solange die Plattform-Abrechnung für deine EEG nicht live geschaltet ist, erscheint oben im Tab ein Hinweis: *Die Rechnung für die Plattform-Nutzung bekommst du derzeit gesondert per E-Mail und zahlst sie per Überweisung.* Die Beträge im Tab rechnet die Plattform aus und stehen auf `Vorschau`; maßgeblich ist die Rechnung, die du per E-Mail bekommst. Sobald die Abrechnung live geschaltet ist, verschwindet der Hinweis.

!!! warning "Derzeit nur in der Test-Umgebung"
    Der Hinweis für kostenlose EEGs ist noch nicht in der Produktiv-Umgebung verfügbar.

> **Kostenlose Nutzung:** Hat deine EEG mit dem Plattform-Betreiber eine kostenlose Nutzung vereinbart, steht oben im Tab *Eure EEG nutzt die Plattform kostenlos.* statt der Kosten-Vorschau. Beim Wechsel auf Pro steht dann statt der Preise „kostenlos“.

#### Was du hier siehst

| Spalte | Bedeutung |
|---|---|
| **Quartal** | Z. B. Q1/2026 — das abgerechnete Kalenderquartal |
| **Status** | `Vorschau` (unverbindlich, noch nicht zahlungspflichtig), `Versandt`, `Bezahlt`, `Überfällig`, `Storniert` oder `Gutschrift` |
| **Brutto** | Endbetrag inkl. USt für dieses Quartal |
| **Versandt** | Wann die Rechnung an dich ging |
| **Bezahlt** | Wann der Plattform-Betreiber die Zahlung über Mollie B.V. erhalten hat |
| **Rechnungs-Nr.** | Externe Rechnungsnummer aus FreeFinance |

#### Was du tun kannst

- **Lesen**: die Liste ist read-only. Status-Änderungen, Gutschriften und PDF-Versand laufen über den Plattform-Betreiber.
- **PDF-Download** kommt in einer späteren Iteration. Heute landet die Rechnung direkt per Mail bei dir.
- **Empty-State**: wenn noch keine Rechnungen erzeugt wurden (nur Gratis-Aktivierungen, keine Aktivierungen oder ein Betrag unter der Bagatellgrenze, der ins nächste Quartal desselben Jahres übertragen wird), siehst du „Noch keine Rechnungen erzeugt". Solange die Plattform-Abrechnung nicht live geschaltet ist, stehen die berechneten Rechnungen mit Status `Vorschau` in der Liste.

#### Was im Hintergrund passiert

!!! warning "Derzeit nur in der Test-Umgebung"
    Die Punkte 1 und 2 gelten noch nicht in der Produktiv-Umgebung.

1. **Gratis-Aktivierungen**: die ersten 5 Mitglieder-Aktivierungen deiner EEG sind kostenlos. Die Karte oben im Reiter zeigt „Gratis-Aktivierungen: x von 5 verbraucht“. Auf der Rechnung stehen sie als eigene Position mit 0 Euro.
2. **Quartalsabschluss**: am 1. des Monats nach Quartalsende (1. Jan / 1. Apr / 1. Jul / 1. Okt) prüft ein automatischer Job die im abgeschlossenen Quartal erstmals aktivierten Mitglieder und erzeugt eine Rechnung mit je einer Position pro Edition (Standard / Pro). Jedes Mitglied wird nur einmal verrechnet, im Quartal seiner ersten Aktivierung — setzt du eine Aktivierung zurück und aktivierst später erneut, kommt es nicht noch einmal auf die Rechnung. Liegt der Betrag eines Quartals unter der Bagatellgrenze, wird er ins nächste Quartal desselben Jahres übertragen; im 4. Quartal wird der aufgelaufene Betrag verrechnet, auch wenn er darunter liegt.
3. **Live-Schalter**: solange die Plattform-Abrechnung **nicht** live geschaltet ist, bleiben alle Rechnungen im Tab auf `Vorschau`. Die Rechnung stellt der Plattform-Betreiber dann gesondert per E-Mail aus; du zahlst sie per Überweisung.
4. **SEPA-Lastschrift via Mollie**: sobald die Plattform-Abrechnung live geschaltet wird, bekommst du eine Mail mit dem vorbereiteten **SEPA-Lastschriftmandat** im Anhang (PDF, Mandatsreferenz im Format *MO-RC-Nummer-Datum*). Trage Kontoinhaber, IBAN, Ort und Datum ein, lass es von einer zeichnungsberechtigten Person unterschreiben und schick es an die in der Mail genannte Adresse des Plattform-Betreibers zurück. Auf dem Mandat steht als Zahlungsempfänger der Zahlungsdienstleister Mollie, der im Auftrag des Plattform-Betreibers einzieht. Sobald der Plattform-Betreiber das Mandat erfasst hat, werden die Quartals-Rechnungen über den Zahlungsdienstleister Mollie automatisch eingezogen. Eine Test-Lastschrift gibt es nicht.
5. **Bei Zahlungsproblemen**: wenn eine Rechnung 14 Tage nach Versand offen ist, wird sie auf `Überfällig` gesetzt. Bis zur Zahlung sind dann einige Zusatzfunktionen gesperrt (Cool-Down): der Import nach eegFaktura, der Excel-Export eines Antrags, die PDF-Downloads je Antrag (Beitrittsbestätigung, SEPA-Mandat, Beitrittserklärung), das Hochladen von Dokumenten nach eegFaktura, Abgleich und Stammdaten-Resync, der Versand einer SEPA-Mandats-Erneuerung und das Einschalten der Anmelde-Seite. Die öffentliche Anmelde-Seite bleibt offen, wenn sie eingeschaltet ist. Sobald du bezahlt hast, wird der Cool-Down automatisch aufgehoben.

#### Edition wechseln

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Funktion ist noch nicht in der Produktiv-Umgebung verfügbar.

Die Edition wechselst du oben auf der Einstellungsseite, siehe [Editionen Standard und Pro](#editionen-standard-und-pro). Wichtig zu wissen:

- **Bestehende Aktivierungen behalten ihren Tarif**: Nur **neue** Mitglieder-Aktivierungen ab dem Wechsel tragen die neue Edition. Alte Buchungen werden nicht rückwirkend teurer.
- **Wirkungs-Zeitpunkt**: der Wechsel wirkt **sofort**; die nächste Mitglieder-Aktivierung in deiner EEG wird mit der neuen Edition berechnet.

#### Fragen?

Bei Rückfragen zur Plattform-Abrechnung wende dich an den Plattform-Betreiber. Die E-Mail-Adresse findest du am Ende jeder Rechnungs-E-Mail.
