# Was ist neu?

Übersicht der Änderungen nach Monat, die für **EEG-Admins** und **Mitglieder** spürbar sind. Technische Details, Bug-Fixes ohne UI-Auswirkung und Infrastruktur-Themen sind hier bewusst weggelassen — die finden sich in der Commit-Historie.

---

## Dezember 2026

**Keine automatische Ablehnung mehr ohne E-Mail-Bestätigung, klarerer Knopf-Name**

!!! warning "Derzeit nur in der Test-Umgebung"
    Diese Änderungen sind noch nicht in der Produktiv-Umgebung verfügbar.

Hat deine EEG „E-Mail-Adresse bestätigen“ ausgeschaltet, werden Anträge mit unbestätigter E-Mail-Adresse nicht mehr nach 30 Tagen automatisch abgelehnt, und du kannst sie ganz normal in Bearbeitung nehmen. Der Knopf „EEG umzuordnen“ heißt jetzt **Anderer EEG zuordnen**. Siehe [E-Mail-Bestätigung](06-admin-settings.md#e-mail-bestatigung) und [Antrag einer anderen EEG zuordnen](05-admin-status.md#eeg-umzuordnen).

**Handbuch neu geordnet**

Zwei neue Seiten: [Wenn etwas nicht klappt](08-troubleshooting.md) sammelt die häufigsten Probleme mit kurzer Lösung, [Kosten und Editionen](09-costs.md) zeigt Preise, Abrechnung und den Unterschied zwischen Standard und Pro. Die [Anleitung für Mitglieder](02-member-registration.md) sagt jetzt am Anfang, was man für die Anmeldung braucht, und am Ende, wie es danach weitergeht. Der Status eines Antrags heißt im Handbuch überall so wie in der Verwaltung.

**Wege zwischen Handbuch, Verwaltung und Startseite**

Im Kopf der Verwaltung führt **Handbuch** direkt zu dieser Anleitung. Unter **Einstellungen → Allgemein** steht der Registrierungslink deiner EEG zum Kopieren. Die Startseite `member-onboarding.eegfaktura.at` verlinkt im Fuß die **Verwaltung** und das **Handbuch**, und der Schriftzug eegFaktura oben führt von Impressum und Datenschutz zurück zur Startseite. Siehe [Mitgliederregistrierung aktiv](06-admin-settings.md#mitgliederregistrierung-aktiv).

**Zählpunktnummer im Anmeldeformular in Fünfergruppen**

Die 20-stellige Zählpunktnummer steht im Anmeldeformular jetzt in Fünfergruppen, zum Beispiel `AT 003100 00000 00000 00000 00990 02210`. So lässt sie sich leichter mit der Stromrechnung abgleichen. Die Leerzeichen tippt das Mitglied nicht selbst. Siehe [Zählpunkte](02-member-registration.md#schritt-6-zahlpunkte-angeben).

**Runde Ecken für die Mitglied-werden-Seite**

In der Edition Pro wählst du beim Erscheinungsbild neben der Schriftart jetzt auch die **Ecken**: eckig, leicht, mittel oder deutlich gerundet. Bisherige Einstellungen bleiben eckig. Der Fuß der Seite zeigt jetzt immer „Powered by eegFaktura“. Siehe [Acht Farbfelder, Schriftart und Ecken](06-admin-settings.md#acht-farbfelder-schriftart-und-ecken).

**Erinnerung zur Datenfreigabe auch für Mitglieder ohne Antrag**

In der Edition Pro zeigt der Dialog „Datenfreigabe ausständig“ nach „Aktivierung im Core prüfen“ auch Mitglieder, die du direkt in eegFaktura angelegt hast, in einem eigenen Abschnitt. Du erinnerst sie im selben Schritt wie die Antragsteller, mit demselben Text. Zählpunkte, die du einem Mitglied mit Antrag später in eegFaktura anlegst, nennt die Erinnerung zum Antrag mit. Wartet nichts mehr, beginnt die Zählung neu. Siehe [Mitglieder, die nur in eegFaktura angelegt sind](04-admin-applications.md#mitglieder-die-nur-in-eegfaktura-angelegt-sind).

**Anmeldeformular übersichtlicher, besonders am Handy**

Am Handy ragt das Feld für die Zählpunktnummer nicht mehr über die Karte hinaus, und die Seite zoomt beim Antippen nicht mehr hinein. Damit die ganze 33-stellige Nummer zum Vergleich mit der Stromrechnung zu sehen ist, steht sie am Handy zusätzlich in kleiner Schrift unter dem Feld. Fehler sind deutlicher: Das Feld bekommt einen roten Rahmen, vor der Meldung steht ein Symbol. Fehlt die Zustimmung zu einem Dokument deiner EEG, erscheint der Hinweis gleich beim ersten Absende-Versuch zusammen mit den anderen Fehlern, und die Seite springt zum ersten Fehler. Die Erklärung „* Pflichtfelder“ steht jetzt oben im Formular, und die Abschnittstitel sind etwas größer.

**Zustimmungsdialog übersichtlicher**

Die drei Bestätigungen (AGB, AVV, Vertretungsbefugnis) stehen jetzt oben im Dialog statt unter der letzten EEG. Ist **Zustimmen** noch grau, steht daneben, was fehlt. EEGs ohne Buchung stehen gesammelt in einer Zeile „Noch nicht gebucht“. Ist ihr Anmeldeformular ausgeschaltet, zählen sie im gelben Streifen nicht mehr mit. Siehe [Neue AGB und AVV bestätigen](06-admin-settings.md#neue-agb-und-avv-bestatigen).

**Hinweis bei kostenloser Nutzung**

Hat deine EEG mit dem Plattform-Betreiber eine kostenlose Nutzung vereinbart, steht im Reiter **Rechnungen** „Eure EEG nutzt die Plattform kostenlos.“ statt der Kosten-Vorschau. Siehe [Rechnungen](06-admin-settings.md#plattform-abrechnungs-rechnungen).

**Ohne Zustimmung zu den neuen AGB ab 1. Jänner 2027 keine Statusänderungen**

Hat eine EEG den AGB und AVV 1.1 bis dahin nicht zugestimmt, kannst du ihre Anträge weiter ansehen, bearbeiten und exportieren, aber nicht mehr prüfen, übernehmen oder aktivieren. Das Anmeldeformular läuft weiter. Im Antrag führt **Jetzt bestätigen** direkt zur Zustimmung. Siehe [Neue AGB und AVV bestätigen](06-admin-settings.md#neue-agb-und-avv-bestatigen).

**Ohne Buchung ab 1. Jänner 2027 keine neuen Anträge**

Hat deine EEG die Plattform nie gebucht, nimmt ihr Anmeldeformular ab 1. Jänner 2027 keine Anträge mehr an; es verhält sich wie ein ausgeschaltetes Formular. Ohne Buchung gibt es keinen Auftragsverarbeitungsvertrag, und ohne ihn dürfen keine Mitgliederdaten erfasst werden. Sobald du in den Einstellungen buchst, ist das Formular sofort wieder offen. Siehe [Neue AGB und AVV bestätigen](06-admin-settings.md#neue-agb-und-avv-bestatigen).

**EEGs mit Pro-Funktionen automatisch auf Pro gestellt**

Hatte deine EEG beim Umstieg auf die Editionen schon mindestens eine Pro-Funktion eingerichtet (zum Beispiel eigenes Erscheinungsbild, Zählpunkt-Präfixe, Genossenschaftsanteile, E-Mail-Bestätigung oder Datenweiterleitung), wurde sie automatisch auf **Pro** gestellt, damit keine Einstellung verloren geht. Welche Edition deine EEG hat, siehst du oben in den Einstellungen und im Zustimmungsdialog. Willst du Standard, kannst du selbst wechseln; der Dialog zeigt vorher, was dabei zurückgesetzt wird. Siehe [Editionen Standard und Pro](06-admin-settings.md#editionen-standard-und-pro).

**Anmeldeformular: fehlende Pflichtangaben am Zählpunkt sichtbar**

Fehlt am Zählpunkt eine Pflichtangabe (zum Beispiel Verbrauch Vorjahr, Verbrauch Prognose, Einspeise-Prognose oder PV-Leistung), markiert das Formular das Feld jetzt schon vor dem Absenden rot und springt hin. Bisher meldete das erst der Server, und der Fehler stand nur oben im Formular, sodass manche Mitglieder den Antrag für abgeschickt hielten. Andere Fehler zeigt der Fehlerkasten oben, zu dem die Seite jetzt scrollt. Außerdem scheitert ein zweiter Absende-Versuch nicht mehr an der Sicherheitsprüfung.

**Plattform-Rechnung zuerst per E-Mail und Überweisung**

Die ersten Rechnungen für die Plattform-Nutzung (erstmals Anfang April 2027 für das erste Quartal) bekommst du per E-Mail und zahlst sie per Überweisung. Das SEPA-Lastschriftmandat kommt später gesondert. Im Reiter **Rechnungen** heißt der Hinweis oben jetzt „Rechnung per E-Mail“ statt „Aktuell kostenlos“; die Beträge dort rechnet die Plattform aus, maßgeblich ist die Rechnung.

Siehe [Rechnungen](06-admin-settings.md#plattform-abrechnungs-rechnungen).

**5 Gratis-Aktivierungen statt 30-Tage-Testphase**

Die ersten 5 Mitglieder-Aktivierungen deiner EEG sind kostenlos; die 30-tägige Testphase entfällt. Jedes Mitglied wird nur einmal verrechnet, auch wenn du eine Aktivierung zurücksetzt und wiederholst. Im 4. Quartal wird der aufgelaufene Betrag verrechnet, auch wenn er unter der Bagatellgrenze liegt. Im Reiter **Rechnungen** siehst du, wie viele Gratis-Aktivierungen verbraucht sind.

Siehe [Rechnungen](06-admin-settings.md#was-im-hintergrund-passiert).

**Zustimmung zu neuen AGB und AVV**

Gibt es neue Fassungen von AGB und AVV, erscheint nach dem Anmelden ein Dialog. Du siehst die Preise beider Editionen, bestätigst die Edition deiner EEG und stimmst zu; der Beleg kommt per E-Mail und ist auf der Vertragskarte herunterladbar. Bei der Buchung und beim Wechsel auf Pro bestätigst du zusätzlich, dass du deine EEG vertreten darfst. Das Preisblatt hat eine eigene Seite.

Siehe [Neue AGB und AVV bestätigen](06-admin-settings.md#neue-agb-und-avv-bestatigen).

**Impressum und überarbeitete Datenschutzerklärung**

Die Plattform hat ein Impressum, verlinkt unten auf der Startseite und auf den Anmeldeseiten. Die Standard-Datenschutzerklärung nennt den Betreiber und seine Dienstleister jetzt namentlich und sagt, dass Anträge gespeichert bleiben, bis deine EEG sie löscht.

**Editionen Standard und Pro**

Der Umschalter „Einfache Ansicht / Alle Optionen“ ist durch die **Edition** ersetzt. Oben auf der Einstellungsseite steht, ob deine EEG **Standard** oder **Pro** nutzt, und du kannst selbst wechseln:

- **Standard** ist der einfache Ablauf: Formular, Prüfung, Import nach eegFaktura. **Pro** umfasst alles, was darüber hinausgeht, etwa eigenes Erscheinungsbild, Genossenschaftsanteile, die Tabs „Antrag & Dokumente“ und „Aktivierung“, Datenweiterleitung und externe API.
- Alle Tabs sind in jeder Edition sichtbar. In Standard sind die Pro-Funktionen ausgegraut und mit **Pro** gekennzeichnet. Der gelbe Hinweis „erweiterte Einstellungen“ entfällt.
- **Auf Pro wechseln** zeigt die Preise je aktiviertem Mitglied. **Auf Standard wechseln** ist endgültig: Der Dialog listet auf, was zurückgesetzt oder gelöscht wird, und verlangt eine Bestätigung.
- Im Antrag steht, mit welcher Edition das Mitglied abgerechnet wird. **Nach eegFaktura hochladen** und **Erinnerung Datenfreigabe** sind Pro-Funktionen.
- Ein Konfigurations-Import in eine EEG mit Standard übernimmt keine Pro-Einstellungen; die Vorschau zeigt sie unter „Pro – wird nicht übernommen“.

Siehe [Editionen Standard und Pro](06-admin-settings.md#editionen-standard-und-pro).

_12. Dezember 2026_

**Schnelleinstieg für neue EEG-Admins**

Neues Kapitel [Schnelleinstieg](01-quickstart.md): in acht Schritten vom ersten Login bis zum ersten aktiven Mitglied, mit Verweisen auf die Detailkapitel. Am Ende eine Übersicht, welche weiteren Einstellungen wann wichtig werden.

_10. Dezember 2026_

**Einstellungen übersichtlicher gegliedert**

Die Einstellungen sind jetzt nach Themen auf sechs Tabs verteilt statt auf zehn Tabs je Editor. Jeder Bereich in einem Tab hat eine eigene Überschrift. Die Schalter selbst und ihre Wirkung sind unverändert.

| Bisher | Jetzt |
|---|---|
| Stammdaten & SEPA: Registrierung aktiv, Stammdaten, Erscheinungsbild | **Allgemein** |
| Einleitungstext, Formular-Felder, Mehrfachteilnahme, Rechtsdokumente; aus Stammdaten & SEPA: Zählpunkt-Prefixes, Genossenschaftsanteile | **Formular** |
| Stammdaten & SEPA: E-Mail-Bestätigung, SEPA-Mandat, Beitrittsdokumente | **Antrag & Dokumente** (nur Alle Optionen) |
| Stammdaten & SEPA: Aktivierungs-Kriterium, Hochladen nach eegFaktura; Erinnerung | **Aktivierung** (nur Alle Optionen) |
| Datenweiterleitung, Externe API, Import / Export | **Daten & Schnittstellen** |
| Rechnungen | **Rechnungen** |

Außerdem: Beim Wechsel von Tab, EEG oder Ansicht werden wartende Änderungen an den Einstellungen und Formular-Feldern sofort gespeichert, statt nach Verwerfen zu fragen. Blockiert eine fehlende Angabe das Speichern, nennt die Status-Anzeige den Tab, in dem sie fehlt. Der Schalter „Standard-Datenschutzerklärung im Registrierungsformular anzeigen“ steht direkt über der Liste der Rechtsdokumente und speichert automatisch. Der gelbe Hinweis in der einfachen Ansicht erscheint jetzt auch, wenn „Beitrittsbestätigung an die EEG senden“ aktiv ist oder ein eigener Text für die Erinnerung zur Datenfreigabe hinterlegt ist. Siehe [Admin-Einstellungen](06-admin-settings.md).

_9. Dezember 2026_

**Beitrittserklärung vom Mitglied unterschreiben lassen**

Neuer Schalter in den Einstellungen (Alle Optionen): Die Beitrittserklärung bekommt eine Unterschriftszeile für das Mitglied und geht als eigenes PDF in derselben Mail wie das SEPA-Mandat an das Mitglied — mit der Eingangsbestätigung oder, bei „SEPA-Mandat erst beim Import“, mit der Mail beim Import. Dazu kommt das Feld **Vertragstext der Beitrittserklärung** für eure eigenen Vereinbarungen (Preise, Vollmacht, Geschäftsanteil …); der Text steht in jeder Beitrittserklärung und Beitrittsbestätigung. Siehe [Admin-Einstellungen](06-admin-settings.md#beitrittserklarung-vom-mitglied-unterschreiben-lassen).

**Plattform-Abrechnung: SEPA-Mandat zum Unterschreiben im Anhang**

Die Mail beim Live-Schalten der Plattform-Abrechnung enthält jetzt das vorbereitete SEPA-Lastschriftmandat als PDF. Du trägst Kontoinhaber, IBAN, Ort und Datum ein, unterschreibst und schickst es an den Plattform-Betreiber zurück.

**Plattform-Abrechnung: SEPA-Mandat statt Test-Lastschrift**

Wird die Plattform-Abrechnung für deine EEG live geschaltet, bittet dich eine Mail, ein unterschriebenes SEPA-Lastschriftmandat an den Plattform-Betreiber zu schicken. Die bisher angekündigte Test-Lastschrift über EUR 0,01 gibt es nicht mehr.

**Edition wechseln: über den Plattform-Betreiber**

Die E-Mail zur Einrichtung des SEPA-Mandats sagt jetzt, dass ein Wechsel zwischen Standard und Pro über den Plattform-Betreiber läuft. In den Einstellungen gibt es dafür keinen Schalter. Die Hilfe zum Tab **Rechnungen** nennt außerdem genau, welche Funktionen während eines Zahlungs-Cool-Downs gesperrt sind.

**Abgleich mit eegFaktura: zu lange Werte werden nicht übernommen**

Ist beim **Stammdaten-Abgleich** ein Wert in eegFaktura länger, als das Bearbeiten-Formular erlaubt (z. B. Straße oder Ort über 100 Zeichen), bleibt der bisherige Wert stehen und eine Warnung nennt das Feld. Bisher wurde der Wert übernommen, und der Antrag ließ sich danach nicht mehr speichern.

_8. Dezember 2026_

**Korrigieren-Link: Ansprechperson und Rechnungs-E-Mail lassen sich entfernen**

Hat ein Unternehmen, eine Gemeinde oder ein Verein beim Korrigieren des Antrags (Status *Info benötigt*) den Haken bei der Ansprechperson oder der abweichenden Rechnungs-E-Mail entfernt, blieben die Angaben bisher trotzdem gespeichert. Jetzt werden sie entfernt. Außerdem führt ein versehentliches Leerzeichen am Ende einer E-Mail-Adresse nicht mehr zu einem Fehler beim Absenden.

**Einheitliche Bezeichnungen**

Mails, Beitritts-PDF und Admin-Oberfläche verwenden für den Mitgliedstyp dieselben Bezeichnungen wie das Beitrittsformular, z. B. „Pauschalierter Landwirt“ und „Gemeinde / öffentliche Körperschaft“. Der Rechnungsstatus heißt überall „Vorschau“ und „Überfällig“.

## November 2026

_26. November 2026_

**Elektronisches SEPA-Mandat: Verifizierung als eigener Satz**

Der Satz zur elektronischen Zustimmung nennt jetzt zuerst Datum und Uhrzeit der Zustimmung: „Der Kunde hat der EEG Musterstadt am 22.11.2026 um 13:40 Uhr auf elektronischem Weg seine Zustimmung zum SEPA-Lastschriftmandat erteilt.“ Hat das Mitglied seine E-Mail-Adresse über den Bestätigungslink bestätigt, folgt „Seine E-Mail-Adresse wurde verifiziert.“ Bisher stand „nach Verifizierung seiner E-Mail-Adresse am …“ — zeitlich ungenau, denn die Bestätigung kommt erst nach dem Absenden.

**Handbuch: Bilder aktualisiert und ergänzt**

Alle Bilder im Handbuch zeigen jetzt den aktuellen Stand der Oberfläche. Neu bebildert sind unter anderem die Dialoge zum Anfordern von Informationen, Ablehnen, Zurücksetzen und Umzuordnen, die Erinnerung zur Datenfreigabe, das Hochladen nach eegFaktura, die Zählpunkt-Adresse und der B2B-Schalter im Dialog **Bearbeiten**, Mehrfachteilnahme und Zusatzinformation sowie die Tabs **Mehrfachteilnahme** und **Rechnungen** in den Einstellungen.

_25. November 2026_

**Neu: Erinnerung zur Datenfreigabe**

Mitglieder, die im Portal ihres Netzbetreibers der Datenfreigabe noch nicht zugestimmt haben, erinnerst du jetzt per Klick. Nach **„Aktivierung im Core prüfen"** zeigt der Dialog **„Datenfreigabe ausständig"** alle Mitglieder, bei denen in eegFaktura noch ein Zählpunkt auf die Zustimmung wartet; **„Erinnerung senden"** schickt die Mail an die ausgewählten. Einzeln geht es im Antrag über **Erneut senden → Erinnerung Datenfreigabe**. Höchstens 3 Erinnerungen pro Antrag, mindestens 7 Tage Abstand, die erste frühestens 7 Tage nach dem Import. Den Text legst du unter **Einstellungen → Erinnerung** fest (Alle Optionen), mit Vorschau; ohne eigenen Text gilt ein Standardtext.

**Neu: Info-Anforderung erneut senden**

Wartest du bei einem Antrag im Status *Info benötigt* noch auf eine Antwort, findest du in der Antragsansicht unter **Erneut senden** den Eintrag **Info-Anforderung …**. Er zeigt deine letzte Rückfrage in einem Dialog; du schickst sie unverändert oder angepasst noch einmal an das Mitglied, samt Link zum Bearbeiten des Antrags. Ein geänderter Text gilt danach als letzte Rückfrage. Im Verlauf siehst du, wann erinnert wurde.

**Hinweis, wenn die Verbindung zu eegFaktura zum falschen Konto gehört**

Gehört die Anmeldung bei eegFaktura auch nach einem automatischen Neuversuch noch zu einem anderen Konto, siehst du oben im Admin-Bereich einen Hinweis. Tarife, Mitgliedsnummer und Import funktionieren dann nicht; melde dich ab und wieder an.

**Elektronisches SEPA-Mandat: „Verifizierung“ nur nach echter Bestätigung**

Im Satz zur elektronischen Zustimmung steht „nach Verifizierung seiner E-Mail-Adresse“ jetzt nur noch, wenn das Mitglied seine Adresse über den Bestätigungslink tatsächlich bestätigt hat. Sonst steht dort „nach Eingabe“, etwa bei Anträgen, die über die Schnittstelle kamen. Bisher stand dort „Verifizierung“, sobald deine EEG die Bestätigung verlangt — unabhängig davon, ob das Mitglied wirklich bestätigt hatte.

**Zusatzinformation: Hinweis, wenn keine Mail verschickt wird**

Änderst du die Zusatzinformation eines Antrags, dessen Mitglied seine E-Mail-Adresse noch nicht bestätigt hat, wird der Text gespeichert, aber keine Mail verschickt. Das siehst du jetzt nach dem Speichern als Hinweis, damit du nicht davon ausgehst, dass das Mitglied informiert wurde.

**Import nach Kontowechsel im selben Browser**

Wer sich im selben Browser nacheinander mit verschiedenen Konten angemeldet hatte, konnte beim Import die Meldung „Der Import läuft ohne Tarif-Zuweisung …“ sehen, und der Import schlug fehl. Die Anmeldung bei eegFaktura gehörte dann noch zum vorherigen Konto. Jetzt wird sie automatisch erneuert, wenn sie nicht zum angemeldeten Konto passt, und beim Abmelden gelöscht.

_24. November 2026_

**Elektronisches SEPA-Mandat: neuer Wortlaut**

Der Satz im SEPA-Mandat-PDF, der die elektronische Zustimmung festhält, ist kürzer: „Der Kunde hat der EEG Musterstadt nach Verifizierung seiner E-Mail-Adresse am 22.11.2026 um 13:40 Uhr auf elektronischem Weg seine Zustimmung zum SEPA-Lastschriftmandat erteilt.“ Der Verweis auf das EIWOG 2010 und die IP-Adresse stehen nicht mehr im PDF. Auch die Mail an das Mitglied und die Datenschutz-Seite nennen den Paragrafen nicht mehr. Die IP-Adresse wird weiterhin gespeichert. Betroffen sind nur EEGs, die das elektronische SEPA-Mandat eingeschaltet haben.

Unabhängig davon ein Tipp: Prüf, ob der Gläubigername deiner EEG in den eegFaktura-Stammdaten mit dem Namen übereinstimmt, den deine Bank zur Creditor-ID hinterlegt hat.

_22. November 2026_

**Neu: Zusatzinformation pro Antrag**

Individuelle Absprachen mit einem Mitglied, etwa zum Teilnahmefaktor oder zu einer Depotzahlung, hältst du jetzt im Antrag als **Zusatzinformation** fest. Im Dialog **Bearbeiten** gibt es dafür immer ein mehrzeiliges Feld. Ist es befüllt, steht der Text auf Beitrittsbestätigung und Beitrittserklärung, in der Eingangsbestätigung, in der Mail „Neuer Antrag“ und im Daten-Export (Spalte **Zusatzinformation**). Änderst du ihn bei einem eingereichten Antrag, bekommt das Mitglied eine E-Mail mit dem neuen Text, die EEG eine Kopie. Unter **Einstellungen → Formular-Felder** (Ansicht „Alle Optionen“) kannst du das Feld auch im Beitrittsformular einblenden — als letzten Abschnitt vor den Einwilligungen, optional oder als Pflicht. Standardmäßig ist es dort ausgeblendet. Nach eegFaktura wird die Zusatzinformation nicht übertragen.

**Ablage-Kopie SEPA-Mandat und „Mitglied aktiviert“: Antworten geht an die EEG**

Auch diese beiden Mails an die EEG können interne Hinweise enthalten, etwa zur Umstellung auf das B2B-Mandat. Ein Klick auf „Antworten“ geht deshalb jetzt an die Kontaktadresse der EEG statt an das Mitglied. Die E-Mail-Adresse des Mitglieds steht in der Mail; schreib dem Mitglied bitte eine neue E-Mail. Die Mail „Neuer Antrag“ bleibt wie bisher: Dort geht „Antworten“ direkt an das Mitglied.

**Beitrittserklärung jederzeit herunterladen**

Im Antrag findest du unter **Herunterladen** jetzt immer die **Beitrittserklärung** — in jedem Status (auch vor der Genehmigung) und auch dann, wenn deine EEG den Vorstands-Genehmigungs-Workflow nicht nutzt. Das PDF wird bei jedem Download aus den aktuellen Antragsdaten erzeugt. Solange noch keine Mitgliedsnummer vergeben ist, fehlt diese Zeile im PDF. Bisher gab es die Beitrittserklärung nur bei Status *Aktiviert* mit Vorstands-Workflow. Die Mail an den Vorstand und das Hochladen nach eegFaktura bleiben unverändert.

_17. November 2026_

**Mails zum Weiterleiten an das Mitglied: Antworten geht an die EEG**

Die Mails **Beitrittserklärung zur Unterzeichnung** (Vorstands-Freigabe) und **Beitrittsbestätigung – bitte ans Mitglied senden** (bisher „bitte weiterleiten“) enthalten interne Hinweise, zum Beispiel zur Umstellung auf das B2B-Mandat. Bisher ging ein Klick auf „Antworten“ direkt an das Mitglied, das dann auch diese Hinweise sah. Jetzt geht eine Antwort an die Kontaktadresse der EEG. Die Mail nennt die E-Mail-Adresse des Mitglieds und bittet, das Dokument in einer neuen E-Mail an das Mitglied zu schicken.

**Anlagenname im Bearbeiten-Dialog**

Im Dialog **Bearbeiten** eines Antrags kannst du jetzt bei jedem Zählpunkt den **Anlagennamen** eintragen oder korrigieren. Bisher ging das nur im Beitrittsformular. Der Anlagenname wird beim Import als Anlagenbezeichnung nach eegFaktura übernommen.

_14. November 2026_

**Fehler „Request Header Or Cookie Too Large“ behoben**

Wer im Admin-Bereich angemeldet war, sah auf manchen Browsern (vor allem Safari) beim Öffnen der Beitrittsseite die Meldung „400 Bad Request – Request Header Or Cookie Too Large“. Die Anmeldung speichert jetzt weniger Daten im Browser, damit der Fehler nicht mehr entsteht. Wer ihn bereits sieht, muss einmal die gespeicherten Websitedaten löschen, denn auch Abmelden scheitert dann an derselben Meldung. In Safari: Einstellungen → Datenschutz → Websitedaten verwalten → „eegfaktura“ suchen → Entfernen. Danach neu anmelden. Alternativ funktioniert ein privates Fenster sofort.

_12. November 2026_

**Beitrittsdatum kommt beim Import nach eegFaktura**

Das vom Mitglied angegebene Beitrittsdatum (**Aktiv am**) wird beim Import jetzt nach eegFaktura übernommen: als **Aktiv am** des Mitglieds und für alle Zählpunkte. Die Anmeldung beim Netzbetreiber wird damit zu diesem Datum angefordert, zum Beispiel zum 01. des Monats. Bisher stand dort immer der Tag des Imports. Bei schon importierten Mitgliedern bitte das Datum in eegFaktura korrigieren.

_10. November 2026_

**Abweichende Zählpunkt-Adresse im Bearbeiten-Dialog**

Im Dialog **Bearbeiten** eines Antrags hat jeder Zählpunkt jetzt die Option **Abweichende Adresse für diesen Zählpunkt** mit Straße, Hausnummer, PLZ und Ort — bei bestehenden und bei neu hinzugefügten Zählpunkten. Eine vom Mitglied angegebene Adresse siehst und korrigierst du dort. Schaltest du die Option aus, übernimmt der Zählpunkt wieder die Adresse des Mitglieds. Bisher musste die Anlagenadresse eines nachträglich ergänzten Zählpunkts nach dem Import in eegFaktura von Hand eingetragen werden.

**Abweichende Rechnungs-E-Mail kommt beim Import nach eegFaktura**

Hat ein Unternehmen, ein Verein oder eine Gemeinde eine abweichende Rechnungs-E-Mail angegeben, überträgt der Import jetzt beide Adressen in das E-Mail-Feld des Mitglieds in eegFaktura, getrennt durch „;“ (zuerst die Haupt-E-Mail). eegFaktura schickt Rechnungen und andere Mails an beide Adressen. Bisher kam nur die Haupt-E-Mail an. Der Import-Dialog zeigt vorher, was übertragen wird, und weist darauf hin, wenn eine Rechnungs-E-Mail nicht übertragen werden kann (zum Beispiel wegen eines Umlauts).

**Hinweis zu weiteren Zählpunkten nennt die Richtung**

Unter dem ersten Zählpunkt steht jetzt: „Weitere Zählpunkte? Unten hinzufügen und bei „Richtung“ Verbraucher oder Erzeuger korrekt wählen.“

_8. November 2026_

**Neu: Frage zur Teilnahme an einer weiteren Energiegemeinschaft**

Arbeitet deine EEG mit einer Bürgerenergiegemeinschaft (BEG) oder einer anderen Energiegemeinschaft zusammen, kannst du neue Mitglieder jetzt beim Beitritt fragen, ob sie zusätzlich dort teilnehmen möchten. Im neuen Tab **Einstellungen → Mehrfachteilnahme** schaltest du die Frage ein und legst Überschrift, Erklärungstext (mit Absätzen und Links) und Frage selbst fest. Das Mitglied wählt im Formular verpflichtend Ja oder Nein. Die Antwort steht im Antrag, in den Mails an EEG und Mitglied, in der Beitrittsbestätigung und im Daten-Export (Spalte **Mehrfachteilnahme**). Im Antrag kannst du sie unter **Bearbeiten** korrigieren. Nach eegFaktura wird sie nicht übertragen. Standardmäßig ist die Frage aus — für deine EEG ändert sich nichts, bis du sie einschaltest.

**Beitrittsformular: Felder sauber ausgerichtet**

Felder mit Info-Symbol (z. B. Zählpunkt, Faktor, Anlagenname, Titel, Kontowortlaut, Beitrittsdatum) standen etwas höher als die Felder daneben. Jetzt liegen alle Eingabefelder einer Zeile auf derselben Höhe. Das Feld für die Wechselrichter-Leistung heißt im Formular kurz **WR-Leistung (kW)**, damit es in eine Zeile passt.

**Upload nach eegFaktura für alle EEGs**

Das Menü **Nach eegFaktura hochladen ▾** im Antrag und die Schalter für den automatischen Upload (Einstellungen, Alle Optionen) stehen jetzt jeder EEG zur Verfügung — nicht mehr nur in der Pro-Edition. Bisher waren sie bei vielen EEGs nicht zu sehen. Ein Wechsel der Edition schaltet die Schalter auch nicht mehr aus.

_7. November 2026_

**Dokumente bei Aktivierung automatisch nach eegFaktura hochladen (Pro)**

*Inzwischen für alle EEGs verfügbar (8. November 2026).*

In den EEG-Einstellungen (Alle Optionen) legst du jetzt pro Dokument fest, ob es beim Wechsel auf „Aktiviert" automatisch beim Mitglied in eegFaktura abgelegt wird: SEPA-Mandat, Beitrittsbestätigung und — bei Vorstands-Genehmigung — die unsignierte Beitrittserklärung. Alle Schalter sind standardmäßig aus. Der Upload läuft im Hintergrund, bremst Aktivierung und E-Mails nicht und steht im Antrag unter **Dokumente in eegFaktura** mit dem Auslöser „automatisch". Bereits hochgeladene Dokumente werden nicht ein zweites Mal hochgeladen. Bei einer Aktivierung ohne Import wird nicht automatisch hochgeladen — dort lädst du die Dokumente bitte manuell hoch und bestätigst das Mitglied im Dialog. Die vom Vorstand unterschriebene Beitrittserklärung ergänzt du weiterhin selbst in eegFaktura — willst du dort nur die signierte Fassung, lass ihren Schalter aus. Verfügbar in der Pro-Edition; beim Wechsel auf Standard werden die Schalter ausgeschaltet.

**PDFs direkt nach eegFaktura hochladen (Pro)**

In der Antrags-Detailansicht gibt es nach dem Import das neue Menü **Nach eegFaktura hochladen ▾**: SEPA-Mandat, Beitrittsbestätigung und Beitrittserklärung landen damit beim Mitglied in eegFaktura unter den Dokumenten. Vor jedem Upload nennt ein Dialog das Mitglied in eegFaktura, an das das Dokument geht; ein zweiter Upload desselben Dokuments braucht eine eigene Bestätigung. Der neue Bereich **Dokumente in eegFaktura** zeigt, was wann hochgeladen wurde oder warum ein Upload fehlgeschlagen ist. Die vom Vorstand unterschriebene Beitrittserklärung musst du weiterhin selbst in eegFaktura ergänzen. Verfügbar in der Pro-Edition.

**Wechselrichter-Leistung geht beim Bearbeiten nicht mehr verloren**

Hat ein Mitglied bei einer PV-Anlage die Leistung des Wechselrichters angegeben, wurde dieser Wert gelöscht, sobald ein Admin den Antrag bearbeitet und gespeichert hat. Das ist behoben: Die Wechselrichter-Leistung bleibt erhalten, lässt sich beim Bearbeiten neben der PV-Leistung ändern und wird in der Zählpunkt-Übersicht des Antrags angezeigt. Bereits verlorene Werte werden nicht wiederhergestellt — bei Bedarf bitte beim Mitglied nachfragen und neu eintragen.

**Weitere Zählpunkte sind leichter zu finden**

Im Registrierungsformular ist der Button **„Zählpunkt hinzufügen"** jetzt farbig und größer, und solange erst ein Zählpunkt eingetragen ist, weist ein kurzer Hinweis darauf hin, dass weitere Zählpunkte (z. B. für eine PV-Anlage) unten hinzugefügt werden können.

**Rechtsdokumente in der Eingangsbestätigung mit Link**

Die Eingangsbestätigung an das Mitglied führt jetzt jedes Rechtsdokument (z. B. Datenschutzerklärung, Satzung, ALB, Informationsblatt) mit **Link und sichtbarer Adresse** auf. So hat das Mitglied die Dokumente in seinem Postfach jederzeit wieder zur Hand, und die Übergabe ist dort dokumentiert — auch wenn die Mail ausgedruckt wird. Dokumente mit **„Nur zur Information"** heißen in der Mail jetzt korrekt **„Zur Kenntnis genommen am …"** statt „Zugestimmt am …". Es gilt der Link, der beim Absenden gespeichert wurde. Du musst dafür nichts einstellen.

## Oktober 2026

_25. Oktober 2026_

**Abweichende Zählpunkt-Adresse wird jetzt nach eegFaktura übernommen**

Hat ein Mitglied für einen Zählpunkt eine eigene, von der Mitgliedsadresse abweichende Adresse angegeben, landet diese Adresse beim Import jetzt auch in eegFaktura am Zählpunkt. Bisher wurde dort immer die Adresse des Mitglieds eingetragen. Zählpunkte ohne eigene Adresse übernehmen wie bisher die Mitgliedsadresse. Bereits importierte Mitglieder werden nicht nachträglich geändert — falls nötig, die Zählpunkt-Adresse bitte direkt in eegFaktura korrigieren.

## Juli 2026

_14. Juli 2026_

**„Aktivierung zurücksetzen" führt nicht mehr in eine Sackgasse**

Wenn du bei einem aktivierten Mitglied **Aktivierung zurücksetzen** klickst, landet der Antrag jetzt wieder im Status **„Bereit zur Aktivierung"** (vorher „Importiert"). Das ist wichtig, weil du ihn von dort aus **erneut aktivieren** kannst — entweder manuell über **„Als aktiv markieren"** oder automatisch über die Core-Prüfung. Bisher blieb ein zurückgesetzter Antrag in „Importiert" stecken und ließ sich weder manuell noch automatisch wieder aktivieren. Falls du den Antrag ganz zurücknehmen willst, steht dir dort weiterhin **„Auf Prüfung zurücksetzen"** zur Verfügung.

_12. Juli 2026_

**Aktivierungs-Kriterium „Variante B" ist genauer geworden**

Nutzt deine EEG das Aktivierungs-Kriterium **Variante B**, werden Mitglieder jetzt erst automatisch auf **„Aktiviert"** gesetzt (und bekommen die Beitrittsbestätigung), wenn beim Netzbetreiber **mindestens ein Zählpunkt wirklich aktiv** ist — die Netz-Registrierung also **abgeschlossen** ist. Bisher genügte es, dass die Registrierung nur *gestartet* war (der Netzbetreiber hatte lediglich geantwortet) — dadurch ging die Bestätigung teils zu früh raus. **Variante A** (Teilnehmer im Core ist „ACTIVE") bleibt unverändert. Umstellen kannst du das jederzeit in den Einstellungen unter **„Aktivierungs-Kriterium"**.

**SEPA-Mandat lässt sich jetzt herunterladen**

Bisher wurde das SEPA-Lastschriftmandat nur per E-Mail an das Mitglied geschickt. Ab sofort kannst du es — wie die Beitrittsbestätigung — jederzeit in der Antrags-Detailansicht über **Herunterladen ▾ → SEPA-Mandat** abrufen. Das Dokument wird unverändert erzeugt, ohne dass eine Mail versendet wird. Gibt es für den Antrag kein Mandat (kein SEPA gewählt) oder fehlen EEG-Stammdaten wie die Gläubiger-ID, bekommst du einen kurzen Hinweis, was noch ergänzt werden muss.

_1. Juli 2026_

**Mitglieder können ihren Antrag nach einer Rückfrage selbst korrigieren**

Stellt eine EEG eine Rückfrage („Info anfordern"), enthält die E-Mail an das Mitglied jetzt einen Button **„Antrag online bearbeiten"**. Darüber öffnet das Mitglied seinen Antrag mit allen bisherigen Angaben bereits vorausgefüllt, korrigiert die gewünschten Stellen und sendet ihn erneut ab — es entsteht **kein neuer Antrag/Duplikat**, und das Mitglied muss nichts doppelt eingeben. Nach dem Absenden geht der Antrag automatisch wieder in die Prüfung. Der Link funktioniert nur, solange der Antrag in Bearbeitung ist; nach Genehmigung ist er nicht mehr darüber änderbar. Als EEG-Admin kannst du Korrekturen weiterhin auch selbst über **Bearbeiten** vornehmen.

**Info, wenn ein Mitglied seinen Antrag aktualisiert**

Reicht ein Mitglied seinen Antrag nach deiner Rückfrage erneut ein, bekommst du jetzt eine **E-Mail-Benachrichtigung** – genau wie bei einem neuen Antrag. Das Mitglied erhält dabei ebenfalls wieder eine Bestätigung mit der Übersicht seiner Angaben. Du musst also nicht mehr selbst in der Liste nachsehen, ob schon jemand geantwortet hat.

## Juni 2026

_20. Juni 2026_

**Plattform buchen schaltet sofort frei**

Wenn du die Plattform buchst (Bestätigung von AGB und AVV unter **„Vertrag & Onboarding-Status"**), ist deine EEG **sofort aktiv** — es ist keine separate manuelle Freischaltung mehr nötig. Du bekommst direkt die Willkommens-Mail mit dem AVV-Beleg.

**Mitgliederregistrierung erst nach Buchung aktivierbar**

Der Schalter **„Mitgliederregistrierung aktiv"** in den Einstellungen lässt sich erst einschalten, wenn deine EEG die Plattform gebucht hat (AGB + AVV). Ist noch nicht gebucht, ist der Schalter ausgegraut mit dem Hinweis, zuerst die Plattform zu buchen. Hintergrund: Damit ist sichergestellt, dass der Auftragsverarbeitungsvertrag (AVV) vorliegt, bevor Mitgliederdaten über das öffentliche Formular erfasst werden.

**Rechnungen-Tab: Hinweis „aktuell kostenlos"**

Solange die Plattform-Nutzung kostenlos ist, erscheint im Tab **„Rechnungen"** oben ein Hinweis: *Die Nutzung ist derzeit kostenlos. Eine kostenpflichtige Nutzung ist geplant und wird rechtzeitig vorab angekündigt.* Die angezeigten Beträge sind eine **unverbindliche Vorschau** und werden aktuell nicht in Rechnung gestellt — das Status-Etikett heißt jetzt entsprechend **„Vorschau"** (statt „Preview"). Sobald für deine EEG echt abgerechnet wird, verschwindet der Hinweis automatisch.

**Rechnungen-Tab: Vorschau der Aktivierungs-Kosten des laufenden Quartals**

Im Tab **„Rechnungen"** siehst du jetzt oben eine Karte **„Aktivierungs-Kosten · laufendes Quartal"**. Sie zeigt, wie viele Mitglieder in diesem Quartal bereits aktiviert wurden (getrennt nach Edition), den Stückpreis je aktiviertem Mitglied und die voraussichtliche Quartals-Summe. Befindest du dich noch in der kostenlosen Testphase, steht das samt Enddatum dabei. So ist jederzeit nachvollziehbar, welche Kosten eine Aktivierung auslöst — auch wenn sie automatisch (z. B. über die Aktivierungs-Prüfung) erfolgt. Die Zahlen sind eine unverbindliche Vorschau.

**Datenweiterleitung: Spalte „Name" auswählbar**

Im Spalten-Editor der Excel-Datenweiterleitung lässt sich jetzt die Spalte **„Name"** auswählen. Sie liefert je nach Mitgliedstyp automatisch den passenden Wert — Firmenname bei Organisationen, Vor- und Nachname bei Privatpersonen — sodass du Vor- und Nachname nicht mehr getrennt zusammensetzen musst. Im Editor ist sie mit dem Zusatz **„· automatisch"** gekennzeichnet und zeigt beim Auswählen einen Erklär-Hinweis, damit klar ist, dass es sich um ein zusammengesetztes Feld handelt und nicht um ein einzelnes Datenfeld. (Zusätzlich neu wählbar: „SEPA-Akzept-IP".) → [Datenweiterleitung — Welche Felder gibt es](06-admin-settings.md#welche-felder-gibt-es)

**AGB: Gerichtsstand Linz**

Der Gerichtsstand in den AGB (§ 11) ist jetzt **Linz**.

**Benutzerhandbuch aktualisiert**

Das Handbuch wurde durchgesehen und auf den aktuellen Stand gebracht — u. a.: Plattform-Buchung schaltet die EEG sofort frei und ist Voraussetzung für die Mitgliederregistrierung, die Rücksetz-Aktionen *Aktivierung zurücksetzen* und *Auf Prüfung zurücksetzen*, die korrekte Reihenfolge der Felder im Registrierungsformular sowie die Feldbezeichnung *Kontowortlaut*.

_18. Juni 2026_

**Datenweiterleitung: Haushalts-Felder wählbar**

Im Spalten-Picker der Datenweiterleitung gibt es jetzt die Kategorie **„Haushalt"** mit *Personen im Haushalt*, *Wärmepumpe*, *E-Auto* (inkl. Anzahl und Jahres-km) und *Elektrische Warmwasserbereitung*. Diese Felder fehlten bisher und lassen sich nun in den Export aufnehmen. Hat ein Mitglied das Feld nicht ausgefüllt (oder ist es unter *Formular-Felder* ausgeblendet), bleibt die Zelle leer.

**Beitrittsbestätigung an die EEG senden (Vorstand leitet weiter)**

In den EEG-Einstellungen gibt es einen neuen Schalter **„Beitrittsbestätigung an die EEG senden"**. Ist er aktiv, bekommt nicht das Mitglied die Beitrittsbestätigung beim Aktivieren, sondern die EEG-Kontakt-E-Mail erhält das fertige Beitrittsbestätigungs-PDF mit der Bitte, es ans Mitglied weiterzuleiten. So kann der Vorstand eine persönliche Grußnachricht ergänzen, bevor er die Bestätigung selbst verschickt. Der Schalter lässt sich nur einschalten, wenn in eegFaktura eine Kontakt-E-Mail hinterlegt und synchronisiert ist. Standardmäßig ist er aus — dann bekommt das Mitglied die Beitrittsbestätigung wie bisher direkt.

_14. Juni 2026_

**Datenweiterleitung: Export pro Zählpunkt**

Im Editor der Datenweiterleitung gibt es jetzt oben einen **Zeilen-Modus**. Neben dem bisherigen *Eine Zeile pro Mitglied* kannst du auf *Eine Zeile pro Zählpunkt* umstellen — dann bekommt jeder Zählpunkt eine eigene Zeile (Mitgliedsdaten werden wiederholt) und du kannst jeden Zählpunkt-Wert als eigene Spalte exportieren (Verbrauch, PV-Leistung, Speicher, Richtung …). Im Mitglieds-Modus zeigen Zählpunkt-Spalten alle Werte eines Mitglieds in einer Zelle, getrennt mit `|`.

> Mehrfach-Werte in einer Zelle (z. B. die Zählpunkt-Liste) werden jetzt mit `|` statt mit Komma getrennt — falls deine Weiterverarbeitung darauf aufbaut, bitte anpassen.

**Behoben: Konfigurations-Import zwischen EEGs**

Der Import einer Konfiguration von einer EEG auf eine andere brach in manchen Fällen mit „fehlgeschlagen" ab (wenn die Quell-EEG keine SEPA-Wahl-Mitgliedstypen gesetzt hatte). Das funktioniert jetzt — Komplett-Bundle und einzelne Sektionen lassen sich sauber importieren.

**Behoben: eigene Farben der Registrierungsseite**

Bei einem eigenen Farbschema wurden manche Hinweistexte schwarz statt in der gewählten Farbe dargestellt. Die Farben werden jetzt auch für helle Designs korrekt berechnet.

_12. Juni 2026_

**Neuer Tab „Rechnungen" in den Einstellungen**

In jeder EEG-Settings-Ansicht gibt es jetzt einen neuen Tab **„Rechnungen"**, in dem du die quartalsweisen Abrechnungs-Rechnungen für die Plattform-Nutzung siehst — Quartal, Status, Brutto-Betrag, Versand- und Bezahldatum, Rechnungsnummer.

Die Liste ist read-only. Solange die Plattform-Abrechnung in der Test-/Pilotphase läuft, bleiben alle Rechnungen auf Status `Preview` — du kannst die zukünftige Quartals-Abrechnung also vorher prüfen, ohne dass Geld fließt.

**Trial-Phase: 30 Tage ab erster Mitglieder-Aktivierung**

Sobald in deiner EEG das erste Mitglied vollständig aktiviert ist, läuft eine 30-tägige Trial-Phase. In dieser Zeit wird zwar gezählt, aber kein Brutto-Betrag berechnet — der Quartals-Eintrag erscheint mit Status `Preview` und Marker `trial_period`.

**Edition Standard / Pro im erweiterten Modus**

*Inzwischen geändert: Die Edition wechselt der Plattform-Betreiber (9. Dezember 2026).*

Im erweiterten Modus findest du in den Stammdaten-Einstellungen einen Switch zwischen den Editionen Standard und Pro. Wichtig: **bestehende Aktivierungen behalten ihren ursprünglichen Tarif**, auch wenn du switchst. Nur neue Mitglieder-Aktivierungen ab dem Switch-Zeitpunkt tragen die neue Edition. Pro → Standard ist nur möglich, wenn keine Pro-only-Features mehr aktiv sind (Datenweiterleitung, eigener Brand-Theme, …). Der Dialog zeigt dir die Sperren mit Direktlinks.

**SEPA-Mandate-Aktivierung beim Produktiv-Start**

*Inzwischen geändert: Statt der Test-Lastschrift unterschreibst du ein SEPA-Lastschriftmandat (9. Dezember 2026).*

Sobald die Plattform-Abrechnung für deine EEG live geschaltet wird, kommt einmalig eine EUR 0,01-Test-Lastschrift von Mollie Payments B.V. auf dein EEG-Konto. Das ist die SEPA-Mandate-Validierung und **kein Fehler** — die Lastschrift wird wieder gutgeschrieben. Danach werden die regulären Quartals-Rechnungen automatisch eingezogen.

Eine ausführliche Beschreibung findest du im User-Guide unter „Einstellungen → Tab Rechnungen".

_11. Juni 2026_

**EEG-Logo größer und rechts im Anmeldeformular-Kopf**

Auf der öffentlichen Mitglied-werden-Seite (`/register/<RC-Nummer>`) ist das EEG-Logo bisher klein (40 × 40 Pixel) links neben dem Schriftzug platziert gewesen — auf dem dunklen Header wirkte es verloren. Es sitzt jetzt prominent rechts ausgerückt und ist 64 × 64 Pixel groß. Der EEG-Name und „Mitglieder-Onboarding"-Untertitel bleiben links. EEGs ohne hinterlegtes Logo zeigen weiterhin das Standard-Blitz-Icon links beim Schriftzug.

**EEG-Kurzform in Listboxen und Antragsliste**

In allen drei Admin-Auswahllisten (EEG-Wechsel in den Einstellungen, EEG-Filter im Antragsbereich, Ziel-EEG-Auswahl beim Umordnen) sowie in der Spalte „EEG" der Antragsliste erscheint jetzt die in eegFaktura hinterlegte Kurzform der EEG (z. B. `EEG-Test`). In den Listboxen kombiniert mit der Referenznummer dahinter (Format `EEG-Test • RC0001`); in der Antragsliste nur die Kurzform, mit der Referenznummer als Tooltip beim Überfahren. In der Stammdaten-Card erscheint die Kurzform zusätzlich als eigene Read-Only-Zeile neben dem langen EEG-Namen.

Sortiert wird alphabetisch nach Kurzform — EEGs ohne Kurzform landen ans Listenende. Hat eine EEG in eegFaktura keine Kurzform hinterlegt, oder wurden die Stammdaten noch nicht synchronisiert, fällt die Anzeige automatisch auf die reine Referenznummer zurück. Der Sync läuft wie bisher manuell über den **Aktualisieren**-Knopf auf dem Stammdaten-Tab; eine Änderung der Kurzform in eegFaktura wird also erst nach dem nächsten Sync sichtbar.

**Erscheinungsbild der Online-Registrierung anpassbar**

Die öffentliche Mitglied-werden-Seite lässt sich jetzt pro EEG farblich an die eigene Marke anpassen. Auf dem Stammdaten-Tab (Modus „Alle Optionen") gibt es einen neuen Block „Erscheinungsbild der Online-Registrierung" mit drei Werkzeugen:

- Eine **Vorlagen-Listbox** mit **22 vorgefertigten Farb-Kombinationen** als Startwert aus drei etablierten Design-Systemen: zwölf **shadcn/ui**-Themes (Red/Orange/Yellow/Green/Blue/Violet jeweils Hell + Dunkel), sechs **IBM Carbon**-Themes (Blue/Teal/Magenta jeweils Hell + Dunkel) und die vier bisherigen **Dark-Mode-Klassiker** (Teal-Standard, Leaf, Sun, Slatey). Ein Klick lädt komplettes Farbschema + Schriftart in die Felder.
- **Acht einzelne Color-Picker** (Hauptfarbe, Text auf Hauptfarbe, Akzent, Text auf Akzent, Hintergrund, Text, Karten-Hintergrund, Text auf Karten) — entweder über die Picker-Quadrate oder per direkter HEX-Eingabe.
- Eine **Schriftart-Auswahl**: Sans-Serif (Inter), Serif (Georgia), Monospace (SF Mono) oder System-UI.

Eine **Live-Vorschau** unter den Pickern aktualisiert sich sofort beim Tippen. Ein **Kontrast-Panel** prüft die drei kritischen WCAG-AA-Paare (Hauptfarbe vs Text, Akzent vs Text, Text vs Hintergrund). Liegt ein Paar unter dem Mindest-Verhältnis 4,5:1, blockiert ein Sicherheitsfilter das Speichern — die Mitglied-werden-Seite würde sonst Texte zeigen, die schwer oder gar nicht lesbar sind. Die Vorschau rendert weiter, damit du auch im Fail-Zustand siehst, was du gerade kombinierst.

Zusätzlich werden auf der Mitglied-werden-Seite das **EEG-Logo** (aus eegFaktura synchronisiert) und der **EEG-Name** im Kopf eingebunden, der Footer zeigt dezent „Powered by eegFaktura". Wo das Branding bewusst nicht wirkt: die E-Mail-Bestätigungs-Seite (`/confirm-email`), der Admin-Bereich und die E-Mail-Templates.

Bestehende EEGs verändern sich nicht — sie behalten das Standard-Theme so lange, bis im Editor aktiv eine Vorlage gewählt oder eine Farbe gesetzt wird.

_10. Juni 2026_

**Antrag ablehnen ohne Mail an den Beitrittswerber**

Im „Antrag ablehnen"-Dialog gibt es jetzt eine Checkbox „Ablehnung per E-Mail an den Beitrittswerber übermitteln". Sie ist standardmäßig aktiv — das übliche Verhalten bleibt also gleich. Wenn ihr sie deaktiviert, wird die Ablehnungs-Mail nicht versendet (z. B. bei offensichtlichem Spam oder wenn das Mitglied telefonisch zurückgezogen hat). Die Begründung landet trotzdem im Statusverlauf, der Status springt normal auf „Abgelehnt". Bei „Info anfordern" gibt es bewusst keine Opt-out — ohne Mail an das Mitglied verliert dieser Status seinen Sinn.

**Reset-Dialoge: bessere Begründungs-Validierung**

Bei „Aktivierung zurücksetzen" und „Auf Prüfung zurücksetzen" blieb der Bestätigen-Button auch bei zu kurzer Begründung klickbar — beim Klick kam dann nur „Validation failed" als nichtssagende Meldung. Jetzt ist der Button erst aktiv, sobald die Mindestlänge erreicht ist (10 Zeichen für die zwei Reset-Pfade aus dem heutigen Vormittag). Falls doch ein Server-Validierungsfehler kommt, wird die genaue Feld-Meldung gezeigt statt eines generischen Texts.

**Datenweiterleitung: neue Spalte „Name"**

Im Spalten-Picker steht in der Kategorie „Stammdaten" jetzt ein einzelnes Feld „Name", das je nach Mitgliedstyp den passenden Wert liefert: bei Unternehmen, Vereinen und Gemeinden den Firmenname, bei Privatpersonen und Landwirten den Vornamen und Nachnamen kombiniert. Wer beides braucht — also Firmenname und Personennamen in getrennten Spalten — fügt die bestehenden Spalten „Vorname", „Nachname" und „Firmenname" zusätzlich hinzu wie bisher.

**Mitglied-werden-Formular: Reihenfolge der Titel-Felder**

Im „Persönliche Daten"-Block stehen Titel vor und Titel nach jetzt zusammen in einer Zeile ganz oben, darunter Vorname und Nachname. Vorher war Titel nach unter den Namen — die Reihenfolge ist jetzt logischer und auch im Admin-Edit-Dialog gleich.

**Mehr Platz für die Vorstands-Unterschrift im Beitrittserklärung-PDF**

Auf dem ausgedruckten PDF der Beitrittserklärung sitzt die Linie für Datum / Ort / Unterschrift Vorstand jetzt deutlich tiefer unter der Überschrift „Genehmigung durch den Vorstand" — genug Schreibhöhe für eine echte handschriftliche Unterschrift, ohne dass sich Tinte und Headline berühren.

**Layout-Politur: IBAN und Kontowortlaut auf einer Linie**

Im Bankverbindungs-Block des Public-Formulars saßen IBAN-Eingabefeld und Kontowortlaut-Eingabefeld minimal versetzt — der Hint-Popover beim Kontowortlaut-Label hat das verursacht. Beide Felder stehen jetzt pixelgenau auf gleicher Höhe.

**Neue Statusaktion „Aktivierung zurücksetzen"**

*Inzwischen geändert: Der Antrag landet in „Bereit zur Aktivierung“ statt in „Importiert“ (14. Juli 2026).*

Im Status *Aktiviert* gibt es jetzt im Status-Block den Button „Aktivierung zurücksetzen". Damit kannst du einen Antrag zurück auf *Importiert* bringen — z. B. weil ein Mitglied versehentlich aktiviert wurde (manueller Klick oder Auto-Aktivierungs-Check trotz fehlender Core-Aktivität). Beim Reset wird ein gelber Warn-Banner eingeblendet, der dich daran erinnert, dass das Mitglied im eegFaktura-Core noch vorhanden sein kann und du dort separat den Status prüfen / korrigieren musst. Pflicht-Begründung von mindestens 10 Zeichen — landet im Statusverlauf mit dem Präfix `[reset-activation]`. Mitgliedsnummer und Core-Verknüpfung bleiben erhalten — es wird nur die Aktivierung selbst zurückgenommen.

**Neue Statusaktion „Auf Prüfung zurücksetzen"**

Im Status *Importiert* steht neben dem bestehenden Button „Import zurücksetzen" (der zurück auf *Genehmigt* führt) jetzt zusätzlich „Auf Prüfung zurücksetzen". Damit bringst du den Antrag in zwei Stufen zurück bis zu *In Prüfung* — und von dort über *Ablehnen* auf *Abgelehnt*. Geeignet wenn ein Antrag inhaltlich verworfen werden soll (Mitglied hat zurückgezogen, Daten-Qualität war ungenügend). Pflicht-Begründung mindestens 10 Zeichen, Präfix `[reset-to-review]` im Statusverlauf. Mitgliedsnummer und alle Import-Verknüpfungen werden genullt; das Mitglied bleibt aber im Core erhalten und muss dort gegebenenfalls separat gelöscht / deaktiviert werden — der Warn-Banner im Bestätigungs-Dialog erinnert daran.

> **Recovery-Pfad in voller Länge:** *Aktiviert* → „Aktivierung zurücksetzen" → *Importiert* → „Auf Prüfung zurücksetzen" → *In Prüfung* → „Ablehnen" → *Abgelehnt*. Jeder Schritt mit Pflicht-Begründung, jeder Schritt sichtbar im Statusverlauf der Detail-Ansicht.

> **Warntext bei „Import zurücksetzen" aktualisiert:** Der bisherige Hinweis „Anträge im Status 'Aktiviert' können nicht zurückgesetzt werden" passt nicht mehr — der Dialog verweist jetzt auf die neue Aktion „Aktivierung zurücksetzen" als ersten Schritt, falls du bei einem aktivierten Antrag gestartet bist.

_9. Juni 2026_

**Neues Toggle „Mitglied für Umstellung auf B2B vorbereiten"**

In der SEPA-Sektion des Bearbeiten-Dialogs gibt es bei Einzugsart „Core" einen neuen Toggle. Wenn aktiv, bekommt das Mitglied beim Import zwei Mandate: das übliche CORE-Mandat plus zusätzlich das B2B-Firmenlastschrift-Mandat zur Vorlage bei der Hausbank. Im eegFaktura-Core wird der Antrag weiterhin als CORE angelegt — sobald die Hausbank die B2B-Aktivierung bestätigt hat, stellst du den SEPA-Typ im Faktura-Core manuell um. Sichtbar in der Detail-Ansicht als Feld „B2B-Vorbereitung: Ja / Nein" (nicht in Listen/Übersichten).

> **Einstellungs-Tipp:** Der Toggle wirkt zusammen mit der EEG-Einstellung „SEPA-Mandat erst beim Import senden". Solange diese deaktiviert ist, wird das B2B-Mandat erst über „SEPA-Mandat erneut senden" zugestellt.

**Status „Warte auf Bank-Bestätigung" entfernt**

Der frühere Marker-Status für B2B-Anträge zwischen Import und Aktivierung entfällt. Anträge laufen jetzt direkt von „Importiert" auf „Bereit zur Aktivierung" — unabhängig vom Mandat-Typ. Bestand-Anträge im alten Status werden bei der Aktualisierung automatisch auf „Bereit zur Aktivierung" gesetzt; ein entsprechender Eintrag im Statusverlauf hält das Datum fest. Der „Bank-Bestätigung erhalten"-Button verschwindet aus der Detail-Ansicht.

**Bestand-Anträge mit Einzugsart „B2B" werden auf „Core" + Vorbereitungs-Toggle migriert**

Direkter Einzugsart-B2B-Pfad bleibt für Sonderfälle weiterhin im Bearbeiten-Dialog wählbar (z. B. wenn die Hausbank-Aktivierung schon erledigt ist und das Mitglied direkt B2B in den Core soll). Existierende Anträge werden mit dem Update automatisch auf das neue Modell (Core + Toggle=Ja) umgestellt.

_8. Juni 2026_

**Behoben: SEPA-Mandat-Mail bat trotz Audit-Trail um Unterschrift**

Wenn ihr den Toggle „Im CORE-Mandat den elektronischen Audit-Trail nutzen" oder „Im B2B-Mandat den elektronischen Audit-Trail nutzen" aktiviert hattet, wurde im PDF der Audit-Trail-Block korrekt gerendert (keine Unterschriftslinie). Die Mail an das Mitglied bat aber trotzdem darum, das PDF zu unterschreiben und zurückzusenden bzw. der Hausbank vorzulegen. Tester-Befund.

Ab jetzt spiegelt die Mail die PDF-Variante:

- Bei aktivem **CORE-Audit-Trail**: Mail sagt „Zustimmung wurde elektronisch dokumentiert, keine weitere Aktion nötig". Eine Ablage-Kopie geht an euch.
- Bei aktivem **B2B-Audit-Trail**: Mail sagt „elektronisch dokumentiert, keine Unterschrift nötig" — aber der Hinweis auf die Pre-Notification bei der Hausbank des Mitglieds bleibt erhalten (das ist SEPA-B2B-Regelwerk, unabhängig vom Mandat-Modus).
- Bei deaktiviertem Audit-Trail: heutige Klassik-Variante bleibt unverändert (Unterschrift + Rücksendung).

**USt-Pflicht-Status wird in der Antrags-Detail-Ansicht angezeigt**

Bei Anträgen vom Mitgliedstyp *Unternehmen* oder *Verein* siehst du jetzt in der Antrags-Detail-Ansicht direkt unter der UID-Nummer einen zusätzlichen Eintrag *„USt-pflichtig: Ja"* oder *„USt-pflichtig: Nein (Kleinunternehmerregelung)"*. Vorher musste der Status aus dem leeren UID-Feld abgeleitet werden — jetzt ist er sofort erkennbar, genau wie in der Bearbeiten-Maske.

**EEG-Stammdaten werden jetzt automatisch gespeichert**

Im Tab **Stammdaten & SEPA** gibt es keinen „Konfiguration speichern"-Button mehr. Jede Änderung wird nach einer halben Sekunde Tipp-Pause automatisch persistiert; oben in der Karte zeigt ein Status-Indikator „Speichert…" / „Gespeichert" — genau wie schon im Formular-Felder-Tab.

Wenn du einen Schalter aktivierst, der eine Folge-Eingabe verlangt (z. B. Genossenschaftsanteile aktivieren, ohne die Anteilswert-Eingabe), zeigt ein gelber Hinweis-Banner direkt unter dem Schalter, was noch fehlt: *„Änderungen werden gespeichert, sobald die folgenden Pflichtfelder ausgefüllt sind: …"*. Sobald du fertig bist, verschwindet der Banner und der Auto-Save speichert. Kein roter Fehler-Toast mehr.

Wenn du einen Schalter wieder ausschaltest, werden die Sub-Felder ausgeblendet und beim nächsten Auto-Save aus der DB geleert.

**EEG-Auswahl wird gemerkt**

Wenn ihr die Einstellungen für eine bestimmte EEG geöffnet habt und beim nächsten Besuch wieder auf `/admin/settings` springt, ist diese EEG direkt vorausgewählt — kein Sprung zurück auf die erste EEG der Liste. Funktioniert pro Browser. Wenn ihr für die zuletzt gewählte EEG keine Berechtigung mehr habt (Rollenwechsel, EEG entfernt), fällt die Auswahl still auf die erste verfügbare zurück.

**Behoben: Einstellungen im Formular-Tab waren nach Tab-Wechsel veraltet**

Wenn ihr in den EEG-Einstellungen ein Formular-Feld (Antragsteller oder Zählpunkt) umgestellt habt, wurde der neue Wert zwar sofort gespeichert. Wenn ihr aber auf einen anderen Tab gewechselt und wieder zurück zum Formular-Tab gesprungen seid, hat der Editor noch den alten Stand angezeigt. Erst ein Hard-Reload der Seite hat den aktuellen Stand gezeigt.

Ab jetzt bleibt die Anzeige nach Tab-Wechsel synchron mit dem gespeicherten Stand. Der Auto-Save selbst ist unverändert — der Bug betraf nur die Anzeige, nicht die Persistierung.

**Firmenlastschrift-Anträge werden im Faktura-Core zunächst als Basislastschrift angelegt**

*Inzwischen geändert: Firmenlastschrift-Anträge gehen als Firmenlastschrift nach eegFaktura, der Status „Auf Bank-Bestätigung warten“ ist entfallen (9. Juni 2026).*

Wenn ein Antrag mit Einzugsart *Firmenlastschrift (B2B)* importiert wird, legt das System ihn im eegFaktura-Core jetzt zunächst als *Basislastschrift (CORE)* an — nicht als B2B. Hintergrund: die B2B-Aktivierung verlangt eine separate Mandatsvereinbarung zwischen Mitglied und dessen Hausbank, die in der Praxis Tage bis Wochen dauert. Eine sofortige B2B-Abbuchung würde ohne Bank-Aktivierung abgelehnt; der CORE-Pfad überbrückt die Klärungs-Phase risikolos.

Die EEG-Kontaktperson bekommt in der Aktivierungs-Mail (Auto-Modus und Vorstands-Modus) einen gelben Hinweis-Block: *„Hinweis B2B-SEPA-Mandat — Der Antrag wurde mit Einzugsart Firmenlastschrift (B2B) angelegt, aber zur Sicherheit im eegFaktura-Core zunächst als Basislastschrift (CORE) importiert. Bitte vereinbaren Sie die Firmenlastschrift-Aktivierung eigenständig mit der Hausbank des Mitglieds. Sobald die Bank die B2B-Aktivierung bestätigt hat, ändern Sie den SEPA-Typ im eegFaktura-Core manuell auf B2B."*

Im Onboarding-Frontend bleibt die Einzugsart auf *Firmenlastschrift (B2B)* sichtbar. Der Antragsstatus läuft weiterhin über *„Auf Bank-Bestätigung warten"*. Anträge, die schon vorher als B2B in den Core importiert wurden, bleiben unangetastet — laufende B2B-Lastschriften mit aktivem Mandat werden nicht gestört.

**SEPA-Feld für ausgewählte Mitgliedstypen optional (Mitgliedstypen-Whitelist)**

Manche EEGs erzwingen SEPA-Lastschrift nicht für alle Mitgliedstypen. Im SEPA-Block der EEG-Einstellungen gibt es jetzt einen Schalter **„SEPA-Feld für ausgewählte Mitgliedstypen auf optional setzen"** mit darunterliegender Auswahl der berechtigten Mitgliedstypen (*Privat*, *Pauschalierter Landwirt*, *Verein*, *Gemeinde*, *Unternehmen*). Für die ausgewählten Mitgliedstypen wird die SEPA-Einwilligungs-Checkbox im Mitgliederformular optional — wenn das Mitglied sie weglässt, wird der Antrag mit „Kein SEPA" gespeichert, ohne Mandat-PDF.

Wichtig: **Bankdaten bleiben in jedem Fall Pflicht** — eegFaktura-Core verlangt sie für jedes Mitglied, unabhängig vom Mandat. Die EEG kann sie nach der Aktivierung für manuelle Zahlungsklärung nutzen.

Wenn ein Mitglied ohne SEPA-Mandat einreicht, bekommt die EEG in allen automatischen Info-Mails (Submit-Bestätigung, Aktivierungs-Mail, Beitrittserklärung an den Vorstand) einen gelben Hinweis-Banner: *„Kein SEPA-Lastschriftmandat erteilt — die Abrechnung muss über einen alternativen Zahlungsweg direkt mit dem Mitglied vereinbart werden."* Im Antrags-Detail siehst du über der Bankverbindungs-Karte denselben Hinweis als blauen Info-Streifen.

Auch Unternehmen sind wählbar — bei „Kein SEPA" gibt es ohnehin keine Lastschrift, also greift das SEPA-B2B-Regelwerk gar nicht. Die Abrechnung läuft dann manuell. Nur wenn das Unternehmen per Firmenlastschrift gezogen werden soll, bleibt das B2B-Mandat zwingend.

**SEPA-Einstellungen vereinfacht**

Der Schalter „SEPA-Mandat als Datei dem Antragsteller übermitteln" entfällt. Das System erzeugt jetzt für jedes Mitglied automatisch ein SEPA-Mandat-PDF. Zwei Schalter steuern weiterhin die Variante:

- **„Im CORE-Mandat den elektronischen Audit-Trail nutzen"** entscheidet, ob das PDF einen Audit-Trail-Block enthält (kein Rücksenden nötig) oder ein klassisches Unterschriftenfeld.
- **„SEPA-Mandat erst beim Import senden"** entscheidet, ob das PDF sofort mit der Bestätigungs-Mail rausgeht (mit Platzhalter „Mandatsreferenz wird von der EEG ausgefüllt" — die EEG trägt sie später händisch nach) oder erst beim Import (Mandatsreferenz = Mitgliedsnummer).

Wenn der Audit-Trail aktiv ist, wird das Mandat automatisch erst beim Import gesendet, weil das PDF beim Submit-Zeitpunkt noch keine Mitgliedsnummer hätte und damit unvollständig wäre.

Wenn der Audit-Trail aktiv ist, bekommt zusätzlich die EEG-Kontaktadresse eine Ablage-Kopie des Mandats — das Mitglied muss nichts zurücksenden, daher hat die EEG sonst kein Beleg-Exemplar.

EEGs, die bisher mit reiner Online-Zustimmung gearbeitet haben (ohne PDF-Versand), bekommen automatisch den Audit-Trail-Modus und das Import-Timing aktiviert. Damit bleibt das Mitglieder-Erlebnis gleich (keine Unterschrift nötig), und die EEG hat ein vollständig dokumentiertes Mandat.

**Bankverbindung: „Kontoinhaber:in" → „Kontowortlaut"**

Das Feld „Kontoinhaber:in" im Mitglieder-Formular heißt jetzt **„Kontowortlaut"** und hat einen erklärenden Hinweis-Text: bitte den exakten Wortlaut aus dem Konto-/Bankauszug eintragen — bei gemeinsamen Konten beide Namen. Hintergrund: bei gemeinsamen Haushaltskonten haben Mitglieder bisher oft nur den eigenen Namen eingetragen, was dazu führte, dass die Bank die SEPA-Lastschrift abgelehnt hat (Kontowortlaut stimmt nicht mit dem Konto überein).

_7. Juni 2026_

**Elektronisches SEPA-Mandat als Opt-in pro EEG (CORE + B2B getrennt)**

In den EEG-Einstellungen (Modus *Alle Optionen*) gibt es zwei neue Toggles:

- **Im CORE-Mandat den elektronischen Audit-Trail nutzen (statt manueller Unterschrift)** — sichtbar nur wenn die Basislastschrift im Onboarding aktiv ist.
- **Im B2B-Mandat den elektronischen Audit-Trail nutzen (statt manueller Unterschrift)** — immer sichtbar im Modus *Alle Optionen*, weil B2B-Mandate beim Import unabhängig erzeugt werden.

Mit diesen Toggles entscheidet die EEG selbst — und für CORE und B2B unabhängig voneinander —, ob das jeweilige Mandat-PDF mit dem elektronischen Audit-Trail-Block oder mit der klassischen Datum/Unterschrift-Zeile ausgestattet wird. **Standard ist „aus" für beide**: das PDF kommt klassisch mit Unterschriftslinie, das Mitglied unterschreibt physisch.

Hintergrund: Die Rechtsbewertung der elektronischen Willenserklärung (formfreie Willenserklärung gem. § 76 (3) EIWOG 2010) wird derzeit geklärt. Bis dahin soll keine EEG unbemerkt in die neue Variante laufen — wer den Audit-Trail bereits jetzt nutzen will, schaltet ihn pro Mandat-Typ bewusst ein. Die Trennung CORE vs. B2B berücksichtigt, dass für Geschäftsleute (Firmenlastschrift) eine andere Sorgfalt gilt als für Verbraucher.

**Was sich für Bestandsanträge ändert:** Beim erneuten Senden eines Mandats („SEPA-Mandat erneut senden" im Antragsdetail) oder bei der automatischen Mandat-Generierung beim Aktivieren übernimmt das System immer den aktuellen Stand der Toggles. Bereits an Mitglieder versandte PDFs bleiben unverändert.

Details und Erklärungen: siehe [Admin-Einstellungen → SEPA-Mandat → Welche Toggle-Kombination ergibt was?](06-admin-settings.md#welche-toggle-kombination-ergibt-was).

**SEPA-Firmenlastschrift-PDF mit elektronischem Audit-Trail**

Bei SEPA-Firmenlastschrift-Mandaten (`einzugsart=b2b`) erscheint im PDF nicht mehr ein leeres Datums- und Unterschriftsfeld, sondern ein Audit-Trail-Text, der die elektronische Zustimmung deines Mitglieds rechtskonform dokumentiert:

> Der Kunde hat der **\<EEG-Name\>** nach Verifizierung seiner E-Mail-Adresse am **\<Datum\>** **\<Uhrzeit\>** von der IP-Adresse **\<IP\>** auf elektronischem Weg (formfreie Willenserklärung gem. § 76 (3) EIWOG 2010) seine Zustimmung zum Vertrag im obigen Sinne sowie für das SEPA-Lastschriftmandat erteilt.

Das Mitglied muss das PDF dadurch **nicht mehr physisch unterschreiben** — die elektronische Zustimmung gilt als formfreie Willenserklärung gemäß EIWOG.

**Voraussetzungen für den Audit-Trail:**
- Der Antrag wurde nach dem 7. Juni 2026 eingereicht.
- Für Anträge aus deiner eigenen Website-Integration über die externe API: dein Backend muss die End-User-IP im neuen `submitterIp`-Body-Feld mitliefern (siehe API-Beschreibung im Settings-Bereich).

**Was passiert mit alten Anträgen?** Bestandsanträge (vor Juni 2026 eingereicht) erhalten weiterhin das klassische Mandat-PDF mit Datum/Unterschriftsfeld — sie wurden ohne IP-Erfassung gespeichert.

**Hinweis Core-Mandat:** Diese Änderung betrifft **nur** SEPA-Firmenlastschrift-Mandate (B2B). Das Basis-SEPA-Mandat für Privat-Mitglieder bleibt im klassischen Format mit Datum/Unterschriftsfeld.

**Vorstands-Genehmigungs-Workflow**

Neuer Toggle „Beitrittserklärung vom Vorstand genehmigen lassen, statt Beitrittsbestätigung automatisch zu versenden" in den EEG-Einstellungen (Alle Optionen). Wenn aktiv:

- Beim Wechsel auf „Aktiviert" geht eine Beitrittserklärung mit Vorstands-Signaturblock an den EEG-Kontakt statt einer Beitrittsbestätigung an das Mitglied.
- Der Vorstand unterschreibt das Dokument und leitet es per Hand an das Mitglied weiter.
- Das Mitglied bekommt die reguläre Aktivierungs-Mail aus eegFaktura und weiß so, dass sein Status auf „Aktiviert" steht — nur die zusätzliche Plattform-Mail entfällt.
- Im Antrags-Detail erscheint nach erfolgreicher Aktivierung ein blauer Hinweisblock plus ein Knopf „Beitrittserklärung herunterladen". Damit kannst du das PDF jederzeit neu erzeugen, z. B. wenn der Vorstand das Dokument verlegt hat.

**Hinweis:** Wenn der Toggle aktiv ist, muss die EEG-Kontakt-Mail gepflegt sein. Fehlt sie, bricht der Aktivierungs-Übergang ab — der Antrag bleibt im vorherigen Status, du siehst die Fehlermeldung direkt.

_1. Juni 2026_

**Stammdaten aktivierter Mitglieder mit eegFaktura abgleichen**

Im Antrags-Detail eines aktivierten Mitglieds stehen jetzt zwei neue Aktions-Knöpfe zur Verfügung:

- **„Stammdaten aus eegFaktura abgleichen"** pullt die aktuellen Mitglieder-Daten aus dem Kernsystem und überschreibt in der Onboarding-Kopie die Felder, in denen das Kernsystem inzwischen einen anderen Wert hält. Abgeglichen werden Name, Titel, UID-Nummer, Wohnort-Adresse, E-Mail, Telefon und Bankverbindung (IBAN, Kontoinhaber, Bankname). **Nicht** angefasst werden Mitgliedstyp, Geburtsdatum, Beitrittsdatum, Zählpunkte und Anteile-Anzahl. Ein Toast meldet die geänderten Felder, das Detail wird sofort neu geladen.
- **„SEPA-Mandat erneut senden"** erzeugt aus den aktuellen Onboarding-Werten ein frisches Mandat-PDF und schickt es an das Mitglied. Sinnvoll nach einem Abgleich, der eine geänderte IBAN oder einen geänderten Kontoinhaber gemeldet hat — das bestehende Mandat ist dann rechtlich nicht mehr gültig für die neue Bankverbindung. Mail-Subject und Wortlaut sind auf den Renewal-Kontext zugeschnitten („deine Bankverbindung wurde aktualisiert").

Beide Knöpfe sind unabhängig voneinander. Der Admin entscheidet selbst, ob nach einem Abgleich eine neue Mandat-Mail nötig ist.

**Bearbeiten-Knopf in nicht-editierbaren Status ausgeblendet**

Der „Bearbeiten"-Knopf erschien bislang in jedem Status — Klicks in z. B. `Aktiviert` führten dann beim Speichern zu einem 409-Fehler. Jetzt wird der Knopf nur noch in den Status angezeigt, in denen Bearbeiten technisch erlaubt ist (`Eingereicht`, `In Bearbeitung`, `Rückfrage`, `Genehmigt`, `Import fehlgeschlagen`). In `Aktiviert` übernehmen die beiden neuen Stammdaten-Abgleich-Knöpfe (siehe oben) die Datenaktualisierung.

→ [Statusverwaltung — Aktiviert: Stammdaten abgleichen + Mandat erneut senden](05-admin-status.md#activated-endzustand)

## Mai 2026

_31. Mai 2026_

**Automatischer Abgleich mit eegFaktura**

Sobald du dich als Admin anmeldest, prüft das Tool im Hintergrund einmal pro Tag und EEG, ob deine offenen Onboarding-Anträge bereits als Mitglieder im eegFaktura-Kernsystem existieren (verglichen werden nur IBAN UND E-Mail-Adresse — beide müssen übereinstimmen). Bei einem eindeutigen Treffer wird die Mitgliedsnummer aus eegFaktura mit dem Antrag verknüpft und im Antrags-Verlauf erscheint ein Hinweis „In eegFaktura erfasst (automatischer Abgleich)".

Damit schließt sich die Lücke, wenn du Onboarding-Daten nicht über den Import-Button überträgst, sondern manuell in eegFaktura eintippst — der Antrag im Onboarding zeigt trotzdem klar an, dass das Mitglied im Bestand existiert. Verarbeitungsdetails (welche Felder werden verglichen, was wird übernommen) stehen in der AVV.

**Excel-Download im Antragsdetail wieder ohne Bestätigungs-Dialog**

Der bisherige Bestätigungs-Dialog vor dem ersten „Excel herunterladen" und der automatische Vermerk „An eegFaktura übergeben am …" beim Excel-Download sind entfernt. Hintergrund: der automatische Abgleich (siehe oben) deckt zuverlässig auf, wenn Onboarding-Daten tatsächlich im Kernsystem landen. Der Vermerk beim Excel-Download produzierte zu oft False-Positives (Backup-Download, „mal sehen wie das aussieht"). Der Excel-Download ist jetzt wieder ein gewöhnlicher Download ohne Bestätigung; der „An eegFaktura übergeben am …"-Vermerk im Detail-Header wird nur noch beim echten Import oder beim automatischen Abgleich gesetzt.

→ [Admin-Einstellungen — Automatischer Abgleich mit eegFaktura](06-admin-settings.md#automatischer-abgleich-mit-eegfaktura)

**Neuer Umschalter „Einfache Ansicht" / „Alle Optionen" für die Einstellungsseite**

Pilot-Rückmeldung: für kleine Vereine ist die Vielzahl der Konfigurationsmöglichkeiten in den EEG-Einstellungen überwältigend. Daher gibt es jetzt einen **Ansichts-Umschalter** rechts oben in der Einstellungsseite:

- **Einfache Ansicht**: zeigt nur die ~5 wichtigsten Optionen, die alle EEGs brauchen (Registrierungs-Toggle, EEG-Stammdaten-Sync, SEPA-Master-Toggle, Einleitungstext, die vier wichtigsten Formular-Felder). Default für neu angelegte EEGs.
- **Alle Optionen**: zeigt die volle Konfiguration wie bisher. Default für bestehende EEGs (niemand wird überrascht). Hier liegen SEPA-B2B, Mandat-Timing, E-Mail-Bestätigung, Genossenschaftsanteile, Zählpunkt-Prefixes, Aktivierungs-Kriterium und alle Formular-Felder.

Der Umschalter speichert pro EEG. Hinterlegte Werte versteckter Sektionen bleiben in der Datenbank — sie wirken weiter im Mitgliederformular, sind nur nicht editierbar. Wenn in der Einfachen Ansicht eine erweiterte Option aktiv ist (z. B. SEPA-B2B), erscheint oberhalb der Tabs ein **gelber Hinweis-Banner** mit Button „Alle Optionen anzeigen" — damit keine versteckte Einstellung unbemerkt wirkt.

In der Einfachen Ansicht zeigt der Formular-Felder-Editor nur die drei im Catalog optional voreingestellten Felder (Telefon, Geburtsdatum, Teilnahmefaktor). Mit Alle Optionen die volle Liste (~27 Felder).

**Default-Änderung:** Bankname-Feld ist seit dieser Version `Ausgeblendet` per Default (statt `Optional`) — IBAN reicht für die meisten EEGs. Bestehende EEGs mit eigenem Eintrag bleiben unverändert. Wer den Bankname zeigen will, stellt das Feld auf `Optional` oder `Verpflichtend` (in **Alle Optionen** zu finden).

→ [Admin-Einstellungen — Editionen Standard und Pro](06-admin-settings.md#editionen-standard-und-pro) (der Umschalter wurde im Dezember 2026 durch die Editionen ersetzt)

_30. Mai 2026_

**Vereinfachung: „Admin-Vorgabe"-Feldstatus bekommt kein Wert-Eingabefeld mehr**

Bisher zeigte der Feld-Konfigurations-Editor bei Auswahl von **„Admin-Vorgabe"** eine zusätzliche Eingabezeile, in die der Admin einen EEG-weiten Standardwert eintragen konnte; der Wert wurde dann beim Submit automatisch auf jeden neuen Antrag gesetzt. Das Feature wurde in der Praxis nicht genutzt und verwirrte mehr, als es half. Ab sofort ist der Status klar und reduziert:

- **Admin-Vorgabe** = Feld wird **nicht** im Mitglieder-Formular angezeigt, ist aber im **Admin-Edit-Dialog jedes Antrags** sichtbar und editierbar.
- Kein EEG-weiter Standardwert mehr — wenn ihr ein Feld systematisch befüllen wollt, müsst ihr es pro Antrag im Admin-Bereich eintragen.

Technisch entfernt: DB-Spalte `field_config.admin_value` (Migration 000058), Go-Funktion `applyAdminValues()`, das Eingabefeld in der Einstellungs-UI sowie das `adminValue`-JSON-Feld in `/api/admin/settings/fields`. Alte Konfigurations-Bundles aus der Konfig-Import/-Export-Funktion, die das Feld noch enthalten, werden weiterhin akzeptiert — der Wert wird beim Import still verworfen.

→ [Admin-Einstellungen — Formular-Felder](06-admin-settings.md#formular-felder-zahlpunktfelder)

**Feature: Automatisches Speichern in den Formular-Felder + Tab-Wechsel-Schutz**

In den Einstellungen waren bisher manche Editoren mit einem „Speichern"-Button versehen, andere nicht — wer den Button vergaß, riskierte Datenverlust beim Tab-Wechsel. Das ist jetzt aufgeräumt:

- **Formular-Felder** (Tab „Formular-Felder"): Speichern-Button entfernt. Jede Toggle-Änderung wird nach kurzer Verzögerung automatisch gespeichert. Ein Status-Indikator oben in der Karte zeigt „Speichert…" / „Gespeichert".
- **Einleitungstext** (Tiptap): Speichern-Button bleibt — der Admin entscheidet bewusst, wann der Text „fertig" ist. Zusätzlich läuft ein 30-Sekunden-Auto-Speichern im Hintergrund als Sicherheitsnetz gegen Browser-Crash oder versehentliches Schließen.
- **Stammdaten & SEPA**: Speichern-Button bleibt unverändert — die ~30 zusammenhängenden Felder sollen weiterhin als ein bewusster „Konfiguration speichern"-Klick abgesetzt werden (z. B. wegen gegenseitiger Validierung von SEPA-Toggle + Mandat-Timing).
- **Allgemein:** Wenn du einen Tab oder die EEG wechselst, **während es ungespeicherte Änderungen gibt**, erscheint jetzt ein Confirm-Dialog („Hier bleiben" / „Verwerfen und wechseln"). Tabs mit ungespeicherten Änderungen tragen ein orangenes Punkt-Symbol. Zusätzlich warnt der Browser beim Schließen des Tabs/Refreshs.

→ [Admin-Einstellungen](06-admin-settings.md)

**Doku-Schärfung: Was das Onboarding ist — und was nicht**

Auf Tester-Nachfrage „Wofür ist Member-Onboarding eigentlich gedacht?" steht jetzt in der Doku-Übersicht eine klare Abgrenzung: Das Tool ist für **Datenerfassung, Antragsprüfung und Übergabe** an ein Zielsystem (typischerweise eegFaktura) gedacht. Es ist explizit **keine** Mitgliederverwaltung, **kein** dauerhafter Datenspeicher und **kein** Reporting-Tool. Auswertungen und das laufende Mitglieder-Geschäft gehören ins Zielsystem; das Onboarding liefert dorthin via direktem Import oder Plugin-Datenweiterleitung (heute: Excel/CSV; künftig: CRM-Anbindungen). Zusätzlich aufgenommen: konkreter Praxis-Nutzen aus Pilot-Rückmeldungen — „neue Mitglieder über eine einfache Formularmaske sauber in eegFaktura bekommen, ohne die typischen Fehlerquellen der manuellen Aufnahme".

→ [Überblick](index.md)

**Geplant: Basic-/Advanced-Modus für Einstellungen**

*Umgesetzt als „Einfache Ansicht“ / „Alle Optionen“ (31. Mai 2026).*

Pilot-Rückmeldung: Die Menge an Konfigurations-Optionen überfordert kleine EEGs, die im Wesentlichen „Antragsdaten erfassen + an eegFaktura übergeben" wollen. Geplant ist daher ein **Toggle „Basic / Erweitert"** am Seitenkopf der Einstellungen: Basic zeigt nur die für den 80%-Use-Case relevanten Optionen (Registrierung aktiv, Stammdaten, einfaches SEPA, Einleitungstext, häufigste Formular-Felder, Rechtsdokumente, Datenweiterleitung), Erweitert blendet alles ein (heutiges Verhalten). Default für neue EEGs: Basic; bestehende EEGs behalten Advanced. Sobald implementiert, spiegelt sich die Klassifizierung auch in dieser Doku wider (z. B. Sektionen mit „(Erweitert)"-Marker, neuer Abschnitt „Welcher Modus passt zu mir?").

**Doku-Schärfung: SEPA-Toggle-Kombinationen klarer erklärt**

Im Stammdaten-&-SEPA-Tab gibt es zwei zusammenhängende Toggles („SEPA-Mandat von der EEG bereitstellen" + „SEPA-Mandat erst beim Import erzeugen"), die in Kombination vier verschiedene Verhaltensvarianten ergeben. Bisher musste man die Kombinationen herausfinden — jetzt steht in der Doku eine Übersichts-Tabelle: welche Toggle-Kombi → was sieht das Mitglied im Formular, wann kommt das Mandats-PDF, welche Mandatsreferenz wird verwendet. Außerdem explizit aufgenommen: Admin-eingetragene Mandatsreferenzen im Antrags-Edit haben Vorrang vor der Auto-Ableitung und werden beim Import an eegFaktura mit übergeben.

→ [Admin-Einstellungen — SEPA-Lastschriftmandat](06-admin-settings.md#welche-toggle-kombination-ergibt-was)

**Doku-Ergänzung: Praxis-Hinweise zur „Netzbetreiber-Vollmacht"**

Aus einer Tester-Runde kamen konkrete Erfahrungswerte, wann das Vollmachts-Feld sinnvoll ist und wann nicht: Bei **Netz OÖ** beschleunigt sie die Kommunikation, wenn das Mitglied beim Online-Portal-Onboarding klemmt — die Netz OÖ verlangt für ein Handeln im Mitglieds-Auftrag genau diese Vollmacht. Bei **Salzburg Netz** läuft es anders herum: dort braucht es **Kundennummer + Vertragskontonummer**, die das Mitglied selbst aus seinem Portal heraussucht — ein Vollmachts-Workflow ist nicht vorgesehen, der Toggle kann ausgeblendet bleiben. Faustregel ergänzt: vor dem Aktivieren beim Netzbetreiber kurz nachfragen.

→ [Admin-Einstellungen — Spezielle konfigurierbare Felder](06-admin-settings.md#spezielle-konfigurierbare-felder)

_29. Mai 2026_

**Feature: Excel-Download zählt jetzt auch als Übergabe an eegFaktura** *(am 2026-05-31 wieder zurückgenommen, siehe oben)*

Das xlsx aus „Excel herunterladen" entspricht 1:1 dem eegFaktura-Import-Template und kann von Admins direkt im Core hochgeladen werden. Der **erste** Klick auf „Excel herunterladen" markiert den Antrag jetzt als an eegFaktura übergeben; vor dem ersten Download erscheint ein Bestätigungs-Dialog. Weitere Downloads ändern den Vermerk nicht und lösen auch keinen Dialog mehr aus. Wer das xlsx nur als Backup oder für die Buchhaltungs-Ablage braucht, nutzt stattdessen den Button **„Datenweiterleitung"** mit frei konfigurierbaren Excel-Formaten. Im Detail-Header eines bereits übergebenen Antrags steht ab sofort eine Zeile „An eegFaktura übergeben am …".

**Feature: Genehmigte Anträge können jetzt abgelehnt werden**

Nach einem „Import zurücksetzen" landet ein Antrag wieder auf „Genehmigt". Bisher gab es in diesem Status keine Möglichkeit mehr, den Antrag final abzulehnen — der „Ablehnen"-Button fehlte. Jetzt erscheint er neben „In eegFaktura importieren" und „Manuell aktivieren …". Beim Klick muss eine Begründung eingegeben werden (wie bei jeder Ablehnung), und der Antrag landet auf „Abgelehnt". Die Mitgliedsnummer wurde bereits beim Reset-Import entfernt — keine separate Aktion nötig.

→ [Antrag ablehnen](05-admin-status.md)

_28. Mai 2026_

**Bug-Fix: SEPA-Mandatsreferenz + Mandatsdatum landen jetzt im Core**

Bei Anträgen, deren EEG das SEPA-Mandat **erst beim Import** versendet (Firmenlastschrift oder Privat-Mandat mit Option „Mandat bei Import"), hat das Onboarding bisher die Mandatsreferenz (= Mitgliedsnummer) und das Mandatsdatum (= Import-Tag) nur für das lokale PDF abgeleitet — im eegFaktura-Core blieben beide Felder leer und mussten von der Admin händisch nachgetragen werden. Behoben: die Werte werden jetzt VOR dem Core-POST persistiert und in das Payload-Feld `accountInfo` mitgesendet. Bestandsanträge VOR diesem Fix tragen die Werte zwar onboarding-seitig korrekt, im Core fehlen sie aber weiterhin — entweder via „Import zurücksetzen + neu importieren" überschreiben oder einmalig manuell im Core eintragen.

**Bug-Fix: „Zusatzangaben" lassen sich jetzt als Admin bearbeiten**

Im Admin-Edit-Form fehlten bisher die Eingabefelder für Beitrittsdatum, Personen im Haushalt, Wärmepumpe, Warmwasser elektrisch, E-Auto (inkl. Anzahl + Jahres-Kilometer), Genossenschaftsanteile und die Netzbetreiber-Vollmacht — sie waren nur in der Detail-Ansicht sichtbar. Jetzt gibt es eine eigene „Zusatzangaben"-Section zwischen Adresse und Zählpunkten. Welche Felder erscheinen, hängt von der EEG-Field-Config in den Einstellungen ab: Felder auf „Optional", „Pflicht" oder „Nur Admin" werden gerendert, Felder auf „Ausgeblendet" nicht. So bleibt das Verhalten konsistent mit dem Mitglieder-Formular. Wenn der E-Auto-Toggle deaktiviert wird, werden Anzahl und Jahres-Kilometer beim Speichern automatisch geleert. Der Zeitstempel der Netzbetreiber-Vollmacht wird beim ersten Setzen serverseitig vergeben und aus Audit-Gründen nicht entfernt.

→ [Antrag bearbeiten](04-admin-applications.md#antrag-bearbeiten)

**Bug-Fix: Aktivierungs-Mail erwähnte das Mandatsformular auch bei reiner Online-Zustimmung**

Mitglieder, die online der SEPA-Lastschrift zugestimmt hatten (ohne dass die EEG ein Papier-Mandat anbietet), bekamen mit der Beitrittsbestätigungs-Mail einen Hinweis-Block „SEPA-Lastschriftmandat — Mandatsreferenz: … bitte ergänze diese auf dem Mandatsformular". Es gibt aber gar kein Formular zum Ergänzen. Der Hinweis erscheint jetzt nur noch dann, wenn die EEG tatsächlich ein Mandat-PDF beim Submit verschickt (also bei `sepa_mandate_enabled = true` und vor dem Import).

→ [Beitrittsbestätigung](07-emails-and-pdfs.md)

_27. Mai 2026_

**Bug-Fix: Konfigurations-Import zeigt jetzt sofort die übernommenen Werte**

Beim Import einer Konfigurations-Datei (Stammdaten + Formular-Felder + Rechtsdokumente + Datenweiterleitung) zeigten die Tabs der Settings-Seite gelegentlich noch den Stand **vor** dem Import — vor allem im Tab „Formular-Felder", wenn dieser schon vorher geöffnet war. Tatsächlich war der Import erfolgreich in der Datenbank, nur das UI hatte den alten Stand zwischengespeichert. Behoben: nach einem erfolgreichen Apply werden alle Tabs der Settings-Seite automatisch neu geladen, ohne Browser-Refresh.

→ [Admin-Einstellungen — Konfiguration Import / Export](06-admin-settings.md#konfiguration-import-export)

**Bug-Fix: Antragsdetails verschwanden nach Admin-Bearbeitung**

Wenn ein Admin einen bestehenden Antrag im Edit-Form geöffnet und gespeichert hat, gingen die Zählpunkt-spezifischen Detailfelder (Verbrauch Vorjahr/Prognose, Einspeisung Prognose, PV-Leistung, Einspeisebegrenzung, Speichersteuerung-Frage, Wechselrichter-Hersteller + Leistung, Speichergröße) stillschweigend verloren — auch wenn der Admin diese Felder gar nicht angefasst hat. Behoben: die Felder bleiben jetzt bei jedem Save erhalten. Bestandsanträge, bei denen das Feld nach einer früheren Speicherung leer ist, müssen einmal manuell erneut eingegeben werden.

**Bug-Fix: Beitrittsbestätigungs-Mail fehlte bei automatischer Aktivierung**

Wenn ein Antrag über den **Aktivierungs-Check-Batch** (automatisch durch das Netzbetreiber-Routing) auf den Status „Aktiviert" wechselte, blieb die Beitrittsbestätigungs-Mail mit PDF aus. Nur der manuelle Admin-Klick auf „Aktivieren" hat sie verschickt. Behoben: beide Pfade verschicken jetzt die Mail. Wiederholungs-Check für die EEG zur Sicherheit: bereits aktivierte Mitglieder ohne empfangene Mail können über erneuten „Aktivieren"-Trigger einmalig nachgezogen werden — der Resend wird durch das Flag `activation_notification_sent_at` blockiert, sodass kein doppelter Versand passiert (das Flag muss in Ausnahmefällen manuell zurückgesetzt werden, sprich uns an).

**Bug-Fix: PDF zeigte „SEPA-Ermächtigung: Per E-Mail" trotz Online-Zustimmung**

Wenn die EEG kein zusätzliches SEPA-Mandat-PDF im Onboarding einbindet, der Antragsteller aber im Formular die SEPA-Lastschrift online angehakt hat, zeigte die Beitrittsbestätigung im Feld „SEPA-Ermächtigung" fälschlich „Per E-Mail". Steht jetzt korrekt **„Online-Zustimmung erteilt"**. Die Werte für die anderen SEPA-Varianten (Basislastschrift, Firmenlastschrift, Kein SEPA) sind unverändert.

→ [Anträge verwalten](04-admin-applications.md)

_26. Mai 2026_

**Bug-Fix: Admin-Detail zeigt jetzt auch die Zusatzangaben**

Im Antrags-Detail im Admin-Tool gab es bisher keine Anzeige für die konfigurierbaren Zusatzangaben (Beitrittsdatum, Personen im Haushalt, Wärmepumpe, E-Auto inkl. Anzahl + Jahres-km, Warmwasser elektrisch). Das Mitglied bekam diese Werte in seiner Submit-Bestätigungs-Mail aufgelistet, der Admin sah sie aber nirgends. Neue Karte „Zusatzangaben" rendert genau die Felder, die tatsächlich Werte enthalten — bleibt also unsichtbar für EEGs, die diese Felder nicht aktiviert haben.

→ [Anträge verwalten — Antrags-Detail](04-admin-applications.md)

**Bug-Fix: Resend-Bestätigungsmail enthält wieder alle Antragsdetails**

Der Admin-Button „Bestätigung erneut senden" verschickte eine stark reduzierte Mail: nur Name und EEG-Daten, ohne Zählpunkte, Adresse, Bankverbindung, Mitgliedstyp-Details. Behoben: die Resend-Mail ist jetzt inhaltsgleich zur initialen Submit-Mail (mit Ausnahme des SEPA-PDFs, das aus rechtlichen Gründen nicht neu erzeugt wird — die original-generierte Mandatsreferenz bleibt gültig).

**Bug-Fix: Beitrittsbestätigung-Download blieb nach Aktivierung verfügbar**

Sobald ein Mitglied in den Status „importiert" oder „aktiviert" wechselte, verschwand der Download-Button für die Beitrittsbestätigungs-PDF (und für den Excel-Export). Der Statusausbau für die Post-Import-Stati hat damals die Allow-List vergessen. Beide Downloads bleiben jetzt in allen Post-Approval-Status verfügbar — Admins ziehen den Excel-Export typischerweise erst nach dem Import zur Ablage.

→ [Anträge verwalten — Antrags-Detail](04-admin-applications.md)

_25. Mai 2026_

**Bug-Fix: EEG-Name in Stammdaten zeigt die Klar-Bezeichnung**

Im Admin-Bereich **Stammdaten** stand im Feld „EEG-Name" bisher der kurze interne Handle aus eegFaktura (z. B. `EEG-TEST`) statt der beschreibenden Bezeichnung (`Testenergiegemeinschaft EEG 1234`). Ursache: der Sync hat das falsche eegFaktura-Feld gelesen — den internen Handle statt der Beschreibung.

Behoben: Klick auf **„Aus eegFaktura aktualisieren"** zieht jetzt die Klar-Bezeichnung. Bestandsdaten werden beim nächsten Klick automatisch überschrieben.

→ [Admin-Einstellungen — Stammdaten](06-admin-settings.md)

**Bug-Fix: Tarif und Netzbetreiber fehlen nach Import im eegFaktura-Core**

Beim Import eines Mitglieds in den eegFaktura-Core wurden zwei Felder pro Zählpunkt nicht korrekt übergeben — mit dem Ergebnis, dass importierte Mitglieder im Core ohne den im Onboarding ausgewählten **Meter-Tarif** und ohne **Netzbetreiber-Zuordnung** angelegt wurden. Der Admin musste beides nachträglich im Core-UI manuell ergänzen.

Behoben:

- **Meter-Tarif** wird jetzt korrekt mitgesendet und pro Zählpunkt im Core gesetzt.
- **Netzbetreiber-ID** wird aus der Zählpunktnummer abgeleitet (E-Control-Standard: `AT` + 6-stelliger Netzbetreiber-Code, z. B. `AT003000` = Netz Oberösterreich). **Netzbetreiber-Name** wird zusätzlich aus dem Core-Stamm aufgelöst.

**Wichtig für BEGs (Bürgerenergiegemeinschaften):** jeder Zählpunkt wird unabhängig aufgelöst — Zählpunkte aus mehreren Netzgebieten in einer Mitgliedschaft funktionieren ohne Sonderkonfiguration.

→ Bereits importierte Mitglieder sind nicht betroffen; der Fix wirkt nur auf Neu-Importe. Bestehende Einträge ohne Tarif/Netzbetreiber im Core bleiben unverändert und müssen weiterhin manuell nachgezogen werden (oder per `/reset-import` → erneuter Import).

_24. Mai 2026_

**Saubere Erfassung: „Umsatzsteuerpflichtig?"-Checkbox bei Unternehmen + Vereinen**

Bei den Mitgliedstypen **Unternehmen** und **Verein** gibt es jetzt eine explizite Checkbox „… ist umsatzsteuerpflichtig (Regelbesteuerung)". Das UID-Eingabefeld erscheint nur, wenn das Häkchen gesetzt ist. So können auch Kleinunternehmer, die zufällig eine UID besitzen (z. B. für innergemeinschaftliche Erwerbe), nicht aus Reflex eine UID eintragen und damit fälschlich als regelbesteuert eingestuft werden. **Gemeinden** bekommen den Toggle bewusst nicht — dort wird die USt-Differenzierung über die Zählpunkte (Hoheitsbereich vs. Betrieb gewerblicher Art) abgewickelt.

→ [Mitglieder-Registrierung — Mitgliedstyp & USt-Pflicht](02-member-registration.md#schritt-2-mitgliedstyp-auswahlen)

**Mitgliedstypen vereinfacht — Kleinunternehmer entfällt als eigener Typ**

Der Mitgliedstyp **Kleinunternehmer** existiert nicht mehr als eigene Auswahl. Stattdessen wählt das Mitglied **Unternehmen** und lässt die UID-Nummer leer — das signalisiert dem System automatisch die Kleinunternehmerregelung (§ 6 Abs 1 Z 27 UStG, 0 % USt.). Mit ausgefüllter UID greift der reguläre Unternehmens-Pfad (20 % USt.). Bestehende Anträge mit altem Typ wurden automatisch auf `company` migriert.

→ [Mitglieder-Registrierung — Mitgliedstyp auswählen](02-member-registration.md#schritt-2-mitgliedstyp-auswahlen)

**USt.-Hinweise aus dem Dropdown entfernt**

Die USt.-Sätze stehen nicht mehr in den Optionen des Mitgliedstyp-Dropdowns — sie waren bei Misch-Typen (Gemeinde, Verein, Unternehmen mit/ohne Kleinunternehmerregelung) ohnehin nur ein grober Hinweis. Die tatsächliche umsatzsteuerliche Einordnung ergibt sich aus den Folgefeldern (z. B. UID-Nummer bei Unternehmen) und wird zwischen Mitglied und EEG geklärt.

**Neue Funktion: Konfiguration sichern und übertragen**

Du kannst die komplette Konfiguration einer EEG (Stammdaten-Settings, Formular-Felder, Rechtsdokumente, Datenweiterleitungs-Configs) als **JSON-Datei** sichern und auf andere EEGs übertragen. Nützlich um:

- mehrere EEGs auf eine gemeinsame Grund-Konfiguration zu bringen,
- vor einem riskanten Änderungs-Schub den Ist-Zustand zu sichern (Apply ist nicht automatisch reversibel),
- Konfigurations-Stände nachvollziehbar in Git oder einem Backup-System zu halten.

Beim Import zeigt eine **Diff-Vorschau** pro Sektion was sich ändert (hinzugefügt / modifiziert / entfernt / unverändert). Du kannst einzelne Sektionen aus- oder abwählen.

→ [Admin-Einstellungen — Konfiguration Import / Export](06-admin-settings.md#konfiguration-import-export)

**Bug-Fix: Antrag für Vereine/Unternehmen blockiert wegen fehlendem Geburtsdatum**

Wenn eine EEG das Feld **Geburtsdatum** als Pflichtfeld konfiguriert hatte, scheiterten Vereins- und Unternehmens-Anträge mit „Geburtsdatum ist erforderlich" — obwohl das Feld im Formular für diese Typen gar nicht angezeigt wird. Behoben: der Pflicht-Check gilt jetzt nur noch für natürliche Personen (Privatperson, Landwirt). Analoge Korrektur für UID-Nummer (nur für Unternehmen, Gemeinde, Verein verlangt).

_23. Mai 2026_

**Neue Funktion: Datenweiterleitung an externe Systeme**

Mit der **Datenweiterleitung** kannst du Antragsdaten an externe Systeme weitergeben — aktuell als **Excel/CSV-Export** mit konfigurierbarem Feldsatz. Pro EEG legst du fest, welche Felder enthalten sind, in welcher Reihenfolge sie stehen und mit welcher Spaltenüberschrift sie erscheinen.

Auslösen kannst du eine Weiterleitung entweder:

- **aus der Antragsliste** per Bulk-Aktion auf mehrere ausgewählte Anträge,
- **aus dem Antragsdetail** für einen einzelnen Antrag.

Jobs laufen asynchron im Hintergrund — eine Übersicht aller Läufe inkl. Download der Ergebnisdatei und Fehler-Diagnose findet sich im Job-Tab. Bei sensiblen Feldern (IBAN, Geburtsdatum) zeigt die UI eine DSGVO-Warnung. Weitere Plugins (Zoho, HubSpot, …) sind als Folge-Phasen geplant.

→ [Admin-Einstellungen — Datenweiterleitung](06-admin-settings.md#datenweiterleitung)
→ [Anträge verwalten — Massenaktionen](04-admin-applications.md#massenaktionen)

_21. Mai 2026_

**Ansprechperson für Organisationen**

Bei Unternehmen, Gemeinden und Vereinen kannst du jetzt eine **Ansprechperson** erfassen — Name, E-Mail und Telefon der konkreten Kontaktperson der Organisation. Wird im Formular per Master-Checkbox ein-/ausgeblendet, damit der Block nur erscheint wenn relevant.

→ [Mitglieder-Registrierung — Persönliche Daten](02-member-registration.md#schritt-3-personliche-daten-eingeben)

**Abweichende Rechnungs-E-Mail für Organisationen**

Bei Org-Mitgliedstypen kann jetzt zusätzlich eine separate **Rechnungs-E-Mail** angegeben werden — unabhängig von der allgemeinen Kontakt-Adresse. Im Admin-Field-Editor zeigen Badges (`+Ansprechperson`, `+Rechnungs-E-Mail`), unter welcher Bedingung das jeweilige Feld im Formular wirklich greift.

→ [Admin-Einstellungen — Formular-Felder](06-admin-settings.md#formular-felder-zahlpunktfelder)

**Netzbetreiber-Info-Seite im Beitrittsbestätigungs-PDF**

Wenn deine EEG die Netzbetreiber-Vollmacht aktiviert hat, kannst du jetzt Netzbetreiber-spezifische Hinweise (Anleitungs-Texte, Kontaktdaten, Portal-URLs) in den Einstellungen hinterlegen — diese erscheinen automatisch auf einer zusätzlichen Seite des Beitrittsbestätigungs-PDFs, das das Mitglied nach Annahme bekommt. Außerdem zwei neue konfigurierbare Felder im Mitgliedsformular:

- **Netzbetreiber Kundennummer** — die Vertragsnummer des Mitglieds beim Netzbetreiber
- **Inventarnummer eines Zählers** — eine eindeutige Kennung am Zähler

Beide nur sichtbar wenn die Netzbetreiber-Vollmacht aktiviert ist (Badge `+Vollmacht` im Admin-Editor).

→ [Admin-Einstellungen — Spezielle konfigurierbare Felder](06-admin-settings.md#spezielle-konfigurierbare-felder)
→ [E-Mails & PDFs — Beitrittsbestätigung](07-emails-and-pdfs.md)

**Hilfetexte am Mitgliedsformular**

- Neuer Hilfetext zur **UID-Nummer** im öffentlichen Registrierungsformular
- Hilfetext mit USt-Erklärung pro Mitgliedstyp
- „Titel" umbenannt in „Titel vor" (Symmetrie zu „Titel nach")
- Hilfetexte für „Titel vor" und „Titel nach"

_20. Mai 2026_

**Mitglieder-Registrierung: UID-Nummer für Vereine jetzt optional**

Bisher wurde die UID-Nummer bei Vereinen vom Validator als Pflichtfeld behandelt — fachlich falsch, da nicht jeder Verein eine UID hat. Das Feld ist jetzt optional und kann leer gelassen werden.

_19. Mai 2026_

**Aktivierungs-Modus pro EEG konfigurierbar**

*Inzwischen geändert: Variante B aktiviert erst, wenn mindestens ein Zählpunkt beim Netzbetreiber aktiv ist (12. Juli 2026).*

Steuert, wann ein Antrag automatisch von „Bereit zur Aktivierung" auf „Aktiviert" wechselt. Zwei Varianten:

- **Variante A (Default):** Mitglied im eegFaktura-Core hat Status `ACTIVE` — klassisches Verhalten.
- **Variante B:** Mindestens ein Zählpunkt im Core hat eine laufende Netzbetreiber-Anmeldung. Aktiviert das Mitglied bereits sobald die EDA-Meldung beim Netzbetreiber gestartet ist, ohne den Abschluss abzuwarten.

Beim Übergang auf „Aktiviert" wird die volle Beitrittsbestätigungs-Mail mit PDF versandt.

→ [Admin-Einstellungen — Aktivierungs-Kriterium](06-admin-settings.md#aktivierungs-kriterium)

**Manueller Skip-Import — Ausnahmefall `approved → activated`**

Falls ein Mitglied im eegFaktura-Core bereits manuell angelegt/überschrieben wurde und der reguläre Import-Pfad übersprungen werden soll, gibt es jetzt im Detail-View den Button **„Manuell aktivieren …"** als Ausnahmefall.

→ [Statusverwaltung — Ausnahmefall: approved → activated](05-admin-status.md#ausnahmefall-approved-activated-manueller-skip-import)

**Teilnahmefaktor pro EEG konfigurierbar**

Pro EEG steuerst du jetzt ob der **Teilnahmefaktor (%)** im Mitgliedsformular sichtbar ist, ob ihn das Mitglied ändern darf oder ob er fest auf 100 % steht. Bei Hidden/Admin-Vorbefüllung wird der Wert serverseitig automatisch auf 100 % gesetzt — Beitrittsbestätigung, Mail und Excel-Export zeigen ihn unverändert.

→ [Admin-Einstellungen — Formular-Felder](06-admin-settings.md#formular-felder-zahlpunktfelder)

_18. Mai 2026_

**SEPA-Mandat-Datum auf Übermittlungstag vorbefüllt**

Beide SEPA-Mandate (Basislastschrift CORE und B2B-Firmenlastschrift) zeigen im Unterschriftsfeld jetzt das **Datum der Übermittlung** vorbefüllt. Das Mitglied trägt nur noch Ort + Unterschrift ein. Das Datum wird im Antrags-Detail unter „Mandatsdatum" angezeigt und beim Faktura-Import als Mandate-Date mitgeführt.

**Zählpunkt-Prefix pro EEG konfigurierbar**

Wenn die Zählpunkte deiner EEG mehrheitlich vom selben Netzbetreiber + PLZ-Bereich kommen, kannst du in den Einstellungen einen **festen Prefix** pro Richtung (Verbraucher / Einspeisung) hinterlegen. Das Mitglied tippt dann nur noch die individuellen letzten Stellen — der Prefix ist gelockt und kann nicht überschrieben werden. Beim Verlassen des Eingabefelds werden fehlende Stellen automatisch mit führenden Nullen ergänzt.

→ [Admin-Einstellungen — Zählpunkt-Prefixes](06-admin-settings.md#zahlpunkt-prefixes)
→ [Mitglieder-Registrierung — Zählpunkte](02-member-registration.md#schritt-6-zahlpunkte-angeben)

**Zählpunkt-Format 2-6-5-20 in PDF + Mail**

Die Zählpunkt-Nummer wird jetzt überall in der offiziellen E-Control-Gruppierung `AT 003100 00000 12345678901234567890` angezeigt (PDFs, Bestätigungs-E-Mails, Admin-Detail-View).

**Bankname als konfigurierbares Feld pro EEG**

Bisher war der Bankname fest sichtbar im Bankverbindungs-Block. Jetzt steuerst du pro EEG ob er ausgeblendet, optional oder Pflicht ist. Default: Optional (bewahrt heutiges Verhalten).

**Firmenbuchnummer optional für Unternehmen**

Bisher Pflichtfeld bei `memberType=company`, jetzt durchgehend optional (auch wenn EEG-Feld-Config sie als „Pflicht" markiert hat).

_17. Mai 2026_

**Erzeugungsform + Batterie-Felder**

Erzeuger-Zählpunkte fragen jetzt die **Erzeugungsform** (PV / Wasser / Wind / Biomasse) ab und — bei PV — optional Batteriespeicher-Daten (Größe, Wechselrichter-Hersteller, Speichersteuerungs-Einverständnis). Alle Felder sind pro EEG konfigurierbar; die Sichtbarkeit ist typabhängig und wird im Admin-Editor mit farbigen Badges (`[Verbraucher]`, `[Einspeisung]`, `[PV]`, `[+Speicher]`, etc.) sofort sichtbar gemacht.

→ [Mitglieder-Registrierung — Zählpunkte](02-member-registration.md#schritt-6-zahlpunkte-angeben)
→ [Admin-Einstellungen — Typabhängige Sichtbarkeit](06-admin-settings.md#typabhangige-sichtbarkeit-badges)

**Energiefelder pro Zählpunkt**

Die früheren Application-Level-Felder „Verbrauch Vorjahr/Prognose", „Einspeisung Prognose" und „PV-Leistung (kWp)" werden jetzt **pro Zählpunkt** abgefragt — direkt im jeweiligen Zählpunkt-Block des Formulars. Zusätzlich neu: **Einspeiselimit (kW)** für Anschlüsse mit begrenzter Einspeise-Leistung.

**B2B-SEPA-Firmenlastschrift mit Mandatsreferenz beim Import**

*Der Status „Warte auf Bank-Bestätigung“ ist inzwischen entfallen (9. Juni 2026).*

Für Unternehmens-Anträge mit B2B-SEPA-Mandat kommt das Mandat-PDF jetzt erst beim Import mit der zugewiesenen **Mitgliedsnummer als Mandatsreferenz** (notwendig damit das Mandat digital signiert werden kann — ein nachträglich modifiziertes Mandat hätte eine ungültige Signatur). Bis dahin wartet der Antrag im Status **„Warte auf Bank-Bestätigung"** auf die Rückmeldung des Mitglieds.

→ [Statusverwaltung — Post-Import-Stati](05-admin-status.md#post-import-stati)

**EEG-Umzuordnung im Admin**

Falls ein Antrag fälschlich in der falschen EEG gelandet ist (Mitglied hat den falschen RC-Link verwendet), kannst du ihn jetzt — solange er noch in der Review-Phase ist — direkt in eine andere EEG umzuordnen, ohne dass das Mitglied neu einreichen muss.

→ [Statusverwaltung — EEG umzuordnen](05-admin-status.md#eeg-umzuordnen)

**E-Mail an Mitglied bei Ablehnung und Info-Anfrage**

Bei den Status-Wechseln **Ablehnen** und **Info benötigt** wird die Begründung jetzt 1:1 im E-Mail-Body an das Mitglied übermittelt — kein generischer Text mehr, sondern dein konkreter Hinweis.

→ [Statusverwaltung — Ablehnen](05-admin-status.md#ablehnen-rejected)
→ [Statusverwaltung — Rückfragen stellen](05-admin-status.md#ruckfragen-stellen-needs_info)

**E-Fahrzeug-Detailerfassung**

Bei „E-Auto vorhanden = Ja" werden jetzt zusätzlich **Anzahl E-Fahrzeuge** und **Jahres-Kilometer** abgefragt.

**Netzbetreiber-Vollmacht pro EEG konfigurierbar**

Ob das Mitglied die EEG bevollmächtigt, beim Netzbetreiber für es zu handeln (z. B. bei Netz OÖ erforderlich), ist jetzt pro EEG ein- oder ausschaltbar.

**Titel-Nach + abweichende Adresse pro Zählpunkt**

Neue optionale Felder:

- **Titel nach** (z. B. „BSc", „MBA") als Pendant zum bisherigen Titel-Vor
- **Bankname** im öffentlichen Formular sichtbar
- **Abweichende Adresse pro Zählpunkt** — falls ein Zählpunkt nicht an der Wohnadresse liegt, kann pro Zählpunkt eine eigene Adresse angegeben werden

---

## Zur Doku selbst

Die **Doku-Site** ist jetzt eine echte Website mit:

- **Linke Sidebar** mit allen Seiten + Inhaltsverzeichnis je Seite
- **Such-Funktion** in der Header-Leiste
- **Light/Dark-Modus** (Toggle rechts oben — folgt standardmäßig dem Browser-Setting)
- **Klickbare „Edit"-Links** auf jeder Seite — führen direkt zum Markdown auf GitHub
- **Mermaid-Diagramme** statt ASCII-Skizzen für die Statusübergänge
- **Section-Screenshots** für die wichtigsten UI-Bereiche — neben der jeweiligen Beschreibung

URL: **<https://gemeinstrom.github.io/eegfaktura-member-onboarding/>**

Wenn dir Inhalts-Lücken auffallen oder ein Screenshot veraltet aussieht, gib Bescheid.
