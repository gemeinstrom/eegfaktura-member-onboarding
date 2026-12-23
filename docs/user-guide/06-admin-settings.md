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

- **Standard** ist der einfache Ablauf: Neue Mitglieder registrieren sich über das Formular, du prüfst den Antrag und importierst ihn nach eegFaktura. Dazu gehören die Registrierung, die Stammdaten, der Einleitungstext, die Mehrfachteilnahme, die Rechtsdokumente, Konfiguration Import / Export, die Rechnungen und diese Formularfelder: Telefon, Geburtsdatum, Teilnahmefaktor, Bankname, Beitrittsdatum, Rechnungs-E-Mail, Anlagenname, Anlagennummer, Trafo, Netzbetreiber-Vollmacht und Kontaktperson (Name, E-Mail, Telefon).
- **Pro** umfasst alles, was darüber hinausgeht: eigenes Erscheinungsbild, Zählpunkt-Prefixes, Genossenschaftsanteile, die übrigen Formularfelder (z. B. PV-Leistung, Wärmepumpe, Verbrauch Vorjahr), alle Einstellungen der Tabs **Antrag & Dokumente** und **Aktivierung**, die Datenweiterleitung, die externe API sowie im Antrag **Nach eegFaktura hochladen** und **Erinnerung Datenfreigabe**.

Du siehst in jeder Edition alle Tabs. In Standard sind die Pro-Funktionen ausgegraut und mit **Pro** gekennzeichnet; du kannst sie lesen, aber nicht ändern. In diesem Handbuch tragen Pro-Abschnitte **„(Pro)“** in der Überschrift.

Abgerechnet wird je aktiviertem Mitglied. Preise und eine Entscheidungshilfe stehen unter [Kosten und Editionen](09-costs.md). Bei der Aktivierung eines Mitglieds wird die dann gültige Edition festgehalten; der Antrag zeigt sie an. Wechseln kannst du die Edition deiner EEG selbst; der Plattform-Betreiber kann das ebenfalls.

### Auf Pro wechseln

Klicke **Auf Pro wechseln**. Der Dialog nennt die Preise je aktiviertem Mitglied für Standard und Pro; ist kein Preis hinterlegt, steht dort „laut Vertrag“. Weil sich damit der Preis ändert, bestätigst du zusätzlich, dass du deine EEG vertreten darfst. Nach dem Bestätigen sind alle Pro-Funktionen sofort bedienbar. Für Mitglieder, die ab jetzt erstmals aktiviert werden, gilt der Pro-Preis; bereits aktivierte behalten ihre Edition.

### Auf Standard wechseln

Der Wechsel auf Standard ist **nicht rückgängig zu machen**. Klicke **Auf Standard wechseln**. Der Dialog listet auf, was bei deiner EEG zurückgesetzt oder gelöscht wird — nur das, was tatsächlich eingeschaltet ist:

- alle Pro-Einstellungen gehen auf ihren Standardwert zurück, das Erscheinungsbild auf die Standard-Vorlage (eigene Farben werden verworfen),
- Formularfelder außerhalb der Standard-Liste werden ausgeblendet,
- der API-Schlüssel der externen API wird widerrufen — eine eigene Anbindung (z. B. ein Formular auf eurer Website) kann danach keine Anträge mehr einreichen,
- die Konfigurationen der Datenweiterleitung werden gelöscht, bisherige Läufe bleiben in der Liste. Ihre Dateien gibt es nur 24 Stunden lang; lade sie vor dem Wechsel herunter. Wartende Läufe werden abgebrochen.

Darunter nennt der Dialog laufende Anträge, für die sich etwas ändert:

- Anträge, die noch auf die **Bestätigung der E-Mail-Adresse** warten: Die Bestätigung entfällt, du kannst sie direkt prüfen. Automatisch abgelehnt werden sie nicht mehr. Schon verschickte Bestätigungslinks funktionieren weiter.
- Anträge, die auf die **Aktivierung** warten, wenn das Aktivierungs-Kriterium „mindestens ein Zählpunkt aktiv“ eingestellt war: Ab der nächsten Aktivierungs-Prüfung gilt wieder das Standard-Kriterium.
- **Offene Anträge**, die von einer zurückgesetzten Einstellung abhängen (z. B. SEPA-Mandat erst beim Import, Genossenschaftsanteile, Vorstands-Genehmigung): Sie laufen mit den Standard-Einstellungen weiter, beim Import entsteht dann zum Beispiel kein SEPA-Mandat mehr.

!!! warning "Derzeit nur in der Test-Umgebung"
    In der Produktiv-Umgebung werden Anträge ohne bestätigte E-Mail-Adresse auch nach dem Wechsel auf Standard noch nach 30 Tagen abgelehnt.

Setze das Häkchen **Ich verstehe, dass das nicht rückgängig zu machen ist** und bestätige. Bereits aktivierte Mitglieder behalten ihre Edition. Wechselst du später wieder auf Pro, musst du die Pro-Funktionen neu einrichten.

Hast du ungespeicherte Änderungen, werden sie vor dem Wechsel gespeichert; geht das nicht, fragt die Seite wie beim Tab-Wechsel nach.

## Automatischer Abgleich mit eegFaktura

Sobald du dich als Admin anmeldest, prüft das System **einmal pro Tag und EEG** im Hintergrund, ob deine offenen Onboarding-Anträge bereits als Mitglieder in eegFaktura existieren. Wird ein eindeutiger Treffer gefunden (gleiche **IBAN UND E-Mail-Adresse**), passiert Folgendes:

- Der Antrag wird im Onboarding mit der Mitgliedsnummer aus eegFaktura verknüpft (sofern diese im Onboarding noch leer ist).
- Im Antrags-Verlauf erscheint ein Eintrag: **„In eegFaktura erfasst (automatischer Abgleich)"**.

**Warum gibt es das?**
Auch wenn du Onboarding-Daten nicht über den Import-Button überträgst, sondern manuell in eegFaktura eintippst, soll der Antrag im Onboarding nicht liegen bleiben. Der Abgleich schließt diese Lücke: jedes Mitglied, das du im Onboarding erfasst hast und das später (auf welchem Weg auch immer) in eegFaktura landet, wird automatisch als verknüpft markiert.

**Was wird abgefragt?**
Bei jedem Abgleich wird die Liste der aktiven Teilnehmer deiner EEG aus eegFaktura abgerufen. Verglichen werden nur **IBAN** und **E-Mail-Adresse**. Vor- und Nachname, Adresse oder weitere Daten werden nicht aus eegFaktura übernommen — nur die Mitgliedsnummer wird zur Verknüpfung gespeichert. Details zur Verarbeitung stehen in der Datenverarbeitungsvereinbarung (AVV) zwischen EEG und Plattform-Betreiber.

**Was wird nicht überschrieben?**
Wenn du einen Antrag bereits per Import-Button verarbeitet hast und die Mitgliedsnummer schon gesetzt ist, ändert der Abgleich daran nichts. Findet der Abgleich eine Übereinstimmung mit einem Mitglied, dessen Mitgliedsnummer im Onboarding aber bereits einem anderen Antrag gehört (z. B. weil Mitglieder in eurer Familie dieselbe IBAN und E-Mail teilen und einer davon schon per Import bearbeitet wurde), wird der zweite Antrag zwar als verknüpft markiert, behält aber **keine fremde** Mitgliedsnummer.

**Wenn dein Antrag im Verlauf den Hinweis „In eegFaktura erfasst" zeigt:** alles in Ordnung. Der Antrag wurde automatisch mit dem Bestand verknüpft, eure manuelle Bearbeitung in eegFaktura wird sichtbar.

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

Sobald du die fehlenden Werte einträgst, verschwindet der Hinweis und die Änderung wird gespeichert. Weil alle Einstellungen gemeinsam gespeichert werden, blockiert eine fehlende Angabe auch Änderungen in anderen Tabs. Dann steht unter der Status-Anzeige, in welchem Tab die Angabe fehlt (z. B. *„Speichern blockiert: Es fehlt eine Angabe im Tab „Antrag & Dokumente““*).

**Schaltest du einen Schalter aus**, werden die Angaben dazu gelöscht. Schaltest du ihn später wieder ein, gibst du sie neu ein.

**Schutz vor Datenverlust:** Wechselst du den Tab, die EEG oder die Edition, werden offene Änderungen an den Einstellungen und Formular-Feldern sofort gespeichert. Ist danach noch etwas ungespeichert (Speichern blockiert oder fehlgeschlagen, oder ungespeicherte Änderungen in Einleitungstext, Mehrfachteilnahme oder Erinnerung), erscheint eine Rückfrage („Hier bleiben" / „Verwerfen und Tab wechseln“ bzw. „… EEG wechseln“ / „… Edition wechseln“), der die betroffenen Bereiche nennt. „Verwerfen" setzt alle zurück. Der aktuelle Tab trägt bei ungespeicherten Änderungen einen orangen Punkt. Schließt du die Seite oder lädst sie neu, warnt dich der Browser.

## Vertrag & Onboarding-Status (Plattform buchen)

Über den Tabs steht eine Zeile mit dem Vertragsstatus deiner EEG, zum Beispiel „Plattform noch nicht gebucht" oder „Plattform gebucht & aktiviert". Die Buchung ist die Voraussetzung dafür, die Mitgliederregistrierung einzuschalten.

![Karte „Vertrag & Onboarding-Status“ vor der Buchung](images/admin-settings-contract.png)

Was es kostet, steht unter [Kosten und Editionen](09-costs.md).

- **Zuerst Stammdaten übernehmen:** Der Knopf **Plattform buchen** ist erst bedienbar, wenn du im Tab Allgemein auf **Aus eegFaktura aktualisieren** geklickt hast und EEG-Name, Adresse und Kontakt-E-Mail gefüllt sind.
- **Plattform buchen:** Mit der Bestätigung von **AGB** und **AVV** (Auftragsverarbeitungsvertrag) buchst du die Plattform. Mit **Anmeldung absenden** schließt du die Buchung ab; sie schaltet deine EEG **sofort frei**. Du erhältst direkt eine Willkommens-Mail mit dem Beleg.

**Was du bei der Buchung bestätigst:** Das Formular verlinkt AGB, AVV und das Preisblatt in der geltenden Fassung und zeigt die Preise beider Editionen. Du bestätigst die Edition, die deine EEG nutzt (wechseln kannst du vorher oben auf der Seite), akzeptierst AGB und AVV und bestätigst, dass du deine EEG vertreten darfst. Buchen kannst du nur für EEGs, die zu deinem Login gehören.

**Nach der Buchung** zeigt die Karte, welcher Fassung deine EEG wann und durch wen zugestimmt hat. **Beleg (PDF)** lädt die Bestätigung herunter.

### Neue AGB und AVV bestätigen

Gibt es eine neue Fassung von AGB und AVV, erscheint nach dem Anmelden ein Dialog. Er fasst die wichtigsten Änderungen zusammen, verlinkt AGB, AVV und Preisblatt und listet jede deiner EEGs, die noch nicht zugestimmt hat:

- **Bestätigungen:** Ganz oben setzt du einmal die drei Bestätigungen (AGB, AVV, Vertretungsbefugnis). Sie gelten für jedes **Zustimmen** darunter.
- **Gebuchte EEG:** Du siehst die Preise beider Editionen, bestätigst die Edition deiner EEG und klickst **Zustimmen**. Hast du mehrere EEGs, stimmst du für jede einzeln zu, auch nur für einen Teil davon. Ist **Zustimmen** noch grau, steht daneben, was fehlt.
- **EEGs ohne Buchung** stehen gesammelt in einer Zeile „Noch nicht gebucht“. Ab dem 1. Jänner 2027 nimmt ihr Anmeldeformular erst nach der Buchung wieder Anträge an, und Statusänderungen sind gesperrt. Ein Klick auf den Namen führt zur Buchung in den Einstellungen, dort stimmst du der neuen Fassung gleich mit zu.

**Später** schließt den Dialog. Ein gelber Streifen oben erinnert weiter daran; mit **Jetzt ansehen** öffnest du den Dialog wieder. Eine EEG ohne Buchung, deren Anmeldeformular ausgeschaltet ist, zählt im Streifen nicht mit und öffnet den Dialog nicht von selbst: Sie steht nur in der Zeile „Noch nicht gebucht“.

Ab dem 1. Jänner 2027 sind für eine EEG ohne Zustimmung keine Statusänderungen mehr möglich: Anträge kannst du ansehen, bearbeiten, exportieren und löschen, aber nicht mehr prüfen, übernehmen oder aktivieren. Das Anmeldeformular einer gebuchten EEG nimmt weiter Anträge an. Statt der Status-Buttons steht im Antrag ein Hinweis mit **Jetzt bestätigen**; der gelbe Streifen nennt die Sperre ebenfalls. Sobald du zustimmst, geht alles sofort wieder. Stimmst du bis 31. März 2027 nicht zu, endet der Vertrag. Die Aktivierungs-Prüfung prüft die Anträge gesperrter EEGs nicht und nennt sie in einer Meldung; die Liste „Datenfreigabe ausständig“ bekommst du trotzdem.

Nach der Zustimmung bekommst du einen Beleg per E-Mail (an die Kontaktadresse der EEG und an dich). Er nennt die Fassungen samt Prüfsumme, die Edition und die Preise. Du kannst ihn jederzeit über **Beleg (PDF)** auf der Karte herunterladen.

> Hintergrund: Der AVV regelt die Verarbeitung der Mitglieder-Daten in deinem Auftrag. Erst wenn er vorliegt, dürfen über das öffentliche Formular personenbezogene Daten erfasst werden — deshalb hängt die Registrierung an der Buchung (siehe [Mitgliederregistrierung aktiv](#mitgliederregistrierung-aktiv)).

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

> **Standard und Pro:** In Standard kannst du die Felder der [Standard-Liste](#editionen-standard-und-pro) einstellen (Telefon, Geburtsdatum, Teilnahmefaktor, Bankname, Beitrittsdatum, Rechnungs-E-Mail, Anlagenname, Anlagennummer, Trafo, Netzbetreiber-Vollmacht, Kontaktperson). Alle übrigen Felder stehen darunter ausgegraut im Pro-Bereich und bleiben im Formular ausgeblendet. In Pro siehst du die volle Liste in der gewohnten Reihenfolge.

Für jedes Feld stehen vier Zustände zur Verfügung:

| Zustand | Beschreibung |
|---------|--------------|
| **Ausblenden** | Das Feld ist im Registrierungsformular nicht sichtbar. |
| **Optional** | Das Feld wird angezeigt, muss aber nicht ausgefüllt werden. |
| **Pflichtfeld** | Das Feld muss vom Mitglied ausgefüllt werden. |
| **Admin-Vorgabe** | Das Feld wird **nicht** im Mitglieder-Formular angezeigt. Im Admin-Bereich kannst du es pro Antrag im **Bearbeiten**-Dialog eintragen — z. B. wenn du als EEG-Admin ein Feld führst, das das Mitglied nicht selbst pflegen soll, aber pro Antrag unterschiedlich sein kann. |

#### Kennzeichen neben den Feldern {#typabhangige-sichtbarkeit-badges}

Neben einigen Feldern steht ein farbiges Kennzeichen. Es zeigt, **wann** das Feld im Formular überhaupt erscheint, auch wenn es ein **Pflichtfeld** ist:

- **`[Verbraucher]`** *(blau)* — wird nur angezeigt, wenn der Antrag mindestens einen Verbraucher-Zählpunkt enthält. Felder: Wärmepumpe, E-Auto, Anzahl E-Fahrzeuge, Jahres-Kilometer, Warmwasser elektrisch, Personen im Haushalt, Verbrauch Vorjahr, Verbrauch Prognose.
- **`[Einspeisung]`** *(amber)* — wird nur bei Erzeuger-Zählpunkten angezeigt. Felder: Einspeise-Prognose (alle Erzeugungsformen).
- **`[PV]`** *(orange, zusätzlich)* — gilt zusätzlich zu `[Einspeisung]` für Felder, die nur bei Erzeugungsform „PV" sinnvoll sind. Felder: Größe Batterie (kWh), Hersteller Wechselrichter, PV-Leistung (kWp), Leistung PV-Wechselrichter (kW), Einspeiselimit (kW).
- **`[+E-Auto]`** *(lila, zusätzlich)* — gilt zusätzlich zu `[Verbraucher]` für Felder, die nur greifen, wenn das Mitglied „E-Auto vorhanden" mit Ja beantwortet hat. Felder: Anzahl E-Fahrzeuge, Jahres-Kilometer.
- **`[+Speicher]`** *(grün, zusätzlich)* — gilt zusätzlich zu `[Einspeisung] [PV]` für Felder, die erst nach dem Häkchen „Batteriespeicher vorhanden" erscheinen. Felder: Größe Batterie (kWh), Hersteller Wechselrichter, Speichersteuerung im Sinne der EEG vorstellbar?.
- **`[Privat/Landwirt]`** — nur bei Privatpersonen und Landwirten. Felder: Geburtsdatum, Personen im Haushalt.
- **`[Org-Typen]`** — nur bei Unternehmen, Vereinen und Gemeinden. Felder: Ansprechperson (Name, E-Mail, Telefon), Abweichende Rechnungs-E-Mail.
- **`[+Ansprechperson]`**, **`[+Rechnungs-E-Mail]`**, **`[+Vollmacht]`** — erscheinen erst, wenn das Mitglied das zugehörige Häkchen im Formular setzt. Bei der Vollmacht sind das die Netzbetreiber Kundennummer und die Inventarnummer eines Zählers.

Das **Info-Symbol** daneben erklärt die Bedingung in Worten.

#### Antragsteller-Felder

![Antragsteller-Felder](images/admin-settings-fields-applicant.png)

Felder, die einmal pro Antrag erfasst werden. 

#### Zählpunkt-Felder

![Zählpunkt-Felder](images/admin-settings-fields-metering.png)

Felder, die pro Zählpunkt im Mitgliedsformular erscheinen — bei mehreren Zählpunkten entsprechend mehrfach.

#### Spezielle konfigurierbare Felder

- **Netzbetreiber-Vollmacht** — das Mitglied erteilt der EEG die Vollmacht, in seinem Namen mit dem Netzbetreiber zu agieren (notwendig z. B. bei Netz OÖ). Der Volltext der Vollmacht ist fest vorgegeben. Du steuerst nur, ob das Häkchen im Formular erscheint. Voreinstellung: `Ausblenden`. Bei `Pflichtfeld` muss das Mitglied das Häkchen aktiv setzen, sonst lässt sich der Antrag nicht einreichen.
  - **Praxis-Hinweis Netz OÖ** — wenn es im Online-Portal der Netz OÖ hakt, geht ein Kontakt der EEG mit dem Netzbetreiber meist schneller als der des Mitglieds. Die Netz OÖ verlangt für ein solches Handeln im Mitglieds-Auftrag die unterschriebene Vollmacht. Stell das Feld daher auf `Pflichtfeld` oder zumindest `Optional`.
  - **Praxis-Hinweis Salzburg Netz** — Salzburg Netz arbeitet nicht mit Vollmachten, sondern mit **Kundennummer + Vertragskontonummer**, die das Mitglied selbst aus seinem Portal-/Rechnungs-Dokument heraussucht. Die Vollmacht bringt dort nichts, das Feld kann auf `Ausblenden` bleiben. Für die Kundennummer gibt es das Feld **Netzbetreiber Kundennummer** *(Pro)*; es erscheint im Formular aber nur, wenn das Mitglied die Vollmacht erteilt. Eine Vertragskontonummer fragt das Formular nicht ab.
  - **Faustregel** — vor dem Aktivieren beim jeweiligen Netzbetreiber kurz nachfragen, ob er die Vollmacht akzeptiert bzw. überhaupt benötigt. Zusammen mit der Vollmacht kannst du auch die **Netzbetreiber Kundennummer** und die **Inventarnummer eines Zählers** abfragen *(Pro)*.
- **Größe Batterie (kWh) / Hersteller Wechselrichter** — Angaben zum Speicher bei PV-Anlagen. Sie erscheinen im Formular nach dem Häkchen „Batteriespeicher vorhanden". Voreinstellung: `Ausblenden`.
- **Speichersteuerung im Sinne der EEG vorstellbar?** *(nur PV)* — Mitglied-Einverständnis, dass die EEG den Heimspeicher gemeinsam mit anderen Speichern der Mitglieder steuern darf. Sichtbar im Mitgliedsformular nur, wenn das Mitglied „Batteriespeicher vorhanden" angehakt hat. Voreinstellung: `Ausblenden`. Auf `Pflichtfeld` setzen, wenn ohne Einverständnis kein Antrag möglich sein soll (greift jedoch nur, wenn das Mitglied tatsächlich einen Speicher angegeben hat — sonst wird die Frage gar nicht erst gestellt).
- **Verbrauch Vorjahr / Verbrauch Prognose** — Energiewerte pro Verbraucher-Zählpunkt. Voreinstellung: `Ausblenden`.
- **Einspeise-Prognose** — jährliche Einspeise-Prognose pro Erzeuger-Zählpunkt (alle Erzeugungsformen). Voreinstellung: `Ausblenden`.
- **PV-Leistung (kWp)** *(nur PV)* — installierte Spitzenleistung pro PV-Zählpunkt. Voreinstellung: `Ausblenden`.
- **Einspeiselimit (kW)** *(nur PV)* — maximal zulässige Einspeiseleistung, wenn der Netzanschluss begrenzt ist. Mitglied wählt zuerst Ja/Nein und gibt bei Ja den Wert in kW ein. Voreinstellung: `Ausblenden`.
- **Bankname** — Voreinstellung: `Ausblenden`. Der Bankname ist für die meisten EEGs nicht zentral, IBAN reicht. Auf `Optional` setzen wenn du das Feld im Mitgliederformular anzeigen willst; auf `Pflichtfeld`, wenn der Bankname explizit gefordert ist (z. B. weil die EEG bei Auslandsüberweisungen die Bank kennen will).
- **Teilnahmefaktor (%)** — im Formular mit 100 % vorbelegt. Voreinstellung: `Optional`, das Mitglied sieht das Feld und kann den Wert ändern. Bei `Ausblenden` oder `Admin-Vorgabe` ist das Feld im Formular weg und es gelten **100 %**. Beitrittsbestätigung, Mail und Excel-Export zeigen den Teilnahmefaktor in jedem Fall.

#### Zusatzinformation

Mit dem Feld **Zusatzinformation** *(Pro)* können neue Mitglieder im Beitrittsformular selbst einen Text zu individuellen Absprachen eintragen, etwa zu Teilnahmefaktor, Depot oder Besicherung. Standard ist **Ausblenden** — für deine EEG ändert sich nichts, bis du das Feld umstellst.

![So erscheint das Feld Zusatzinformation im Beitrittsformular](images/register-form-zusatzinformation.png)

- **Optional** oder **Pflichtfeld:** Das Formular zeigt als letzten Abschnitt direkt vor den Einwilligungen ein mehrzeiliges Textfeld (höchstens 2000 Zeichen). Bei „Pflichtfeld“ lässt sich der Antrag ohne Text nicht einreichen.
- **Ausblenden** oder **Admin-Vorgabe:** Das Feld erscheint nicht im Formular. Beide Zustände wirken hier gleich, denn im Dialog **Bearbeiten** eines Antrags kannst du die Zusatzinformation immer pflegen. Ein schon gespeicherter Text bleibt erhalten, auch wenn das Mitglied den Antrag nach einer Rückfrage korrigiert.

Ist der Text befüllt, erscheint er unabhängig von dieser Einstellung auf Beitrittsbestätigung und Beitrittserklärung, in den Mails zum Antrag und im Daten-Export (Spalte **Zusatzinformation**). Nach eegFaktura wird er nicht übertragen. Anträge über die externe API kennen das Feld nicht; dort gilt auch „Pflichtfeld“ nicht.

### Mehrfachteilnahme

Viele EEGs arbeiten mit einer Bürgerenergiegemeinschaft (BEG) oder einer anderen Energiegemeinschaft zusammen. Im Bereich **Mehrfachteilnahme** kannst du neue Mitglieder beim Beitritt fragen, ob sie zusätzlich dort teilnehmen möchten. Der Bereich ist in beiden Editionen bedienbar (Standard und Pro).

![Bereich Mehrfachteilnahme](images/admin-settings-mehrfachteilnahme.png)

- **Schalter** „Frage zur Mehrfachteilnahme im Beitrittsformular anzeigen" — Standard ist aus. Ist er an, erscheint im Beitrittsformular direkt nach den Zählpunkten ein eigener Abschnitt, und das Mitglied muss **Ja** oder **Nein** wählen.
- **Überschrift** — einzeilig, höchstens 200 Zeichen. Darf leer bleiben; dann zeigt das Formular keine Überschrift.
- **Erklärungstext** — derselbe Editor wie beim Einleitungstext (Fett, Kursiv, Listen, Links). Hier ist Platz für die Beschreibung der Partner-Gemeinschaft, einen Link zu ihr und Hinweise, etwa zum Teilnahmefaktor. Links öffnen im Formular in einem neuen Tab.
- **Frage** — einzeilig, höchstens 300 Zeichen. Pflicht, solange der Schalter an ist.

Beim ersten Einschalten stehen in Überschrift und Frage neutrale Vorgabetexte („Teilnahme an einer weiteren Energiegemeinschaft" bzw. „Möchtest du zusätzlich an einer weiteren Energiegemeinschaft teilnehmen?"). Passe sie an deine Partner-Gemeinschaft an, z. B. „Möchtest du zusätzlich bei der Muster-BEG teilnehmen?". Klicke auf **Speichern** — dieser Bereich speichert nicht automatisch. Fehlt bei eingeschaltetem Schalter die Frage, wird nicht gespeichert und das Feld zeigt den Fehler.

Wo die Antwort danach steht:

- im Antrag (Detailansicht und Bearbeiten, siehe [Anträge verwalten](04-admin-applications.md#mehrfachteilnahme)),
- in der Mail „Neuer Antrag" an die EEG und in der Eingangsbestätigung an das Mitglied,
- in der Beitrittsbestätigung und der Beitrittserklärung (PDF),
- im Daten-Export und in der Datenweiterleitung als Spalte **Mehrfachteilnahme** (Ja, Nein oder leer).

Die Antwort wird **nicht** nach eegFaktura übertragen. Mitglieder, die Ja gewählt haben, legst du in der zweiten Gemeinschaft selbst an — zum Beispiel mit einem Werkzeug, das den Export liest.

Schaltest du die Frage später aus, bleiben bereits gespeicherte Antworten erhalten und sichtbar. Neue Anträge bekommen dann keine Antwort. Beim Einschalten bleiben ältere Anträge auf „keine Angabe".

### Weitere Formular-Optionen *(Pro)*

> Pro-Funktion: in Standard ausgegraut.

#### Zählpunkt-Prefixes

![Zählpunkt-Prefixes](images/admin-settings-eeg-mp-prefix.png)

Eine Zählpunktnummer hat 33 Stellen. Beginnen die Nummern in deiner EEG meist gleich (gleicher Netzbetreiber, gleiche Postleitzahl), gibst du den Anfang hier vor. Das Mitglied tippt dann nur noch den Rest.

- **Verbraucher-Prefix**: Anfang für Verbraucher-Zählpunkte.
- **Einspeisungs-Prefix**: Anfang für Einspeise-Zählpunkte.
- Du kannst auch nur eines von beiden vorgeben. Bei der anderen Richtung tippt das Mitglied alle Stellen nach „AT" selbst.

**Format**: muss mit `AT` beginnen, max 33 Stellen, danach Ziffern (Stellen 3–13) und ab Stelle 14 auch Großbuchstaben. Leerzeichen, Punkte und Bindestriche entfernt das System beim Speichern.

Die **Vorschau** unter jedem Feld zeigt, wie viele Stellen das Mitglied im Formular noch selbst eintippen muss („AT + 31 Stellen frei" bei leerem Feld, sonst „[Prefix] + N Stelle(n) vom Mitglied").

**Im Mitgliedsformular**:
- Beim Wechsel der Zählpunkt-Richtung wird der passende Prefix automatisch in das Zählpunkt-Feld eingetragen.
- Das Mitglied kann den vorgegebenen Anfang nicht ändern.
- Beim Verlassen des Eingabefelds werden fehlende Stellen zwischen Prefix und Mitglieds-Eingabe mit führenden Nullen aufgefüllt (z. B. tippt das Mitglied `12345` und bekommt nach dem Klick weg `[Prefix]000000000012345`).
- Ein Zählpunkt mit einem anderen Anfang wird beim Absenden abgelehnt. Gib den Anfang deshalb nur vor, wenn er für alle Mitglieder passt.

#### Genossenschaftsanteile

![Genossenschaftsanteile](images/admin-settings-eeg-cooperative.png)

Nur relevant für EEGs, deren Rechtsträger eine Genossenschaft ist:

- **Genossenschaftsanteile erfassen**: Wenn aktiv, sehen neue Mitglieder im Registrierungsformular einen eigenen Block „Genossenschaftsanteile" mit Eingabefeld für die Anzahl gezeichneter Anteile und dem Gesamtbetrag.
- **Pflichtanteile je Standort**: Mindestanzahl, die ein Mitglied zeichnen muss (z.B. 1, 3). Das Eingabefeld im Formular ist mit diesem Wert vorbefüllt und akzeptiert keine kleineren Werte; das Mitglied kann freiwillig mehr zeichnen.
- **Genossenschaftsanteilswert**: Preis pro Anteil in Euro (z.B. 100,00). Formular und Beitrittsbestätigung zeigen Anzahl × Wert = Gesamtbetrag.

Beide Wert-Felder sind nur sichtbar, wenn der Schalter an ist. Änderungen gelten für neue Anträge. Liegt ein bestehender Antrag unter einem später erhöhten Pflichtanteil, zeigt er einen orangen Hinweis, bleibt aber unverändert.

Die Anteilsinformation wird **nicht** an eegFaktura übertragen — sie steht nur im Antrag und auf der Beitrittsbestätigung.

### Rechtsdokumente

![Rechtsdokumente](images/admin-settings-legal.png)

Hier verwaltest du EEG-spezifische Dokumente (z.B. Satzung, Nutzungsbedingungen). Jedes Dokument wird auf eine von zwei Arten behandelt. In der Eingangsbestätigung an das Mitglied erscheint jedes Dokument mit Link, der Adresse und dem passenden Vermerk:

| Modus | Anzeige im Formular | Was wird protokolliert |
|---|---|---|
| **Mitglied muss zustimmen** | Häkchen im Formular. Ohne Häkchen kann der Antrag nicht abgesendet werden. | „Zugestimmt am …" mit Zeitstempel im Antrag und im Beitrittsbestätigungs-PDF. |
| **Nur zur Information** | Das Dokument erscheint als Link im Block „Zur Information", kein Häkchen. | „Kenntnis genommen am …" mit Zeitstempel — die Kenntnisnahme erfolgt implizit mit dem Absenden des Antrags. |

Ein freiwilliges Häkchen gibt es nicht.

#### Standard-Datenschutzerklärung anzeigen

Direkt über der Liste der Dokumente steht der Schalter **Standard-Datenschutzerklärung im Registrierungsformular anzeigen** (Standard: an). Schalte ihn aus, wenn deine EEG eine eigene Datenschutzerklärung als Dokument in der Liste darunter hinterlegt hat. Der Schalter wird wie die anderen Einstellungen automatisch gespeichert.

Die Standard-Datenschutzerklärung sagt den Mitgliedern, dass Anträge gespeichert bleiben, bis deine EEG sie löscht. Lösche abgelehnte Anträge deshalb, sobald du sie nicht mehr brauchst.

#### Dokument hinzufügen

![Dokument hinzufügen — Dialog](images/admin-settings-legal-add.png)

1. Klicke auf **Dokument hinzufügen**.
2. Gib einen Titel und die URL des Dokuments ein.
3. Wähle über den Schalter **„Mitglied muss zustimmen"** vs **„Nur zur Information"** — der Hinweistext unter dem Schalter erklärt das Verhalten.
4. Klicke auf **Speichern**.

> **Tipp: Links mit Versionsnummer verwenden.** Gespeichert wird beim Absenden der Link zum Dokument, nicht das Dokument selbst. Verwende daher Links mit Versionsnummer oder Datum (z. B. `…/alb-2026-10.pdf`) und lade eine geänderte Fassung unter einem **neuen** Link hoch, statt die Datei unter derselben Adresse zu ersetzen. So bleibt nachvollziehbar, welche Fassung ein Mitglied bestätigt hat.
>
> **Beispiel ALB und Informationsblatt:** Seit 1. 10. 2026 müssen die Allgemeinen Lieferbedingungen und ein Informationsblatt neuen Mitgliedern nachweislich vor Vertragsabschluss zur Verfügung gestellt werden (§ 69 Abs 1 Z 2 ElWG — ob deine EEG darunter fällt, hängt u. a. von der Anlagengröße ab). Lege dafür einfach zwei eigene Dokumente mit **„Mitglied muss zustimmen"** an. Sind ALB und AGB bei euch getrennte Dokumente, legst du beide separat an. Die Eingangsbestätigung an das Mitglied führt jedes Dokument mit Link und sichtbarer Adresse auf — so ist die Übergabe auch im Postfach des Mitglieds dokumentiert.

#### Dokument bearbeiten oder löschen

Mit **Bearbeiten** und **Löschen** in der Dokumentenliste änderst oder entfernst du Einträge, mit den Pfeilen änderst du die Reihenfolge.

> **Hinweis:** Die zentrale Datenschutzerklärung (für alle EEGs gemeinsam) legt der Plattform-Betreiber fest, nicht du.

---

## Tab „Antrag & Dokumente“ *(Pro)*

> Alle Einstellungen dieses Tabs sind Pro-Funktionen; in Standard sind sie ausgegraut.

Was beim und nach dem Absenden eines Antrags passiert: E-Mail-Bestätigung, SEPA-Mandat und die Beitrittsdokumente.

### E-Mail-Bestätigung

![E-Mail-Adresse bestätigen](images/admin-settings-eeg-email-confirm.png)

- **E-Mail-Adresse bestätigen**: Wenn aktiv, bekommt das neue Mitglied in der Eingangsbestätigung einen Knopf „E-Mail-Adresse bestätigen". Erst nach dem Klick wechselt der Antrag in den Status **„E-Mail bestätigt"** und ist für deine Bearbeitung freigegeben. Solange die Bestätigung aussteht, siehst du den Antrag mit dem Status „Eingereicht" und einer Warnung in der Detail-Ansicht.

Empfehlung: aktivieren, wenn du regelmäßig Müll-Anträge oder Tippfehler bei der E-Mail-Adresse erlebst. Teste es nach dem Einschalten mit einem eigenen Antrag.

Falls eine Bestätigungs-Mail im Spam-Ordner landet: in der Antragsdetail-Seite schickst du mit **Erneut senden → Bestätigungs-Link** einen neuen Link; der alte wird ungültig. Anträge, die 30 Tage lang nicht bestätigt werden, werden automatisch abgelehnt.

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

> **So steht die elektronische Zustimmung auf dem Mandat:**
> *Der Kunde hat der Musterstadt EEG am 21.05.2026 um 11:50 Uhr auf elektronischem Weg seine Zustimmung zum SEPA-Lastschriftmandat erteilt. Seine E-Mail-Adresse wurde verifiziert.*

> **Hinweis:** Die IP-Adresse steht nicht im PDF, wird aber weiterhin gespeichert.

Datum und Uhrzeit sind der Moment der Zustimmung, also das Absenden des Formulars. Der Satz „Seine E-Mail-Adresse wurde verifiziert.“ steht (CORE und B2B) nur, wenn das Mitglied seine Adresse danach über den Bestätigungslink tatsächlich bestätigt hat; sonst fehlt er — etwa bei Anträgen, die über die Schnittstelle kamen, oder bei Mitgliedern, die nie bestätigt haben. Das Mandat aus der Eingangsbestätigung entsteht vor dem Bestätigungsklick und hat den Satz deshalb nie; ein später erzeugtes Mandat (beim Import, erneut gesendet oder heruntergeladen) hat ihn, sobald das Mitglied bestätigt hat.

> Fehlt bei einem älteren Antrag die gespeicherte IP-Adresse, hat das Mandat trotz Audit-Trail ein Unterschriftenfeld.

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

**Schalter an:** Beim Aktivieren bekommt das Mitglied keine Beitrittsbestätigung. Stattdessen geht eine Beitrittserklärung mit Unterschriftszeile für den Vorstand an die in den EEG-Stammdaten hinterlegte Kontakt-E-Mail. Der Vorstand unterschreibt das Dokument und schickt es selbst an das Mitglied. Das Mitglied wird zusätzlich über die reguläre eegFaktura-Aktivierungs-Mail über seinen Status informiert.

**Schalter aus (Standard):** Das Mitglied bekommt die Beitrittsbestätigung automatisch als PDF.

**Voraussetzung:** In den Stammdaten muss eine Kontakt-E-Mail stehen. Fehlt sie, lässt sich der Antrag nicht aktivieren, und du siehst eine Fehlermeldung.

**Beitrittserklärung herunterladen:** Im Antrag über **Herunterladen → Beitrittserklärung**, jederzeit und auch ohne diesen Schalter.

#### Beitrittsbestätigung an die EEG senden

Standardmäßig bekommt das Mitglied beim Aktivieren die Beitrittsbestätigung als PDF automatisch per Mail. Manche EEGs wollen die Bestätigung aber lieber selbst überreichen — z. B. um eine persönliche Grußnachricht oder Zusatzinfos zu ergänzen. Genau dafür ist dieser Schalter da.

**Schalter an:** Beim Wechsel auf Status „Aktiviert" geht **eine** Mail mit dem Beitrittsbestätigungs-PDF an die in den EEG-Stammdaten hinterlegte **Kontakt-E-Mail** — mit einem kurzen Vorspann „Anbei die Beitrittsbestätigung für … Bitte leite sie an das Mitglied weiter; du kannst eine persönliche Nachricht ergänzen." Der Vorstand leitet die Mail dann selbst (in seinem Mail-Programm) ans Mitglied weiter. Das **Mitglied bekommt vom System nichts** — keine separate Aktivierungs-Mail.

**Schalter aus (Standard):** Das Mitglied bekommt die Beitrittsbestätigung direkt als PDF-Anhang, die EEG-Kontaktperson eine Kopie.

**Nur mit hinterlegter Kontakt-E-Mail aktivierbar:** Der Schalter lässt sich nur einschalten, wenn in eegFaktura eine Kontakt-E-Mail hinterlegt **und** hier übernommen ist. Fehlt sie, ist der Schalter gesperrt: Pflege die Adresse zuerst in eegFaktura und klicke im Tab **Allgemein** „Aus eegFaktura aktualisieren".

> **Zusammen mit der Vorstands-Genehmigung** weiter oben hat dieser Schalter keine Wirkung: Beim Aktivieren geht dann nur die Beitrittserklärung an die EEG. Die Beitrittsbestätigung holst du bei Bedarf im Antrag über **Herunterladen**. Zum Unterschied: Dort geht eine *Beitrittserklärung* (Dokument zum Unterschreiben) an die EEG; hier geht die fertige *Beitrittsbestätigung* zum Weiterleiten an die EEG.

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

Alle drei sind standardmäßig **aus**. Hochgeladen wird nur, was es für den Antrag auch gibt — ohne SEPA-Mandat (z. B. Mitglied ohne Lastschrift) fällt das SEPA-Mandat weg, die Beitrittserklärung gibt es nur mit **Vorstands-Genehmigung**. Das gilt, wenn du „Aktiviert" setzt und bei der Aktivierungs-Prüfung gegen eegFaktura. **Bei einer Aktivierung ohne Import wird nicht automatisch hochgeladen:** Dort wird das Mitglied nur über die eingetragene Mitgliedsnummer gefunden, und eine vertippte Nummer würde die Dokumente einem anderen Mitglied zuordnen. Lade sie bitte über **Nach eegFaktura hochladen ▾** hoch — der Dialog zeigt dir vorher das Mitglied zur Bestätigung.

**Wichtig bei Vorstands-Genehmigung:** Hochgeladen wird die **unsignierte** Beitrittserklärung. Die vom Vorstand unterschriebene Fassung musst du selbst in eegFaktura beim Mitglied ergänzen. Willst du in eegFaktura nur die signierte Fassung haben, lass diesen Schalter aus und schalte zum Beispiel nur das SEPA-Mandat ein.

Der Upload läuft im Hintergrund nach der Aktivierung, parallel zur Aktivierungs-Mail: Aktivierung und E-Mails warten nicht darauf, und ein Fehler macht die Aktivierung nicht rückgängig. Das Ergebnis siehst du im Antrag unter **Dokumente in eegFaktura** (Auslöser „automatisch"); einen fehlgeschlagenen Upload holst du dort mit **Nach eegFaktura hochladen ▾** nach. Ein Dokument, das schon einmal erfolgreich an dasselbe Mitglied hochgeladen wurde, wird nicht automatisch ein zweites Mal hochgeladen — auch nicht nach „Aktivierung zurücksetzen" und erneuter Aktivierung. Wurde der Antrag zurückgesetzt und an ein anderes Mitglied in eegFaktura neu importiert, geht das Dokument an das neue Mitglied.

Ist der Plattform-Vertrag der EEG ausgesetzt, wird nicht automatisch hochgeladen. Lehnt eegFaktura deine Anmeldung ab (z. B. weil sie während einer langen Aktivierungs-Prüfung abgelaufen ist), bricht der automatische Upload für die übrigen Anträge ab — prüfe dann unter **Dokumente in eegFaktura**, was fehlt, und lade es manuell nach.

Die Schalter sind Pro-Funktionen; in Standard sind sie ausgegraut.

### Erinnerung zur Datenfreigabe

Im Bereich **Erinnerung zur Datenfreigabe** legst du den Text der [Erinnerung zur Datenfreigabe](04-admin-applications.md#erinnerung-zur-datenfreigabe) fest. Er gilt für Antragsteller und für [Mitglieder, die nur in eegFaktura angelegt sind](04-admin-applications.md#mitglieder-die-nur-in-eegfaktura-angelegt-sind). Das Senden der Erinnerung ist eine Pro-Funktion.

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

Die Spalten-Auswahl im Editor enthält vier Arten von Feldern:

- **Stammdaten und Zählpunkt-Daten** — gibt das Mitglied im Formular ein (z. B. Name, Adresse, IBAN, Zählpunkt-Bezeichnung).
- **Einstellbare Formularfelder** — haben nur einen Wert, wenn deine EEG das Feld unter **Einstellungen → Formular-Felder** auf *Optional*, *Pflichtfeld* oder *Admin-Vorgabe* gestellt hat. Steht das Feld auf *Ausblenden*, sieht das Mitglied es nicht im Formular und der Wert bleibt leer. Beispiele: Beitrittsdatum, Personen im Haushalt, Wärmepumpe, E-Auto-Details, Genossenschaftsanteile.
- **Zeitpunkte** — setzt das System, sobald der Antrag den jeweiligen Status erreicht.
- **Zusammengesetzte Felder** — bildet das System aus mehreren Werten. Das wichtigste ist **Name**: Es liefert den *Firmennamen* bei Organisationen (Unternehmen, Verein, Gemeinde) und sonst *Vorname + Nachname*. So musst du nicht Vor- und Nachname getrennt wählen und im Zielsystem zusammensetzen. Im Editor sind solche Felder mit dem Zusatz **„· automatisch"** gekennzeichnet und zeigen beim Auswählen einen kurzen Erklär-Hinweis.

Die wichtigsten zeitbezogenen Felder im Vergleich:

| Feld | Quelle | Wann befüllt |
|---|---|---|
| **Beitrittsdatum** | Mitglied im Formular | Nur wenn das Feld unter *Formular-Felder* sichtbar ist *und* das Mitglied einen Wert einträgt |
| **Importiert am** | System | Sobald der Antrag nach eegFaktura importiert wurde |
| **Aktiviert am** | System | Sobald der Antrag den Status *Aktiviert* erreicht |
| **Eingereicht am** | System | Sobald das Mitglied den Antrag abschickt |

> Wenn die Spalte **Beitrittsdatum** im Export leer bleibt, prüfe unter *Einstellungen → Formular-Felder*, ob das Feld auf *Ausblenden* steht. In dem Fall hat das Mitglied keinen Wert eintragen können. Wer als „Beitritt" eher das Datum der formellen Aktivierung im System meint, nimmt stattdessen **Aktiviert am**.

#### Zeilen-Modus: pro Mitglied oder pro Zählpunkt

Im Editor wählst du oben den **Zeilen-Modus**. Er bestimmt, wie Mitglieder mit mehreren Zählpunkten in der Datei dargestellt werden:

- **Eine Zeile pro Mitglied** (Standard) — jedes Mitglied ist genau eine Zeile. Zählpunkt-Felder (z. B. *Verbrauch Vorjahr*, *PV-Leistung*) zeigen **alle** Werte des Mitglieds in einer Zelle, getrennt mit einem senkrechten Strich `|` (Beispiel: `3000 | 1500`).
- **Eine Zeile pro Zählpunkt** — jeder Zählpunkt wird eine **eigene** Zeile. Die Mitgliedsdaten (Name, Mitgliedsnummer, Adresse …) werden in jeder Zeile dieses Mitglieds wiederholt. So bekommst du **einen Einzelwert pro Zählpunkt** in jeder Spalte. Ein Mitglied ohne Zählpunkt erscheint mit einer Zeile und leeren Zählpunkt-Spalten.

In **beiden** Modi kannst du dieselben Zählpunkt-Felder als Spalten wählen — nur die Darstellung unterscheidet sich. Die Summen-Felder (z. B. *Jahresverbrauch (Summe)*) und die *Zählpunkte (Liste)*-Spalte gibt es nur im Modus *Eine Zeile pro Mitglied*; wechselst du auf *Eine Zeile pro Zählpunkt*, werden bereits gewählte Summen-Spalten automatisch entfernt (ein kurzer Hinweis zeigt, welche).

> Die Zeilen werden nach **Mitgliedsnummer** sortiert; Mitglieder ohne Nummer stehen am Ende, alphabetisch nach Name. Im Zählpunkt-Modus sind die Zählpunkte eines Mitglieds nach Zählpunkt-Nummer geordnet — so bleibt die Datei über wiederholte Exporte vergleichbar.

> **Hinweis zum Trennzeichen:** Mehrfach-Werte in einer Zelle (z. B. die Zählpunkt-Liste oder mehrere Zählpunkt-Werte im Mitglieds-Modus) werden mit `|` getrennt.

#### Bisherige Läufe {#job-ubersicht}

![Datenweiterleitung Jobs](images/admin-settings-datenweiterleitung-jobs.png)

Der Reiter **Jobs** zeigt alle bisherigen Läufe (Status, Anzahl Anträge, Zeitpunkt, Ergebnisdatei). Die Ergebnisdatei kannst du **24 Stunden** lang herunterladen, danach steht der Lauf auf „Abgelaufen". Mit **Erneut ausführen** erzeugst du sie neu. Schlägt ein Lauf fehl, bekommt die Kontaktadresse deiner EEG eine E-Mail.

> **DSGVO-Hinweis:** Beim Hinzufügen sensibler Felder (IBAN, Geburtsdatum) zu einer Exportkonfiguration erscheint eine Warnung. Achte darauf, dass du diese Daten im anderen System verwenden darfst.

### Externe API

> Pro-Funktion: in Standard ausgegraut. Beim Wechsel auf Standard wird ein aktiver API-Schlüssel widerrufen.

![Externe API](images/admin-settings-api.png)

> Dieser Abschnitt richtet sich an Personen, die ein eigenes Formular programmieren. Nutzt du das normale Anmeldeformular, brauchst du ihn nicht.

Dieser Abschnitt zeigt, ob ein API-Key für die externe Registrierungs-API aktiv ist und wann er zuletzt erzeugt wurde. Der Key ermöglicht das Einreichen von Mitgliedsanträgen über eine eigene Integration (z.B. ein Formular auf deiner Website).

> **Sicherheitshinweis:** Der API-Key darf ausschließlich server-seitig verwendet werden — niemals direkt in Browser-seitigem Code. Behandle ihn wie ein Passwort.

Den Key selbst siehst du **nur einmal**, direkt nach **API-Key generieren**. Kopiere ihn sofort und bewahre ihn sicher auf.

- **Neuen Key generieren** macht den bisherigen Key sofort ungültig. Nutze das nicht, um den Key nachzusehen: Eine laufende Anbindung funktioniert danach erst wieder mit dem neuen Key.
- **Key widerrufen** schaltet die Schnittstelle ab, ohne einen neuen Key zu erzeugen.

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

**Mitgliedstypen** und **Pflichtfelder** richten sich nach den Formular-Feldern der EEG — die gleichen Regeln wie im öffentlichen Formular. Für `private`/`farmer` sind `firstname` + `lastname` Pflicht, für `company`/`municipality`/`association` ist `companyName` Pflicht.

**Vollständige technische Referenz** (alle Felder, Validierungen, Fehler-Codes, Mitgliedstyp-Details): Die API-Spezifikation erhalten Integrations-Partner auf Anfrage beim Betreiber.

**IP-Adresse des Mitglieds:** Du kannst im Request-Body das optionale Feld `submitterIp` mitgeben (z.B. `"submitterIp": "203.0.113.42"`). Wenn dein Backend die End-User-IP aus dem ursprünglichen Browser-Request kennt, speichert die Plattform sie als Audit-Trail der elektronischen Zustimmung. Hat die EEG das elektronische Mandat für den Mandatstyp (Basis- oder Firmenlastschrift) aktiviert, bekommt das SEPA-Mandat-PDF dann den Audit-Block statt der Unterschriftslinie. Ohne dieses Feld wird das PDF im klassischen Format mit Datum/Unterschriftsfeld erstellt.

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

1. **Am Quartalsende** (1. Jänner, 1. April, 1. Juli, 1. Oktober) rechnet das System aus, wie viele Mitglieder im Quartal zum ersten Mal aktiviert wurden, getrennt nach Standard und Pro.
2. **Kleine Beträge** wandern ins nächste Quartal desselben Jahres, siehe [Kosten und Editionen](09-costs.md#rechnung-und-zahlung).
3. **Zahlung:** zuerst per Überweisung. Sobald die automatische Abrechnung startet, bekommst du per E-Mail ein vorbereitetes **SEPA-Lastschriftmandat**. Trage Kontoinhaber, IBAN, Ort und Datum ein, lass es von einer zeichnungsberechtigten Person unterschreiben und schick es an die Adresse in der Mail zurück. Als Zahlungsempfänger steht dort der Zahlungsdienstleister Mollie, der im Auftrag des Plattform-Betreibers einzieht.
4. **Offene Rechnungen:** 14 Tage nach dem Versand gilt eine Rechnung als überfällig. Bis zur Zahlung sind gesperrt: der Import nach eegFaktura, der Excel-Export eines Antrags, die PDF-Downloads im Antrag, das Hochladen nach eegFaktura, der Abgleich mit eegFaktura, das erneute Senden des SEPA-Mandats und das Einschalten des Anmeldeformulars. Ein eingeschaltetes Formular bleibt offen. Nach der Zahlung endet die Sperre automatisch.

#### Edition wechseln

Die Edition wechselst du oben auf der Einstellungsseite, siehe [Editionen Standard und Pro](#editionen-standard-und-pro). Der Wechsel gilt **sofort** und nur für Mitglieder, die du ab dann aktivierst. Schon aktivierte werden nicht teurer.

#### Fragen?

Bei Rückfragen zur Plattform-Abrechnung wende dich an den Plattform-Betreiber. Die E-Mail-Adresse findest du am Ende jeder Rechnungs-E-Mail.
