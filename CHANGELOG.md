# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden hier dokumentiert.
Format basiert auf [Keep a Changelog](https://keepachangelog.com/de/1.0.0/).

> Die Versionsnummern im CHANGELOG sind unabhängig von den Git-Tags vergeben,
> da die ursprünglichen Tags nicht konsistent nummeriert wurden.

---

## [Unreleased]

## 2026-12-21

Deployed: Test und Prod, `sha-2523e68` (v1.56.0; #284–#290 seit v1.55.2), Migration 000108 (Schema 108); danach `sha-3c66a16` (v1.56.1; #291) und `sha-fdf60dd` (v1.56.2; #292), jeweils ohne Migration.

### PROJ-150: Links zwischen Startseite, Verwaltung und Handbuch

- Startseite, Impressum, Datenschutz: Fuß mit „Für Energiegemeinschaften: Verwaltung · Handbuch“; der eegFaktura-Schriftzug im Kopf führt zur Startseite, ebenso auf der E-Mail-Bestätigung und den Fehlerseiten der Anmeldeseite. Das Anmeldeformular selbst bleibt ohne Link.
- Verwaltung: Menüpunkt „Handbuch“ (öffnet das User-Guide in neuem Tab).
- Einstellungen → Allgemein: Registrierungslink der EEG unter „Mitgliederregistrierung aktiv“, mit Kopieren-Knopf.

### PROJ-148 Nachtrag: Kontrollzeile der Zählpunktnummer am Handy größer

- Die vollständige Zählpunktnummer unter dem Feld (nur unter `sm`) steht jetzt in `text-sm` (14 px) statt `text-xs` (12 px); Gruppen brechen bei Bedarf ganzzahlig um.

### Beitrittsformular: Zählpunktnummer in Fünfergruppen (PROJ-148)

- Maske und Kontrollzeile am Handy teilen die 20-stellige Zählpunktnummer in Fünfergruppen: `AT 003100 00000 00000 00000 00990 02210` statt `AT 003100 00000 00000000000099002210`. Gespeichert wird weiter ohne Leerzeichen.
- Damit die Nummer ab 640 px Breite ganz ins Feld passt (auch mit der breiteren Mac-Schrift): Feld 310 statt 300 px, Schrift durchgehend 12 px (vorher ab 768 px 14 px), Faktor-Feld 96 statt 112 px.
- Admin-Ansicht, Mails und PDFs unverändert.

### Datenfreigabe-Erinnerung: zusätzliche Zählpunkte bei mehreren Anträgen (PROJ-147)

- Ist ein Mitglied in eegFaktura mit mehreren Anträgen („Bereit zur Aktivierung“/„Aktiviert“) verknüpft, nennt jetzt die Erinnerung zum ältesten Antrag (`created_at`, dann ID) die wartenden Zählpunkte, die nur in eegFaktura angelegt sind. Vorher wurden sie in diesem Fall nie erinnert (QA-Befund). Zählpunkte der anderen verknüpften Anträge erscheinen dort nicht; deren eigene Erinnerung bleibt unverändert.
- Gilt gleich in der Liste nach dem Aktivierungs-Check, im Sammelversand und im Einzelversand aus dem Antrag.

### Datenfreigabe-Erinnerung: QA-Befunde (PROJ-147)

- Aktivierungs-Check: Kann die Liste „Datenfreigabe ausständig“ für eine EEG ohne Anträge in `ready_for_activation` nicht geladen werden (z. B. eegFaktura nicht erreichbar), nennt die Antwort die EEG im neuen Feld `consentListFailed`; die Anträge-Seite zeigt eine Warnung mit der RC-Nummer. Vorher landete der Fehler nur im Server-Log und war nicht von „niemand wartet“ zu unterscheiden.
- Dialog: Nach einem Neustart der Zählung zeigt die Zeile „Erinnert: 0/3“ mit dem Datum der letzten Erinnerung statt „Noch nicht erinnert — letzte Erinnerung am …“. Die Antragsdetailseite zeigt das Feld „Erinnerung Datenfreigabe“ dann ebenfalls (vorher nur bei Zähler > 0).

### Eckenrundung der Anmeldeseite je EEG (PROJ-149)

- `brand_theme` bekommt den optionalen Schlüssel `radius` (`none`/`sm`/`md`/`lg`), Auswahl „Ecken“ im eigenen Theme (Pro). Validator `ValidateBrandTheme` lehnt andere Werte mit 400 ab, auch beim Configexport-Import. Die rem-Werte (0 / 0,375 / 0,5 / 0,75) stehen nur in `src/lib/brand-presets.ts`; `themeStyleBlock` setzt `--radius` nur aus dieser Liste. Keine Migration, `v` bleibt 1; fehlender Schlüssel = eckig wie bisher.
- Theme ohne Farbschlüssel (nur Schrift und/oder Ecken) übernimmt die Vorlagen-Variablen 1:1. Vorher wurden die Nebenfarben (Rahmen, gedämpfte Töne) neu abgeleitet und wichen sichtbar ab — betrifft EEGs mit eigenem Theme nur aus Schriftart.
- Vorlage laden behält die Rundung; Live-Vorschau zeigt sie (mit Beispiel-Eingabefeld). Kontrollkästchen höchstens 4 px rund.
- Fußzeile der Anmeldeseite immer „Powered by eegFaktura“; `isNonDefaultBrandTheme`/`isNonDefaultBrandPreset` entfernt.
- Edition-Liste: „Eigene Farben, Schrift und Ecken“. Admin-Bereich, Mails und PDFs unverändert.

### Beitrittsformular: mobil, Fehler und Ordnung (PROJ-148)

- Zählpunkt-Feld: unter `sm` volle Breite in eigener Zeile und 16 px Schrift (vorher feste 300 px, ragte bei 375 px über die Karte; iOS zoomte beim Fokus). Ab `sm` unverändert. Weil die 33-stellige Nummer bei 16 px erst ab etwa 430 px Breite ganz ins Feld passt, steht sie unter `sm` zusätzlich als Kontrollzeile (12 px, Gruppierung 2-6-5-20) unter dem Feld.
- Fehler: Feldfehler mit Icon und `role="alert"`, Felder mit Fehler bekommen einen roten Rahmen (`aria-invalid`), auch Faktor und Ja/Nein-Frage der Mehrfachteilnahme. Der erste Fehler wird fokussiert (bei Containern das erste bedienbare Element). Fehlende Zustimmungen zu Pflicht-Dokumenten der EEG erscheinen jetzt gleichzeitig mit den Feldfehlern statt erst, wenn alle Felder gültig sind; die Seite scrollt zum ersten Fehler in Seitenreihenfolge. `FormMessage` (`ui/form.tsx`) zeigt Icon und `role="alert"` auch im Admin.
- Ordnung: Kartentitel als `h2` und etwas größer, „* Pflichtfelder“ am Anfang des Formulars, `aria-required` an Pflichtfeldern, mobil `p-4` in den Karten, Kopf der Anmeldeseite so breit wie der Inhalt und unter `sm` Logo über dem Namen. „Sie“ im SEPA-Hinweis auf Du umgestellt.
- Nur Frontend, keine Änderung an API, Datenbank oder Theme-Farben.

### Erinnerung zur Datenfreigabe auch für Mitglieder nur in eegFaktura (PROJ-147)

- Aktivierungs-Check: Für EEG-Admins fragt er jetzt jede Pro-EEG bei eegFaktura ab und liefert `awaitingConsentCoreOnly`. Das sind Teilnehmer ohne verknüpften Antrag in „Bereit zur Aktivierung“/„Aktiviert“, deren Zählpunkte auf die Datenfreigabe warten. Der Dialog „Datenfreigabe ausständig“ zeigt sie im Abschnitt „Nur in eegFaktura (ohne Antrag)“, gemeinsames Senden.
- `POST /api/admin/applications/consent-reminders` nimmt zusätzlich `participants: [{rcNumber, participantId}]` an (zusammen höchstens 5). Erlaubt nur für die Admins der eigenen EEG, nur in Pro. Die Mail geht mit derselben Vorlage an die E-Mail-Adresse aus eegFaktura. „Sie“ bei `businessRole = EEG_BUSINESS` (auch Vereine/Gemeinden, wenn so in eegFaktura geführt), in der Fußzeile die Mitgliedsnummer.
- Migration 000108: Die Zähler-Tabelle `core_participant_consent_reminder` und das Protokoll `core_participant_consent_reminder_log` speichern nur die eegFaktura-Kennung, Zähler und Zeitpunkte, keine Namen, E-Mail-Adressen oder Zählpunkte. Das Protokoll bleibt bis zum Löschen der EEG. Rein additiv.
- Erinnerung zum Antrag:
  - Zählpunkte, die nur in eegFaktura angelegt sind, zählen mit, wenn genau ein Antrag mit dem Teilnehmer verknüpft ist.
  - Wartezeit je Zählpunkt: ein Antrags-Zählpunkt 7 Tage nach dem Import, ein eegFaktura-Zählpunkt 7 Tage nach `modifiedAt`. Ist das Datum unbekannt, wird nicht erinnert.
- „Wartet“ heißt jetzt `status = INIT` und `processState = PENDING`. Abgemeldete Zählpunkte mit stehengebliebenem `PENDING` lösen keine Erinnerung mehr aus.
- Wartet nichts mehr, beginnt die Zählung beim Check neu (nur Pro). Das Datum der letzten Erinnerung bleibt stehen (7-Tage-Abstand), beim Antrag mit Eintrag im Status-Protokoll. Liefert eegFaktura keine Teilnehmer, wird nichts zurückgesetzt.
- Antragsansicht: Gesperrt wird nur noch nach Anzahl und Abstand. Die Wartezeit prüft der Server beim Senden.
- Der Check-Endpunkt verlängert die Antwortfrist auf 58 s.
- Mail-Fußzeile in der förmlichen Fassung korrigiert („weil Sie Mitglied … sind“).

### Zustimmungsdialog: Bestätigungen oben, EEGs ohne Buchung in einer Zeile (PROJ-144)

- Die gemeinsamen Bestätigungen (AGB, AVV, Vertretungsbefugnis) stehen vor der Liste der EEGs statt unter der letzten. Bei vielen EEGs lagen sie außer Sicht, und jedes „Zustimmen“ blieb ohne Erklärung grau (Rückmeldung einer EEG-Betreuerin mit mehreren EEGs). Neben einem grauen „Zustimmen“ steht jetzt, was fehlt (Edition und/oder Bestätigungen).
- EEGs ohne Buchung bekommen keinen eigenen Block mehr, sondern eine Zeile „Noch nicht gebucht“ mit Links zur Buchung und dem Hinweis, was ab dem Stichtag gilt (Formular zu, Statusänderungen gesperrt; Datum aus `lockFrom`).
- Streifen und automatisches Öffnen nur noch für EEGs, die etwas tun müssen: gebucht (oder Buchung eingereicht) oder mit aktivem Anmeldeformular. EEGs ohne Buchung und mit ausgeschaltetem Formular zählen nicht mehr; „Jetzt bestätigen“ im Antrag öffnet den Dialog weiterhin für alle.
- Nur Frontend, keine Änderung an API oder Sperre.

## 2026-12-20

Deployed: Test und Prod, `sha-021525e` (v1.55.0; #241–#281 seit v1.54.2), Migrationen 000103–000107 (Schema 107); danach `sha-e28eee7` (v1.55.1; #282) und `sha-f184f22` (v1.55.2; #283), ohne Migration.

### Kostenkarte: Hinweis auf den Abrechnungsstart

- Liegt das laufende Quartal ganz vor dem Abrechnungsstart (Q4/2026), sagt die Karte „Aktivierungs-Kosten“ im Tab Rechnungen: „Verrechnet werden erste Aktivierungen ab dem 01.01.2027 – in diesem Quartal fällt kein Entgelt an.“ Neues Feld `billingStartsAt` in der Projektion.
- Beträge in der Karte im österreichischen Format (`€ 1,00` statt `EUR 1.00`).

### Zustimmungsdialog: Bestätigungen nur, wenn zugestimmt werden kann

- Der Block „Bestätigungen (gelten für „Zustimmen“)“ erscheint nur noch, wenn mindestens eine EEG im Dialog zustimmen kann (gebucht und Preise hinterlegt). Bei EEGs ohne Buchung, mit Buchung in Prüfung oder ohne Preise standen die Häkchen bisher ohne Knopf da.

### Texte vor dem Prod-Release (Gesamt-Review 2026-12-20)

- AGB 1.1 und AVV 1.1 vor der Veröffentlichung präzisiert; Prüfsummen neu.
- Datenschutzerklärung: neuer Abschnitt für Energiegemeinschaften und ihre Administratoren.
- Edition-Wechsel-Dialog, Zustimmungsdialog und Kostenvorschau: Wortlaut zu Pro-Preis und Bagatellgrenze an AGB und Preisblatt angeglichen.

### Einzelne EEGs kostenlos stellen (PROJ-146)

- Der Owner kann im Tab „EEGs“ der Plattform-Abrechnung eine EEG kostenlos stellen bzw. das aufheben, jeweils mit Pflicht-Grund (10–500 Zeichen); Grund und Person stehen im Abrechnungs-Audit-Log (`billing_exempt_set`), in derselben Transaktion wie der Schalter.
- Maßgeblich ist der Stand beim Rechnen eines Quartals: Ein kostenlos gestelltes Quartal bekommt den Vermerk `billing_exempt` (Zählungen bleiben, Summen 0, kein Übertrag; ein offener Übertrag verfällt), es entsteht weder Rechnung noch Vorschau. Quartale mit Rechnung zur Freigabe oder freigegebener Rechnung bleiben unverändert.
- Live schalten, Mandats-PDF und Mandat erfassen gibt es für kostenlos gestellte EEGs nicht (Knöpfe ausgeblendet, Server `409 billing_exempt`). Fehlt `exempt` im Request, antwortet der Server 400 statt die Befreiung still aufzuheben.
- Der Audit-Eintrag je EEG im Quartalslauf nennt jetzt den Vermerk (`note`), warum keine Rechnung entstand (auch für Gratis-Aktivierungen, Übertrag, keine Aktivität).
- Die EEG sieht im Tab „Rechnungen“ „Eure EEG nutzt die Plattform kostenlos.“ statt der Kosten-Vorschau, im Edition-Wechsel „kostenlos“ statt Preisen; die API liefert dafür keine Beträge. Buchung, Zustimmung und Sperren bleiben unverändert.
- Migration 000107: Spalte `registration_entrypoint.billing_exempt`, Perioden-Vermerk `billing_exempt`.

### AGB/AVV 1.1: Angaben ergänzt (Entwurf, noch nicht veröffentlicht)

- AGB 1.1 und Impressum: UID ergänzt; AGB 1.1 verlinkt das Impressum.
- AVV 1.1: Link zum Feldkatalog im öffentlichen Handbuch.
- AVV 1.1, Anhang A: VfEEG mit Vereinsname, ZVR und Sitz; Rechenzentrum Peter Rauter GmbH, Österreich; Platzhalter zur Rolle von VfEEG beim Kernsystem entfernt (Text ist in beiden Fällen zutreffend); Datensicherung bei Wasabi Technologies (USA), Speicherort Frankfurt, beim Anbieter verschlüsselt gespeichert, als Drittland gekennzeichnet (Grundlage: Standardvertragsklauseln im Wasabi-DPA).
- AVV 1.1, Anhang B: Zusage zur Datenträger-Verschlüsselung durch belegte Aussage ersetzt (Sicherungen beim Speicheranbieter verschlüsselt).
- AGB/AVV 1.1 und Preisblatt auf das notwendige Minimum gekürzt: keine festen Fristen für Meldungen, Tests und Prüfungen, keine Wartungsankündigung, keine gegenseitige Geheimhaltung, keine Kopie der Unterauftragsverarbeitungsverträge, kein Aussetzungs- und Sonderkündigungsrecht; Fassungen bleiben während der Laufzeit und drei Jahre danach abrufbar.
- AGB 1.1: Preise zuzüglich gesetzlicher Umsatzsteuer (derzeit keine); Haftung bei nicht krass grober Fahrlässigkeit höchstens 10.000 € je Schadensfall, ohne entgangenen Gewinn, Verjährung ein Jahr; Änderungen per Widerspruchslösung, ausdrückliche Zustimmung nur noch für Entgelterhöhungen und Abrechnung zulasten der Gemeinschaft; Kündigungsrecht des Anbieters bei Widerspruch; bei Zahlungsverzug Sperre von Formular und Statusänderungen, Kündigung ab 30 Tagen Verzug; Bagatellbetrag bei Vertragsende wird verrechnet; eingeschränkter Betrieb ohne Zustimmung endet am 31. März 2027 mit dem Vertrag.
- AVV 1.1: IP-Adresse und Browsermerkmale der Formularnutzer sowie abweichende Kontoinhaber ergänzt; Zählen der Aktivierungen für die Abrechnung als Ausnahme vom Verbot eigener Zwecke; Kündigungsrecht beider Parteien bei Widerspruch gegen einen Unterauftragsverarbeiter.
- Zustimmungsdialog und Bestätigungs-PDF an die neuen Texte angepasst (eingeschränkter Betrieb bis 31. März 2027; Umsatzsteuer-Hinweis).
- Prüfsummen von AGB 1.1, AVV 1.1 und Preisblatt 1.0 neu; Test-Zustimmungen zum alten Entwurf passen damit nicht mehr.
- Nach Review: Haftung in § 11 widerspruchsfrei (unbeschränkt nur bei Vorsatz, krass grober Fahrlässigkeit und Personenschäden), Kündigung bei Widerspruch mit einem Monat Frist, Verschiebung genutzter Funktionen in eine höhere Edition braucht Zustimmung; AVV: Folge eines Widerspruchs gegen Unterauftragsverarbeiter geregelt, Kontrollen nur bei unzureichenden Nachweisen oder Anlass, Regress im Innenverhältnis nach § 11 AGB, AVV-Änderungen zu Zwecken, Datenkategorien und Drittländern nur mit Zustimmung; Umsatzsteuer- und Abrufbarkeits-Hinweise in Zustimmungsdialog und PDF angeglichen.
- Zweiter Review: Vertrag kommt mit Freischaltung der Buchung zustande (AVV ab Absenden); verrechnet wird je Mitgliedsantrag; Export-Zusagen auf den Export je Antrag beschränkt (Sammel-Export ist Pro); Rückgabe nach Vertragsende in maschinenlesbarem Format; Umsatzsteuer ist keine Entgelterhöhung; Zugangsregel für E-Mails; Kündigungsfristen ausdrücklich abweichend von § 7 Abs. 2; Anhang B (TLS, Keycloak, Wasabi) und Löschumfang präzisiert; Feldkatalog ohne URL.
- Kleinunternehmer ab 1. Jänner 2027; für Gemeinschaften ohne Buchung (kein AVV) nimmt das Anmeldeformular ab 1. Jänner 2027 erst nach der Buchung wieder Anträge an (Text in AGB § 15 Abs. 3 und Zustimmungsdialog; die Sperre selbst kommt mit eigenem PR).

### Formular gesperrt für EEGs ohne Buchung (PROJ-144)

- Ab dem Stichtag der Zustimmungs-Sperre (`TERMS_LOCK_FROM`) nimmt das öffentliche Formular einer EEG, die die Plattform nie gebucht hat, keine Anträge an: Ohne Buchung besteht kein AVV (AGB 1.1 § 15 Abs. 3). Formular-Aufruf und Anlage (auch über die externe Schnittstelle) antworten wie bei einem deaktivierten Formular. Mit der Buchung ist das Formular sofort wieder offen.
- Admin-Bearbeiten eines Antrags holt die Feldkonfiguration jetzt über den Admin-Endpunkt statt über die öffentliche Konfiguration. Vorher blendete der Dialog bei abgeschaltetem (oder jetzt gesperrtem) Formular alle Zusatzangaben aus, sodass sie nicht bearbeitet werden konnten (gespeicherte Werte blieben erhalten).

### Abhängigkeiten aktualisiert (Sammel-Update 2026-12-19)

- Radix-UI (21 Pakete), Tiptap (3), react-colorful 5.9.0, vitest 5.1.2, @playwright/test 1.66.0.
- Go: golang.org/x/text 0.45.0 (zieht x/crypto 0.59.0, x/net 0.63.0 nach).
- CI: github/codeql-action/upload-sarif 4.39.6.
- Keine Code-Anpassung nötig.

### Beitrittsformular: fehlende Pflichtfelder am Zählpunkt sichtbar

- Pflichtfelder am Zählpunkt (z. B. Verbrauch Vorjahr, Verbrauch Prognose, Einspeise-Prognose, PV-Leistung,
  Transformator) prüft das Formular jetzt schon vor dem Absenden. Bisher prüfte das nur der Server, und der Fehler stand
  im Fehlerkasten oben im Formular. Wer unten auf „Antrag einreichen“ geklickt hatte, sah ihn nicht und konnte den
  Antrag für abgeschickt halten. Jetzt ist das Feld rot markiert und die Seite springt hin.
- Meldet der Server trotzdem einen Feldfehler am Zählpunkt, erscheint er am Feld. Andere Fehler zeigt der Fehlerkasten,
  zu dem die Seite jetzt scrollt.
- Nach einem abgelehnten Absenden lädt das CAPTCHA ein neues Token. Der zweite Versuch scheiterte bisher mit
  „Sicherheitsprüfung fehlgeschlagen“, weil ein Token nur einmal gilt.
- Sind „Anzahl E-Fahrzeuge“ und „Jahres-Kilometer“ Pflicht, prüft das Formular sie jetzt auch selbst (bei E-Auto = ja),
  nicht erst der Server.
- Gemeinsame Testfälle für die Pflichtfeld-Regeln in Backend und Formular
  (`internal/application/testdata/required-field-rules.json`); ein Test vergleicht zudem die Standard-Zustände der
  konfigurierbaren Felder. Der Backend-Standard für „Bankname“ ist jetzt wie im Formular „ausgeblendet“ (keine
  Verhaltensänderung, nur Gleichlauf).
- Sind die E-Auto-Details Pflicht und die E-Auto-Frage ausgeblendet (Wert vom Admin gesetzt, Antrag in Korrektur),
  zeigt das Formular den Abschnitt mit den Details jetzt an, statt das Absenden stumm zu blockieren.

### Abrechnung absichern: Befunde aus dem Gesamt-Review (2026-12-13)

- **Höchstens eine Rechnungszeile je Periode** (F6): Migration 000106 legt `uq_billing_invoice_per_period` an. Laufen Cron und „Jetzt abrechnen“ gleichzeitig, zählt der zweite Lauf als „schon abgerechnet“ statt eine zweite Zeile anzulegen (im Live-Modus: zwei freigebbare Rechnungen, die die Lauf-Freigabe beide an FreeFinance geschickt hätte). Scheitert der Pre-Lookup, bricht die EEG ab statt blind weiterzumachen. Vor dem Deploy Prüf-Query aus der Migration laufen lassen (muss leer sein).
- **Rechnung und Gutschrift nur einmal an FreeFinance** (F12): Kein automatischer Retry mehr bei Netzfehler/5xx/429 für `POST /inv/invoices` und `/inv/credit_memos` — FreeFinance ignoriert den Idempotency-Key, ein Retry nach erfolgreicher Anlage ergab eine zweite Nummer. Andere Aufrufe wiederholen wie bisher; der 401-Token-Refresh zählt nicht mehr als Versuch. Bleibt der Ausgang unklar (Netzfehler, Timeout, 5xx), wird die Rechnung mit Haltegrund „FreeFinance-Antwort unklar …“ zurückgehalten: „Ganzen Lauf freigeben“ überspringt sie, der Owner prüft FreeFinance und gibt sie einzeln frei. Bei 4xx bleibt sie wie bisher freigebbar.
- **Vorschau-Rechnungen ohne Mock-IDs** (F9): Die Fake-IDs `tr_mock_N`/FF-Mock-IDs landeten in den echten Spalten und wiederholten sich nach jedem Pod-Neustart. Der FreeFinance-Mock entfällt (Code gelöscht); der Mollie-Mock bleibt für den Status-Sync im Preview-Modus. Bestehende Vorschau-Zeilen behalten ihre alten Mock-IDs, nur neue Vorschauen kommen ohne aus.
- **Preis höchstens mit zwei Nachkommastellen** beim Anlegen eines Preisplans (F11) — die DB rundete bisher still.
- **Warnung im Log**, wenn ein Quartal abrechenbare Aktivierungen hat, aber am Quartalsbeginn kein Preisplan oder einer mit 0 € gilt (F3). Nur im Quartalslauf, nicht beim Öffnen der Vorschau; kein Abbruch.

### CHANGELOG-Schnipsel: CI, Mirror und Doku nachgezogen

- `changelog.d/**` in `paths-ignore` von CI und Image-Build: ein Push, der nur Schnipsel ändert, löst keinen Build aus (wie bisher bei `CHANGELOG.md`).
- Mirror-Whitelist und `changelog.d/README.md`: Schnipsel werden nicht gespiegelt, erst `CHANGELOG.md` nach dem Einsammeln beim Deploy. CLAUDE.md (Review-Checklisten) nennt die Schnipsel.

### Tests: Lücken aus dem Gesamt-Review (2026-12-13)

- Integrationstests (`internal/integration`) für den Cleanup-CronJob der Datenweiterleitung (Zombie-Jobs → `failed`, abgelaufene Ergebnisse löschen und fertige Jobs → `expired`, Konfigurationen nach 7 Jahren Soft-Delete löschen; was bleibt; Abbruch bei Fehler je Schritt; zweiter Lauf ohne Wirkung), für den Auto-Reject unbestätigter E-Mail-Adressen (nur `submitted` mit abgelaufenem, unbestätigtem Token; Statuslog `system`, Token gelöscht, keine Mail) und für die Statusänderungs-Sperre auf Handler-Ebene (423 für die eigene gesperrte EEG; fremde EEG bekommt 403, unbekannter Antrag 404, ohne dass die Sperre geprüft wird; Sammelaktion überspringt fremde Anträge ohne 423).
- Die Integrationstests schlagen in CI (`CI` gesetzt) fehl, wenn `TEST_DATABASE_URL` fehlt, statt still übersprungen zu werden; lokal weiter Skip mit Hinweis.
- Vitest setzt Mocks, `vi.stubGlobal` und `vi.stubEnv` nach jedem Test zurück (`restoreMocks`, `unstubGlobals`, `unstubEnvs`). Kein Test musste angepasst werden.

### Sicherheit: Befunde aus dem Gesamt-Review (2026-12-13, Liste A)

- **Rate-Limit greift jetzt auch für GET und PUT** (F1). Der Limiter zählte nur POST; die Limits auf `GET /api/public/registration/{rc}`, `GET`/`PUT /api/public/applications/{id}` waren wirkungslos. Jetzt gilt: Lesen 60/min/IP, Anlegen/Bearbeiten/Einreichen zusammen 10 je 10 min/IP. Die Registrierungsseite reicht beim serverseitigen Laden den `X-Forwarded-For` des Ingress an das Backend weiter, damit pro Besucher gezählt wird und nicht alle Besucher unter der Frontend-Pod-IP.
- **Turnstile-Prüfung mit 5-s-Timeout** und dem Request-Context (F7). Die Fehlermeldung an das Formular ist generisch; Cloudflare-/Netzwerkdetails stehen nur im Log.
- **Mollie-Webhook:** IDs, die nicht die Form `tr_…` haben, werden ohne Mollie-Aufruf und ohne Audit-Eintrag mit 200 quittiert; der Mollie-Client setzt alle IDs pfad-escaped in die URL (F4).
- **Leerer EEG-Filter heißt „nichts“** (F5). Ein Tenant-Admin ohne EEG im Token bekam bisher in Antragsliste, Sammelaktion, Import, Aktivierungsprüfung und EEG-Umhängen den Superuser-Pfad; „Entwürfe löschen“ hätte die Entwürfe aller EEGs gelöscht. Heute verhindert das die Auth-Middleware (403 ohne Tenant); jetzt ist es auch in den Handlern und im Repository abgesichert (`tenantScope`).
- `/health` gibt bei DB-Ausfall keinen Fehlertext mehr zurück (F8).
- Längengrenzen: `email` (254, öffentliches Formular, Admin und externe API), `privacyVersion` (50).

### CHANGELOG-Einträge als Schnipsel je PR

- PRs schreiben ihren Eintrag nach `changelog.d/<branch>.md` statt in `CHANGELOG.md`; parallele PRs kollidieren damit nicht mehr bei jedem Merge.
- `node scripts/changelog-collect.mjs` übernimmt beim Deploy alle Schnipsel unter `## [Unreleased]` (neuester oben) und löscht sie; `--dry-run` zeigt nur an.

### Aufräumen: Frontend-Duplikate (Gesamt-Review 2026-12-13)

- **Downloads über einen gemeinsamen Helper** (D8): Anhänge, Mandats-PDF, AVV-PDF, Datenexport, Konfig-Export/-Import und EEG-Logo nutzen `adminBlobRequest`/`adminFetch`. Abgelaufene Sitzung (401) führt jetzt auch hier zur Anmeldung, eine abgelehnte Pro-Funktion (403) lädt die Edition neu — wie bei allen anderen Admin-Aufrufen.
- **Zeiten immer in Wiener Zeit** (D9): Kunden-Onboarding, Rechnungslisten (Abrechnung und EEG-eigene Rechnungen), Abrechnungs-Audit-Log, Preisplan, Onboarding-Status-Karte und AGB-Übersicht zeigen Datum/Uhrzeit über `formatDate`/`formatDateTime` (`01.02.2026, 09:05` statt `1.2.2026, 09:05:03`). Der Sperr-Stichtag im AGB-Zustimmungsdialog erschien in Browsern außerhalb Österreichs einen Tag zu früh.
- **Erzeugungsarten aus einer Quelle** (D10): Das Admin-Formular nutzt die Liste des Beitrittsformulars. Labels unverändert.
- **Euro-Formatierung** (D12): `formatEur` in `src/lib/currency.ts`, Ausgabe unverändert.

### Aufräumen: Backend-Duplikate und Swagger (Gesamt-Review 2026-12-13)

- **Swagger wieder erzeugbar** (S1): `swag init` brach an `brandTheme` (`json.RawMessage`) ab; jetzt `swaggertype:"object"`. Neu erzeugt — holt nebenbei die fehlenden 423-Antworten der Statusänderungs-Sperre und das Feld `locked` der Aktivierungsprüfung nach.
- **Billing-Owner-Mails an einer Stelle verdrahtet** (G5): HTTP-Server, Quartals- und Tageslauf nutzen `setBillingOwnerMailers` statt dreier Handverdrahtungen. Jeder Pfad löst weiterhin nur seine Mails aus.
- **Ein IBAN-Vergleich** (D3): die identischen `normalizeIBANForMatch`/`normalizeIBANForResync` sind `compactIBAN`. `normalizeIBAN` (Anzeige in 4er-Gruppen) und die Mandats-Eingabe bleiben, weil sie anderes tun.
- `safeDeref` im Billing durch `shared.Deref` ersetzt, der Klon `strDeref` durch das gleichlautende `deref` (D4).
- **Export-Katalog:** Der Paritätstest prüft jetzt auch den Feldtyp je Key (D7).

### Aufräumen: große Frontend-Komponenten aufgeteilt (Gesamt-Review 2026-12-13)

- `src/components/metering-point-fields.tsx` (1022 Zeilen) als Ordner `metering-point-fields/` (Zeile, Erzeugung, Verbrauch, abweichende Adresse, Batterie, Masken-Helfer); Import-Pfad unverändert. Die zwei bestehenden ESLint-Suppressions sind auf die neuen Dateien umgezogen.
- `src/components/admin-application-detail.tsx` (1287 → 909 Zeilen): die sechs reinen Anzeige-Karten (Mitgliedsdaten, Zusatzangaben, Bankverbindung, Einwilligungen, Genossenschaftsanteile, Antragsdaten) samt `Field`/`BoolField` nach `admin-application-detail/`. JSX unverändert (geprüft), Karten bekommen nur `application`. Statusaktionen und State bleiben in der Hauptkomponente.

### Aufräumen: Antrags-Repository und Mail-Service aufgeteilt (Gesamt-Review 2026-12-13)

- `internal/application/application_repo.go` (1863 Zeilen): Import-/Reset-/Aktivierungs-Transaktionen und Abrechnungszählung nach `application_repo_lifecycle.go`, E-Mail-Bestätigung nach `application_repo_email_confirmation.go`. `internal/mail/service.go` (1750): Mitglieds- und Statusmails nach `member_mails.go`, Mandat-/Aktivierungs-/Vorstandsmails nach `post_import_mails.go`, Format- und Render-Helfer nach `render.go`. Reiner Move, alle Deklarationen unverändert (geprüft; nur Leerzeilen zwischen den NoOp-Methoden); vier Kommentar-Verweise auf den neuen Ort angepasst.

### Aufräumen: Billing-Scheduler und Server-Start aufgeteilt (Gesamt-Review 2026-12-13)

- `internal/billing/scheduler.go` (1260 Zeilen): Mollie-Status-Sync, Chargeback, Überfällig-Prüfung und Webhook-Verarbeitung nach `scheduler_status.go`. `cmd/server/main.go` (1030): Cron-Einstiege (Daten-Export-Cleanup, Billing quartalsweise/täglich) nach `cron.go`, Billing-Verdrahtung und Mail-Adapter nach `billing_wire.go`. Reiner Move im selben Paket (geprüft); nur gofmt-Kommentar-Leerzeile, Abschnittsüberschriften angepasst und der Doc-Kommentar von `applyMollieStatus` über die Funktion statt über `paymentChargedBack` gesetzt. Blank-Imports (`lib/pq`, Excel-Plugin, Swagger-Docs) bleiben nur in `main.go`.

### Aufräumen: große Service-Dateien aufgeteilt (Gesamt-Review 2026-12-13)

- `internal/application/admin_service.go` (2548 Zeilen) aufgeteilt in `admin_service.go` (Liste, Detail, Status, Resends, Sammelaktion, Löschen), `admin_update.go`, `admin_recovery.go`, `admin_notifications.go`, `admin_documents.go`; `application_service.go` (2095) in `application_service.go`, `application_rules.go` (Validierung/Normalisierung), `application_mandate.go`. Reiner Move im selben Paket: alle Deklarationen unverändert (geprüft), nur gofmt-Ausrichtung in `buildApprovalPDFData` und einer Regel-Funktion.

### Aufräumen: ein Mail-Sendeweg (Gesamt-Review 2026-12-13)

- `mail.Sender` hat nur noch `Send(…, attachments ...Attachment)`; `SendWithAttachment`/`SendWithAttachments` und die sechs Verzweigungen „mit/ohne Anhang“ entfallen. Die Willkommens-Mail des Kunden-Onboardings läuft über den gemeinsamen Render-/Sende-Helfer (zählt jetzt auch einen Render-Fehler als `failed`; Render-Fehlertext `render customer_onboarding_welcome template`, Warn-Log `mail: customer_onboarding_welcome send failed` — die Aufrufer loggen weiter mit eigenem Text). Mails, Empfänger, Header und Anhänge unverändert; Fehlertext beim SMTP-Versand einheitlich `failed to send mail`.

### Aufräumen: toter Code (Gesamt-Review 2026-12-13)

- Ungenutzte Funktionen ohne Aufrufer entfernt: `AssignMemberNumberTx`, `SetMandateDate`, `GetNumbersByApplicationIDs`, `BillingInvoiceRepository.MarkSent`/`SetVendorIDs`, `PricingService.CalculateLastQuarter`, `customeronboarding.Repository.CreateSubmission`, `WithHTTPClient` (FreeFinance-TokenSource, FreeFinance- und Mollie-Client), `BRAND_MODE_PRESET`; toter Prop `reloadKey` der Export-Jobliste. Veraltete Kommentare korrigiert. Kein Verhalten geändert.

### PROJ-144 Teil B: Sperre der Statusänderungen ohne Zustimmung

- Ab dem Stichtag `TERMS_LOCK_FROM` (Helm `backend.customerOnboarding.termsLockFrom`, leer = keine Sperre; Owner: 1.1.2027) antworten die statusändernden Endpunkte (Status, Sammelaktion, Import, Resets, manuell übernommen/aktiviert) für eine EEG ohne Zustimmung zu den aktuellen AGB/AVV mit 423 `terms_not_accepted` und Klartext-Grund. Superuser ausgenommen; Lesen, Bearbeiten, Löschen, Export, Einstellungen, Formular und Zustimmung bleiben.
- Der Aktivierungs-Abgleich prüft die Anträge gesperrter EEGs nicht (nicht in `checked`) und meldet sie in `locked`; die Liste „Datenfreigabe ausständig“ (PROJ-139) kommt für sie weiter. Die Sammelaktion berücksichtigt nur EEGs aus dem eigenen Login (fremde Anträge bleiben übersprungen, ohne ihren Sperrstand zu verraten); eine 423 zeigt die Liste als Fehlermeldung. Nach der Zustimmung im Dialog erscheinen die Status-Buttons sofort wieder; der Hinweis „Letzter Import fehlgeschlagen“ bleibt auch bei gesperrter EEG sichtbar. Swagger: `@Failure 423` an den gesperrten Endpunkten.
- Oberfläche: im Antrag statt der Status-Buttons ein Hinweis mit „Jetzt bestätigen“ (öffnet den Zustimmungsdialog); der Streifen nennt den Stichtag bzw. die Sperre. `GET …/terms/status` liefert `lockFrom`.

### PROJ-143: 5 Gratis-Aktivierungen, jeder Antrag einmal verrechnet, Q4 immer verrechnet

- **Abrechnungsdatum je Antrag** (Migration 000105): `application.first_activated_at` + `first_activation_edition`, gesetzt bei der ersten Aktivierung (alle drei Pfade), von keinem Reset gelöscht — ein zurückgesetzter und erneut aktivierter Antrag wird nicht noch einmal verrechnet. Gelöscht nur beim Umhängen in eine andere EEG und beim technischen Rückbau einer Batch-Aktivierung, wenn das Datum aus genau dieser stammt. Backfill aus `status_log` (früheste echte Aktivierung nach dem letzten Umhängen, ohne Phantom-Aktivierungen; Fallback `activated_at`).
- **Quartalszählung** nach dem Abrechnungsdatum: die ersten 5 Anträge je EEG sind gratis (`billing_period.count_free`, neuer Vermerk `free_activations`); verrechnet wird erst ab 1.1.2027 (`BILLING_BILLABLE_FROM`, ersetzt `BILLING_DEPLOYED_AT`) und nur, wenn die EEG AGB 1.1 zugestimmt hat — egal wann (eine Zustimmung im März verrechnet auch Jänner bis März).
- **30-Tage-Testphase entfernt**: kein `trial_started_at` mehr, keine virtuelle Kulanz, kein Badge „Testphase Tag x/30“, Mail-Texte „Die ersten 5 Mitglieder-Aktivierungen sind kostenfrei“. Alte Perioden und Audit-Einträge bleiben als Historie.
- **Q4 immer verrechnet**: unter der Bagatellgrenze wird das 4. Quartal ab 0,01 € abgerechnet (statt Verfall); Q1–Q3 übertragen weiter.
- **Rechnungspositionen** mit Preis und USt-Satz aus dem Pricing-Plan je Edition (vorher gemittelter Stückpreis, pauschal 20 %), eigene 0-€-Position „Gratis-Aktivierungen“. 0-%-Positionen bekommen die FreeFinance-Steuerklasse aus `BILLING_FREEFINANCE_TAX_FREE_CLASS_ENTRY_ID` (Helm `backend.billing.freefinanceTaxFreeClassEntryId`) und die Rechnung den Hinweis „Umsatzsteuerfrei – Kleinunternehmer gem. § 6 Abs. 1 Z 27 UStG“.
- **Abgerechnete Perioden sind fest**: „Jetzt abrechnen“ rechnet eine Periode mit Rechnung nicht neu.
- **Oberfläche**: Reiter „Rechnungen“ zeigt „Gratis-Aktivierungen: x von 5 verbraucht“ statt der Testphase; Owner-Tab „EEGs“ mit Spalte „Gratis-Aktivierungen“, Freigabe mit „· n gratis“. API: `trialStartedAt`, `inTrial`, `trialEndsAt` entfallen; neu `freeActivationsUsed`, `freeActivationsTotal`, `countFree`.

### PROJ-144: Zustimmung zu AGB/AVV 1.1

Backend und Oberfläche in einem PR (der Buchungs-Request ändert sich).

- **Dialog nach dem Login**, wenn eine EEG aus dem eigenen Login den aktuellen Fassungen nicht zugestimmt hat: Kurzfassung der Änderungen, Links auf AGB/AVV/Preisblatt, je EEG Preise beider Editionen, Bestätigung der Edition und „Zustimmen“; Bestätigungen AGB, AVV, Vertretungsbefugnis. „Später“ schließt ihn für die Browser-Sitzung, ein Streifen bleibt. EEGs ohne Buchung werden zur Buchung geführt.
- **Buchungsformular** mit versionierten Links, Preisen, Edition und Vertretungsbefugnis; Vertragskarte zeigt Fassung, Datum und Person der letzten Zustimmung und „Beleg (PDF)“.
- **Wechsel auf Pro** im Einstellungs-Dialog mit Checkbox Vertretungsbefugnis, wenn die EEG im eigenen Login ist.
- **Preisblatt** unter `/preisblatt` und `/preisblatt/v1.0`; der Hinweis „archivierte Fassung“ erscheint nur noch bei älteren Fassungen (gemeinsame Seite für AGB, AVV, Preisblatt).
- **Übergang ab 1. Jänner 2027** (Owner 2026-12-13): Mit der Zustimmung werden Aktivierungen ab 1. Jänner 2027 verrechnet, auch bei späterer Zustimmung (AGB 1.1 § 15 Abs. 2, ausdrücklich abweichend von Abs. 1). Ohne Zustimmung läuft die Plattform ab 1. Jänner nur eingeschränkt (§ 15 Abs. 3: Formular, Lesen, Bearbeiten, Export, Löschen; keine Statusänderungen) — die Sperre selbst kommt mit PROJ-144 Teil B. Vorher hieß es „bis 31. März wie bisher und kostenlos“, womit Warten das erste Quartal gespart hätte. Zustimmungsdialog und Dezember-Mail-Entwurf angepasst; Prüfsumme AGB 1.1 neu (die Fassung lief nur auf Test).
- **Zahlung per Überweisung bis zum Lastschrift-Mandat** (Owner 2026-12-13): AGB 1.1 § 6 Abs. 2 erlaubt Überweisung, solange kein Mandat angefordert ist — Übergangsphase, in der der Owner die Rechnungen aus der Vorschau von Hand in FreeFinance stellt (globaler Live-Modus bleibt aus). Dialog und Dezember-Mail nennen keine Lastschrift mehr; der Hinweis im Tab „Rechnungen“ der EEG heißt „Rechnung per E-Mail“ statt „Aktuell kostenlos“. Prüfsumme AGB 1.1 neu.
- **BackOffice** (Plattform-Buchungen): Bereich „Zustimmung zu AGB/AVV“ mit allen EEGs, Filter auf fehlende Zustimmungen, „Beleg senden“.

- **Neue Tabelle `terms_acceptance`** (Migration 000104): eine Zeile je EEG und AGB/AVV-Fassung mit Prüfsummen, Edition, Preisen, zustimmender Person und Vertretungsbestätigung. Bestehende 1.0-Zustimmungen werden aus den Buchungen übernommen.
- **Zustimmungs-Endpunkte** unter `/api/admin/customer-onboarding/terms`: Stand der eigenen EEGs, Zustimmen, Beleg herunterladen; für den Betreiber die Übersicht aller EEGs und der erneute Belegversand. Der Beleg (PDF) nennt Person (mit Benutzerkennung), Fassungen mit SHA-256-Prüfsumme, Edition und Preise. Bei der Zustimmung geht er per Mail an die Kontaktadresse der EEG, den zustimmenden Admin und den Betreiber; bei der Buchung mit der Willkommens-Mail an die Kontaktadresse der EEG.
- **Buchung**: sendet die angezeigten Fassungen, die Edition und die Vertretungsbestätigung mit; abweichende Fassung oder Edition → 409. Schreibt die Zustimmung in derselben Transaktion. Zustimmen und Buchen nur mit der EEG im eigenen Login (Superuser ohne die EEG im Login: 403).
- **Wechsel auf Pro** durch einen EEG-Admin verlangt die Vertretungsbestätigung. Für eine EEG außerhalb des eigenen Logins darf nur der Owner (Allowlist) auf Pro wechseln, die Superuser-Rolle allein bekommt 403.
- **Neue Fassungen** AGB 1.1, AVV 1.1 und Preisblatt 1.0 unter `src/content/legal/` (noch mit offenen Stellen; erst nach Freigabe veröffentlichen). Ein Test prüft die Prüfsummen und damit, dass veröffentlichte Fassungen unverändert bleiben.
- Voraussetzung: ein heute gültiger Preisplan ohne Umsatzsteuer für Standard und Pro, sonst lehnen Zustimmung und Buchung mit `no_valid_price` ab.

### PROJ-145: Preisplan-Historie

- Tab „Pricing-Plan“ der Plattform-Abrechnung zeigt unter den Karten die Tabelle „Alle Versionen“ (beide Editionen, Preis netto, USt, Gültig ab/bis, angelegt am, Status aktuell/abgelaufen/geplant), auch Erstausstattungs- und künftige Versionen.
- `GET /api/admin/billing/pricing-plans` liefert alle Versionen mit `status` statt nur der heute gültigen; die Karten nehmen die Version mit `current`. Keine Migration.

### Abrechnung: Audit-Log lesbar

- Audit-Log zeigt die Payload als JSON statt base64 (der Endpunkt lieferte die JSONB-Spalte als Byte-Array). Einträge im Audit-Log und das Lauf-Ergebnis in der Freigabe nutzen den Karten-Hintergrund des dunklen Themes statt Weiß (Badge und RC waren kaum lesbar); Rechnungsstatus „Versendet“ und „Überfällig“ als dunkle Badges.

### Pricing-Plan mit 0 % Umsatzsteuer

- Neue Pricing-Versionen können mit **0 % USt** angelegt werden (Kleinunternehmer ab 2027). Vorher war „Anlegen“ bei 0 gesperrt und das Backend machte aus 0 still 20 %. Fehlt die USt im Request, gilt weiter 20 %; Werte außerhalb 0–100 → 400.

### Rechtstexte: Impressum, Datenschutzerklärung, Kontaktadresse

- **Impressum** neu unter `/impressum` (§ 5 ECG, § 63 GewO, § 25 MedienG), verlinkt im Footer der Startseite, der Datenschutzerklärung (gemeinsame Komponente `PublicFooter`) und der Anmeldeseiten der EEGs. Die Anmeldeseiten verlinken nur das Impressum, in neuem Tab (sonst ginge ein halb ausgefülltes Formular verloren), weil die EEG ihre Datenschutzerklärung selbst wählt.
- **Datenschutzerklärung** (Stand Dezember 2026): Betreiber ist Matthias Martetschläger, GemeinStrom Digital, als Auftragsverarbeiter; Dienstleister namentlich (VfEEG, Wasabi für die Datensicherungen, Scaleway, World4You); Cloudflare Turnstile auch als eigener Verantwortlicher; Server in Österreich statt „europäisches Rechenzentrum“. Die Zusage „Löschung abgelehnter Anträge spätestens nach 12 Monaten“ ist entfernt, weil es keine automatische Löschung gibt — die EEG entscheidet über die Speicherdauer.
- **Kontaktadresse** des Betreibers einheitlich `office@gemeinstrom.at` (Statuskarte der EEG-Anmeldung, Default von `CUSTOMER_ONBOARDING_OWNER_EMAIL`). Willkommens- und Ablehnungs-Mail nehmen die Adresse jetzt aus `CUSTOMER_ONBOARDING_OWNER_EMAIL` statt fest im Template. AGB/AVV 1.0 bleiben unverändert.
- **AVV-Bestätigungs-PDF**: Feld „Name der Gemeinschaft“ statt „Vereinsname“; der Akzept-Text verweist auf die genannten Fassungen statt auf die „jeweils gültige Fassung“.

### PROJ-130: Editionen Standard/Pro — Frontend (PR2)

Wird zusammen mit dem Backend-PR ausgerollt.

- **Edition in den Einstellungen**: Kopfzeile mit Edition und „Auf Pro wechseln" / „Auf Standard wechseln". Upgrade-Dialog mit den Preisen aus der eigenen Abrechnung (sonst „laut Vertrag"); Downgrade-Dialog mit Vorschau (was zurückgesetzt wird, laufende Anträge) und Pflicht-Bestätigung.
- **Pro-Abschnitte**: in Standard sichtbar, ausgegraut und gesperrt (Badge „Pro" + Info-Hinweis) — Erscheinungsbild, Formular-Optionen, Pro-Formularfelder, E-Mail-Bestätigung, SEPA, Beitrittsdokumente, Aktivierung, Erinnerungstext, API-Schlüssel, Datenweiterleitung. Alle sechs Tabs immer sichtbar.
- **Ansicht „Standard / Alle Optionen" entfernt** (Frontend + Endpunkte `/settings/view-mode`); Spalte `settings_view_mode` bleibt unbenutzt in der DB. Konfig-Export schreibt `settingsViewMode` nicht mehr, alte Dateien werden weiter akzeptiert.
- **Antrags-Detail**: Badge „Abgerechnet als …" bzw. „Aktuelle Edition der EEG"; „Erinnerung senden" und manueller Upload in Standard gesperrt. Der Sammel-Dialog „Erinnerung senden“ zeigt Anträge von Standard-EEGs als nicht auswählbar (Erinnerung nur in Pro). „Datenweiterleitung“ im Antrag ist in Standard gesperrt.
- **Konfigurations-Import**: Vorschau zeigt verworfene Pro-Werte.
- Alter Owner-Wechseldialog in der Abrechnung entfernt. User-Guide und Admin-Handbuch nachgezogen.

### PROJ-130: Editionen Standard/Pro — Backend (PR1)

Wird zusammen mit dem Frontend-PR ausgerollt (die Prüfung ohne Oberfläche würde Auto-Save-Fehler erzeugen). Migration 000103.

- **Pro-Liste im Backend** (`internal/application/edition.go`): jede Pro-Einstellung mit Standardwert, „aktiv?"-Prüfung und lesbarem Namen; feste Standard-Feldliste (13 Felder, E15), alle übrigen Formularfelder sind Pro. `GET /settings/fields` liefert `proFields`.
- **Wechsel-Dienst** `POST /api/admin/settings/edition` (EEG-Admin für die eigene EEG, Superuser für jede) und **Downgrade-Vorschau** `GET /api/admin/settings/edition/downgrade-preview` (aktive Pro-Funktionen, sichtbare Pro-Felder, API-Schlüssel, Weiterleitungen, unbestätigte Anträge, wartende Aktivierungen bei Kriterium B, laufende Anträge mit zurückgesetzter Einstellung). Der Wechsel auf Standard setzt in einer Transaktion alles Pro zurück (Einstellungen, Felder, Farben, API-Schlüssel widerrufen, Weiterleitungen weich gelöscht, wartende Läufe fehlgeschlagen); Audit in derselben Transaktion, Akteur aus dem Login.
- **Owner-Endpunkt `POST /api/admin/billing/eegs/{rc}/edition` entfallen** — der Owner wechselt über die Einstellungsseite.
- **Pro-Prüfung auf allen Schreibwegen** (403 `pro_feature_required`): Einstellungen, Formularfelder, Erinnerungstext, API-Schlüssel erzeugen, Datenweiterleitung (Konfiguration, Lauf, Wiederholung), manueller Upload; Erinnerungen senden lehnt je Antrag ab; der Konfigurations-Import verwirft Pro-Werte bei Standard-EEGs (Vorschau: `proDiscarded`). Ausschalten und unveränderte Werte gehen immer.
- **Eine EEG-Sperre** (die des Konfigurations-Imports) für Wechsel, Import und alle Pro-Schreibwege; die Edition wird innerhalb der Transaktion gelesen.
- **Einstellungen speichern ist eine Transaktion** (vorher bis zu 13 Einzel-Updates; ein Fehler mittendrin hinterließ einen halben Stand). Alle Prüfungen laufen vor dem ersten Schreibzugriff. Die Buchungsprüfung (PROJ-118) greift nur noch beim Einschalten der Registrierung; eine schon aktive EEG ohne gültige Buchung bekommt beim Speichern kein 409 mehr.
- **Migration 000103** (Kriterien **Entwurf** bis zur Feedback-Runde der EEGs): hebt jede Standard-EEG mit aktiver Pro-Funktion auf Pro (Audit `edition_switched`, Akteur `system`), leert Rest-Themes von Standard-EEGs und setzt dort den Farbmodus auf die Vorlage. Down: No-Op. Gleichlauf-Test Migration ↔ Go-Liste in `internal/integration/edition_test.go`.
- Test-Daten: `RC123456` und `RC-DEMO` im Dev-Seed auf Pro (E2E-Specs setzen Pro-Funktionen).

## 2026-12-12

Deployed: Test und Prod, `sha-72d2a95` (v1.54.2; #240), ohne Migration (Schema 102).

### Abhängigkeiten: Sammel-Update 2026-12-12

- **Go 1.26.12** (`go.mod`): behebt fünf erreichbare Lücken der Standardbibliothek in `net/http` und `mime/multipart` (u. a. GO-2026-7037, GO-2026-7039, GO-2026-7049), die govulncheck mit 1.26.11 meldet. Betroffen sind u. a. Mollie-Webhook, Konfigurations-Import und Turnstile-Prüfung.
- golang-jwt/jwt 5.4.0 (strengere Token-Prüfung; uns betrifft sie nicht, die Auth-Middleware nutzt `RegisteredClaims`, nicht `MapClaims`), Radix-Gruppe (21 Pakete), @playwright/test 1.65.2, @hookform/resolvers 7.0.12, @types/react 19.3.3, @types/react-dom 19.3.0, actions/setup-node 7.2.0.
- Fasst die Dependabot-PRs #229–#235 zusammen.

## 2026-12-10

Deployed: Test und Prod, `sha-bce75c1` (v1.54.0; #217, #228, #237, #238). Migrationen 000101–000102 angewendet; Test-Hinweise im User-Guide entfernt. Danach Test und Prod `sha-db31eea` (v1.54.1; #239), ohne Migration.

### PROJ-142: doppelte Überschrift in den Einstellungen

- Die Karten „Mehrfachteilnahme“ (Tab Formular) und „Erinnerung zur Datenfreigabe“ (Tab Aktivierung) zeigten ihren Titel ein zweites Mal unter der gleichnamigen Bereichs-Überschrift. Der Kartentitel entfällt; die Bereichs-Überschrift bleibt.

### PROJ-142: Admin-Einstellungen thematisch in Tabs

- Sechs Tabs nach Themen statt zehn Tabs je Editor: **Allgemein**, **Formular**, **Antrag & Dokumente**\*, **Aktivierung**\*, **Daten & Schnittstellen**, **Rechnungen** (\* nur „Alle Optionen“; ein ausgeblendeter aktiver Tab springt auf Allgemein). Jeder Bereich mit h3-Überschrift (`SettingsGroup`, jetzt mit Einleitungssatz).
- `AdminEEGSettingsEditor` bekommt `part` und wird je Tab einmal eingesetzt; Core-Abgleich und Logo lädt nur „Allgemein“. Speichern weiter über `PUT /api/admin/settings/eeg` mit allen Feldern.
- Tab-, EEG- und Ansichtswechsel speichern einen wartenden Auto-Save des Einstellungsformulars und der Formular-Felder sofort (laufendes Speichern wird abgewartet); der Verwerfen-Dialog kommt nur noch, wenn danach etwas ungespeichert ist, und nennt die Bereiche. Dirty-Registry jetzt je Bereich (`SettingsArea`) mit `flushAll`.
- Fehlt eine Pflichtangabe in einem anderen Tab, nennt die Auto-Save-Anzeige diesen Tab.
- Datenschutz-Schalter (`showCentralPolicy`) im gemeinsamen Formular-Stand statt eigenem PUT mit Mount-Snapshot im Rechtsdokumente-Editor (hätte im selben Tab gespeicherte Schalter zurückgesetzt).
- Hinweis-Banner der einfachen Ansicht erkennt zusätzlich „Beitrittsbestätigung an die EEG“ und einen eigenen Erinnerungstext.
- Ersetzt die Gruppen-Überschriften aus dem Eintrag darunter. User-Guide `06-admin-settings.md` nach Tabs gegliedert, Screenshot-Generator und drei Playwright-Tests angepasst.

### Admin-Einstellungen: Gruppen-Überschriften unter „Alle Optionen“

- Der Tab „Stammdaten“ zeigt die erweiterten Einstellungen in fünf Gruppen mit Überschrift (Registrierung, SEPA-Mandat, Beitrittsdokumente, Aktivierung, Erscheinungsbild). Neue Komponente `SettingsGroup` (gleicher Stil wie der Erscheinungsbild-Abschnitt); die Auto-Upload-Schalter sind als `DocumentUploadSection` aus `ActivationDocumentsSection` herausgelöst und stehen unter „Aktivierung“. Felder, Speichern und Validierung unverändert. Die thematische Neuaufteilung der Tabs folgt als eigenes Feature.

### PROJ-141: Beitrittserklärung vom Mitglied unterschreiben lassen

- **Neu:** Per-EEG-Schalter „Beitrittserklärung vom Mitglied unterschreiben lassen“ und Textfeld „Vertragstext der Beitrittserklärung“ (Migration 000102, Spalten `member_signs_joining_declaration`, `joining_declaration_contract_text` mit CHECK ≤ 5.000 Zeichen). Beide in `GET/PUT /api/admin/settings/eeg` (Patch-Semantik) und im Konfigurations-Export/-Import.
- **PDF:** Abschnitt „VEREINBARUNGEN“ in Beitrittserklärung und Beitrittsbestätigung, wenn Text befüllt. Mit Schalter Unterschriftsblock für das Mitglied in der Beitrittserklärung, vor dem Vorstandsblock; beide Blöcke nie über einen Seitenumbruch getrennt.
- **Mails:** Mit Schalter hängt die Beitrittserklärung als zweites PDF an der Mail mit dem SEPA-Mandat: Eingangsbestätigung (Absenden, Wieder-Einreichen, externe Schnittstelle, erneutes Senden) oder Import-Mail bei „SEPA-Mandat erst beim Import“ (Einzugsart core/b2b und vollständige EEG-Stammdaten fürs Mandat); sonst immer die Eingangsbestätigung. Nicht bei der Mandats-Erneuerung, nicht in der EEG-Ablage-Kopie des Mandats. Der Hinweis in der Mail nennt die tatsächlich angehängten Dokumente. Vorstands-Mail bei Aktivierung mit eigenem Text, wenn das Mitglied unterschreibt.
- **Prüfung beim Speichern:** nur im PDF darstellbare Zeichen (Windows-1252), Meldung nennt das erste ungültige Zeichen; dieselbe Prüfung im Konfigurations-Import und gespiegelt im Admin-Web (Sofort-Meldung am Feld, Auto-Save wartet).

### Schema: Spalte `application.bank_confirmed_at` gelöscht (Audit DC6, Schritt 2 von 2, Migration 000101)

- Migration 000101 `DROP COLUMN IF EXISTS bank_confirmed_at`. Der Code liest und schreibt die Spalte seit Schritt 1 (#215, ausgerollt 2026-12-09) nicht mehr. Werte aus der Zeit vor PROJ-91 gehen verloren; der Übergang selbst steht im `status_log`. Die Down-Migration legt die Spalte leer wieder an. **Rollback:** vor einem Rollback auf ein Image vor Schritt 1 erst `migrate down 1`.

## 2026-12-09

Deployed: Test und Prod, `sha-c0097a2` (v1.53.0; #176–#227 und #236). Migrationen 000098–000100 angewendet; Test-Hinweise im User-Guide und im Admin-Handbuch entfernt. Helm: `billingDaily.trustedProxyCIDRs` aus den Env-Values entfernt (jetzt `backend.trustedProxyCIDRs`).

### Billing: Gutschrift-Mail an die EEG

- **Text korrigiert:** Die Mail sagte, die Gutschrift werde „in der nächsten Abrechnungs-Periode verrechnet“ — das passiert nicht. Die Gutschrift storniert die Rechnung; eine offene Lastschrift wird storniert, ein bereits eingezogener (oder noch eingehender) Betrag wird erstattet. Die Mail sagt das jetzt so.

### Billing: Mandats-PDF für die Plattform-Abrechnung

- **Neu:** Die Plattform erzeugt das SEPA-Lastschriftmandat (SEPA-Basis-Lastschrift, wiederkehrend), das die EEG unterschreibt. Zahlungsempfänger ist Stichting Mollie Payments mit Mollies Gläubiger-ID `NL08ZZZ502057730000` „im Auftrag von“ dem Plattform-Betreiber (`CUSTOMER_ONBOARDING_OWNER_NAME`/`_ADDRESS`, keine neue Konfiguration); Zahlungspflichtiger ist die EEG mit Name und Anschrift aus den Core-Stammdaten. Kontoinhaber, IBAN, BIC, Ort/Datum und Unterschrift trägt die EEG ein. Mandatsreferenz `MO-<RC>-<YYYYMMDD>` (Erzeugungsdatum, Wiener Zeit). Name, Anschrift und Gläubiger-ID von Mollie vor dem Livegang bestätigen.
- **Mail beim Live-Schalten:** Ohne aktives Mandat hängt die Mail das PDF an (`sepa-lastschriftmandat-<Mandatsreferenz>.pdf`) und nennt die Referenz; den Zahlungsdienstleister nennt sie neutral „Mollie“. Scheitert die PDF-Erzeugung, geht keine Mail raus und die EEG wird nicht live geschaltet. Ohne `CUSTOMER_ONBOARDING_OWNER_NAME` bricht das Live-Schalten (ohne aktives Mandat) mit `409 owner_name_missing` ab.
- **Owner-Download:** neuer Endpoint `GET /api/admin/billing/eegs/{rc}/mandate-pdf` (Owner-only, unabhängig vom Live-Status; Header `X-Mandate-Reference`, Referenz im Dateinamen; `409 owner_name_missing` ohne Betreiber-Name) und Button „Mandats-PDF“ im Tab EEGs bei EEGs ohne aktives Mandat; die Meldung nach dem Download nennt die Referenz. Jeder Download und jedes Live-Schalten an einem anderen Tag erzeugt eine neue Referenz — maßgeblich ist die auf dem unterschriebenen Papier.
- **Review #226:** lange EEG-Namen und Anschriften brechen im PDF um statt aus dem Rahmen zu laufen.
- **Mandat erfassen:** Hinweis unter dem Feld Mandatsreferenz („Steht auf dem unterschriebenen Mandat“); die Referenz wird bewusst nicht vorbefüllt, weil das Papier von einem anderen Tag stammen kann.

### Billing: Owner-Abrechnung — Preis-Version, Halte-Sperre, Rechnungsliste, Doppel-Gutschrift, Reaktivierung, Cockpit-Cool-down, Texte

- **Neue Preis-Version:** „Neue Version anlegen“ scheiterte immer am EXCLUDE-Constraint (die offene Version wurde nicht geschlossen). Jetzt schließt eine Transaktion die offene Version der Edition zum neuen Startdatum und legt die neue an. Startdatum nicht nach dem Start der offenen Version → `400`; Überschneidung mit einer älteren Version → `409`. Der Dialogtext nennt die Regel.
- **Lauf-Freigabe überspringt zurückgehaltene Rechnungen:** „Ganzen Lauf freigeben“ gab bisher auch zurückgehaltene Rechnungen frei. Jetzt `outcome=skipped_held` und Zähler `skippedHeld` in der Antwort; die Freigabe-Ansicht zeigt den Haltegrund an der Zeile und die Zahl im Bestätigungsdialog. Der Claim schließt gehaltene Rechnungen im Lauf selbst aus (auch eine, die während des Laufs gehalten wird). Die Einzel-Freigabe gibt eine zurückgehaltene Rechnung weiter frei; der Haltegrund fällt erst mit dem Versand weg — scheitert die Übertragung, bleibt sie gehalten.
- **Rechnungen-Tab zeigt alle Rechnungen:** `GET /api/admin/billing/invoices` lieferte nur offene Rechnungen mit Mollie-Zahlung (Sync-Abfrage), Status-Filter und Spalte „Bezahlt“ blieben leer. Jetzt alle Status, neueste zuerst, höchstens 500, ohne PDF-Bytes. Neuer Statustext „Wartet auf Freigabe“; der Gutschrift-Button fehlt bei bereits gutgeschriebenen Rechnungen.
- **Keine zweite Gutschrift:** `POST …/credit-note` antwortet `409`, wenn die Rechnung schon eine Gutschrift hat (auch der Verlierer zweier gleichzeitiger Anfragen, SQLSTATE 23505). Migration 000100 (vor der Spalten-Löschung `bank_confirmed_at`, die auf 000101 wandert) legt den UNIQUE-Index `uq_billing_invoice_credit_note_per_invoice` an (schlägt fehl, falls es schon Doppel-Gutschriften gibt — vor dem Deploy prüfen).
- **Vertrag reaktivieren:** neuer Owner-Endpoint `POST /api/admin/customer-onboarding/submissions/{id}/reactivate` (Pflicht-Grund 10–2000 Zeichen) und Button „Vertrag reaktivieren“ auf der Detailseite. Nur für manuelle Sperren; schreibt `reactivated` mit `reason_code='owner_decision'`, keine Mail. Bisher ließ sich eine manuelle Sperre nur per SQL aufheben.
- **Cockpit zeigt Cool-down:** Die Cockpit-Spalte las nur den Buchungsstatus und zeigte nie „Cool-Down“. Jetzt entscheidet bei freigeschalteter Buchung der jüngste Vertrags-Event (wie `CheckContract`); ein beendeter Vertrag (`terminated`) erscheint als „beendet“. Der 403-Hinweis nennt die Owner-Allowlist statt „Superuser“.
- **Cron-Alert nennt die betroffenen EEGs:** Fehler je EEG standen nur im Log. Das `cron_completed`-Audit trägt jetzt `failed: [{rc_number, error_class}]` (`[]` ohne Fehler) (Fehlerklasse = Verarbeitungsschritt, kein Fehlertext), die Alert-Mail listet die RC-Nummern. Die Schritte der Mail verweisen auf dieses Feld und das Server-Log statt auf nicht existierende `scheduler_run`-Fehlereinträge und auf den Button „Jetzt abrechnen“ im Tab „EEGs“ statt auf ein nicht existierendes „Quartal neu berechnen“.
- **Texte:** Der Suspendieren-Dialog behauptete `is_active=false` und „6 Mehrwert-Endpoints“; er nennt jetzt die tatsächlich gesperrten Funktionen (öffentliche Anmeldung bleibt offen). Die Suspendierungs-Mail listet dieselben Funktionen (neu: PDF-Downloads, Dokument-Upload, Mandats-Erneuerung, Einschalten der Anmelde-Seite; entfernt: „Resend von Approval-Mails“, „Bulk-Aktionen“, Beitrittsbestätigungs-Versand — diese waren nie gesperrt). Die Mandats-Setup-Mail sagt nicht mehr, die EEG könne die Edition in ihren Einstellungen wechseln (es gibt dafür keine Oberfläche), sondern: „Ein Wechsel der Edition ist über den Plattform-Betreiber möglich.“ Der User-Guide (Einstellungen, Tab „Rechnungen“) beschrieb denselben nicht existierenden Schalter und „sechs“ gesperrte Funktionen; korrigiert.

### Billing: SEPA-Mandat der EEG direkt über die Mollie-Mandates-API

- **Fehler:** Beim Live-Schalten einer EEG legte die Plattform eine EUR-0,01-Erstzahlung mit `method=directdebit` an. Mollie bietet Lastschrift nicht als Erstzahlungs-Methode an, die Mail an die EEG hatte keinen Bezahl-Link, und der Webhook kannte die Zahlung nicht (nur Rechnungen) — `mollie_mandate_active` wurde nie gesetzt, keine Rechnung ließ sich freigeben.
- **Neu:** Die EEG schickt ein unterschriebenes SEPA-Lastschriftmandat an den Plattform-Betreiber. Der Owner erfasst es in `/admin/billing` → Tab EEGs → **Mandat erfassen** (nur bei live geschalteten EEGs ohne aktives Mandat); neuer Endpoint `POST /api/admin/billing/eegs/{rc}/mandate` legt es per `POST /v2/customers/{id}/mandates` an. Nur bei Mollie-Status `valid` wird das Mandat aktiv. Validierung serverseitig (IBAN-Prüfsumme, Datum höchstens 36 Monate alt und nicht in der Zukunft, Referenz im SEPA-Zeichensatz); 409 bei bereits aktivem Mandat, nicht live geschalteter EEG oder kostenloser Phase, 503 `mollie_not_configured` ohne Live-Mollie-Client (kein Mock-Fallback, nichts wird angelegt), 502 bei Mollie-Fehler (bei 4xx-Ablehnung „Eingaben prüfen“, sonst „nicht erreichbar oder falsch konfiguriert“). Audit `mandate_activated` (valid) bzw. neu `mandate_registered` (pending/invalid, Filter „Mandat erfasst (nicht aktiv)“), ohne IBAN (nur letzte vier Stellen), vor dem Flag-Update geschrieben. Idempotency-Key aus Customer-ID + Mandatsreferenz; bei pending/invalid neu erfassen mit neuer Referenz oder nach einer Stunde.
- **Live-Schalten:** kein Mollie-Aufruf mehr. Die Mail an die EEG (Betreff jetzt „SEPA-Lastschriftmandat Plattform-Nutzung“, weiter hard-fail) bittet um das unterschriebene Mandat bzw. bestätigt ein bereits aktives; der Hinweis auf die 0,01-Euro-Lastschrift entfällt. Response ohne `mandateSetupPaymentId`. Ohne `CUSTOMER_ONBOARDING_OWNER_EMAIL` bricht der Flip mit 409 `owner_email_missing` ab (die Mail nennt diese Adresse als Empfänger des Mandats und für Rückfragen). Pre-Flight-Dialog zeigt „SEPA-Mandat: fehlt — nach dem Live-Schalten erfassen“.
- **Lastschrift bei der Freigabe:** `CreateRecurringPayment` lehnte die leere Mandats-ID ab, die die Freigabe übergibt (Mollie nimmt dann das gültige Mandat des Customers) — der Einzug wäre an jeder Freigabe gescheitert. Prüfung in Client und Mock entfernt; `mandateId` fehlt dann im Body.
- **Deploy-Hinweis:** Bereits live geschaltete EEGs ohne aktives Mandat haben die alte 0,01-Euro-Mail bekommen. Der Owner muss bei ihnen das unterschriebene Mandat anfordern: `SELECT rc_number FROM member_onboarding.registration_entrypoint WHERE billing_live AND NOT mollie_mandate_active;`
- `mollie.Client.CreateFirstPayment` entfernt (keine Aufrufer mehr); `application.validateIBAN` exportiert (`ValidateIBAN`) für den neuen Endpoint.

### Sicherheit: Backend startet ohne Keycloak nur mit `ENVIRONMENT=development`

- Ohne `KEYCLOAK_JWKS_URL` prüft das Backend keine Anmeldung, `/api/admin` wäre offen. Bisher verweigerte es den Start nur bei exakt `ENVIRONMENT=production` — ein Tippfehler (`prod`, `Production`) oder eine fehlende Variable außerhalb von Helm ließ es ungeschützt starten. Jetzt gilt dieselbe Allowlist wie für `TEST_AUTH_MODE=headers`: leeres JWKS nur mit `ENVIRONMENT=development` (`validateKeycloakConfig`, Tabellentest).
- Lokal: `make run` setzt `ENVIRONMENT=development`, wenn nichts gesetzt ist; `.env.local.example` nennt die Variable. CI (E2E) setzt sie schon. Helm: Die Installations-Prüfung nutzt dieselbe Allowlist — ohne Keycloak-Issuer bricht `helm install/upgrade` bei jedem `backend.environment` außer `development` ab (vorher nur bei `production`). Prod und Test laufen mit dem Default `production` und gesetztem Issuer, also ohne Änderung. `.env.example` nennt `ENVIRONMENT=development` (vorher das ungenutzte `ENV`), README ergänzt.

### Billing: Mindestbetrag-Übertrag, gescheiterte Lastschrift, Gutschrift mit FreeFinance und Mollie

- **Mindestbetrag-Übertrag (AC-8):** Bisher wurde ein Quartal unter dem Mindestbetrag nur als `carryover` markiert, der Betrag aber nie ins Folgequartal übernommen (ging verloren; das QA-Häkchen war falsch). Jetzt addiert die Berechnung das nicht abgerechnete Vorquartal desselben Jahres, setzt `carryover_from_period_id` und prüft den Mindestbetrag gegen die Summe. In Q4 verfällt ein Rest unter dem Mindestbetrag (`below_minimum`), es gibt keinen Übertrag ins Folgejahr. Ein Quartal ohne eigene Aktivierung, aber mit Übertrag, ist nicht mehr `no_activity`. Die Rechnung weist den Übertrag als eigene Position aus; die Lastschrift zieht den Gesamtbetrag. Re-Runs sind idempotent, solange das Vorquartal unverändert ist. Defensiv verweigert die Berechnung ein Quartal, dessen Übertrag das Folgequartal schon übernommen hat (409 `carryover_consumed`, sonst würde der Betrag doppelt verrechnet); über Cron und „Jetzt abrechnen“ ist das heute nicht erreichbar, weil beide nur das letzte abgeschlossene Quartal rechnen. Aktivierungs-Kosten-Projektion: neues Feld `carryoverGrossEur`, `projectedGrossEur` enthält den Übertrag; die EEG-Karte zeigt „Übertrag aus Vorquartal(en)“ und in Q4 „verfällt“.
- **Gescheiterte Lastschrift:** Meldet Mollie `failed`, `canceled` oder `expired`, bleibt die Rechnung offen (`sent`/`overdue`) statt still auf `cancelled` zu gehen. Sie wird nach 14 Tagen über den normalen Pfad überfällig (inkl. Cool-down). Der Überfällig-Check fragt vorher Mollie: läuft die aktuelle Lastschrift noch (`open`/`pending`/`authorized`, z. B. nach „erneut anstoßen“) oder ist sie laut Mollie bezahlt (der Status-Sync bucht sie), wird die Rechnung an diesem Tag übersprungen (Log, Zähler `overdue_deferred`). Ist Mollie nicht lesbar, wird bis 7 Tage nach der 14-Tage-Schwelle übersprungen, danach trotzdem gemahnt; Lesefehler zählen als Fehler des Daily-Laufs (Cron-Alert). Gutgeschriebene Rechnungen werden nicht mehr überfällig. Rechnungen, die der alte Code bei einer gescheiterten Lastschrift schon auf `cancelled` gesetzt hat, bleiben `cancelled`; prüfen mit `SELECT id, billing_period_id, mollie_payment_id, sent_at FROM member_onboarding.billing_invoice WHERE status = 'cancelled' AND mollie_payment_id IS NOT NULL AND freefinance_invoice_id IS NOT NULL;` Neu: Audit `mollie_payment_failed` und Owner-Mail „Lastschrift gescheitert“ einmal pro Zahlung; bei einer gutgeschriebenen Rechnung nur Audit.
- **Lastschrift erneut anstoßen:** Neuer Owner-Endpoint `POST /api/admin/billing/invoices/{id}/retry-debit` und Knopf im Rechnungen-Tab. Nur für offene Rechnungen ohne Gutschrift, EEG live mit aktivem Mandat, und nur wenn die bisherige Lastschrift gescheitert ist oder fehlt (offen, bei der Bank oder bezahlt → 409). Nutzt den Freigabe-Pfad inkl. Vendor-Pre-Lookup; gespeichert per Compare-and-set, damit zwei Klicks keine zweite Lastschrift anlegen. Wird die Rechnung währenddessen gutgeschrieben, wird die neue Lastschrift storniert (Audit `mollie_payment_canceled`) und der Retry antwortet 409. Bestätigungsdialog vor dem Einzug; für gutgeschriebene Rechnungen kein Knopf. Audit `debit_retried`.
- **Gutschrift (AC-21a):** Legt jetzt eine Gutschrift in FreeFinance an (bisher nur DB-Zeile) und speichert deren Nummer. Eine offene, stornierbare Mollie-Lastschrift wird storniert (`DELETE /v2/payments/{id}`, neue Client-Methode). Ist sie schon bezahlt, zeigt der Dialog „Rückerstattung manuell im Mollie-Dashboard“ — keine automatische Erstattung. Teilfehler: scheitert FreeFinance, wird die Gutschrift-Zeile wieder entfernt (502, neuer Versuch möglich, Audit `credit_note_failed`); Fehler danach (Referenz speichern, Mollie) rollen nichts zurück und erscheinen als Hinweis im Dialog. Zweite Gutschrift zur selben Rechnung → 409 (Zeilensperre); falscher Status → 409 `invalid_status` (vorher 500), unbekannte Rechnung → 404. Die Gutschrift storniert die aktuelle Lastschrift (nach einer erneuten Lastschrift die neue). Die Gutschrift-Positionen entstehen aus der aktuellen Periode; wird ein schon abgerechnetes Quartal per „Jetzt abrechnen“ neu berechnet, können sie von der Rechnung abweichen (bekannte Grenze: keine gespeicherten Rechnungspositionen, ohne Migration nicht lösbar). Audit `mollie_payment_canceled`. Die EEG-Mail bleibt.
- Keine Migration. FreeFinance-Gutschrift-Body vor dem ersten Live-Einsatz im Trial prüfen (nicht live verifiziert).

### Fix: Aktivierungs-Mail-Marker nach Reset nicht mehr gesetzt

- Im Auto-Modus geht die Beitrittsbestätigung nach dem Commit asynchron raus und setzt danach `activation_notification_sent_at`. Wurde der Antrag in diesen Sekunden per `reset-activation` (oder einen späteren Reset) zurückgesetzt, ging die Beitrittsbestätigung trotzdem raus und der Marker stand danach wieder am Antrag; bei der nächsten Aktivierung übersprang der Versand die Mail. Jetzt prüft der Versand nach dem Neuladen auch den Status (nicht mehr `activated` → keine Mail, Info-Log), und es setzen `SetActivationNotificationSentAt` und `SetBoardDeclarationSentAt` (Vorstands-Modus, gleiches Muster nach dem Commit bzw. im Aktivierungs-Check-Batch) den Marker nur, solange der Antrag `activated` ist (`WHERE status = 'activated'`); sonst Info-Log „activation marker skipped: application not found or not activated". Bewusstes Restrisiko: Reset und erneute Aktivierung beide innerhalb eines laufenden SMTP-Versands (Sekunden) — dann setzt der alte Versand den Marker der neuen Aktivierung. Swagger-Text zu `reset-activation` nennt jetzt `ready_for_activation` statt `imported` (PROJ-125). Beide Marker werden nur direkt nach einer Aktivierung gesetzt, sonst ändert sich nichts.

### Billing: bezahlte Rechnung hebt keine manuelle Sperre mehr auf

- `OnInvoicePaid` nutzt denselben Helfer wie Gutschrift und Chargeback-Rücknahme: Reaktivierung nur, wenn keine überfällige Rechnung mehr offen ist **und** die jüngste Sperre der Zahlungs-Cool-down ist. Vorher hob jede bezahlte letzte Rechnung auch eine manuelle Sperre des Owners still auf. Ausnahme bleibt: Wurde die Rechnung erst *nach* der manuellen Sperre überfällig, ist der Zahlungs-Cool-down die jüngste Sperre, und die Zahlung hebt beide auf (Single-Reason-Modell).
- Logs nennen jetzt, warum ein Cool-down nach einer Zahlung bleibt (`open_overdue` bzw. `latest_reason_code`).
- Nebenwirkung: Bei einer EEG, die gar nicht gesperrt ist, schreibt eine Zahlung kein `reactivated`-Event mehr, und der Daily-Sync zählt sie nicht mehr als „Cool-down aufgehoben“.

### Billing: Chargeback-Folgepunkte aus #200 (Mail-Race, Teil-/zurückgenommene Chargebacks, Vendor-Pre-Lookup, Cool-down nach Gutschrift)

- **Mail-Race:** Webhook (Server-Pod) und Daily-Cron (CronJob-Pod) konnten denselben Chargeback gleichzeitig verarbeiten; beide sahen „noch nicht gemeldet“ → zwei Owner-Mails, zwei Audit-Zeilen. Neu: `InsertOncePerPayment` prüft und schreibt das Audit-Ereignis unter einer transaktionalen Advisory-Sperre je Art + Zahlung; Mandat-Flip und Mail laufen nur für den Gewinner. Der Schlüssel enthält die ID des jüngsten offenen Chargebacks, damit ein zweiter Chargeback nach einer Rücknahme wieder gemeldet wird (Einträge ohne ID gelten weiter pro Zahlung).
- **Zurückgenommener Chargeback:** Bei einem Chargeback liest der Sync jetzt `GET /payments/{id}/chargebacks`. Tragen alle Chargebacks `reversedAt`, geht die Rechnung zurück auf `paid` (nur aus `sent`/`overdue` ohne `paid_at`, nicht bei Gutschrift), ein reiner Zahlungs-Cool-down endet (manuelle Sperren bleiben), neues Audit `mollie_chargeback_reversed` (einmal pro Zahlung). Das Mandat bleibt aus, keine Mail. Bisher blieb die Rechnung offen, obwohl das Geld zurück war.
- **Teil-Chargeback:** Mail („Zurückgebuchter Betrag: EUR X von EUR Y“) und Audit nennen den offenen (nicht zurückgenommenen) Betrag statt `amountChargedBack`; Audit trägt `payment_amount` und `partial`. Die Rechnung wird weiterhin ganz geöffnet (sie kennt keinen Teilbetrag). Ist die Chargeback-Liste nicht lesbar, gilt wie bisher `amountChargedBack`.
- **Vendor-Pre-Lookup vor der Lastschrift:** Vor `CreateRecurringPayment` sucht die Freigabe unter den Zahlungen des Mollie-Kunden eine gültige mit `metadata.billing_invoice_id` = Rechnung und übernimmt sie (Metadaten tolerant gelesen: eine von Hand angelegte Zahlung mit anderem Metadaten-Typ wird übersprungen). Schützt vor Doppel-Lastschrift nach Absturz + Neu-Freigabe außerhalb von Mollies 1-h-Idempotenz-Fenster. Ist Mollie nicht lesbar, wird nicht eingezogen (Rechnung `sent` mit Fehlervermerk, wie bei gescheitertem Create). FreeFinance bleibt beim bestehenden DB-Pre-Lookup (Restfenster PROJ-108c).
- **Cool-down nach Gutschrift:** Storniert eine Gutschrift die letzte überfällige Rechnung einer EEG, endet der Zahlungs-Cool-down sofort (`reactivated`, `reason_code='credit_note'`) — nur wenn die jüngste Sperre der Zahlungs-Cool-down ist; manuelle Sperren bleiben.
- `invoice_repo`: Spaltenliste und Scan-Schleife je einmal (`invoiceSelect`, `queryInvoices`) statt viermal.
- Keine Migration (`billing_audit_log.kind` und `reason_code` ohne CHECK).

### Audit-Restpunkte: Core-Resync-Längen, CI-Postgres per Digest, Mail-`ctx` (Audit 2026-12-08)

- **Core-Resync übernimmt keine zu langen Werte mehr.** Ist ein Wert in eegFaktura länger, als das Admin-Bearbeiten erlaubt (z. B. Straße oder Ort über 100 Zeichen), bleibt der Onboarding-Wert stehen; die Antwort meldet das Feld in `skipped`, die Admin-Oberfläche zeigt eine Warnung. Vorher wurde der Wert übernommen und der Antrag ließ sich danach im Admin-Bearbeiten nicht mehr speichern. Die übrigen Felder werden normal abgeglichen.
- **CI:** Postgres-Service im E2E-Job per Digest gepinnt.
- **Mail-`ctx` (Q-B15-Rest):** bewusst nicht an den SMTP-Versand weitergereicht — ein abgebrochener Request würde sonst eine Mail abbrechen, deren Auslöser die DB schon gespeichert hat, ohne Wiederholung (Kunden-Onboarding). Begründung als Kommentar am `MailService`; gegen hängendes SMTP schützt der 10-s-Timeout.

### Backend: `application.bank_confirmed_at` wird nicht mehr gelesen (Audit DC6, Schritt 1 von 2)

- Die Spalte stempelte den Übergang `awaiting_bank_confirmation → ready_for_activation`; den Status gibt es seit PROJ-91 (2026-06-09) nicht mehr. Seitdem schrieb kein Code die Spalte, gelesen wurde sie nie (nur in `Application.BankConfirmedAt` gescannt; nicht im Frontend, Export oder Config-Export). Entfernt: Feld, Scan, Parameter von `UpdateStatusAdminTx`, die `= NULL`-Zeilen in `ResetImportTx`/`ResetToReviewTx`, API-Feld `bankConfirmedAt` (war `omitempty` und für alle seit PROJ-91 bearbeiteten Anträge leer), Swagger und Doku. Die Spalte bleibt vorerst in der Datenbank (ein alter Pod liest sie während des Rollouts); der Drop folgt in einem eigenen PR, wenn dieser Stand in Test und Prod läuft.
- Doku: Die Reset-Pfade nannten eine Feldanzahl (13), die nicht mehr stimmte (`edition_at_activation`, `consent_reminder_*` kamen dazu). Die Zahl ist überall entfernt; `docs/api-spec.md` (`/reset-import`) führt jetzt die vollständige Liste, die anderen Stellen verweisen darauf.

### Formular-Konsistenz und einheitliche Bezeichnungen (Audit 2026-11-07 K15; Review-Folgepunkte #199/#201)

- **Fehlerbehebung – Korrigieren-Link (`needs_info`):** Ein Unternehmen, eine Gemeinde oder ein Verein konnte beim Korrigieren die Ansprechperson bzw. die abweichende Rechnungs-E-Mail nicht entfernen. Das Formular schickte beim abgewählten Haken keinen Wert, der Server las das als „unverändert“, Ansprechperson und Rechnungs-E-Mail blieben gespeichert. Jetzt geht der Haken bei Organisationen immer als `true`/`false` mit (wie im Admin-Bearbeiten); der Server leert die Felder bei `false` (bestehende Logik). Bei Personentypen bleibt er weggelassen. Ebenso lassen sich Name und Telefon der Ansprechperson einzeln leeren (geleertes Feld geht als `""` mit, der Server speichert NULL — wie im Admin-Bearbeiten).
- **Fehlerbehebung – Leerzeichen in E-Mail-Feldern:** Das Beitrittsformular prüfte E-Mail der Ansprechperson und Rechnungs-E-Mail getrimmt, schickte aber den Rohwert; „max@example.org “ scheiterte erst am Server mit 400. Jetzt trimmt der Payload E-Mail, Ansprechperson und Rechnungs-E-Mail wie das Admin-Bearbeiten; ein nur aus Leerzeichen bestehender Wert geht nicht mit.
- **Externe API:** `residentStreet` und `residentCity` haben jetzt die Grenze 100 wie im öffentlichen Formular und im Admin-Bearbeiten (vorher 255). Ein längerer Wert wurde gespeichert, der Antrag ließ sich danach im Admin-Bearbeiten aber nicht mehr speichern. Längere Werte → `422 validation_error` mit Feldname; `docs/api-spec.md` 8.1 nennt die Grenzen. Abwägung: die DB-Spalte erlaubt 255; ein Integrator mit Straßen- oder Ortsnamen über 100 Zeichen bekommt jetzt 422 statt 201 — bei österreichischen Adressen praktisch ausgeschlossen. Werte über 100 Zeichen können weiterhin über den Core-Resync (`resync_service.go`) in den Antrag kommen — Folgepunkt, nicht in diesem PR.
- **K15 – eine Quelle je Bezeichnung.** Backend: `shared.MemberTypeLabel` für Mails und das Beitritts-PDF (vorher zwei Kopien). Frontend: `MEMBER_TYPE_LABELS` aus `MEMBER_TYPE_OPTIONS` für Antrags-Detail, Admin-Bearbeiten und SEPA-Einstellungen; `billing/invoice-status.ts` für Owner-Rechnungsliste und EEG-eigene Rechnungen. Datenexport bleibt bewusst bei eigenen Tabellen (Zellwerte sind eine Datenschnittstelle für EEG-Tabellen und Plugins).
- **Sichtbare Textänderungen** (Wortlaut des Beitrittsformulars ist maßgeblich):
  - Mitglieder-Mail „Antrag eingegangen“, EEG-Benachrichtigung „Neuer Antrag“, Beitritts-PDF (Beitrittsbestätigung und Beitrittserklärung): Mitgliedstyp „Landwirt“ → „Pauschalierter Landwirt“, „Gemeinde“ → „Gemeinde / öffentliche Körperschaft“.
  - Admin-Antragsdetail und Admin-Bearbeiten: „Gemeinde / öffentl. Körperschaft“ → „Gemeinde / öffentliche Körperschaft“.
  - EEG-Einstellungen SEPA-Wahl: „Privat“ → „Privatperson“, „Gemeinde“ → „Gemeinde / öffentliche Körperschaft“.
  - Rechnungen (Owner-Liste und EEG-Ansicht): „Draft“ → „Entwurf“, „Preview“ → „Vorschau“ (Owner), „Ueberfaellig“ → „Überfällig“; Billing-Audit-Filter „Ueberfaellig markiert“ → „Überfällig markiert“. Benutzerhandbuch (Rechnungen) spricht jetzt durchgehend von „Vorschau“.
  - Unverändert: Datenexport-Zellwerte, Erzeugungsart (Kurzform „PV“ in der Zählpunkt-Detailzeile von Mail/PDF/Admin, Langform „Photovoltaik“ im Export — beides bewusst, jetzt im Code begründet).

### Backend-Kleinkram (Audit 2026-11-07: T5, Q-B11, Q-B15; Review-Folgepunkte)

- **Admin-`iban`:** Ein mitgesendeter, unveränderter IBAN-Wert (verglichen ohne jeglichen Whitespace und ohne Groß-/Kleinschreibung) wird jetzt angenommen und ignoriert; nur ein abweichender Wert bleibt `400`. Ein API-Client, der den ganzen Datensatz zurückschickt, scheitert nicht mehr. Test.
- **Core-Pfadsegmente escaped:** Teilnehmer-ID, Tenant und Billing-Config-ID gehen per `url.PathEscape` in die Core-URLs — ein `/` oder `?` im Wert trifft keinen anderen Endpunkt. Für gültige Werte (UUIDs, RC-Nummern) ändert sich nichts. Test.
- **T5** Sperre für `TEST_AUTH_MODE=headers` als `validateTestAuthMode` mit Tabellentest. Seit 2026-12-09 Allowlist: der Modus startet nur mit `ENVIRONMENT=development` (CI, Screenshots). Vorher sperrte nur der exakte Wert `production` — ein Tippfehler oder ein fehlender Wert hätte die fälschbaren Test-Header durchgelassen. Helm setzt `production` als Default, laufende Umgebungen sind nicht betroffen.
- **Q-B11** Person-/Adressfelder und Zusatzangaben als gemeinsame Feldgruppen `PersonFieldsUpdate`/`ExtraFieldsUpdate` (eingebettet, JSON-Keys flach, Tags unverändert) mit je einem Helfer für Mitglieder- und Admin-Bearbeiten; dazu `grantNetworkOperatorAuthorization`. Gleiche Reihenfolge und Fehler wie vorher.
- **Q-B15** `shared.Deref` statt acht gleicher `deref*`-Helfer; `claimsSubject(r)` statt 18 Inline-Kopien und `billingSubject`; ein `YesNoLabel` für Ja/Nein in Mails und Beitrittsbestätigungs-PDF (vorher sechs Inline-Kopien); `ResolveSepaMandateType` ohne ungenutzten Parameter; `ApplicationRepository.HasAnyActivationFor` (ohne Aufrufer) entfernt.

### Backend: Tenant-Prüfung an einer Stelle (Audit 2026-11-07 Q-B7)

- Die EEG-Berechtigung der Admin-Handler läuft über `canAccessRC(claims, rc)` und `writeForbidden` in `internal/http/tenant.go`; die beiden gleichnamigen `parseRCAndCheck` (Admin, Datenexport) sind eine Funktion. 16 Inline-Prüfungen umgestellt (API-Key, Rechtsdokumente, Tarife, Antragsdetail, Kunden-Onboarding, EEG-Rechnungen, Config-Export), Zugriff unverändert: Superuser alles, Tenant-Admin nur RCs aus dem Token, ohne RCs nichts.
- **Sichtbar:** Ein 403 wegen fremder EEG meldet in allen Handler-Prüfungen `Kein Zugriff auf diese EEG.` (Code `forbidden` wie bisher). Vorher je nach Endpunkt `Forbidden`, `Kein Zugriff auf diesen Antrag.` oder `Kein Zugriff auf diese EEG.`; drei Prüfungen in Services (EEG-Wechsel, fremde Datenexport-Konfigurationen/-Jobs, Kunden-Onboarding-Status) melden weiter `Forbidden`. Der Datenexport meldet ein fehlendes `rc_number` mit demselben Text wie die übrigen Admin-Endpunkte.
- Listen-Filter (Antragsliste, Bulk-Aktionen, Import-/Aktivierungs-Batch, EEG-Liste) bleiben unverändert — dort ist `nil` das Superuser-Signal, keine Ja/Nein-Prüfung.
- Query-Parameter-Namen unverändert; `docs/api-spec.md` §3 nennt jetzt die zwei Ausnahmen mit `rcNumber` (Tarife, Config-Export/-Import) und das 403-Format.
- Tests: Tabellentests für `canAccessRC` (Superuser, mehrere RCs, `nil`/leere RC-Liste) und `parseRCAndCheck`.

### Helm: Postgres mit schreibgeschütztem Root-Dateisystem (KSV-0014)

- Der Postgres-Container läuft mit `readOnlyRootFilesystem: true`. Beschreibbar sind nur das Daten-Volume und zwei `emptyDir` für `/var/run/postgresql` (Socket, Lockfile) und `/tmp`. Lokal mit `postgres:16-alpine`, UID 999 und read-only Root geprüft: Erst-Init, Neustart mit vorhandenen Daten, `CHECKPOINT` (Velero-Hook) und ein auf Platte ausgelagerter Sort laufen. Die KSV-0014-Ausnahme in `.trivyignore.yaml` entfällt; Trivy 0.77 meldet für `postgres.yaml` nichts. **Deploy:** Das Postgres-StatefulSet startet dabei einmal neu (kurze DB-Unterbrechung).

### Tests: DB-gestützte Integrationstests für Statuswechsel, Resets, Einreichen und Import (Audit 2026-11-07, T6)

- Neues Paket `internal/integration`: läuft nur mit `TEST_DATABASE_URL` (sonst übersprungen), legt auf dem Server eine eigene Datenbank an, spielt alle Migrationen ein und löscht sie am Ende. Verdrahtung wie `cmd/server` mit echten Repositories und PDF-Generatoren, Mail und Core als Fakes; jeder Test legt seine eigene EEG an.
- Abgedeckt: Aktivierung setzt Edition-Snapshot und Trial-Start (nur beim ersten Mal), auch über den Aktivierungs-Check-Batch; Ablehn-Mail-Fehler schreibt nichts, `notifyMember=false` geht ohne Mail durch; Vorstands-Modus rollt bei Mailfehler die Aktivierung samt Billing-Feldern zurück und verweigert ohne Kontaktadresse; PROJ-31-Sperre vor der Bestätigung; unerlaubter Übergang; `reset-import` (auch Sperre bei laufendem Import), `reset-activation` (Import-Daten bleiben), `reset-to-review` (Feld-Cleanup); Einreichen mit Einwilligungen, unbekanntes Dokument → 400 ohne Schreibvorgang, Bestätigungs-Token nur als Hash; Import erfolgreich bis `ready_for_activation`, Core-Fehler → `import_failed` und erneuter Import, Ablehnung vor dem Core-Aufruf (Status, fremder Tenant, Mitgliedsnummer im Core oder lokal vergeben).
- CI: Der Backend-Job bekommt einen Postgres-16-Service und `TEST_DATABASE_URL`; `go test ./...` führt die Tests dort mit aus. Lokal: `TEST_DATABASE_URL=postgres://postgres:password@localhost:5432/postgres?sslmode=disable go test ./internal/integration/`.

### Frontend: Zählpunkt-Felder, Downloads und Status-Dialoge entflochten (Audit 2026-12-08, F11–F13, verhaltensneutral)

- **F11** `MeteringPointFields` und seine Blöcke (Zählpunkt-Zeile, Erzeugung, Batterie, Verbrauch, abweichende Adresse) holen das Formular über `useFormContext` statt über eine `form`-Prop und leiten Sichtbarkeit/Pflicht je Feld selbst aus dem Feld-Zustand ab — die Zeile bekam vorher 21 Props, jetzt 6. Die beiden Effekte für die Checkboxen „Abweichende Adresse“ und „Batteriespeicher vorhanden“ bleiben bewusst: sie öffnen den Block, wenn Werte nachträglich per `form.reset` (Entwurf/Admin-Laden) ankommen, und lassen ihn danach offen; eine abgeleitete Variante würde beim Leeren aller Felder den Block zuklappen.
- **F12** Die vier Download-Handler im Antrags-Detail (Excel, Beitrittsbestätigung, Beitrittserklärung, SEPA-Mandat) laufen über einen Hook `useDownload` (Lade-Flag, Fehlermeldung bzw. Toast, Browser-Download).
- **F13** `AdminStatusActions` (809 → 446 Zeilen): die Dialoge „Begründung“ (Ablehnen, Infos anfordern, drei Resets), „EEG umzuordnen“ und „Manuell aktivieren“ liegen in `admin-status-dialogs.tsx` mit eigenem State; der Elternteil remountet sie je Öffnung per `key` statt die Felder von Hand zurückzusetzen. Fehlerbeschreibung (Konflikt mit „Seite neu laden“) ist eine gemeinsame Funktion.
- Aus dem Review: Begründungs-Dialog und „Manuell aktivieren“ lassen sich während des Requests nicht schließen (sonst Escape + Wiederöffnen → zweiter Statuswechsel bzw. zweiter POST); die Aktionsleiste bleibt gesperrt, solange der Begründungs-Dialog sendet (wie vor dem Aufteilen). Test `admin-status-dialogs.test.tsx`.

### Frontend-Kleinkram (Audit 2026-11-07: K13, Q-F2, Q-F3, Q-F5)

- **K13** Der Statusfilter der Antragsliste bietet jetzt auch „E-Mail bestätigt“ an. Die Optionen kommen aus der Badge-Konfiguration (`STATUS_CONFIG`) statt aus einer eigenen Liste — gleiche Labels, kein Status fehlt mehr.
- **Q-F2** „Cockpit“, „Abrechnung“ und „Plattform-Buchungen“ in der Admin-Navigation sind eine Komponente `OwnerNavLinks` mit einer Owner-Probe (`GET /api/admin/owner-cockpit/me`) statt drei Komponenten mit drei gleichen Requests. Sichtbarkeit unverändert (nur Owner). Test.
- **Q-F3** Der Kunden-Onboarding-Client (`src/lib/customer-onboarding-api.ts` → `src/lib/api/customer-onboarding.ts`, über `@/lib/api` importiert) läuft über `adminRequest` wie die anderen Module: abgelaufene Sitzung leitet zur Anmeldung weiter, Fake-Auth-Header in Test-Builds, Fehler kommen mit der deutschen Server-Meldung statt „List failed: 500“. AVV-PDF-Download mit derselben Fehlerbehandlung wie die anderen PDF-Downloads. Test.
- **Q-F5** Die Cockpit-Seite lädt über `listCockpitEEGs` (`adminRequest`, `no-store`) statt eigenem Fetch mit eigener Base-URL; 403 wird am Fehlercode `forbidden` erkannt. Der Core-Token wird an zwei Stellen (Stammdaten-Resync, `coreAuthHeader`) über `loadCoreToken()` gelesen statt über den hart kodierten localStorage-Schlüssel.
- Q-F6 (toter Code) war bereits mit #192 erledigt. `SettingsEditorProvider` bleibt als dünne Hülle: sie hält den Context privat, sodass Editoren nur über `useSettingsEditor` anbinden.

### Backend: lange Orchestrierungsfunktionen in Schritte zerlegt (Audit 2026-12-08, B9, B1-Rest, verhaltensneutral)

- **B9** `ImportService.Import` (319 → 55 Zeilen), `submitApplication` (301 → 61), `AdminUpdateApplication` (275 → 74), `ChangeStatus` (195 → 115) und `main()` (662 → 161) rufen benannte Schritte auf (Vorprüfungen, Payload-Bau, Fehlerbuchung, Transaktion, Mailversand, Verdrahtung). Routen in `cmd/server/routes.go`. Gleiche Aufrufreihenfolge, gleiche Fehlerpfade und Meldungen, SQL, Status-Übergänge und Mails unverändert; die Routenliste ist vorher und nachher identisch (141 Registrierungen, gleiche Reihenfolge).
- **B1-Rest** Die Aktivierungs-Mail des Aktivierungs-Check-Batches (Auto-Modus async, Vorstands-Modus sync mit Rückrollen auf `ready_for_activation` bei Mailfehler) liegt jetzt in `AdminApplicationService.DispatchActivationMail` statt im HTTP-Handler. Die Entscheidungen (Modus, Wieder-Aktivierung, Rückrollen, Marker) sind per Test abgedeckt. Drei nur dafür exportierte Service-Wrapper entfallen.

### Frontend: Settings-Editoren melden Dirty-Stand und Verwerfen über einen Hook (Audit 2026-12-08, F8)

- **F8** Die fünf Editoren der Einstellungsseite (Stammdaten & SEPA, Einleitungstext, Formular-Felder, Mehrfachteilnahme, Erinnerung) hingen je über eine `onDirtyChange`-Prop und ein imperatives Handle (`ref` + `discardChanges`) an der Seite; die Seite hielt fünf Refs und eine if-Kette zum Verwerfen. Jetzt meldet jeder Editor beides über `useSettingsEditor(tab, dirty, verwerfen)` (`src/hooks/use-settings-editor.tsx`), die Seite liest Dirty-Stand und Verwerfen über `useSettingsEditorRegistry` (Context). Kein `forwardRef` mehr in diesen Editoren. Die Speicherwege bleiben je Editor, wie sie sind (Auto-Save 500 ms, Button, Button + Auto-Save nach 30 s); Texte, Debounce-Zeiten und Dirty-Erkennung unverändert.
- **Verhaltensänderung (Fehlerbehebung):** Wird ein Editor abgebaut, gilt sein Tab als sauber — bisher nur bei „Erinnerung“. Bei „Verwerfen und Tab wechseln“ baut Radix den Tab im selben Schritt ab, sodass der Editor „nicht mehr dirty“ nie melden konnte; der Punkt am Tab und die Warnung beim Verlassen der Seite blieben stehen.
- Der React-Compiler-Lint prüft die drei bisherigen `forwardRef`-Editoren jetzt mit. Behoben statt unterdrückt: Token-Ref wird im Effekt statt beim Rendern gesetzt; Laden setzt `loaded` nicht mehr vorab zurück (Editoren sind pro EEG per `key` neu gemountet), Fehlerzustände werden nach dem Laden zurückgesetzt; der Einleitungstext lädt erst, wenn der Editor steht, und der Auto-Save vergleicht mit dem zuletzt getippten Text statt den erst später angelegten Editor zu lesen. Suppressions-Baseline unverändert.
- Aus dem Review (bestehende Fehler, jetzt behoben): Einleitungstext, Mehrfachteilnahme und Erinnerung luden neu, sobald NextAuth das Access-Token erneuerte (z. B. beim Fensterfokus), und überschrieben dabei ungespeicherte Eingaben; beim Einleitungstext konnte ein währenddessen fälliger Auto-Save den alten Text zurückschreiben. Jetzt wird einmal pro Mount (pro EEG) geladen, das Token über eine Ref gelesen. Der Einleitungstext zeigt nach einem Ladefehler eine Meldung und bleibt gesperrt (bisher leerer, speicherbarer Editor, der den gespeicherten Text überschreiben konnte) und ist wie die anderen erst nach dem Laden editierbar. Settings-Seite: Nach dem Wechsel in die einfache Ansicht aus dem Tab „Erinnerung“ fragte ein Tab-Wechsel weg von den Stammdaten nicht nach Verwerfen (gemerkter und sichtbarer Tab liefen auseinander) — Tab-Wechsel, Verwerfen und Dialog stützen sich jetzt auf den sichtbaren Tab. Das Sperren/Freigeben der Text-Editoren (`setEditable`) löst kein update-Event mehr aus — sonst wurde ein gespeicherter Text mit Apostroph oder Anführungszeichen (vom Server als `&#39;`/`&#34;` bereinigt) beim bloßen Öffnen dirty, beim Einleitungstext samt Auto-Save nach 30 s. Die Status-Knöpfe der Formular-Felder tragen `aria-pressed`. Tests: Token-Wechsel ohne Neuladen (je Editor), Ladefehler Einleitungstext, `page.test.tsx` für den Tab-Wechsel.
- Tests: `settings-editors-dirty.test.tsx` nagelt Dirty, Verwerfen, Speichern und Auto-Save je Editor fest (erst gegen die alte Anbindung grün, danach nur der Adapter getauscht); `src/test/settings-editor-harness.tsx` rendert einen Editor wie die Seite.

### Frontend-Folgepunkte (Audit 2026-12-08: F16, F17-Rest; Review-Folgepunkte)

- **Feldlängen wie im Backend:** Das Beitrittsformular ließ bei Vorname/Nachname, Straße und Ort 255 Zeichen zu, bei Firmenname und Kontowortlaut 255 — das Backend nimmt 100 bzw. 150 an; ein zu langer Wert scheiterte erst beim Absenden mit 400. Jetzt gelten die Backend-Grenzen, dazu erstmals Grenzen für Telefon (50), Netzbetreiber-Kundennummer und Zählerinventarnummer (100), Ansprechperson (150/200/50) und Rechnungs-E-Mail (200). Gilt auch für Admin-Bearbeiten (abgeleitetes Schema; Kontoinhaber 150, Mandatsreferenz 255). Felder, die je nach Mitgliedstyp oder Haken ausgeblendet und dann nicht gesendet werden (Name/Firma, Titel, Firmenbuchnummer, Ansprechperson, Rechnungs-E-Mail, Netzbetreiber-Felder im Beitrittsformular), werden nur geprüft, wenn sie gesendet werden (`GATED_MAX_LENGTH`) — ein versteckter, zu langer Wert blockiert das Absenden nicht stumm. Gemessen wird die rohe Länge wie im Backend. Ansprechperson und Rechnungs-E-Mail gelten im Beitrittsformular nur noch bei Org-Typen (Pflicht-, Längenprüfung und Payload mit derselben Bedingung); beim Wechsel auf Privatperson/Landwirt werden beide Haken zurückgesetzt — vorher blockierte ein stehengebliebener Haken (z. B. leerer Name der Ansprechperson) das Absenden stumm. Tests.
- **Deutsche Fehlermeldungen im Beitrittsformular** für zod-Standardfälle (Länge, Zahl, Typ) — ein gemeinsamer Helfer `germanZodMessage` für Beitrittsformular und Admin-Bearbeiten (dort weiter mit Feldname). Test.
- **F17-Rest:** Kunden-Onboarding-Status hat eine Farbe je Zustand (`CUSTOMER_ONBOARDING_STATE_BADGE`) für Antragsliste, Detailseite, Cockpit und Status-Karte. „Wartet auf Freischaltung“ war in Liste und Status-Karte amber, im Cockpit blau — jetzt überall blau, amber bleibt „suspendiert“. Keine `dark:`-Reste außerhalb von `ui/` mehr.
- **F16 Playwright:** `tests/generate-screenshots.spec.ts` gelöscht — lief in der CI ohne eine einzige Assertion und ist durch `scripts/generate-screenshots.ts` ersetzt. Assertions, die 401 neben 200/400 akzeptierten, geschärft: ohne Header genau 401, mit Test-Auth-Headern genau 200 bzw. 400 (Lesezugriffe, Validierung, Bulk-Aktion mit nicht existierender ID). Schreibende Aufrufe auf die geteilte Test-EEG bleiben bewusst unauthentifiziert (würden parallel laufende Specs stören). `BACKEND` und `skipIfNoTestAuth` je einmal in `tests/helpers/` statt 14× bzw. 8× kopiert. Im Screenshot-Skript warten drei Schließ-Schritte auf das Verschwinden von Dialog/Menü statt auf feste Zeit (Timeout + Warnung wie die übrigen Schritte). Kommentar in `tests/helpers/auth.ts` korrigiert: im Dev-Modus ohne `KEYCLOAK_JWKS_URL` lässt das Backend alles durch.

### Billing: Chargeback öffnet die Rechnung wieder, Chargeback-Recheck, abgeleiteter Idempotency-Key (Folge von #189, Audit B11)

- **Rechnung nach Chargeback** wieder `overdue`, `paid_at` geleert (`MarkChargedBack`, idempotent, vor dem Dedupe-Check). Bisher blieb sie `paid`, obwohl das Geld zurückgebucht war. Gibt es zur Rechnung schon eine Gutschrift, bleibt sie unverändert (Mandat aus, Audit, Mail laufen trotzdem). Umgekehrt zählt eine `overdue`-Rechnung mit Gutschrift nicht mehr als offen (`CountOpenOverdueForRC`/`CountOpenOverdueByRCs`): bisher blieb der Cool-down danach stehen und die Freigabe-Ansicht zeigte die EEG als überfällig. Kein automatischer Cool-down und kein erneuter Einzug (Mandat ist aus); die Owner-Mail nennt den Rechnungsstand nur, wenn er sich geändert hat. Tests.
- **Verlorener Chargeback-Webhook:** neuer Schritt `RunDailyChargebackRecheck` im Daily-Cron, nach Status-Sync, Overdue-Check und Reaper. Prüft bezahlte Rechnungen der letzten 13 Monate (Erstattungsfrist bei nicht autorisierter SEPA-Lastschrift) auf `amountChargedBack` und verarbeitet nur Chargebacks; Deadline 30 min, Fehler werden gezählt statt den Lauf abzubrechen; lädt nur die nötigen Spalten. Log-Feld `paid_rechecked`. Test.
- **Idempotency-Key** für Mollie-Lastschriften aus Rechnungs-ID + Body-Hash abgeleitet, für `EnsureCustomer` aus der RC-Nummer — wiederholte oder parallele Aufrufe derselben Rechnung innerhalb von Mollies 1-h-Fenster buchen nicht doppelt ab. **Nicht** abgedeckt: Absturz zwischen Mollie-POST und DB-Write mit späterer Neu-Freigabe (die In-Flight-Sperre löst erst der tägliche Reaper, also außerhalb des Fensters) — dafür braucht es vor Live-Billing einen Vendor-Pre-Lookup. Mandats-Start (0,01 EUR) behält eine Zufalls-UUID. Test.
- **B11** `backoffFn`-Paketvariablen (Mollie, FreeFinance) → Feld am Client; Tests setzen es am Client statt per `init()`.

### Backend: Core-Client, HTTP-Writer, Export-Katalog, Übergangs-Test (Audit 2026-12-08, B12)

- **Q-B9** Core-Client: ein gemeinsamer Request-Ablauf (`guard`, `send`, `readBody`, `decodeJSONList` in `coreclient/core_request.go`) statt acht Kopien von Vorbedingungen, Headern, Timeout-Mapping, begrenztem Lesen und Leer-Body-Diagnose; netto ~140 Zeilen weniger. Vorher festgehaltener Tabellentest über alle sieben Aufrufe (Methode, Pfad, Header, Vorbedingungen, 502, Timeout, Abbruch, HTML-Antwort, Leer-Body-Diagnose) lief vor und nach dem Umbau grün. Textänderungen nur bei (praktisch nie erreichten) Fehlern beim Bauen eines Requests: „failed to build request“ → „build core request“ (Teilnehmer anlegen/lesen/Feld-Update, Tarife, Netzbetreiber), „build request“ → „build graphql request“ (EEG-Stammdaten).
- **Q-B1 (Rest)** `internal/http`: ein `writeJSON` und ein `writeErrorResponse`; die `writeJSON`/`writeError`-Methoden der Handler und `writeJSONCockpit`/`writeJSONError` delegieren dorthin (Aufrufer unverändert), dazu auf `writeJSON` umgestellt: Vertrags-Sperre (423), EEG-Rechnungsliste, Abgleich/Resync/Mandats-Erneuerung, Health-Endpoints. Einziger eigener Writer bleibt der Konfig-Export (Download mit `charset` und `Content-Disposition`). Kodierfehler werden jetzt überall geloggt; das Log-Präfix „admin/billing:“ beim Kodierfehler entfällt. Ein `writeValidationErrors` für die vier Validierungs-Writer; ein Fehler, der keine Validator-Liste ist (Programmierfehler), wird geloggt und gibt 500 statt einer leeren 400-Validierungsantwort (Admin-Writer panickte vorher).
- **Q-B12** Export-Katalog (`fields.go`): ungenutzte Felder `Key`, `Label`, `Category` entfernt — Labels und Kategorien gehören dem Frontend-Katalog (`data-export-fields.ts`), das Backend liest nur Typ und Extraktor; Map-Keys unverändert. `SupportsFormat` einmal statt zweimal.
- **T4** Tabellentest der Admin-Übergangsmatrix: jede Kombination aus Ausgangs- und Zielstatus gegen die Liste in CLAUDE.md (nur generischer `/status`-Pfad).

### Redundante Indizes entfernt (Audit 2026-12-08: I8)

- Migration 000099 löscht fünf Indizes, die ein anderer Index vollständig abdeckt: `idx_application_registration_slug` (000002 wollte ihn ohne Schema-Präfix löschen, er blieb und lag seit der Umbenennung doppelt auf `rc_number`), `idx_application_rc_number`, `idx_status_log_application_id`, `idx_metering_point_application_id`, `idx_document_consent_application_id` (je Präfix eines zusammengesetzten Index). Grundlage: `pg_stat_user_indexes` in Prod vom 2026-12-08. Indizes ohne Zugriffe, die seltene Pfade bedienen (Suche, Billing, Abgleich, externe API), bleiben. Down stellt alle fünf wieder her; Up/Down/Up gegen frisches Postgres 16 geprüft.

### Backend: Folgepunkte aus den Reviews (Audit 2026-12-08, B6-Rest)

- **Neuantrag nutzt `ContactFieldsUpdate`:** `CreateApplicationRequest` bettet dieselbe Struktur ein wie Mitglieder- und Admin-Update (Netzbetreiber-Info, Ansprechperson, Rechnungs-E-Mail), der Service übernimmt sie mit `applyContactFieldsUpdate`. JSON-Schlüssel, Validierung und Fehler-Feldnamen unverändert (Test). Folge: Diese Felder werden beim Einreichen jetzt getrimmt, leere Werte als NULL statt `""` gespeichert — wie schon beim Bearbeiten. Betrifft nur das öffentliche Formular; die externe API kennt diese Felder nicht.
- **Admin-`iban`:** stand im Admin-DTO, wurde aber nie übernommen (still verworfen). Die IBAN ist im Admin-Bereich bewusst nicht änderbar (das SEPA-Mandat wurde mit der gespeicherten IBAN erteilt; Bankwechsel laufen über Abgleich + „SEPA-Mandat erneut senden“). Eine gesendete `iban` ergibt jetzt `400` mit Feld `iban`, statt `200` ohne Wirkung. Das Admin-Formular schickt sie nicht.
- **Kontoinhaber-Verlauf:** der Zusatz „SEPA-Mandat wurde mit dem bisherigen Namen ausgestellt“ setzt jetzt neben `mandate_date` eine SEPA-Einzugsart voraus — bei `kein_sepa` gibt es kein Mandat, auch wenn ein altes Mandatsdatum stehen geblieben ist.
- **„Bestätigungs-Mail erneut versendet“** protokolliert im Verlauf die ID des Admins statt des festen Werts `"admin"` (wie die anderen Admin-Aktionen). Bestehende Einträge bleiben.
- **Cockpit-Liste:** `ListEEGs` läuft mit dem Request-Kontext; bricht der Client ab, endet die Abfrage mit. Test.
- **B6-Rest:** die letzten drei `status_log`-Literale (Statuswechsel, manuelle Aktivierung, Aktivierungs-Check-Batch) und der Kontoinhaber-Eintrag nutzen `shared.NewStatusLogEntry`. Inhalt der Einträge unverändert.

### Billing-Korrektheit (Audit 2026-12-08: K1, K3, K4, K5)

- **K1** Neue Funktion `application.ApplyActivationBillingTx` (Edition-Snapshot `edition_at_activation` + `trial_started_at` der EEG bei der ersten Aktivierung) — jetzt in allen drei Aktivierungspfaden: generischer Statuswechsel, manuelle Aktivierung ohne Import (PROJ-53) **und** Aktivierungs-Check-Batch (`importing.markActivated`), der sie bisher übersprang. Bestandsdaten werden nicht nachgezogen.
- **K3** Mollie: POSTs tragen einen `Idempotency-Key`, gleich über alle Wiederholungsversuche eines Aufrufs → keine zweite Lastschrift, wenn die erste Antwort verloren geht. Test.
- **K4** Chargeback-Owner-Alert: der Webhook nutzt jetzt den Scheduler des Servers (mit Mailer, geteilte DB) statt eines zweiten Schedulers mit eigenem DB-Pool; der Daily-Cron hängt den Chargeback-Mailer an (Status-Sync erkennt Chargebacks). Ein Scheduler-Builder statt zwei Kopien (`buildBillingScheduler` öffnet nur die DB und nutzt `billingSchedulerForHTTP`). Chargeback-Audit und -Mail nur beim ersten Erkennen pro Zahlung (`ExistsByKindAndPayment`) — Mollie wiederholt Webhooks, und ist die Rechnung noch offen (verlorener „paid“-Webhook), sieht auch jeder Daily-Lauf die Zahlung erneut. Test.
- **Chargeback-Erkennung** (bestehender Fehler, im Review gefunden, mit Mollie-Doku bestätigt): Mollie kennt keinen Zahlungsstatus `charged_back` — ein Chargeback kommt als erneuter Webhook, die Zahlung bleibt `paid` und trägt `amountChargedBack`. Bisher wurde ein Chargeback deshalb als Zahlungseingang verbucht (und ein Cool-down aufgehoben). Erkannt wird er im Normalfall nur über den Webhook; der Daily-Sync sieht nur noch offene Rechnungen. Jetzt: `mollie.Payment.IsChargedBack()`; Mandat aus, Audit, Owner-Mail (einmal pro Zahlung), Betrag aus `amountChargedBack`. Rechnungsstatus bleibt unverändert (fachliche Entscheidung offen). Konstante `PaymentStatusChargedBack` entfernt. Tests.
- **K5** PROJ-31-Gate „fail closed“: kann der Entrypoint nicht geladen werden, bricht der Statuswechsel aus `submitted` ab, statt ohne E-Mail-Bestätigung durchzulassen.

### CI-Gates (Audit 2026-12-08: I5, I6, I9, I11)

- **I5** `govulncheck` (v1.10.0) im Backend-Job und `npm audit --omit=dev --audit-level=high` im Frontend-Job als harte Gates (beide Stand 0). gosec ohne `-no-fail` (Stand 0 Findings). Semgrep-Image gepinnt (`semgrep/semgrep:1.187.0@sha256:…`, vorher ungepinntes `returntocorp/semgrep`). Semgrep (21 Warnings) und Trivy-Dockerfiles bleiben bis zur Sichtung nur meldend; Kopfkommentar von `security-scan.yml` korrigiert. `docs/security.md`: Vorgehen, wenn ein Gate ohne verfügbaren Fix rot ist.
- **I6** Mirror-Workflow hängt an Pushes der gespiegelten Pfade statt an „CI Build & Test“ (dessen `paths-ignore` genau diese Pfade ausschloss → Mirror lief bei Code- statt Doku-Pushes; der manuelle `gh workflow run` entfällt). Läuft nur auf `main`.
- **I9** Docker-Build-Cache je Image (`scope=backend`/`frontend`, vorher überschrieben sich die Jobs gegenseitig); `.dockerignore` schließt `private/` (u. a. 12-MB-Video), `site/`, `helm/`, `k8s/`, Test-Reports, `scripts/`, `.env` und `*.pem` aus. Beide Images lokal gebaut.
- **I11** Postgres 16 überall: CI-E2E (vorher 17) und `docker-compose.yml` (vorher 15) wie Helm. README: Hinweis für bestehende lokale 15er-Volumes.

### Security-Scans als harte Gates (Audit 2026-12-08: I5-Rest, I14-Rest)

- **Semgrep** bricht bei Findings ab (`--error`; vorher `|| true`). Die 20 bestehenden Funde sind geprüft und an der Fundstelle mit `nosemgrep: <rule-id> -- <Begründung>` markiert: 6× `string-formatted-query` (Spaltenlisten/WHERE aus Konstanten bzw. Whitelist, Werte gebunden), 1× `go-unsafe-deserialization-interface` (`encoding/json` in `interface{}` nur zum Vergleich), 10× `var-in-href` in Mail-Templates (`html/template` filtert URL-Attribute, kein `template.URL`), 2× `react-dangerouslysetinnerhtml` (DOMPurify bzw. nur validierte Theme-Konstanten).
- **Trivy** prüft den Helm-Chart jetzt wirklich: der Chart wird mit denselben Werten wie der CI-Helm-Job gerendert (vorher scheiterte das Rendern an den `required`-Guards, der Scan fand nie etwas). Eigener Gate-Schritt (Tabelle, HIGH/CRITICAL, Exit 1) nach dem SARIF-Upload. Ausnahmen in `.trivyignore.yaml` mit Begründung: KSV-0014 nur für `postgres.yaml` (`readOnlyRootFilesystem` braucht emptyDir-Mounts und einen StatefulSet-Neustart → eigener Helm-PR), DS-0026 (kein Docker-`HEALTHCHECK`, Kubernetes nutzt die Probes).
- **`docker-publish.yml`**: tote `type=semver`-Image-Tags entfernt. Der Tag-Trigger wurde 2026-06-08 bewusst gestrichen (Race beim Helm-Bump); Images laufen über `sha-<kurz>`, Git-Tags bleiben reine Release-Labels.

### Backend: Zählpunkt-Richtung als Enum, ein Mail-Helfer (Audit 2026-12-08, B3, B4)

- **B3** Beitrittsbestätigungs-PDF bekommt die Richtung als `shared.MeterDirection` statt des Anzeige-Texts. `CNSM`/`GNRT` (Netzbetreiber-Seite) und „Verbrauch:“/„Erzeugung:“ vor der Detail-Zeile hängen am Enum, nicht mehr an `"Verbrauch"`/`"Einspeisung"`. Ein `shared.DirectionLabel()` für „Verbrauch“/„Einspeisung“ (PDF und Eingangs-Mails) statt zweier Kopien, dazu `shared.DirectionDetailLabel()` für „Verbrauch“/„Erzeugung“ vor der Detail-Zeile (PDF und Mitglieder-Mail; die Mail bekommt es als Feld statt `{{if eq .Direction "Verbrauch"}}` im Template). Sichtbarer Text unverändert. Bewusst eigene Wortwahl behalten und kommentiert: Erinnerungs-Mail „Bezug“, Excel-Export „Verbraucher“/„Erzeuger“. Tests rendern beide Richtungen.
- **B4** Ein `renderAndSend` (vorher nur Billing/Kunden-Onboarding) jetzt auch für die einfachen Mitglieder-Mails: Ablehnung, Rückfrage, Bestätigung erneut senden, Datenfreigabe-Erinnerung, Zusatzinformation (Mitglieder-Teil). Betreff, Empfänger, Reply-To, Metrik-Namen und Sync-Verhalten unverändert. Vereinheitlicht: ein Render-Fehler zählt jetzt überall als `mail_sent_total{result="failed"}` (bisher nicht bei „erneut senden“ und den sieben Billing-/Kunden-Onboarding-Mails); ein Sende-Fehler der Mitglieder-Mails erzeugt zusätzlich die Warn-Zeile `mail: <kind> send failed` (Empfänger-Domain, Fehler, `application_id`; kein Mail-Text), die Datenfreigabe-Erinnerung loggt den Fehler dafür nicht mehr doppelt. Fehlertexte beim Render heißen jetzt `render <kind> template`. Nicht umgestellt (Anhänge, Mehrfach-Empfänger, eigene Log-Semantik): Eingangs-Mail an Mitglied und EEG, EEG-Kopie der Zusatzinformation, Mandat-bei-Import, Aktivierung, Vorstands-Mail, Kunden-Onboarding-Willkommen. Tests: Erfolg, Render-Fehler, Sende-Fehler.

### Helm: Named Templates statt Kopien, UID angeglichen (Audit 2026-12-08, I10, I14)

- **I10** `_helpers.tpl` bekommt `dbEnv` (DB-Env für Backend, Billing- und Cleanup-CronJobs), `dbPasswordEnv` (Migrate-/Seed-Job), `billingEnv` (Backend + beide Billing-CronJobs), `podSecurityContext` (UID als Argument), `containerSecurityContext` und `waitForPostgres` (Init-Container in Migrate- und Seed-Job). Neuer Wert `postgres.image` (Default `postgres:16-alpine`) statt vier harter Image-Refs. Drei Werte, die Templates lasen, fehlten in `values.yaml`: `ingress.proxyBodySize` (`"10m"`, wie der Template-Default), `secrets.freefinanceClientSecret` und `secrets.mollieApiKey` (leer). `values-env.yaml.example` kennt `ingress.proxyBodySize` und `postgres.image` (auskommentiert); die beiden Secrets stehen schon in `values-secret.yaml.example`. Gerendertes Ergebnis semantisch identisch (Vergleich vorher/nachher mit vier Wertekombinationen, nur Reihenfolge der Env-Einträge und Kommentare anders).
- **I14** Dockerfiles laufen jetzt mit UID 1000 wie im Helm-Chart (`runAsUser: 1000`; vorher Image-UID 1001, im Cluster wirkte schon immer 1000). Backend: `adduser -u 1000`; Frontend: der vorhandene `node`-User (UID 1000 ist im `node:22-alpine`-Image belegt). Im Cluster bleibt die UID gleich; der Backend-Prozess bekommt jetzt die primäre GID 1000 aus dem Image statt 0 (kein Root-Gruppen-Zugriff mehr). `docker run` läuft mit derselben UID wie im Cluster. `postgres.image` darf nicht leer sein (Render bricht mit Meldung ab). Alte Roh-Manifeste `k8s/test/` (mit `:latest`, nicht mehr genutzt) gelöscht; das Helm-Chart ist der einzige Deploy-Pfad. Offen bleiben die toten `type=semver`-Tag-Regeln in `docker-publish.yml` (folgen nach dem CI-PR). Screenshot-Skript: 6 von 35 `waitForTimeout` ersetzt (nach Escape auf das Schließen des Dialogs warten, mit Warnung, wenn er offen bleibt; vor einem Element-Screenshot unnötig), die übrigen brauchen einen Lauf gegen das Backend.

### Frontend: Admin-Bearbeiten auf react-hook-form (Audit 2026-12-08, F10)

- `AdminEditForm` (48 `useState` + eigenes `validate()`) läuft jetzt mit react-hook-form und einem Admin-Schema (`src/lib/registration-form/admin-edit.ts`), das vom zod-Schema des Beitrittsformulars abgeleitet ist. Aufgeteilt in Abschnitte unter `src/components/admin-edit-form/` (`useFormContext`). Gemeinsam mit dem Beitrittsformular: Zählpunkt-Felder (`meteringPointFieldsSchema`), Adress-Regel (`addMeterAddressIssues`), 1–10 Zählpunkte (`meteringPointsArraySchema`), Pflichtfelder je Mitgliedstyp (`addMemberTypeIssues`). Beitrittsformular unverändert.
- Neu geprüft wie im Beitrittsformular: Zählpunkt-Format (AT + 11 Ziffern + 20 alphanumerische Stellen), höchstens 10 Zählpunkte, Feldlängen, ganze/nicht-negative Zahlen. Die Zählpunktnummer geht ohne Leerzeichen und in Großbuchstaben an das Backend. Die E-Mail-Prüfung bleibt so locker wie das Backend (Umlaut-Domains erlaubt); E-Mail der Ansprechperson/Rechnungs-E-Mail werden bei gesetztem Haken auf Format geprüft (das Backend lehnt ungültige ab).
- Fehlermeldungen kommen aus dem Beitrittsformular (ohne Schlusspunkt; leere Zählpunktnummer → „Zählpunkt ist erforderlich“). Länge/Zahl/Typ: deutsche Meldung mit Feldname nur im Admin-Schema (z. B. „Titel vor: höchstens 50 Zeichen“). Fehler eines Zählpunkts beginnen mit „Zählpunkt ‹normalisierte Nummer›:“.
- Ausgeblendete Werte blockieren das Speichern nicht: E-Auto abwählen leert Anzahl/km, Wechsel von Richtung oder Erzeugungsart leert die nicht mehr passenden Energie-Felder des Zählpunkts (beim Zurückschalten erscheint wieder der gespeicherte Wert).
- Leeren für Backend #199: geleerte Netzbetreiber-Kundennummer, Zähler-Inventarnummer, Name und Telefon der Ansprechperson gehen als `""` mit (statt weggelassen). Leere E-Mail der Ansprechperson bleibt weggelassen, geleert wird über den Haken. Damit Leeren nicht still verpufft: Rechnungs-E-Mail bei gesetztem Haken Pflicht („Rechnungs-E-Mail ist erforderlich“, wie Backend #199), ein gespeicherter Kontoinhaber lässt sich nicht leeren („Kontoinhaber darf nicht geleert werden“, außer bei „Kein Sepa“).
- Beim Admin bleibt bewusst lockerer: keine Pflichtfelder aus der Feld-Einstellung der EEG, Kontoinhaber optional, keine Pflichtfelder der Ansprechperson, Mehrfachteilnahme „keine Angabe“ und Zusatzinformation immer bearbeitbar.
- Payload beim Speichern eines unveränderten, vollständig befüllten Antrags unverändert (Vergleich vorher/nachher, Org- und Personentyp, Zusatzangaben ein- und ausgeblendet). Tests `admin-edit-form.test.tsx`, `admin-edit.test.ts`.

### Admin-Bearbeitung: Kontoinhaber, Ansprechperson, Rechnungs-E-Mail und Netzbetreiber-Info wurden nicht gespeichert

- Auch der **Kontoinhaber** wurde beim Admin-Bearbeiten nicht gespeichert: das Feld stand im Request und im SQL, der Service übernahm es aber nie. Jetzt übernommen (getrimmt); leer bzw. nur Leerzeichen → `400`, weil die Bankdaten für den Import Pflicht bleiben. Eine echte Änderung (getrimmt verglichen) schreibt einen Verlaufseintrag in derselben Transaktion: „Kontoinhaber geändert (SEPA-Mandat wurde mit dem bisherigen Namen ausgestellt)“, wenn schon ein Mandatsdatum gesetzt war, sonst „Kontoinhaber geändert“ — der Mandats-Download zeigt den neuen Namen, das verschickte Mandat trug den alten. Namen werden nicht protokolliert.
- Leeren im Admin-Pfad: `""` (oder nur Leerzeichen) leert Netzbetreiber-Kundennummer, Zähler-Inventarnummer, Name und Telefon der Ansprechperson auf NULL; weggelassen = unverändert. Die beiden E-Mails lehnen `""` weiter ab (wie beim Mitglied) und werden über den Haken geleert. Das Admin-Formular schickt geleerte Felder derzeit noch gar nicht mit (eigener Frontend-PR).
- Admin: Haken „Abweichende Rechnungs-E-Mail" ohne Rechnungs-E-Mail → `400` „Rechnungs-E-Mail ist erforderlich" (gleiche Regel wie beim Einreichen; vorher speicherbar).
- Mitglied (kleine Verhaltensänderung): leere Werte dieser vier Textfelder werden jetzt als NULL gespeichert statt als leerer Text. Kein Leser unterscheidet NULL und `""` (Go: `derefStr`/`missingStr`/`CoreContactEmail`; Frontend: `?? ""` bzw. `value || "—"`).
- Der Bearbeiten-Dialog im Admin schickte Ansprechperson (`hasContactPerson`, Name, E-Mail, Telefon), abweichende Rechnungs-E-Mail (`hasBillingEmail`, `billingEmail`), Netzbetreiber-Kundennummer und Zähler-Inventarnummer mit — das Backend kannte die Felder im Admin-Request nicht und schrieb die Spalten im Admin-Update nicht. **Änderungen von Admins an diesen Feldern wurden bisher nicht gespeichert**, ohne Fehlermeldung.
- Jetzt im Admin-Request (`shared.ContactFieldsUpdate`, gemeinsam mit dem Mitglieder-Update, gleiche Validierung), im Service (`applyContactFieldsUpdate`, gemeinsam mit dem Mitglieder-Update) und im SQL von `UpdateAdminTx`. Regeln wie beim Mitglied: Haken aus oder Mitgliedstyp Privat/Landwirt → Felder leer; ohne Netzbetreiber-Vollmacht keine Netzbetreiber-Info. Die Feld-Konfiguration der EEG gilt für den Admin nicht (wie bei den Zusatzangaben). Keine Mail an das Mitglied. Tests in `admin_contact_fields_test.go`; Swagger neu erzeugt.

### Datenkorrektur: B2B-Toggle-Einträge mit Datum 0001-01-01 (Migration 000098)

- Der Status-Log-Eintrag für „B2B-Vorbereitung aktiviert/deaktiviert“ wurde ohne Zeitpunkt gespeichert und stand in der Antrags-Historie mit 01.01.0001 an falscher Stelle (Prod: 4 Einträge; neue Einträge sind korrekt, sobald das Backend-Aufräumen B5/B6/B10 live ist — muss vor dieser Migration ausgerollt werden). Der echte Zeitpunkt ist nicht bekannt; die Migration setzt ihn auf 1 Sekunde nach dem Eintrag, mit dem der Antrag in den damaligen Status kam (ersatzweise 1 Sekunde vor dem ersten Import bzw. nach dem letzten Eintrag), und ergänzt den Grund um „(Zeitpunkt nachträglich geschätzt)“. Andere Einträge bleiben unberührt; die Down-Migration stellt den alten Zustand her.

### Backend: Status-Log-Konstruktor, Zählpunkt-Normalisierung, SQL in Repositories (Audit 2026-12-08 B5, B6, B10, verhaltensneutral)

- **B5 (Rest Zählpunkt)** Ein `normalizeMeteringPointInput` statt drei Inline-Kopien (öffentliches Formular, Mitglieds-Update, Admin-Bearbeitung). Entfernt wie bisher nur Leerzeichen, nicht Tabs/Zeilenumbrüche — `NormalizeMeterNumber` (Core-Abgleich, entfernt jeden Whitespace) hätte solche Eingaben neu akzeptiert. `meterAddress`/`formatMeteringPointAddress` bleiben (unterschiedliche Ausgabe). Test.
- **B6** `shared.NewStatusLogEntry(appID, from, to, actor, reason, at)` (leere Werte → NULL) ersetzt 18 Literale samt `actorPtr`-Boilerplate. Einzige gewollte Änderung: der Eintrag beim Umschalten der B2B-Vorbereitung setzt jetzt `created_at` (vorher Zero-Value `0001-01-01`). Nicht angefasst: `ChangeStatus`, `MarkActivatedSkipImport`, `markActivated` (laufender Billing-PR). Toter Helfer `stringPtr` entfernt. Test.
- **B10** SQL außerhalb der Repositories verschoben, Text unverändert: `FOR UPDATE`-Lock aus `ResendEmailConfirmation` → `ApplicationRepository.LockEmailConfirmationStateTx`; Cockpit-Aggregation aus dem Handler → `application.CockpitRepository.ListEEGs`; `customeronboarding.CheckContract`/`HasApprovedActiveBooking` → Methoden auf `customeronboarding.Repository` (`Service` braucht dafür kein `*sql.DB` mehr).
- **B11** (`backoffFn` als Paket-Variable) bewusst nicht in diesem PR — berührt `internal/mollie/client.go`, das der Billing-PR ändert.

### Frontend: Stammdaten-Editor mit einem Formular-Stand (Audit 2026-12-08, F9)

- **F9** `AdminEEGSettingsEditor` hielt die 21 editierbaren Felder in 21 `useState` und schrieb die Feldliste ~8× aus (Laden, Snapshot, Dirty-Vergleich, Payload, Discard, `onSaved`). Jetzt ein Objekt `EEGSettingsFormState` mit den reinen Funktionen `fromSettings` und `toPayload` (`src/lib/api/eeg-settings-form.ts`); dirty = Vergleich mit dem geladenen Stand, Verwerfen = zurück auf diesen Stand. Die Sektionen liegen in `src/components/eeg-settings/` (Registrierung, Stammdaten, SEPA, Dokumente bei Aktivierung, Genossenschaftsanteile, Zählpunkt-Prefixes, E-Mail-Bestätigung, Aktivierungs-Kriterium); der Editor schrumpft von 1635 auf 367 Zeilen. Verhalten unverändert: Auto-Save, Validierungs-Hinweise, Dirty-Meldung und Ansicht „Einfach/Alle Optionen“. Tests: `eeg-settings-form.test.ts` hält die Schlüsselliste des PUT fest (Full-Replace), `admin-eeg-settings-editor.test.tsx` prüft Laden ohne Speichern, Auto-Save mit vollem Payload, CORE-Audit-Kopplung, Verwerfen und Standard-Ansicht — er läuft auch gegen den alten Editor grün. Im Cache des Parents steht ein leerer Zählpunkt-Prefix nach dem Speichern jetzt als `null` statt `""`, wie nach einem Neuladen.
- `forwardRef` entfällt (React 19: `ref` ist ein normaler Prop, `useImperativeHandle` und der Aufruf in der Settings-Seite bleiben). Damit sieht der React-Compiler-Lint die Komponente weiter — eine Datei, deren einzige Komponente in `forwardRef` steckt, lässt er aus. Die 6 eingefrorenen Funde (`refs`, `set-state-in-effect`, `preserve-manual-memoization`, je 2) stehen unverändert in `eslint-suppressions.json`.

### Helm: Werte und Routen, die nicht wirkten (Audit 2026-12-08, I1–I4)

- **I1** `trustedProxyCIDRs` stand in `values.yaml` und `values-env.yaml.example` unter `billingDaily:`; das Backend-Template liest `backend.trustedProxyCIDRs` → `TRUSTED_PROXY_CIDRS` war leer, das Backend ignorierte `X-Forwarded-For` und das per-IP-Rate-Limit sah nur die Ingress-IP. Jetzt unter `backend:`.
- **I2** Billing-CronJobs (daily, quarterly) bekamen kein `SMTP_*`, `CUSTOMER_ONBOARDING_OWNER_EMAIL`, `ADMIN_BASE_URL` → der Quartals-Cron-Mailer fiel auf NoOp zurück („Lauf bereit“, Cron-Alert). Gemeinsamer Block `member-onboarding.smtpEnv` in `_helpers.tpl` für Backend und Crons. Der Daily-Cron baut noch keinen Mailer (Audit K4, eigener PR) — die Env ist dafür die Voraussetzung. Mails gehen nur, wenn `backend.customerOnboarding.ownerEmail` gesetzt ist.
- **I3** Ingress leitet jetzt auch `/api/external` (externe API) und `/api/webhooks` (Mollie) ans Backend; bisher landeten sie am Frontend. `/api/docs` (Swagger, listet alle Admin-Endpunkte) bleibt bewusst unveröffentlicht. Tote Route `/api/registration` entfernt. Chart-Guard bricht ab, wenn noch `billingDaily.trustedProxyCIDRs` gesetzt ist.
- **realIP**: mit wirksamen `trustedProxyCIDRs` las das Backend den **linken** `X-Forwarded-For`-Eintrag (vom Client setzbar → Rate-Limit-Umgehung, gefälschte Zustimmungs-IP). Jetzt von rechts der erste Eintrag, der kein Trusted-Proxy ist; `X-Real-IP` nur als Rückfall. `clientIP` im Kunden-Onboarding (AGB/AVV-Zustimmungs-IP, las den ersten XFF-Eintrag ganz ohne Vertrauensprüfung) nutzt jetzt `realIP`. Test `TestRealIP`.
- **I4** `values-env.yaml.example` rendert wieder (`mollieWebhookUrl` leer, bis Billing live geht). Neuer CI-Job `helm`: `helm lint` + `helm template` mit Example-Werten und Dummy-Secrets (`helm/member-onboarding/ci/ci-values.yaml`) + `kubeconform -strict` (v0.8.0, Prüfsumme gepinnt).

### Backend-Kleinkram (Audit 2026-12-08: B5 teilweise, B7, B8, I7)

- **B5** Ein `shared.Application.DisplayName()` statt vier Kopien (Mails, Erinnerungs-Liste, Excel-Sortierung und Exportfeld „Name“), die sich schon im Trimmen unterschieden. Firmentypen (Unternehmen, Verein, Gemeinde) → Firmenname, sonst Vor- und Nachname, jeder Teil getrimmt. Ein leerer/unbekannter Mitgliedstyp zeigt jetzt den Personennamen (vorher in Mails den Firmennamen; mit gültigen Daten nicht erreichbar). Test.
- **B7** Veraltete Kommentare (Batch-Größe 1–20 → 5, „13 columns“), „(PROJ-60)“ aus dem Text der Datenweiterleitungs-Fehlermail an EEGs entfernt.
- **B8** `NewSMTPMailService`: ein `parse`-Helfer statt 12× desselben Template-Ladeblocks (Fehler wird weiterhin zurückgegeben).
- **I7** `make seed-dev` / `make screenshots-stack` luden `db/seed/dev_screenshots.sql`, das seit Migration 000071 still scheiterte → laden jetzt `db/seeds/dev_seed.sql` + `db/seeds/screenshot_seed.sql` mit `ON_ERROR_STOP` (ein kaputtes Seed bricht ab); die kaputte Kopie ist gelöscht. `screenshot_seed.sql` blendet zusätzlich E-Auto-Anzahl/-km und Netzbetreiber-Vollmacht ein.

### Frontend: Kleinkram aus dem Audit 2026-12-08 (F1–F4, F7)

- **F1** ESLint ignoriert `.claude/**` (liegengebliebene Agent-Worktrees machten das lokale Lint rot).
- **F2** Tote Versions-Refs im Stammdaten-Editor entfernt (nur geschrieben, nie gelesen; dirty kommt aus dem Snapshot-Vergleich).
- **F3** Feld-Konfiguration: Seiteneffekte (Version, dirty, Auto-Save) aus dem State-Updater herausgezogen (Updater müssen rein sein, StrictMode ruft sie doppelt); `useDebouncedAutoSave` liefert sein Ergebnis per `useMemo` (stabil zwischen Status-Wechseln statt pro Render neu).
- **F4** 22 `session as unknown as {…}`-Casts entfernt — `src/types/next-auth.d.ts` typisiert `accessToken`, `roles`, `tenant` bereits.
- **F7** Verwerfen-Dialog nennt beim Tab „Erinnerung“ jetzt den Tab-Namen statt des Schlüssels; `TAB_LABELS` ist `Record<DirtyTab, string>`, `DIRTY_TABS` daraus abgeleitet.

### Frontend: Aufräumen ohne Verhaltensänderung (Audit 2026-12-08, F5, F6, F14, F15, F17)

- **F5** Auto-Save-Indikator (EEG-Einstellungen, Feld-Konfiguration) als eine Komponente `src/components/auto-save-indicator.tsx` mit optionalem `loaded`; Ausgabe unverändert.
- **F6** Export-Katalog-Test liest `internal/dataexport/excel/fields.go` und vergleicht die Map-Keys von `AvailableFields` und `AvailableMeteringPointFields` in beide Richtungen mit `EXCEL_FIELD_CATALOG`; Zählpunkt- und `memberOnly`-Keys kommen ebenfalls aus `fields.go` statt aus Handlisten.
- **F14** jsdom-Polyfills (Pointer-Capture, `scrollIntoView`, `ResizeObserver`, Range-Messung, `elementFromPoint`) zentral in `src/test/setup.ts` (auf `Element.prototype`) statt in fünf Testdateien.
- **F15** Toter Code ohne Aufrufer entfernt: `ui/sidebar.tsx`, `hooks/use-mobile.tsx`, `listCockpitEEGs`, `getBillingInvoice`, `syncEntrypoints`, `listLegalVersions`, `BRAND_MODE_CUSTOM`, `SETTINGS_VIEW_MODE_STANDARD/ADVANCED`, die nur von der Sidebar genutzten `--sidebar-*`-Farben; zugehörige ESLint-Suppressions bereinigt. K13 und K15 bewusst nicht umgesetzt (würden sichtbare Filter-Optionen bzw. Labels ändern).
- **F17** Wirkungslose `dark:`-Varianten außerhalb von `ui/` entfernt (Feld-Badges, `dark:prose-invert`); es gibt kein `.dark`-Theme.

### Abhängigkeiten: Sammel-Update 2026-12-08

- cross-spawn 7.1.2 transitiv (eslint, nur Entwicklung) — GHSA-ghv9-86vm-4v8m (critical), GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f (high); Command-/Argument-Injection unter Windows.
- dompurify 3.5.1 (GHSA-hrxw-jjj6-2g2j, high; betrifft nur `SAFE_FOR_TEMPLATES`, das wir nicht nutzen), minimatch 11.0.11 transitiv (GHSA-3924-r96c-gp9w, low, nur Entwicklung).
- tiptap 3.35.1, react-hook-form 7.92.0, @testing-library/jest-dom 8.0.0 (Major: verlangt vitest ≥ 5, vorhanden 5.1), postcss 8.5.34, github/codeql-action/upload-sarif 4.39.5.
- Fasst die Dependabot-PRs #177–#183 zusammen; TypeScript 7 (#152) bleibt offen.

### SEPA-Mandat: Verifizierung als eigener Satz

- Audit-Text im elektronischen SEPA-Mandat (CORE und B2B): „Der Kunde hat der <EEG> am <Datum> um <Uhrzeit> Uhr auf elektronischem Weg seine Zustimmung zum SEPA-Lastschriftmandat erteilt.“ Bei bestätigter E-Mail-Adresse folgt „Seine E-Mail-Adresse wurde verifiziert.“, sonst nichts (bisher „nach Verifizierung/Eingabe seiner E-Mail-Adresse am …“, zeitlich ungenau: die Bestätigung kommt nach dem Absenden). Mit der EEG abgestimmt, die den ursprünglichen Wortlaut vorgegeben hatte.

### Admin-UI: dunkle Hinweistexte und Chips im dunklen Theme lesbar

- 39 Textfarben der Stufen 600–900 direkt auf dem dunklen Hintergrund auf die Stufe 400 gehoben: Erfolgsmeldungen („… gespeichert“), Hinweise in den EEG-Einstellungen und im Antrag, Punkte für ungespeicherte Änderungen, Symbole, durchscheinende Status-Chips (Vertragsstatus, Cockpit, Kunden-Onboarding). Tote `dark:text-*`-Varianten an diesen Stellen entfernt.
- Bewusst unverändert: helle Badges (`bg-*-100`), Umgebungsbanner, Rechtstexte mit hellem Hintergrund, öffentliche Bestätigungsseite und Beitrittsformular.
- Einstellungs-Screenshots neu (Chip „Plattform gebucht & aktiviert“).

### Admin-UI: Hinweiskästen im dunklen Theme, keine Platzhalter, Datum einmal

- Helle Hinweiskästen (`bg-*-50` + dunkle Schrift, `dark:`-Varianten ohne Wirkung, da es nur ein dunkles `:root`-Theme gibt) auf das durchscheinende Muster umgestellt: Status-Dialoge, Info erneut senden, Import-Dialog, Umzuordnen, Ansichts-Banner, Stammdaten-Abgleich, Validierungs-/Bestätigungshinweise der EEG-Einstellungen, Import-hängt-Banner, WCAG-Prüfbox, Billing-Fehlerboxen, „Aktuell kostenlos“, Core-Callback. Öffentliche Bestätigungsseite unverändert (eigener heller Stil).
- Platzhalter entfernt (Projektregel): Begründungsfelder der Status-Dialoge (Hinweis samt Mindestlänge jetzt als Info-Popover am Label, Frontend-Regel), Zählpunktnummer, Bankverbindung, Admin-Notiz (2×), Mitgliedsnummer im Import-Dialog („Wird ermittelt…“ als Statuszeile, das Formatbeispiel steht bei einem Fehler in der Meldung), RC-Nummer auf der Startseite.
- Liste „Datenfreigabe ausständig“: nennt der Sperrgrund das Datum der letzten Erinnerung selbst, steht es nicht noch einmal davor.
- Screenshots der betroffenen Dialoge neu; Generator bildet für den Import-Dialog Tarife und Mitgliedsnummer-Vorschlag nach.

### Doku: alle User-Guide-Screenshots neu, 22 Bilder ergänzt

- Alle bestehenden Bilder neu erzeugt (Stand Mai–Juli, u. a. veralteter Text zu Aktivierungs-Kriterium Variante B, fehlende Tabs).
- Neue Bilder: Status-Dialoge (Informationen anfordern, Ablehnen, Aktivierung zurücksetzen, Auf Prüfung zurücksetzen, EEG umzuordnen), Upload nach eegFaktura (Menü + Protokoll), abweichende Zählpunkt-Adresse und B2B-Schalter im Bearbeiten-Dialog, Mehrfachteilnahme und Zusatzinformation (Formular + Antrag), Einstellungen (Ansicht, Vertragskarte, Erscheinungsbild, Tabs Mehrfachteilnahme und Rechnungen).
- User-Guide: veraltete Schritte korrigiert — Button heißt „Informationen anfordern“, Ablehnen-Dialog hat die Checkbox für die Mail.
- Neues `db/seeds/screenshot_seed.sql` (nur für den Screenshot-Lauf, nicht in CI). Generator: Vertragsstatus, Upload-Protokoll und zweite EEG in der Sitzung per `page.route` nachgebildet; neue Helfer `shootClip`, `shootButtonDialog`, `shootInDialog`.

### Doku: Screenshots Erinnerung zur Datenfreigabe und Info-Anforderung

- Vier neue Bilder im User-Guide: Dialog „Datenfreigabe ausständig“, Dialog „Info-Anforderung erneut senden“, Einstellungskarte „Erinnerung zur Datenfreigabe“ und deren Vorschau.
- `scripts/generate-screenshots.ts`: Shots dafür (Aktivierungs-Check-Antwort mit Musterdaten nachgebildet, da lokal kein eegFaktura); CSRF-Token per Request statt über die gerenderte Seite (Turbopack); Next.js-Dev-Symbol ausgeblendet.
- `db/seeds/dev_seed.sql`: entfernte Spalte `sepa_mandate_enabled` aus dem RC-DEMO-Eintrag gestrichen — der Seed lief seit PROJ-80 nicht mehr durch.

### PROJ-139: Erinnerung zur Datenfreigabe

- Migration 000097 (additiv): `application.consent_reminder_count` (INTEGER NOT NULL DEFAULT 0, CHECK ≥ 0), `application.consent_reminder_last_sent_at` (TIMESTAMPTZ NULL), `registration_entrypoint.consent_reminder_text` (TEXT NULL, bereinigtes HTML).
- Aktivierungs-Check: für EEG-Admins zusätzlich `activated`-Anträge; neues Antwortfeld `awaitingConsent` mit allen Anträgen, deren eigene Zählpunkte in eegFaktura `processState = PENDING` haben (Abgleich über die Zählpunktnummer, gleicher `GET /participant`-Aufruf pro EEG). Für Superuser unverändert (keine Liste, sonst Abfrage aller EEGs). Aktivierungs-Logik unverändert.
- Neuer Endpoint `POST /api/admin/applications/consent-reminders` (1–5 IDs, Mandanten-Prüfung je ID vorab; Schreib-Deadline der Route auf 58 s verlängert): je Antrag Status-Prüfung, frische eegFaktura-Abfrage, Grenzen (max. 3, 7 Tage Abstand, erste frühestens 7 Tage nach dem Import), Reservierung per Compare-and-swap, Mail, bei Mail-Fehler Rücknahme; `status_log`-Eintrag „Erinnerung Datenfreigabe gesendet (n/3): …“. Ergebnis je Antrag (`sent`/`skipped`/`failed`).
- Neue Mail-Vorlage `consent_reminder_member.html` (nur Mitglied, Reply-To EEG-Kontakt): Anrede, EEG-Text oder Standardtext, wartende Zählpunkte (Bezug/Einspeisung, abweichende Adresse), fester Rückfrage-Satz, Kontakt. EEG-Text wird beim Rendern erneut bereinigt. Metrik `member_consent_reminder`.
- Einstellungen: `GET`/`PUT /api/admin/settings/consent-reminder`, `POST …/consent-reminder/preview` (echte Vorlage mit Beispieldaten). Neuer Helfer `sanitize.HTMLHasText` — ein geleerter Editor (`<p></p>`) gilt als leer = Standardtext. Text ist Teil des Konfigurations-Exports/-Imports.
- Detail-Antwort: `consentReminderCount`, `consentReminderLastSentAt`, `consentReminderBlockedReason` (vom Backend berechnet).
- `ResetImportTx`/`ResetToReviewTx` und der generische Statuswechsel zurück nach `under_review` setzen Zähler und Zeitpunkt zurück; `ResetActivationTx`/`RollbackActivation` lassen sie stehen.
- Admin-UI: Dialog „Datenfreigabe ausständig“ nach dem Check (Vorauswahl, Versand in Paketen zu 5, Ergebnis je Antrag, nach einem Paket-Fehler lassen sich die offenen erneut senden), Menü-Eintrag „Erinnerung Datenfreigabe“ unter „Erneut senden“, Anzeige im Antrag, Einstellungs-Tab „Erinnerung“ (nur „Alle Optionen“) mit Editor und Vorschau (sandboxed iframe).
- Pro-Funktion laut Owner; wie der Dokument-Upload ohne eigene Sperre, auf der Pro-Liste von PROJ-130.
- Tests: `consent_reminder_test.go` (application, mail, http), `TestHTMLHasText`, `consent-reminder-dialog.test.tsx`, `admin-consent-reminder-editor.test.tsx`.

### PROJ-138: Info-Anforderung erneut senden

- Neuer Endpoint `POST /api/admin/applications/{id}/resend-needs-info` (204), Body `{ "reason": "…", "expectedReason": "…" }`: schickt die Mail „Rückfragen zu deinem Beitrittsantrag“ erneut, gleicher Bearbeiten-Link (PROJ-121). Der Text (unverändert oder geändert) wird als `needs_info_reason` gespeichert. Leerer Text 400, Status nicht `needs_info` 409; weicht die gespeicherte Rückfrage von `expectedReason` (Vorbefüllung des Dialogs) ab, 409 vor dem Versand — eine veraltete Seite überschreibt keine neuere Rückfrage. Kein Statuswechsel.
- Nach erfolgreichem Versand in einer Transaktion: `needs_info_reason` (Compare-and-swap: nur solange noch `needs_info` und unverändert) und `status_log`-Eintrag `needs_info → needs_info` — „Info-Anforderung erneut gesendet“ bzw. bei geändertem Text „Info-Anforderung geändert und erneut gesendet: <Text>“. Mail-Fehler → 500 ohne Änderung. Kein Rate-Limit (Muster SEPA-Mandat-Resend).
- Bearbeiten-Link über gemeinsamen Helper `needsInfoEditURL`, auch vom Statuswechsel genutzt.
- Admin-UI: Eintrag „Info-Anforderung …“ im Menü „Erneut senden“ (nur `needs_info`) öffnet den Dialog `AdminResendNeedsInfoDialog`, vorbefüllt mit der letzten Rückfrage; bei 409 schließt er und lädt die Ansicht neu.
- Tests `TestValidateNeedsInfoResend`, `TestNeedsInfoResendLogReason`, `TestNeedsInfoEditURL`, `admin-resend-needs-info-dialog.test.tsx`.

### PROJ-137: Hinweis-Banner und Token-Löschen bei abgelaufener Sitzung

- Folgepunkte: Gibt der Tab nach einem zweiten fremden eegFaktura-Token auf, zeigt der Admin-Bereich oben ein Banner (abmelden und neu anmelden), statt erst beim Import zu scheitern.
- Ist die NextAuth-Sitzung im offenen Tab weg (`useSession` = `unauthenticated` und `/api/auth/session` antwortet 200 mit leerem Objekt), löscht `CoreAuthBootstrap` den eegFaktura-Token samt Aufgabe-Merker. Ein abgelaufenes Keycloak-Refresh (`RefreshAccessTokenError`) führt stattdessen über `SessionRefreshGuard` zur neuen Anmeldung; meldet sich dann ein anderes Konto an, greift die Benutzer-Bindung. Ein bloß fehlgeschlagener Session-Abruf (next-auth meldet dann ebenfalls `unauthenticated`, z. B. nach dem Aufwachen eines Laptops) lässt ihn stehen. Ein geschlossener Tab bleibt bewusst ungelöst (Owner-Entscheidung, kein Wechsel auf `sessionStorage`).
- Tests in `core-auth-bootstrap.test.tsx`.

### SEPA-Mandat: „Verifizierung“ nach der tatsächlichen Bestätigung

- Folgepunkt zum neuen Wortlaut (#158): `AuditEmailVerified` kam aus `registration_entrypoint.require_email_confirmation` und sagte „nach Verifizierung“ auch für Mitglieder, die nie bestätigt haben (z. B. Anträge über die externe API).
- Jetzt `application.email_confirmed_at != nil`, gleich für alle Aufrufer von `buildSEPAMandateData` (Submit, Import, Download, Resync). Eine EEG, die die Bestätigung später ausgeschaltet hat, bekommt für bestätigte Mitglieder „Verifizierung“. Ein PDF mit Audit-Satz beim Einreichen gibt es praktisch nicht (CORE-Audit verlangt Versand beim Import, B2B geht beim Import raus).
- Bekannte Grenze: Ändert sich die E-Mail-Adresse nach der Bestätigung, bleibt `email_confirmed_at` stehen.
- Test `TestBuildSEPAMandateData_EmailVerifiedFollowsConfirmation`.

### PROJ-135: Hinweis, wenn die Änderungsmail zurückgehalten wird

- Folgepunkt: Ändert der Admin die Zusatzinformation, solange das Mitglied seine Adresse noch nicht bestätigt hat (PROJ-31), wird gespeichert und keine Mail verschickt — bisher ohne Rückmeldung.
- `PUT /api/admin/applications/{id}` meldet dann `additionalInformationMailHeld: true` (additiv, `omitempty`); das Admin-Formular zeigt einen Info-Toast.
- Test in `admin-additional-information.test.tsx`.

## 2026-11-25

Deployed: Test und Prod, `sha-b5a1e04` (PROJ-135 #157, SEPA-Wortlaut #158, PROJ-137 #159). Migration 000096 angewendet; Test-Hinweise im User-Guide entfernt.

### PROJ-137: eegFaktura-Token an den angemeldeten Admin binden

- Meldung 2026-11-24: Import, Tarife und Mitgliedsnummer scheiterten mit 403 von eegFaktura. Der eegFaktura-Token im `localStorage` (`CORE_AUTH_MODE=exchange`) stammte von einem anderen Konto, das zuvor im selben Browser angemeldet war; er wurde nie gegen den Login geprüft und beim Abmelden nicht gelöscht.
- `CoreAuthBootstrap` vergleicht jetzt `sub` des Tokens mit der Keycloak-Benutzer-ID der Session. Bei Abweichung: Token samt Refresh-Token verwerfen, einmal still neu anmelden; ein zweiter fremder Token im selben Tab stoppt die Weiterleitungen (`sessionStorage`-Merker).
- „Abmelden“ löscht den eegFaktura-Token.
- Nur Frontend; Modus `direct` unverändert. Tests `core-token-store.test.ts`, `core-auth-bootstrap.test.tsx`.

### SEPA-Mandat: Wortlaut des elektronischen Audit-Blocks ohne EIWOG-Verweis

- Wunsch einer EEG (2026-11-24): Der Verweis „formfreie Willenserklärung gem. § 76 (3) EIWOG 2010“ ist veraltet. Neuer Satz im PDF: „Der Kunde hat der <EEG> nach Verifizierung (bzw. Eingabe) seiner E-Mail-Adresse am TT.MM.JJJJ um HH:MM Uhr auf elektronischem Weg seine Zustimmung zum SEPA-Lastschriftmandat erteilt.“ IP-Adresse und „Zustimmung zum Vertrag im obigen Sinne“ entfallen. Kopfzeile nur noch „Elektronisch erteiltes Mandat“. Gilt für CORE und B2B, betrifft nur EEGs mit eingeschaltetem elektronischen Mandat.
- Der Paragraf entfällt auch in der Mitglieder-Mail beim Import (4 Absätze), auf der Datenschutz-Seite, in den Hilfetexten der EEG-Einstellungen und im User-Guide.
- Unverändert: Die IP-Adresse wird weiter gespeichert, und ohne gespeicherte IP bleibt das PDF beim klassischen Unterschriftsblock. Die Erzeugung des PDFs, das Timing und der Datenexport bleiben gleich.
- Satz in `sepaAuditText` ausgelagert, Test `TestSEPAAuditText` prüft beide Varianten wörtlich.

### PROJ-135: Zusatzinformation pro Antrag

- **Migration 000096** (additiv): `application.additional_information TEXT NULL`.
- Neue Feld-Einstellung `additional_information` (Standard `hidden`). Bei `optional`/`required` zeigt das Beitrittsformular ein mehrzeiliges Feld als letzten Abschnitt vor den Einwilligungen; „Pflicht“ prüfen Frontend und Backend beim Einreichen (externe API ausgenommen, sie kennt das Feld nicht).
- Prüfung an einer Stelle (`internal/application/additional_information.go`): Trimmen, Zeilenumbrüche vereinheitlicht, leer → NULL, mehr als 2000 Zeichen → 400. Formular und Rückfrage-Link übernehmen den Wert nur bei eingeblendetem Feld; bei `hidden`/`admin_only` bleibt ein gespeicherter Text unverändert.
- Admin-Bearbeiten zeigt das Feld immer und sendet es bei jedem Speichern mit. Eine echte Änderung an einem eingereichten Antrag schickt dem Mitglied die Mail „Zusatzinformation zu deinem/Ihrem Antrag geändert“ (Reply-To EEG) und der EEG eine Kopie (Reply-To EEG). Versand synchron nach dem Commit; scheitert die Mitglieder-Mail, bleibt die Änderung gespeichert und die Antwort meldet `additionalInformationMailFailed: true` („Mitglied nicht informiert“). Solange ein Antrag `submitted` ist und die E-Mail-Adresse bei Pflicht-Bestätigung (PROJ-31) noch nicht bestätigt wurde, geht keine Mail raus. Der Rückfrage-Link sendet den Text nur, wenn das Mitglied ihn geändert hat.
- Ausgabe, wenn befüllt (unabhängig von der Feld-Einstellung): Antrags-Detail, Eingangsbestätigung inkl. erneut senden, Mail „Neuer Antrag“, Beitrittsbestätigung und Beitrittserklärung (eigener Abschnitt vor dem Vorstands-Signaturblock, Umbruch über Seiten), Excel-Export (Spalte „Zusatzinformation“, Stammdaten, Backend- und Frontend-Katalog gleich). Kein Core-Import, keine externe API.
- PDF: Zeichen außerhalb von Windows-1252 (z. B. Emoji) werden im Zusatztext als „?“ ausgegeben statt den ganzen Text zu verstümmeln; vorher NFC-Normalisierung. Der Vorstands-Signaturblock der Beitrittserklärung rutscht geschlossen auf eine neue Seite, wenn er nicht mehr passt.
- HTML-Mails: Zeilenumbrüche als `<br>` (Outlook ignoriert `pre-wrap`); NUL im Text → 400, übrige Steuerzeichen außer Zeilenumbruch/Tab werden entfernt.

### NetworkPolicies: Ingress im hostNetwork und Billing-CronJobs

- **Neuer Wert `networkPolicies.ingressNodeCIDRs`** (Default leer = unverändert): Läuft der Ingress-Controller mit `hostNetwork`, kommt sein Verkehr mit Node-Adressen an, die der `namespaceSelector` nie trifft. Mit den Node-CIDRs bleiben Frontend und Backend erreichbar, sobald der Cluster NetworkPolicies durchsetzt. Ohne Policy-Engine (z. B. nur flannel) ändert sich nichts.
- **Postgres-Policy:** Die CronJobs `billing-daily` und `billing-quarterly` (PROJ-104) fehlten in der Liste der erlaubten Clients. Mit einer Policy-Engine hätten sie die Datenbank nicht mehr erreicht.

## 2026-11-22

Deployed: Test rev 375 / Prod rev 39, `sha-7f1b573` (PROJ-136); danach Test rev 376 / Prod rev 40, `sha-ab37fcd` (Dependabot-Welle); danach Test rev 377 / Prod rev 41, `sha-2ad0fab` (Reply-To EEG-Kopien, #156).

### Reply-To der EEG-Kopien „SEPA-Mandat“ und „Antrag aktiviert“ = EEG-Kontakt

- Folge von #146: Die Ablage-Kopie zum SEPA-Mandat (`SendMandateAtImportNotification`) kann den internen B2B-Hinweis enthalten, die EEG-Kopie „Antrag aktiviert“ (`SendActivationNotification`) zusätzlich den Hinweis „kein SEPA-Mandat“. Reply-To ist jetzt der EEG-Kontakt statt des Mitglieds.
- Beide Mails nennen die Mitglieds-E-Mail („E-Mail des Mitglieds“), der Footer sagt, wohin eine Antwort geht.
- Bewusst unverändert: „Neuer Antrag“ an die EEG behält Reply-To = Mitglied, weil die EEG dort Rückfragen direkt stellt. Ihr einziger Hinweis-Block (kein SEPA-Mandat) betrifft die eigene Angabe des Mitglieds; der B2B-Hinweis erscheint dort nicht. Mails an das Mitglied: Reply-To = EEG-Kontakt wie bisher.
- Test `TestEEGCopies_ReplyToIsEEGContact`.

### Dependabot-Welle 2026-11-22 gesammelt (#145, #148–#151, #153)

- **Go:**
  - `keyfunc/v3` 3.9.2
  - `x/text` 0.44.0, zieht `x/mod` 0.42.0 und `x/tools` 0.52.0 mit
- **npm:**
  - `next` 16.4.6
  - tiptap 3.34.0: alle Pakete auf derselben Version, Lockfile aus #150
  - `lucide-react` 1.73.0
  - `dompurify` 3.4.18
- **Nicht übernommen:** `typescript` 7.0.2 (#152, Major). `tsc` selbst läuft, aber `typescript-eslint` 8.73 (über `eslint-config-next`) unterstützt TS 7 noch nicht (Peer `typescript <6.1.0`) und bricht `npm run lint` mit „typescript-eslint does not support TS 7.0“ ab. TypeScript bleibt auf 6.0.3, bis typescript-eslint nachzieht.

### PROJ-136: Beitrittserklärung jederzeit herunterladen

- `GET /api/admin/applications/{id}/joining-declaration.pdf` liefert das PDF in jedem Status außer `draft` und für jede EEG (vorher nur `activated` + Vorstands-Workflow). Neue Regel `JoiningDeclarationDownloadUnavailableReason`.
- Upload nach eegFaktura (PROJ-129) und Vorstands-Mail behalten die alte Regel (`JoiningDeclarationUnavailableReason`); `uploadableDocuments` prüft die Beitrittserklärung jetzt separat statt über `pdfAvailability`.
- Ohne Mitgliedsnummer entfällt die Zeile im PDF (Renderer-Verhalten unverändert).
- „Datum“ im Beitritts-PDF: vor der Genehmigung das Einreichungsdatum statt des Download-Tags (`buildApprovalPDFData`).
- Der Download ist jetzt wie Beitrittsbestätigung und SEPA-Mandat bei pausiertem Vertrag gesperrt (423, PROJ-71); vorher fehlte die Prüfung.

## 2026-11-17

Deployed: Test rev 374 / Prod rev 38, `sha-cbbb73a`.

### Vorstands- und Weiterleitungs-Mail: Reply-To = EEG-Kontakt

- **Nutzer-Rückmeldung 2026-11-16:** Ein Mitglied bekam die „Beitrittserklärung zur Unterzeichnung“ (PROJ-76) samt internem B2B-Hinweis. Die Mail ging nur an die EEG, hatte aber Reply-To = Mitglied; ein „Antworten“ mit dem unterschriebenen PDF schickte das Zitat mit.
- `SendBoardApprovalRequest` und die Forward-Mail aus `SendActivationNotification` (PROJ-114) setzen Reply-To jetzt auf den EEG-Kontakt.
- Beide Mails nennen die Mitglieds-E-Mail und bitten, das Dokument in einer neuen E-Mail zu schicken, nicht über „Antworten“ oder „Weiterleiten“. Auch der Re-Aktivierungs-Hinweis der Vorstands-Mail sagt das jetzt.
- Betreff der Forward-Mail: „Beitrittsbestätigung für … – bitte ans Mitglied senden“ (vorher „bitte weiterleiten“).
- Offen: Die normale EEG-Kopie „Mitglied aktiviert“ und die SEPA-Ablage-Kopie können ebenfalls interne Hinweise (B2B, kein SEPA) enthalten und behalten Reply-To = Mitglied.
- Tests prüfen Reply-To und die Mitglieds-Adresse im Text (`spySender` erfasst jetzt `opts.ReplyTo`).

### Anlagenname im Admin-Bearbeiten

- **Nutzer-Rückmeldung 2026-11-17:** Im Bearbeiten-Dialog fehlte ein Eingabefeld für den Anlagennamen (`installation_name`), obwohl das Public-Form ihn per Field-Config anbietet. Der Wert wurde beim Speichern unverändert durchgereicht, war aber nicht änderbar.
- `admin-edit-form.tsx` hat jetzt pro Zählpunkt ein Feld **Anlagenname** (max. 100 Zeichen wie im Backend), unabhängig von der Field-Config. Backend und Import (`EquipmentName`) unverändert.
- Anlagennummer und Trafo haben im Bearbeiten-Dialog weiterhin kein Feld.

## 2026-11-14

### PROJ-134: Kleineres Login-Cookie

- **Fehler „400 Request Header Or Cookie Too Large“** auf allen Seiten der Domain (gemeldet in Safari, auch auf der öffentlichen Beitrittsseite) nach einem Admin-Login. Ursache: Das NextAuth-Session-Cookie enthielt Access-, ID- und Refresh-Token; alle Cookie-Teile zusammen überschritten das nginx-Limit von 8 KB pro Header-Zeile.
- Das ID-Token liegt jetzt in einem eigenen `httpOnly`-Cookie (`src/lib/id-token-cookie.ts`) mit Pfad `/api/auth/keycloak-logout`. Der Browser schickt es nur beim Abmelden mit. Es ist auch nicht mehr über `/api/auth/session` im Browser lesbar.
- „Abmelden“ läuft jetzt über `/api/auth/keycloak-logout`. Die Route setzt `id_token_hint`; ohne Cookie (Login vor dem Update) sendet sie `client_id`, und Keycloak fragt einmal nach.
- Das ID-Token-Cookie wird beim Token-Refresh aktualisiert. Session und Cookie laufen über `SESSION_MAX_AGE_SECONDS` (30 Tage) gemeinsam ab.
- Bestehende Sessions bleiben gültig. Sie verschieben das ID-Token beim nächsten Session-Abruf in das neue Cookie.
- **Nicht** behoben für Browser, deren Cookie-Zeile schon über dem Limit liegt: nginx lehnt dort jede Anfrage ab, auch Abmelden und den Session-Abruf, sodass das Cookie nie neu geschrieben wird. Abhilfe ist einmaliges Löschen der Websitedaten (im User-Guide-Changelog beschrieben).
- Die Abmelde-Route löscht das Session-Cookie jetzt samt aller Teile (`.0`, `.1`, …) mit passendem `Path` und `Secure`; vorher blieb der Löschversuch für `__Secure-`-Cookies wirkungslos.

### Dependabot-Welle 2026-11-14 gesammelt (#131–#140)

- **Go:**
  - `go-mail` 0.8.2
  - `x/sync` 0.25.0
  - `keyfunc/v3` 3.9.1, zieht `jwkset` 0.11.4 mit
- **npm:**
  - tiptap 3.33.0: alle Pakete auf derselben Version, weil tiptap die Peer-Abhängigkeiten exakt pinnt. Ein Einzel-Update auf 3.34 scheiterte an `@tiptap/pm`.
  - `react-colorful` 5.8.1
- **npm, nur Dev:**
  - `eslint` 10.15
  - `postcss` 8.5.33
  - `jsdom` 31: Major-Update, verlangt Node ≥ 22.22.2. CI nutzt Node 22, lokal läuft 22.23.
- **GitHub Actions:**
  - `docker/login-action` 4.8.0
  - `codeql-action/upload-sarif` 4.39.3
- Der minimatch-Override bleibt nötig, weil auch eslint 10.15 noch minimatch 10 verlangt.

### Sicherheitsupdates der Abhängigkeiten

- **excelize 2.11.1** (Dependabot-Alert #120, hoch): Eine präparierte Excel-Datei mit unbegrenzter Spaltenangabe konnte den Prozess hängen lassen oder den Speicher füllen. Mitgezogen: `golang.org/x/net` 0.62.0, `mscfb`, `efp`.
- **Go 1.26.11** (`go.mod`): behebt die erreichbare `net/http`-Lücke, die govulncheck mit 1.26.10 meldet. Das Backend-Image baut ohnehin mit `golang:1.26-alpine`; die Mindestversion zwingt jetzt auch CI und lokale Builds auf den Patch-Stand.
- **minimatch 11.0.8 per npm-Override** (Alert #119, mittel, nur Dev-Werkzeuge): eslint verlangt selbst in der neuesten Version noch die verwundbare 10er-Linie. Das Override `minimatch@>=7.0.0 <11.0.1 → ^11.0.1` trifft nur diese; minimatch 3.x (eslint-Plugins) ist nicht betroffen und bleibt. Kann entfernt werden, sobald eslint auf minimatch 11 hebt.

## 2026-11-12

### PROJ-133: Beitrittsdatum wird beim Import übertragen

- Tester-Meldung: Die Anmeldung beim Netzbetreiber (ANFORDERUNG_ECON) lief zum Importtag statt zum Beitrittsdatum (z. B. 01.12.). Ursache: Der Import setzte `participantSince` und `meters[].registeredSince` immer auf den Importzeitpunkt; `membership_start_date` ging nicht in den Payload. Der Core nimmt als Prozessdatum das spätere der beiden Daten (morgen, wenn nicht in der Zukunft).
- `BuildPayload` sendet jetzt das Beitrittsdatum (Mitternacht UTC, der Core liest nur den Datumsteil) als `participantSince` und als `registeredSince` aller Zählpunkte, wie das Registrieren-Formular des Cores. Ohne Beitrittsdatum unverändert der Importzeitpunkt. Übrige Import-Felder unverändert. Nebenwirkung im Core: Ist das Mandatsdatum leer (nur ohne vollständige Mandatsdaten der EEG oder bei Altanträgen), nimmt die Core-Abrechnung `participantSince` als Mandatsdatum, also jetzt das Beitrittsdatum. Bereits importierte Mitglieder bleiben unberührt.
- `docs/import-mapping.md` §4 und User-Guide Kapitel 5 angepasst.

## 2026-11-10

### PROJ-131: Mehrfachteilnahme direkt nach den Zählpunkten

- Owner-Wunsch: Der Abschnitt „Mehrfachteilnahme" steht im Beitrittsformular jetzt direkt nach den Zählpunkten und vor „Weitere Angaben" (vorher vor den Einwilligungen). Nur Reihenfolge; Spec, User-Guide 02 und 06 angepasst.

### PROJ-132: Abweichende Zählpunkt-Adresse im Admin-Bearbeiten

- **Nur Frontend:** Jeder Zählpunkt im Bearbeiten-Dialog hat die Option „Abweichende Adresse für diesen Zählpunkt" mit Straße, Hausnr., PLZ, Ort (neuer Baustein `admin-meter-address-fields.tsx`, gesteuert über Werte). Beim Öffnen an, sobald ein Adressfeld befüllt ist; Ausschalten leert die vier Felder, der Server setzt den Zählpunkt dann auf die Mitgliedsadresse zurück. Fehler wie im restlichen Dialog: eine Meldung „Zählpunkt <Zählpunktnummer>: …" plus markierte leere Felder.
- **Gemeinsame Prüfregel** `src/lib/meter-address.ts` („alle vier oder keines", liefert die fehlenden Felder, plus Längen) — genutzt vom zod-Schema des Beitrittsformulars (Verhalten und Meldung unverändert) und vom Bearbeiten-Dialog. Backend unverändert (`validateMeteringPointAddresses` besteht).

### PROJ-58: Abweichende Rechnungs-E-Mail wird beim Import übertragen

- Tester-Rückmeldung 2026-11-09: Die Rechnungs-E-Mail kam nicht nach eegFaktura. Der Core hat je Teilnehmer nur `contact.email`, nimmt dort aber eine `;`-getrennte Liste an und verschickt Rechnungen und Mitglieds-Mails an jede Adresse (`model.ValidateEmailList`; Hinweis aus der Tester-Gruppe, im Core-Code verifiziert). Owner-Entscheidung: `shared.CoreContactEmail` hängt bei Org-Mitgliedstypen eine gesetzte Rechnungs-E-Mail an die Haupt-E-Mail an (`main;billing`); weggelassen bei gleicher Adresse oder wenn sie die Core-Regel je Adresse nicht erfüllt (z. B. Umlaut — sonst würde der ganze Import scheitern). Der Admin-Detail-Response liefert den Wert als `importContactEmail`, der Import-Dialog zeigt ihn. Rückweg: Resync (PROJ-70) schreibt nur den ersten Teil zurück und gilt als unverändert, wenn die Onboarding-E-Mail einem Teil entspricht; die Reconciliation (PROJ-69) indexiert jeden Teil. `docs/import-mapping.md` nachgezogen.

## 2026-11-09

### PROJ-128: Hinweis zu weiteren Zählpunkten nennt die Richtung

- Tester-Vorschlag: Der Hinweis unter dem ersten Zählpunkt lautet jetzt „Weitere Zählpunkte? Unten hinzufügen und bei „Richtung“ Verbraucher oder Erzeuger korrekt wählen.“ — mit den Begriffen, die das Auswahlfeld zeigt.

## 2026-11-08

### PROJ-131: Abfrage „Mehrfachteilnahme" im Beitrittsformular

- **Migration 000095** (rein additiv, Owner-Freigabe vor dem Anwenden nötig): `registration_entrypoint.multi_participation_enabled BOOLEAN NOT NULL DEFAULT FALSE` + `multi_participation_heading/_explanation/_question TEXT NULL`; `application.multi_participation_requested BOOLEAN NULL`.
- **Einstellungen:** neuer Tab „Mehrfachteilnahme" (einfache Ansicht und Alle Optionen) mit eigener Speicherung `GET/PUT /api/admin/settings/multi-participation?rc_number=…` (Tenant-Check zuerst). Überschrift ≤ 200 Zeichen, Frage ≤ 300 Zeichen und Pflicht bei eingeschaltetem Schalter, Erklärung mit `sanitize.HTML` bereinigt (≤ 50 KiB). Beim ersten Einschalten Vorgabetexte. Der Text-Editor des Einleitungstexts ist als `rich-text-editor.tsx` herausgelöst und wird von beiden Karten genutzt.
- **Formular:** Abschnitt vor den Einwilligungen nur bei eingeschalteter Frage (`RegistrationConfig.multiParticipation`), Ja/Nein als Radio-Gruppe, anfangs leer, Pflicht (zod + Server). Erklärung zweistufig bereinigt (Server + DOMPurify), Links öffnen im neuen Tab.
- **Prüfstelle** im Antrags-Service (`internal/application/multi_participation.go`): Formular und Self-Edit-Link verlangen beim Einreichen eine Antwort, die externe API nicht. Bei ausgeschalteter Frage wird ein mitgeschickter Wert verworfen und ein gespeicherter nicht angetastet.
- **Admin:** Detailansicht zeigt „Mehrfachteilnahme: Ja / Nein / keine Angabe" (keine Angabe nur bei eingeschalteter Frage), Bearbeiten setzt Ja / Nein / keine Angabe immer — explizites `null` leert den Wert, ein fehlender Key lässt ihn stehen.
- **Ausgaben:** Zeile in EEG-Mail (gemeinsame Zusatzfeld-Liste) und Eingangsbestätigung (alle Sendewege), im Mitglieder-Block beider PDF-Varianten, Export-Spalte `multi_participation_requested` „Mehrfachteilnahme" (Kategorie Stammdaten, Backend + Frontend), externe API, Config-Export/-Import (Import bereinigt und prüft wie der Endpoint). Kein Core-Import.

### PROJ-128: Ausrichtung der Formularfelder

- Labels mit Info-Icon steckten in einer Flex-Zeile (14 px hoch), Labels ohne Icon belegen eine Textzeile (24 px). In Grids saßen Felder mit Icon deshalb 10 px höher (gemeldet: „Anlagenname"; gleich bei Zählpunkt/Faktor neben „Richtung", Beitrittsdatum neben „Personen im Haushalt"). Fix: Label-Zeile mit Icon als `h-6`-Block mit Inline-Icon (`ml-1 align-middle`) statt Flex — strukturgleich zu Labels ohne Icon. Betroffen: Zählpunkt-Felder, Mitgliedstyp, Titel vor/nach, Firmen-/Vereinsnummer + UID, IBAN/Kontowortlaut, Beitrittsdatum, Mandatsreferenz im Admin-Bearbeiten.
- Label „Leistung PV-Wechselrichter (kW)" im Beitrittsformular → „WR-Leistung (kW)" (brach in der dreispaltigen PV-Zeile um). Admin, Export und PDF unverändert.
- Geprüft per Playwright-Messung (Oberkante aller Eingabefelder je Zeile) für alle fünf Mitgliedstypen bei 1440/768/375 px mit allen optionalen Feldern: 0 Abweichungen.

### PROJ-129: Upload nach eegFaktura ohne Edition-Sperre

- **Owner-Entscheidung 2026-11-08:** Bis zur Einführung der Editionen (PROJ-130) ist der Upload für jede EEG verfügbar. Unter „Alle Optionen" stehen die drei Auto-Upload-Schalter immer (in der einfachen Ansicht weiterhin nicht), im Antrag das Menü „Nach eegFaktura hochladen" ab dem Import. Vorher waren beide bei Standard-EEGs ausgeblendet, auch mit „Alle Optionen".
- **Backend:** Die Pro-Prüfungen sind entfernt — Einstellungen speichern (vorher `403 pro_edition_required` beim Einschalten), manueller Upload und Ziel-Abfrage (vorher `403`), automatischer Upload bei Aktivierung (vorher bei Standard übersprungen) und Config-Import (verwarf die Schalter bei Standard). Der Fehlercode `pro_edition_required` entfällt.
- **Edition-Wechsel:** Der Owner-Wechsel auf Standard (`POST /api/admin/billing/eegs/{rc}/edition`) schaltet die Auto-Upload-Schalter nicht mehr aus (`SetEegEditionTx`). Die Edition-Logik kommt mit PROJ-130 neu.
- **Bewusst gelassen:** `eegEdition` in der Upload-Protokoll-Antwort bleibt (für PROJ-130), wird vom Frontend aber nicht mehr gelesen.

## 2026-11-07

### Dependabot-Updates gesammelt

- Go: `github.com/go-playground/validator/v10` 10.30.5 → 10.30.6 (transitiv `golang.org/x/crypto`, `golang.org/x/sys` u. a. per `go mod tidy`).
- Frontend: `vitest` + `@vitest/ui` 4.1.12 → 5.1.0, `@hookform/resolvers` 6.0.2 → 7.0.3, `lucide-react` 1.16.0 → 1.70.0, `@vitejs/plugin-react` 6.0.2 → 6.2.1, `autoprefixer` 10.6.1 → 10.6.2.
- CI: `actions/setup-python` v7.0.0 → v7.1.0 (SHA-Pin gegen Upstream-Tag geprüft).
- Keine Code-Anpassung nötig: Der rote CI-Lauf von #110 kam nur daher, dass `@vitest/ui` auf 4.x stehen blieb (Peer `vitest@4.1.12`). Der Breaking Change von resolvers 7 betrifft nur den TypeBox-Resolver, nicht `zodResolver`.
- minimatch-Alert (GHSA-g3hv-75wg-m249, nur dev über eslint) bleibt offen: die eslint-Plugins von `eslint-config-next` verlangen weiter minimatch 3.x, eslint selbst 10.x; behoben ist es erst in 11.

### PDFs nach eegFaktura hochladen — Automatik bei Aktivierung (PROJ-129, Teil 3)

- Drei neue Pro-EEG-Einstellungen (Owner-Entscheidung: pro Dokument statt eines Schalters) `auto_upload_sepa_mandate`, `auto_upload_joining_confirmation`, `auto_upload_joining_declaration` (Migration 000094, Default aus; entfernt die nie gelesene Spalte `auto_upload_documents` aus 000093). Volle Kette: `GET/PUT /api/admin/settings/eeg` (Patch-Semantik je Feld, Einschalten bei Standard-EEG → 403 `pro_edition_required`; `GET` liefert zusätzlich `eegEdition`), EEG-Einstellungs-Editor (nur „Alle Optionen" und nur bei Pro), Awareness-Banner, Konfig-Export/-Import (Import übernimmt TRUE nur bei Pro-Ziel-EEG). Der Wechsel auf Standard (`SetEegEditionTx`, Owner-Endpunkt `POST /api/admin/billing/eegs/{rc}/edition`) schaltet die drei Schalter in derselben Anweisung aus; ein Downgrade wird dadurch nicht gesperrt.
- Gemeinsamer Aktivierungs-Haken `DocumentUploadService.StartActivationUploads` für alle Aktivierungswege (Statuswechsel, Aktivierung ohne Import, Aktivierungs-Prüfung): nach dem Commit (parallel zur Aktivierungs-Mail), im Hintergrund, mit dem Core-Token und der Kennung des auslösenden Admins; lädt die eingeschalteten und für den Antrag verfügbaren Dokumente hoch (Protokoll `trigger_source = activation`). Bereits erfolgreich hochgeladene Dokumente werden übersprungen; Fehler blockieren nichts und stehen im Protokoll; ohne Core-Token nur eine Warnung im Log.
- Manueller Upload: der `POST` nimmt die im Dialog bestätigte `participantId` mit; weicht das jetzt ermittelte Mitglied ab → 409 `target_changed` (nichts protokolliert), die Oberfläche lädt das Ziel neu und fragt erneut.
- Review-Fixes: Statuswechsel und Aktivierung ohne Import senden `X-Core-Authorization` (sonst scheiterte der automatische Upload im Exchange-Modus als `filestore_unauthorized`); kein automatischer Upload, wenn das Zielmitglied nur über die Mitgliedsnummer gefunden würde (Aktivierung ohne Import — manuell mit Bestätigung) oder der Plattform-Vertrag ausgesetzt ist; „bereits hochgeladen" gilt je Zielmitglied (neue Spalte `document_upload.participant_id` in Migration 000094, bestehende Erfolgs-Einträge mit der Import-Teilnehmer-ID befüllt; Feld `participantId` im Protokoll); Panic-Schutz je Antrag im Hintergrund-Lauf; der erste abgelehnte Core-Token beendet den Lauf (Log mit Anzahl übersprungener Anträge); Zeitbudget 1 min je Dokument statt 2 min je Antrag; Antrag, EEG und Zielmitglied werden je Antrag einmal geladen; `PUT /settings/eeg` lädt die EEG nur noch einmal.
- Tests: Go-Unit-Tests für den Haken (Edition, Schalter, Duplikat je Zielmitglied, kein SEPA, Vorstands-Workflow, Fehler, Hintergrund-Lauf, Vertrag ausgesetzt, Aktivierung ohne Import, Abbruch bei abgelehntem Token, Panic) und eine Quelltext-Prüfung, dass jeder Aufrufer einer Aktivierungs-Methode im Modul danach den Haken aufruft; Render-Test für den Upload-Zustand der Antrags-Detailansicht; Konfig-Roundtrip.

### PDFs nach eegFaktura hochladen — Oberfläche (PROJ-129, Teil 2)

- Antrags-Detailansicht: Menü **Nach eegFaktura hochladen ▾** (SEPA-Mandat, Beitrittsbestätigung, Beitrittserklärung) neben „Herunterladen" — nur Pro-Edition, nur ab `imported`, gleiche Dokument-Regeln wie der Download (gemeinsamer Helfer `src/lib/application-documents.ts`). Bestätigungsdialog nennt das Ziel-Mitglied in eegFaktura; bei 409 `already_uploaded` Rückfrage mit Datum und erneutem Senden mit `confirmRepeat`; Menü gesperrt, solange ein Upload läuft. Neuer Bereich **Dokumente in eegFaktura** (Protokoll-Tabelle). Ist der Upload nicht verfügbar (503, z. B. ohne https-`CORE_BASE_URL`), bleibt beides ausgeblendet.
- Neuer Endpunkt `GET /api/admin/applications/{id}/eegfaktura-uploads/target`: nennt vor dem Upload das eegFaktura-Mitglied (Nummer, Name, Quelle `import`/`member_number`), damit eine vertippte Mitgliedsnummer bei Aktivierung ohne Import auffällt. Gleiche Prüfungen wie der Upload, schreibt nichts; gleiche Mitglieds-Suche wie der Upload (gemeinsame Funktion). Zusätzlich meldet er 409 `participant_not_found`, wenn die beim Import gespeicherte Teilnehmer-ID in der gelesenen Teilnehmerliste fehlt (Mitglied in eegFaktura gelöscht).
- `GET .../eegfaktura-uploads` liefert zusätzlich `eegEdition` (die Oberfläche bietet den Upload nur für Pro an); `uploads` ist ohne Einträge ein leeres Array statt `null`.
- User-Guide: Abschnitt „Dokumente nach eegFaktura hochladen" (Antrags-Detailansicht), Verweis in „E-Mails & PDFs", Was-ist-neu-Eintrag.

### PDFs nach eegFaktura hochladen — Backend (PROJ-129, Teil 1)

- Neue Admin-Endpunkte `POST`/`GET /api/admin/applications/{id}/eegfaktura-uploads`: SEPA-Mandat, Beitrittsbestätigung oder (unsignierte) Beitrittserklärung werden mit denselben Generatoren wie „Herunterladen" erzeugt und als Vertragsdokument zum Mitglied in den eegFaktura-Filestore hochgeladen. Nur Pro-Edition, nur nach dem Import; Mitglied ohne Import-Referenz (manuelle Aktivierung) wird über die Mitgliedsnummer im Core gesucht.
- Doppel-Upload nur mit Bestätigung (409 mit Datum des letzten Uploads); jeder Versuch landet im neuen Upload-Protokoll (Tabelle `document_upload`, Migration 000093) mit fester Fehlerkennung, ohne Statuswechsel.
- Keine eigene Konfiguration: Der Filestore wird unter `{CORE_BASE_URL}/filestore` angesprochen (wie eegfaktura-web). Ohne `CORE_BASE_URL` oder ohne https (außer localhost/Cluster-interne Hosts) ist der Upload aus (Endpoints 503, Warnung im Log). Neue EEG-Spalte `auto_upload_documents` (Default aus) — Einstellung, Automatik bei Aktivierung und Oberfläche folgen.

### Fehlerbehandlung: 409/400 statt 500 (Audit K6–K8)

- Klick auf den Bestätigungs-Link, nachdem der Antrag schon abgelehnt oder weiterbearbeitet wurde, liefert jetzt 409 (Konflikt, Antrag wartet nicht mehr auf Bestätigung) statt eines Serverfehlers.
- Admin-Aktionen, die an einem gleichzeitigen Statuswechsel scheitern, melden 409 (Konflikt) statt 500; öffentliche und Admin-Endpunkte nutzen dafür eine gemeinsame Fehlerzuordnung.
- Admin-Bearbeitung mit doppelt erfasstem Zählpunkt wird jetzt als Validierungsfehler (400) abgelehnt statt mit einem Serverfehler; das Admin-Formular zeigt dabei noch nicht an, welcher Zählpunkt doppelt ist (Follow-up).
- Die Konfliktmeldungen „wartet nicht mehr auf Bestätigung" / „nicht mehr im Status Eingereicht" sind jetzt deutsch (die Bestätigungsseite zeigt sie dem Mitglied an).

### Admin-Bearbeiten: Wechselrichter-Leistung bleibt erhalten (Audit K2)

- Behoben: Das Admin-Bearbeiten-Formular kannte `inverterPowerKw` nicht; da das Backend beim Speichern alle Zählpunkte ersetzt, wurde die Wechselrichter-Leistung bei jedem Admin-Speichern genullt. Das Feld ist jetzt im Formular editierbar (neben PV-Leistung) und in der Zählpunkt-Tabelle der Detailansicht sichtbar.
- Ursache behoben (Q-F1): Public-Form, Member-Edit und Admin-Edit nutzen ein gemeinsames Zählpunkt-Mapping `toMeteringPointRequest` (`src/lib/registration-form/payload.ts`) mit Test, statt zweier Kopien.

### „Zählpunkt hinzufügen" hervorgehoben (PROJ-128)

- Registrierungsformular: Button „Zählpunkt hinzufügen" primär (farbig) und in Standardgröße statt klein und umrandet, Hinweis „Weitere Zählpunkte? Unten hinzufügen." solange nur ein Zählpunkt erfasst ist. Tester-Rückmeldung: mehrere Zählpunkte wurden übersehen.

### Lint läuft wieder und ist Teil der CI (PROJ-85)

- `npm run lint` war seit Next 16 kaputt (`next lint` wurde entfernt), die CI hat nie gelintet. Jetzt: eslint-CLI mit Flat-Config (`eslint.config.mjs`, gleiches Regelset `next/core-web-vitals` wie vorher), neuer Schritt „Lint" im Frontend-Job.
- Bestandsfunde (63, v. a. neue React-Compiler-Regeln aus eslint-plugin-react-hooks 7) sind in `eslint-suppressions.json` eingefroren — neuer Code muss sauber sein, Abbau als Follow-up.
- Neue Regel: kein `placeholder` auf Eingabefeldern (Hint-Popover verwenden); `react/no-unescaped-entities` aus.
- Behoben: Die Sortier-Köpfe der Antragsliste wurden bei jedem Render als neue Komponente angelegt und dadurch neu montiert; die Links „aktuelle Fassung" auf den archivierten AGB-/AVV-Seiten nutzen jetzt `next/link`.

### Rechtsdokumente mit Link in der Eingangsbestätigung (PROJ-127)

- Die Eingangsbestätigung an das Mitglied zeigt jedes Rechtsdokument mit Link auf die beim Absenden gespeicherte URL und die URL zusätzlich als Text (ElWG § 69: ALB und Informationsblatt nachweislich bereitstellen). Gilt für Erst-Submit, erneuten Versand und Re-Submit.
- Info-Dokumente (`consent_type = informational`) heißen jetzt „Zur Kenntnis genommen am …" statt „Zugestimmt am …".
- Nur `http(s)`-URLs werden klickbar; alles andere erscheint als Text. EEG-Benachrichtigung, PDFs und Schema unverändert.
- **Sicherheit:** Beim Einreichen übernahm der Server Titel und URL der Zustimmungen ungeprüft aus dem öffentlichen Request — so hätte ein fremder Link in die Eingangsbestätigung gelangen können. Jetzt zählen nur Dokumente, die die EEG konfiguriert hat (bzw. die zentrale Datenschutzerklärung); Titel und URL kommen aus der Konfiguration. Passt ein angehaktes Dokument nicht (Admin hat es geändert, während das Formular offen war), lädt das Formular die aktuellen Dokumente nach und bittet um erneute Bestätigung — die übrigen Eingaben bleiben erhalten.
- Re-Submit nach Rückfrage speichert die Zustimmungen nicht mehr doppelt; die ursprünglichen Einträge mit Zeitstempel bleiben.
- Text-Version aller Mails: `<br>` wird jetzt zum Zeilenumbruch (vorher klebten Zeilen zusammen).

## 2026-11-03

### Dependabot-Updates gesammelt

- Gesammelte Dependabot-Updates (#94, #97–#105): React 19.3.1, Tiptap 3.32.2, `@hookform/resolvers` 6 (Breaking Change betrifft nur den Effect-Resolver, wir nutzen zod), tsx, setup-node 7, Docker-/CodeQL-/gosec-Actions.
- Schließt alle 10 offenen Dependabot-Meldungen: undici (DoS, high), `@vitest/mocker`, postcss-selector-parser 6.1.5 — alle nur Test-/Build-Tooling. fast-uri fällt weg, weil resolvers 6 ajv nicht mehr mitzieht.
- Offen, nur Dev-Tooling: minimatch über eslint (GHSA-g3hv-75wg-m249), Fix nur in Major 11.

## 2026-10-25

### Sicherheits-Update Next.js 16.4.3 und Go 1.26.10

- **Next.js 16.3.8 → 16.4.3:** behebt eine neue kritische Lücke (GHSA-2464-fhr4-w9xw, Remote-Code-Ausführung ohne Anmeldung über die Bild-Optimierung). Der Frontend-Image-Build blockierte an dieser Lücke (Trivy-Gate).
- **Go 1.26.10:** behebt GO-2026-6809 (`crypto/x509`, kompromittierte Zwischenzertifikate), erreichbar über die Core-Anbindung.
- Gesammelte Dependabot-Updates (#79–#92), u. a. **Playwright 1.64.1** — der GitHub-Runner `ubuntu-latest` ist jetzt Ubuntu 26.04, auf dem Playwright 1.60 Chromium nicht mehr installieren kann (sonst wäre jeder E2E-Lauf rot).

## 2026-10-13

### Sicherheits-Updates der Abhängigkeiten

Dependabot-Alerts waren für das Repo deaktiviert, und alle drei Update-Kanäle hingen am PR-Limit — seit Juli kamen keine Updates mehr an. Der Frontend-Image-Build scheiterte seit September am Trivy-Gate (kritische Next.js-Lücken), es wurde nichts mehr ausgerollt.

- **Frontend:** `next` 16.2.7 → 16.3.8 (u. a. unauthentifizierte Remote-Code-Ausführung über die Image-Optimierung, SSRF, Middleware-Bypass, Cache-Poisoning), `eslint-config-next` 16.3.8, `next-auth` 4.24.14 → 4.24.15, `dompurify` → 3.4.17 (Sanitizer-Bypässe), `@tiptap/*` 3.25 → 3.31.4 inkl. `prosemirror-view` 1.42.6 (XSS beim Einfügen, ReDoS). `npm audit --omit=dev`: keine kritischen Funde mehr; Rest betrifft nur Build-Werkzeuge.
- **Backend:** Go 1.26.4 → 1.26.9 (HTTP/2-Server-DoS, `html/template`-Kontext-Fixes, TLS), `golang.org/x/net` 0.60.0, `golang.org/x/text` 0.42.0, `excelize` 2.11.0. `govulncheck`: 0 erreichbare Schwachstellen.
- Dependabot-Alerts + Security-Updates wieder aktiviert.

### Abweichende Zählpunkt-Adresse wird beim Import in den Core übernommen (PROJ-126)

Nutzer-Rückmeldung: Beim Import landete an jedem Zählpunkt die Adresse des Mitglieds, auch wenn im Antrag eine abweichende Zählpunkt-Adresse erfasst war.

- **Ursache:** Die Übernahme der abweichenden Adresse (PROJ-39) war beim Core-Import nie umgesetzt worden — der Import setzte die Zählpunkt-Adresse immer aus der Mitgliedsadresse.
- **Fix:** Zählpunkte mit eigener Adresse übergeben diese an den Core; Zählpunkte ohne eigene Adresse erben weiterhin die Mitgliedsadresse. Wohn- und Rechnungsadresse des Mitglieds bleiben unverändert.
- Bereits importierte Anträge werden nicht nachträglich korrigiert.
- Kein Schema-Change.

## 2026-07-14

### reset-activation landet in „Bereit zur Aktivierung" statt „Importiert" (PROJ-125)

Tester-Befund (Manuel Wurzinger): Anträge, die per **Aktivierung zurücksetzen** von `activated` zurückgerollt wurden, blieben in `Importiert` hängen — dort war weder eine manuelle Aktivierung noch eine erneute Core-Prüfung möglich.

- **Ursache:** Der Aktivierungs-Check-Batch scannt nur Anträge in `ready_for_activation`, und aus `imported` gibt es keinen Vorwärts-Übergang (die Auto-Schaltung `imported → ready_for_activation` macht nur der Import-Service, einmalig beim Import). `reset-activation` landete aber in `imported` → Sackgasse.
- **Fix:** `ResetActivationTx`/`ResetActivation` setzen jetzt auf **`ready_for_activation`** zurück (genau wie der PROJ-76-interne `RollbackActivation` bereits). Von dort greifen Batch (`ready_for_activation → activated`) und manuelle Aktivierung wieder.
- `reset-to-review` akzeptiert zusätzlich `ready_for_activation` als Quelle, damit der Voll-Cleanup-Recovery-Pfad (`→ under_review`, 13 Felder genullt) erhalten bleibt.
- Frontend: Toast/Warnung nennen „Bereit zur Aktivierung"; „Auf Prüfung zurücksetzen" ist auch im ready_for_activation-Block verfügbar.
- **Bestands-Rettung (Migration 000092):** Anträge, die durch das alte Verhalten schon in `imported` gestrandet sind, werden einmalig nach `ready_for_activation` gehoben (nur abgeschlossene Importe, In-Flight ausgeschlossen; reine Daten-Korrektur ohne DDL, idempotent).
- **Kein Schema-Change.** Drift-Guard-Tests unverändert grün (`activated`/`imported` bleiben ohne Eintrag in der Transition-Map — Rollbacks laufen weiter über dedizierte Endpoints). Status-Transition + Daten-Migration → `/security-review` APPROVED (0 Findings, gosec 0).

## 2026-07-12

### Aktivierungs-Kriterium Variante B: „Zählpunkt aktiv" statt „Registrierung gestartet" (PROJ-123)

Das per-EEG-Aktivierungs-Kriterium Variante B (`any_meter_registration_started`) löst den Übergang `ready_for_activation → activated` (und damit die Beitrittsbestätigungs-Mail) jetzt erst aus, wenn **mindestens ein Zählpunkt im Core `processState = ACTIVE`** hat — die Netzbetreiber-/EDA-Registrierung also abgeschlossen ist. Vorher genügten bereits die Zwischenstadien `PENDING`/`APPROVED` („Registrierung gestartet"), wodurch Mitglieder zu früh aktiviert und die Beitrittsbestätigung vor Abschluss der Netz-Registrierung versandt wurde (Tester-Befund 2026-07-12).

- `shouldActivate` (`internal/importing`): Mode-B-Zweig triggert nur noch bei `processState == "ACTIVE"`.
- Der gespeicherte DB-Wert `any_meter_registration_started` bleibt unverändert (Legacy-Identifier) → **keine Migration**; CHECK-Constraint, Configexport und `sanitize`-Whitelist unberührt. Geändert wurden nur Bedeutung, Settings-Label, Doku und Tests.
- Variante A (`participant_active`) unverändert.
- Status-Transition → `/security-review` APPROVED (reine Verschärfung, kein neuer Endpoint/Auth/Tenant/PII/Schema; gosec 0). Deploy `v1.49.0-PROJ-123`.

### SEPA-Lastschriftmandat als Admin-Download (PROJ-124)

Das SEPA-Mandat-PDF wurde bisher nur per E-Mail an das Mitglied verschickt und war — anders als die Beitrittsbestätigung — im Admin-UI nicht abrufbar (Kundenfrage 2026-07-12). Neu: On-Demand-Download in der „Herunterladen ▾"-Gruppe der Antrags-Detailansicht.

- **Neuer Endpoint** `GET /api/admin/applications/{id}/sepa-mandate.pdf` (`DownloadSEPAMandatePDF`): read-only Reproduktion des Mandats. `GenerateCompany` für `einzugsart=b2b`, sonst `Generate`. Tenant-Iso (`checkTenantAccess`) + PROJ-71-Cool-Down-Gate wie beim Beitrittsbestätigungs-Download.
- `409` mit klarer Meldung, wenn kein Mandat existiert (`kein_sepa`/leer oder EEG-Stammdaten unvollständig, z. B. fehlende Gläubiger-ID) — der Admin sieht die Ursache als Toast.
- **Read-only:** der Download schreibt nichts (keine `mandate_reference`/`mandate_date`-Persistierung); vor Import ohne Referenz, danach mit Mitgliedsnummer.
- Mandatsreferenz + B2B-Debtor-Name kommen aus dem gemeinsamen Helfer `applyMandateReferenceAndDebtor` — dieselbe Quelle wie der Import-Mail-Pfad (keine divergierende Zweit-Implementierung).
- **Kein Schema-Change.** Neuer Admin-Endpoint + PII-Download → `/security-review`.

## 2026-07-01

### Mitglieder-Bearbeitungslink im needs_info-Flow (PROJ-121)

Die „Info anfordern"-Mail (needs_info) enthält jetzt einen funktionierenden **Bearbeitungslink** — vorher versprach der Mailtext einen „ursprünglichen Antragslink", den es nicht gab. Das Mitglied korrigiert seinen Antrag selbst, ohne alles neu einzugeben.

- **Neuer öffentlicher Endpoint** `GET /api/public/applications/{id}` (`GetApplicationForEdit`): liefert den Antrag in Formular-Form. Capability = Antrags-UUID (schützt bereits `PUT`/`submit`), Zugriff status-gegatet auf `draft`/`needs_info` → sonst generisches `404` (verrät nicht, ob eine ID existiert-aber-gesperrt). Response enthält **nur** die eigenen Formular-Felder — keine Admin-/Internal-Felder (adminNote, memberNumber, needsInfoReason, mandateReference, targetParticipantId, SEPA-IP, Status-Log). Rate-Limit wie die Registration-Config. **Kein Schema-Change.**
- **needs_info-Mail** (`application_needs_info_member.html` + `buildStatusChangeData` + `admin_service`): Button „Antrag online bearbeiten" mit `/register/{rc}?edit={id}`. Ohne `publicBaseURL` entfällt der Button (Fallback-Text).
- **`UpdateApplication` / `UpdateApplicationRequest`** um die Zusatzangaben-Felder erweitert (membershipStartDate, personsInHousehold, heatPump, electricVehicle[+count/km], electricHotWater) — fehlten und wären beim Member-Edit still verloren gegangen. **`UpdateTx` um `cooperative_shares_count`** ergänzt (Pre-Existing-Lücke: nur der Admin-Update-Pfad persistierte es).
- **Frontend:** `getApplicationForEdit` + `updatePublicApplication`, Inverse-Mapper `mapApplicationToFormValues` (Gegenstück zu `buildCreatePayload`, per Round-trip-Test fixiert) + `buildUpdatePayload`. `RegistrationForm` erhält einen Edit-Modus (`editApplication`-Prop): vorbefüllte Werte, Edit-Banner, `PUT`+`submit` statt `create`, kein Turnstile. `/register/[rc_number]?edit=<id>` lädt den Antrag serverseitig (RC-Guard, Fehler-Alert).
- Sicherheit: berührt Public-Endpoint + Status-Transition → `/security-review` vor Deploy.

### Benachrichtigung beim Wieder-Einreichen nach Rückfrage (PROJ-122)

Follow-up zu PROJ-121: Reicht ein Mitglied seinen Antrag nach einer Rückfrage über den Bearbeitungslink erneut ein (`needs_info → submitted`), läuft jetzt **dieselbe Verständigungskette wie beim Erstantrag** — vorher war der Rückweg stumm.

- **Mitglied** bekommt erneut die Bestätigungs-Mail mit der **Übersicht der übermittelten Werte** (inkl. aktualisiertem SEPA-Mandat-PDF, falls zutreffend).
- **EEG** wird über die Aktualisierung **informiert** (gleiche EEG-Benachrichtigung wie beim Erstantrag).
- Umsetzung in `ApplicationService.SubmitApplication`: der bestehende `SendSubmissionEmails`-Block feuert jetzt bei `draft` **oder** `needs_info`; das E-Mail-Bestätigungs-Token wird nur noch beim Erst-Submit (`draft`) gemintet (Mitglied ist beim Wieder-Einreichen bereits bestätigt → EEG-Info geht sofort raus, nicht deferred). Submit-Zähler bleibt erst-Submit-only. Kein neues Template, kein Schema-/Endpoint-Change.

## 2026-06-20

### Kostenlose Phase: Hinweis-Banner + No-Charge-Gate (PROJ-115)

Strategie-Wechsel: das Produkt geht zunächst **kostenlos** live, mit Hinweis, dass eine kostenpflichtige Nutzung geplant ist und vorab angekündigt wird. Der Abrechnungs-Apparat bleibt schlafend (`IsLive = globalLiveMode && eeg.billing_live`, beide false → Mock-Clients, Preview-Rechnungen).

- **Free-Banner** im Rechnungen-Tab (`eeg-own-invoices.tsx`): sichtbar, wenn die EEG nicht live abgerechnet wird. Quelle: neues berechnetes Feld `billingLive` (= `IsLive`) in der Response von `GET /api/admin/eeg/{rc}/invoices` (Handler um `entrypointRepo` + `globalLiveMode` erweitert; `globalLiveMode` wird **nicht** roh ausgeliefert).
- **Status-Badge** `preview`: „Preview" → **„Vorschau"** (gekeyt auf `status==='preview'`, getrennt vom Banner-Flag).
- **No-Charge-Guard (409 `free_phase_active`):** `SetBillingLive` (true-Zweig, vor jeder Mail/Vendor-Aktion) + `CreateCreditNote` blocken bei `globalLiveMode=false` — verhindert versehentliche EEG-Mandats-/Gutschrift-Mails in der kostenlosen Phase. Off-Toggle bleibt erlaubt. Der Cron sendet im Preview-Modus ohnehin keine EEG-Mail. Keine DB-Migration.

### Umgebungs-Indikator (PROJ-117)

Globaler, dauerhafter Banner (Admin + öffentliche Registrierung), der erscheint, wenn ein Umgebungs-Label konfiguriert ist; Prod = leer = kein Banner. Sicherheits-Hintergrund: die Test-Zone hängt am Produktiv-Faktura-Core — ein Import wirkt real. Label + Hinweistext kommen als **Laufzeit-Env** (`ENVIRONMENT_LABEL` / `ENVIRONMENT_NOTICE`, kein `NEXT_PUBLIC` — dasselbe Image läuft in Test und Prod). Server-seitig in den dynamisch gerenderten Layouts (Admin + Public-Shell) gelesen → statische Info-Seiten backen nichts ein. Hinweistext bewusst konfigurierbar (NICHT pauschal „keine Produktivdaten", da Core produktiv). Helm: `frontend.environmentLabel` / `environmentNotice` (Default leer). Kein Go-Backend, keine DB.

### Owner-Identität via Allowlist — Superuser auf Datensicht reduziert (PROJ-120)

Die Betreiber-Funktionen **Cockpit** (`/admin/cockpit`), **Abrechnung** (`/admin/billing`) und **Plattform-Buchungen** (`/admin/customer-onboarding`) sind jetzt entkoppelt von der Keycloak-`superuser`-Rolle: Zugang nur noch über die **Owner-Allowlist** (`OWNER_ALLOWED_EMAILS`, mit Rückwärts-Fallback auf das frühere `COCKPIT_ALLOWED_EMAILS` — kein Flag-Day). Die `superuser`-Rolle bleibt reine **Datensicht** (alle Anträge/EEGs tenant-übergreifend sehen + verwalten) und gewährt **keinen** Owner-Funktions-Zugang mehr.

- Backend: neuer `claims.IsOwner(allowlist)`-Check (Email-Match, ohne Superuser-Zweig) ersetzt `requireSuperuser` auf den 17 Billing-Endpoints, den 4 Customer-Onboarding-BackOffice-Endpoints und im Cockpit-Gate. Alle übrigen `IsSuperuser`-Stellen (Anträge-Liste/Bulk/Reassign/Import, Tenant-Bypass-Lesepfade, Customer-Onboarding-Submit/AVV/Tenant-Status) bleiben unverändert.
- Frontend: die drei Owner-Nav-Links rendern nur noch für Owner-Allowlist-Identitäten (gemeinsame Eligibility-Probe `/api/admin/owner-cockpit/me`, jetzt allowlist-only).
- E2E: neuer `X-Test-Email`-Header (nur im Test-Auth-Modus; in Produktion weiterhin per Start-Guard gesperrt).
- **Betrieb:** Die Betreiber-Login-Email **muss** in `ownerAllowedEmails` (bzw. via Fallback `cockpitAllowedEmails`) stehen — die Superuser-Rolle allein schützt nicht mehr vor Selbst-Aussperrung. Keine DB-Migration.

### Plattform-Buchung aktiviert sofort (PROJ-119) + AVV-Gate für die Registrierung (PROJ-118)

Zwei gekoppelte Änderungen am EEG-Buchungs- und Aktivierungs-Lifecycle.

- **Auto-Akzept (PROJ-119):** „Plattform buchen" (Bestätigung von AGB + AVV) aktiviert die EEG jetzt **sofort** — der separate manuelle Owner-Freigabe-Schritt entfällt. Umgesetzt als eine atomare Transaktion (`SubmitAndActivateTx`: Submission direkt `approved` + Event `activated`/`auto_accept` + `is_active=true`, advisory-lock gegen Suspend-Race). Welcome-Mail (mit AVV-PDF) + Owner-FYI laufen best-effort nach dem Commit; die Owner-Benachrichtigung ist nur noch eine Info („gebucht & automatisch aktiviert"). Doppel-Buchungs- und Suspend-Schutz bleiben (eine suspendierte EEG kann nicht heimlich re-aktivieren). BackOffice-Approve bleibt als Reserve.
- **AVV-Gate (PROJ-118):** Die Mitgliederregistrierung kann nur noch scharf geschaltet werden, wenn die EEG eine freigegebene Plattform-Buchung hat (AVV-Nachweis) — der Settings-Toggle „Mitgliederregistrierung aktiv" ist sonst deaktiviert (mit Hinweis „erst Plattform buchen"), und das Aktivieren über die API antwortet mit `409 booking_required`. Das Gate-Prädikat prüft eine **freigegebene, nicht suspendierte** Buchung (nicht nur „Vertrag aktiv"). **DB-Migration `000091`:** neue Spalte `registration_entrypoint.activation_grandfathered` (Bestandsschutz für EEGs, die zum Migrations-Zeitpunkt aktiv waren, aber keine Buchung haben) + `is_active`-Default von `TRUE` auf `FALSE` (nur für neue Einträge; bestehende Werte unangetastet).

### Aktivierungs-Kosten-Transparenz für EEG-Admins (PROJ-111)

Der EEG-Admin sieht im **„Rechnungen"-Tab** jetzt eine Karte **„Aktivierungs-Kosten · laufendes Quartal"** über der Rechnungsliste: aktuelle Edition, Stückpreis je aktiviertem Mitglied (oder „kein Tarif hinterlegt"), Aufschlüsselung Standard/Pro, rohe und **voraussichtliche** Quartals-Summe, Trial-Hinweis („kostenlos – bis &lt;Datum&gt;") sowie ein dezenter „Vorschau"-Tag, solange nicht live abgerechnet wird. Read-only Projektion — **keine** Migration, kein Vendor-Call, keine Schreibpfade.

- **Single-Source:** Zahlen kommen serverseitig aus denselben Quellen wie die echte Abrechnung. Dafür wurde `PricingService.CalculateQuarter` in nebenwirkungsfreie Helfer zerlegt: `projectPeriod` (kein UPSERT) + ein idempotenter Upsert; read-only `resolveTrialAnchor` (ohne Audit-Write, der bleibt im Cron-Pfad); gemeinsame `computeTotals`; geteilte Quartals-Ableitung `CurrentQuarter(now)`. Cron-Verhalten bit-identisch (Pinning-Tests unverändert grün).
- **Pfad-unabhängig:** Gezählt wird auf `activated_at` × `edition_at_activation` — manuelle **und** Batch-Aktivierungen (PROJ-46) sind automatisch erfasst.
- **Auslieferung:** der bestehende, tenant-geprüfte `GET /api/admin/eeg/{rc}/invoices` liefert zusätzlich ein `currentQuarter`-Objekt (best-effort, Fehler → `null`). Owner-Billing-Sicht unverändert.

### Bugfixes

- **Datenweiterleitung: Spalte „Name" (+ „SEPA-Akzept-IP") im Excel-Editor wählbar.** Beide Felder existierten nur im Backend-Katalog (`internal/dataexport/excel/fields.go`), fehlten aber im hartkodierten Frontend-Katalog (`src/lib/data-export-fields.ts`), aus dem der Spalten-Editor seine Auswahl liest — daher waren sie für Admins nicht auswählbar (gleicher FE/BE-Drift wie zuvor bei `mandate_reference`/PROJ-99). Beide nachgezogen (`member_name` = Firmenname bei Orgs, sonst Vor- + Nachname; `sepa_mandate_accepted_ip` als sensibles Feld markiert) + Regressions-Test, der die früher gedrifteten Member-/Bank-Felder absichert.
- **Customer-Onboarding-Seiten im dunklen Admin-Theme.** Liste + Detail nutzten das helle `leaf/sun/slatey`-Brand-Palette und wuschen auf dem dunklen Admin-Shell aus; auf Semantic-Tokens + shadcn `Table/Badge/Card/Dialog` migriert (gleiche Behandlung wie Cockpit/Abrechnung).
- **Öffentliche AGB-Seite:** interner Kommentar (Owner-Cutover-Notiz) wurde vom Markdown-Renderer als sichtbarer Klartext ausgegeben → entfernt, Renderer mit `skipHtml` gehärtet. Gerichtsstand in § 11 von Wien auf **Linz** geändert.
- **Datenweiterleitung: „Name" als abgeleitetes Feld kenntlich gemacht.** Das Feld ist kein eigenes DB-Feld, sondern wird zur Export-Zeit zusammengesetzt (Firmenname bzw. Vor-/Nachname). Der Spalten-Editor markiert es jetzt mit „· automatisch" und zeigt beim Auswählen einen Erklär-Hinweis (`derived`/`hint`-Flag im Feldkatalog). Rein additiv, kein Einfluss auf bestehende Exporte.
- **Registrierungs-Toggle blieb nach „Plattform buchen" gesperrt.** Nach einer Buchung über die Settings-Karte aktualisierte sich nur die Karte selbst — die Settings-Seite las `canActivateRegistration` (AVV-Gate) nicht neu, sodass der Toggle „Mitgliederregistrierung aktiv" trotz vorliegender Buchung ausgegraut blieb (bis Reload). Fix: `onBooked`-Callback erhöht `applyEpoch` → `getEEGSettings` lädt neu. Backend-Gate war korrekt.
- **„Vertrag & Onboarding-Status"-Karte kompakter.** Die ausführliche, große Karte (redundante EEG-Name/Kontakt-Zeilen) ist jetzt eine dezente einzeilige Status-Zeile mit getöntem Chip + AGB/AVV-Links + AVV-PDF-Button, auf Semantic-Tokens (passt sich dem dunklen Admin-Theme an).
- **AVV-Akzept-PDF passt auf eine Seite.** Der Footer wurde manuell via `SetY(-15)`+`CellFormat` platziert und löste — weil das unter dem AutoPageBreak-Trigger liegt — einen Seitenumbruch auf eine zweite, sonst leere Seite aus. Auf `SetFooterFunc` umgestellt + Regressions-Test (1 Seite auch bei voller Stammdaten-Variante).
- **Plattform-Buchungen-Detailseite zeigte überall `undefined` / `Invalid Date`.** Das Owner-BackOffice-Detail gibt `Submission`/`EntrypointStammdaten`/`ContractStatus` direkt aus, aber diese Structs hatten **keine** json-Tags → Go marshalte PascalCase (`RCNumber`, `AGBVersion`, …), das Frontend liest camelCase. camelCase-Tags ergänzt + Regressions-Test; der AVV-PDF-Blob wird jetzt zusätzlich mit `json:"-"` aus der Detail-Antwort ausgeschlossen (eigener Download-Endpoint). Die Liste war nie betroffen (eigenes DTO).
- **Plattform-Willkommens-Mail: obsoleter „Login wird eingerichtet"-Schritt entfernt.** Die Mail an die EEG (nach Buchung/Aktivierung) beschrieb, dass der Plattform-Betreiber sich zur Einrichtung eines Admin-Logins meldet — das stammt aus der Public-Form-Ära. Die EEG bucht heute aus den Admin-Einstellungen heraus, ist also bereits per Keycloak eingeloggt. Schritt entfernt, Konfigurations-Hinweis auf „mit Ihrem bestehenden Login" umformuliert; dieselbe obsolete Zeile auch aus der Owner-FYI-Mail entfernt.
- **Plattform-Buchung blockiert ohne synchronisierte EEG-Stammdaten.** Buchte eine EEG, bevor ihre Stammdaten aus eegFaktura synchronisiert waren, hatte die generierte **AVV-Akzept-PDF einen leeren Auftraggeber** (kein Vereinsname/Anschrift/Kontakt) — ein ungültiger AVV. Server-Guard (`stammdatenCompleteForAVV`) in `Submit` bricht die Buchung mit klarer Meldung (`stammdaten_not_synced`) ab, bis Vereinsname, Anschrift und Kontakt-E-Mail vorliegen; die Buchungs-Karte deaktiviert den „Plattform buchen"-Button vorab mit Hinweis „erst aus eegFaktura aktualisieren". (Tester-Befund 2026-06-20.)
- **Mehrere EEG-Kontakt-Adressen werden korrekt zugestellt.** Enthält die aus eegFaktura gesyncte Kontakt-E-Mail mehrere Adressen (`;`- oder `,`-getrennt, z. B. `a@b.de;c@d.com`), wurde der ganze String als **eine** Adresse an den Mailer gegeben — go-mail lehnt das ab, die Mail wurde **nicht versendet** (bei der Hart-Fail-Beitrittsbestätigung-an-EEG sogar mit Rollback des Aktivierungs-Übergangs). Zentral im Mailer (`splitRecipients`) behoben: To adressiert jetzt **alle** Adressen, Reply-To die erste. Wirkt für **alle** Mail-Pfade. (Tester-Befund 2026-06-20.)

### Dokumentation

- **Benutzerhandbuch (`docs/user-guide/`) durchgesehen und aktualisiert** gegen den aktuellen Code: Plattform-Buchung/Auto-Akzept + AVV-Gate für die Registrierung (06), Rücksetz-Aktionen `Aktivierung zurücksetzen`/`Auf Prüfung zurücksetzen` (05 + index, vorher als „nicht resetbar" beschrieben), Beitrittsbestätigung-an-EEG-Mailweg (07), korrekte Formular-Reihenfolge + Feldlabel `Kontowortlaut` + Ansprechperson/Rechnungs-E-Mail/Netzbetreiber-Subfelder (02).

## 2026-06-18

### Datenweiterleitung: Haushalts-/Verbrauchs-Felder im Export (PROJ-113)

Tester-Befund: E-Auto + Wärmepumpe fehlten in der Datenweiterleitung. Die ganze Haushalts-Gruppe war nicht im Export-Feld-Katalog. Ergänzt (Kategorie „Haushalt", Backend `AvailableFields` + Frontend `EXCEL_FIELD_CATALOG`): `persons_in_household`, `heat_pump`, `electric_vehicle`, `electric_vehicle_count`, `electric_vehicle_annual_km`, `electric_hot_water`. NULL-Werte → leere Zelle (deref-Helper gegen typed-nil-Pointer-Falle, kein „<nil>"/„0"). Keine DB-Migration. Gleiche Klasse wie PROJ-99.

### Beitrittsbestätigung an die EEG statt ans Mitglied (PROJ-114)

Tester-Wunsch des Vorstands: die Beitrittsbestätigung selbst ans Mitglied schicken (mit persönlicher Grußnachricht). Neuer per-EEG-Toggle `joining_confirmation_to_eeg` (Migration 000090, `BOOLEAN NOT NULL DEFAULT FALSE`). Wenn aktiv, geht beim `→ activated`-Übergang **eine** Forward-Mail mit dem Beitrittsbestätigungs-PDF + „bitte weiterleiten"-Vorspann an die EEG-Kontakt-E-Mail (Reply-To = Mitglied); das Mitglied bekommt **nichts**, die bisherige separate EEG-Kopie entfällt. Toggle aus (Default) → Bestand (Member-Mail + EEG-Kopie). Eigenes Template `application_activated_eeg_forward.html` mit `pdfFailed`-Branch. D2-Validierung: Toggle nur aktivierbar, wenn synchronisierte `contact_email` vorhanden (400 sonst), Frontend sperrt den Schalter zusätzlich; Sendezeit-Fallback ans Mitglied + Warn-Log falls `contact_email` doch leer (Defense-in-Depth). Full-Chain inkl. Config-Export/-Import (Pointer-Muster). Unabhängig vom PROJ-76-Vorstands-Workflow (anderes Dokument). Mail-Routing-Test (3 Pfade) + Configexport-Roundtrip grün.

## 2026-06-14

### Datenweiterleitung: Export-Granularität „eine Zeile pro Zählpunkt" (PROJ-112)

Der Excel/CSV-Export der Datenweiterleitung kennt jetzt pro Config einen `rowMode`:

- **`member`** (Default/Bestand): eine Zeile pro Mitglied. Zählpunkt-Felder zeigen alle Werte eines Mitglieds pipe-getrennt in einer Zelle.
- **`metering_point`**: eine Zeile pro Zählpunkt, Mitgliedsdaten je Zeile wiederholt; jedes Zählpunkt-Feld ein Einzelwert. Mitglied ohne Zählpunkt → eine Zeile mit leeren Zählpunkt-Spalten.

21 Zählpunkt-Felder neu als Spalten wählbar (Verbrauch, PV-Leistung, Speicher, Richtung, Faktor, abweichende Adresse, Erzeugungsform, Wechselrichter …). Implementierung als ein Renderer-Pfad via Flatten (`exportRow`), getrennter Zählpunkt-Feld-Katalog (`Extract func(MeteringPoint)`), Modus-Sichtbarkeit (Aggregate + Zählpunkt-Liste nur im member-Modus), Sortierung nach Mitgliedsnummer (ohne Nummer ans Ende → Name; im Zählpunkt-Modus nach Zählpunkt-Nummer). Klonbare Standardvorlage „Zählpunkt-Export". Keine DB-Migration, kein neues Paket. Frontend-Config-Editor mit Modus-Auswahl + modusabhängigem Picker + Auto-Drop ungültiger Spalten beim Modus-Wechsel. Beifang: fehlende PROJ-99-Felder (Mandatsreferenz + 4 Aggregate) im Frontend-Picker nachgezogen.

**Achtung Bestand-Änderung:** Das Trennzeichen für Mehrfach-Werte in einer Zelle (bisher Zählpunkt-Liste) wechselt von `", "` auf `" | "` — gilt auch für bestehende Mitglieds-Modus-Configs.

### Tester-Fixes

- **Config-Import schreibt `sepa_optional_member_types` nie als NULL (PROJ-61-Fix):** Der Komplett-Bundle-Import zwischen EEGs scheiterte mit 500 (NOT-NULL-Verletzung), wenn die Quell-EEG keine SEPA-Wahl-Mitgliedstypen hatte. Sanitizer liefert jetzt immer ein non-nil Slice (`'{}'`). Plus klare Frontend-Meldung bei leeren/kaputten Import-Dateien.
- **Brand-Theme: `muted-foreground` robust ableiten (PROJ-103-Fix):** Bei hellen Custom-Themes mit dunkler Textfarbe kippte die abgeleitete Hilfstext-Farbe nach Schwarz. Neue Formel mischt 35 % Richtung Hintergrund statt stur −30 % Helligkeit (TS + Go, gemeinsamer Test-Vektor).

## 2026-06-13

### God-File-Refactor `internal/http/admin.go` komplett (PROJ-107)

Dritte und schwerste der drei God-Files aus Phase 2 ist in vier Sub-Wellen komplett refactored. **admin.go: 3316 → 281 Zeilen (−92 %)**. 18 neue fokussierte Domain-Files unter `internal/http/` + `tenant.go`-Konsolidierung.

- **107a (Solo-Cluster)**: `admin_external_keys.go` (PROJ-13 API-Key-Mgmt), `admin_legal_documents.go` (Legal-Docs CRUD + Reorder), `admin_attachments.go` (Excel + Beitrittsbestätigungs-PDF + Beitrittserklärungs-PDF Downloads), `admin_members.go` (PROJ-27 Next-Member-Number-Sync). Plus `tenant.go` (29 Zeilen) Single-Source-Helper für `containsRC` mit Doku-Header zur nil-Slice-Falle (Memory `feedback_tenant_filter_nil_vs_empty`) + `tenant_test.go` mit 8 Test-Vektoren inkl. nil-Slice-Bypass-Sicherung.
- **107b (Settings-Cluster)**: 5 Files für die 11 EEG-Settings-Handler — `admin_settings_field_config.go` (PROJ-8/15/68), `admin_settings_intro.go` (PROJ-11 mit bluemonday-Sanitize), `admin_settings_view_mode.go` (PROJ-67 Standard/Advanced), `admin_settings_core_sync.go` (PROJ-32/33 Compare + Sync + GetEEGLogo + buildEEGSettingsComparison-Helper), `admin_settings_eeg.go` (390 Zeilen Get/SaveEEGSettings mit allen Cross-Field-Validatoren für PROJ-37 Genossenschaftsanteile, PROJ-80 SEPA-CORE-Audit-Coupling, PROJ-81 SEPA-Wahl-Whitelist, PROJ-103 Brand-Theme-Validator).
- **107c (Applications-Cluster)**: 6 Files für die 18 Application-Handler inkl. hochsensible Recovery-Pfade — `admin_applications.go` (Core-CRUD mit DSGVO pii-read-Audit-Log), `admin_applications_bulk_delete.go` (PROJ-25 Bulk + Delete mit expliziter Superuser-vs-Tenant-Admin-Logic), `admin_applications_email.go` (PROJ-31 Resend-Confirmation), `admin_applications_import.go` (PROJ-46 ImportApplication + CheckActivation + dispatchActivationMail für PROJ-76 Auto-vs-Vorstand + PROJ-27 ListTariffs), `admin_applications_reassign.go` (PROJ-40 mit Source+Target-Doppel-Tenant-Check), `admin_applications_recovery.go` (PROJ-30/-34/-46/-53/-100 Reset-Pfade).
- **107d (Cleanup + Slimming)**: `admin_reconciliation.go` (PROJ-69/70 mit PII-Hardening 300-Char-Truncation), `admin_entrypoints.go` (PROJ-101 mit explizitem nil-vs-empty-Slice-Mapping gegen horizontal-privilege-escalation), `admin_helpers.go` (parseID + writeJSON + writeError + writeValidationError + handleServiceError + intQueryParam + isKnownStatus + validationMessage).

`admin.go` (281 Zeilen) ist jetzt purer Constructor-Hub mit Cross-Cutting: `AdminHandler`-Struct + Constructor, `eegMasterDataCache` mit TTL (PROJ-32), `enforceCustomerContractByID`/`enforceCustomerContract` (PROJ-71 Soft-Suspend), `parseRCAndCheck`/`checkTenantAccess` (Auth-Helpers), `coreBearerToken` (Bearer-Extraktion), die Setter für Reconciliation-Service und Core-Auth-Mode.

`/security-review` 2026-06-13 **APPROVED** mit 0 Findings: Verifikations-Matrix bestätigt 48/48 Public-Handler in 17 Files behalten ihren Tenant-Iso-Anker (89 Anker total), Routing-Wiring (52 `cmd/server/main.go`-Bindings) unverändert, PII-Hardening + DSGVO-Audit-Logs + bluemonday-Sanitize + Status-Whitelist + Input-Validation alle unverändert nach File-Split. Keine Doppel-Method-Definitionen, keine neuen Public-Exports. `go build`, `go test ./...`, `govulncheck` (0 callable), `gosec -severity medium ./internal/http/...` (0 Issues, 38 Files / 7849 LOC) alle clean.

Damit ist Phase 2 (God-Files-Refactor) inhaltlich abgeschlossen: PROJ-105 (api.ts) + PROJ-106 (registration-form.tsx) + PROJ-107 (admin.go). Drei God-Files mit Reduktionen von −97,8 % / −78 % / −92 %.

### God-File-Refactor `src/components/registration-form.tsx` (PROJ-106)

Zweite der drei God-Files aus Phase 2 ist refactored. **registration-form.tsx: 2080 → 456 Zeilen (−78 %)**. AC-2 (Root <500 Zeilen) erfüllt.

Welle 2A — Logic-Module unter `src/lib/registration-form/`:
- `schema.ts` (344 Zeilen) — Zod-Schemas (`meteringPointSchema` mit PROJ-39 abweichende-Adresse-Validierung + PROJ-49 Energie-Felder pro Zählpunkt + PROJ-45 generationType + `baseSchema` für alle App-Level-Felder) + `RegistrationFormValues`-Type + `buildFormSchema`-Cross-Field-Validator (PROJ-37/56/57/58/80/81 alle erhalten).
- `defaults.ts` (54 Zeilen) — pure `buildDefaultValues(config)`-Function.
- `payload.ts` (99 Zeilen) — pure `buildCreatePayload(values, config, fieldState, turnstileToken)`-Function für den `POST /api/public/applications`-Body.
- `options.ts` (18 Zeilen) — `MEMBER_TYPE_OPTIONS` + `PRIVACY_VERSION` + `TURNSTILE_SITE_KEY`.

Welle 2B — sieben Card-Sektion-Komponenten unter `src/components/registration-form/`, alle via `useFormContext()` aus dem Parent-`<Form>`-Provider (keine Prop-Drilling-Schicht für `form.control`):
- `member-type-section.tsx` (143 Zeilen) — Mitgliedstyp-Auswahl mit Info-Popover-Erklärung.
- `member-data-section.tsx` (409 Zeilen) — Persönliche- vs. Organisations-Daten mit PROJ-63 USt-Pflicht-Toggle + PROJ-57 Ansprechperson + Email/Telefon.
- `address-section.tsx` (92 Zeilen) — Rechnungsadresse.
- `cooperative-shares-section.tsx` (98 Zeilen) — PROJ-37 Genossenschaftsanteile mit Gesamtbetrags-Anzeige.
- `bank-section.tsx` (231 Zeilen) — IBAN + Kontowortlaut + SEPA-Einwilligungs-Checkbox (PROJ-75/80/81) + PROJ-58 Abweichende-Rechnungs-E-Mail.
- `extra-fields-section.tsx` (240 Zeilen) — konfigurierbare Felder (Beitrittsdatum, PV, E-Auto mit PROJ-42 EV-Details, Wärmepumpe, Warmwasser) + parseBoolSelect/boolSelectValue-Helper.
- `consent-section.tsx` (257 Zeilen) — Datenschutz + Pflicht-Dokumente + PROJ-44 Netzbetreiber-Vollmacht + PROJ-56 Netzbetreiber-Info-Felder + Info-Dokumente.

Keine Verhaltens-Änderung — 1:1 visuell + funktional. Tests grün: `tsc --noEmit` clean, 238/238 Vitest grün, Production-`NEXT_PUBLIC_TEST_AUTH_MODE= npm run build` clean.

Welle 1C schließt den api.ts-Refactor ab: die drei größten verbleibenden Blöcke wurden in dedizierte Module extrahiert. **api.ts: 1295 → 53 Zeilen (von ursprünglich 2442 → −97,8 % gesamt)**. AC-2 (api.ts <50 Zeilen) damit voll erfüllt (53 Zeilen mit Header-Kommentar).

- `_form-types.ts` (376 Zeilen) — Public-Registration-Form-Types: FieldState, FieldConfig, AdminFieldConfig, ConfigurableField (mit CONFIGURABLE_FIELDS-Konstante), VisibilityTag, MemberType, MeteringPointRequest, CreateApplicationRequest, RegistrationConfig, ApplicationResponse, SubmitResponse, LegalDocumentItem, ConsentInput, DocumentConsentView + `resolveFieldState`-Helper + NETWORK_OPERATOR_AUTH_TEXT + GENERATION_TYPES. Keine Network-Calls.
- `_admin-types.ts` (352 Zeilen) — Admin-API-Types: ApplicationStatus, ApplicationListItem, ApplicationListResponse, MeteringPointDetail, StatusLogEntry, AdminApplicationDetail, EEGSettings-Types, Recovery-Payloads (MarkImportedManuallyRequest, ClearImportLockRequest, MarkActivatedRequest), AdminUpdateApplicationRequest, AdminUpdateResponse, ChangeStatusRequest/Response, SortColumn/SortOrder, ListApplicationsParams. Plus die drei kleinen Recovery-Funktionen (markImportedManually, clearImportLock, markActivated) die direkt zu den Types gehören.
- `applications.ts` (566 Zeilen) — Admin-Application-Funktionen: listApplications, getApplicationDetail, listRegistrationEntrypoints (PROJ-101), updateApplication, setAdminNote, changeApplicationStatus, importApplication, checkActivations (PROJ-46), fetchNextMemberNumber, fetchTariffs (PROJ-27), resetImportApplication (PROJ-30), resetActivationApplication + resetToReviewApplication (PROJ-100), syncEntrypoints, reassignApplicationToEEG (PROJ-40), resendMemberConfirmation, deleteApplication, deleteDraftApplications, getFieldConfig + saveFieldConfig, EEGSettings + ActivationMode + EEGSettingsSavePayload, confirmEmail + resendEmailConfirmation (PROJ-31), getEEGSettings + saveEEGSettings, getSettingsViewMode + saveSettingsViewMode (PROJ-67).

`src/lib/api.ts` ist jetzt reines Barrel-Re-Export-Modul (53 Zeilen, inkl. Header-Kommentar) und re-exportiert insgesamt 15 Domain-Module: `_internal`, `_form-types`, `_admin-types`, `public`, `applications`, `attachments`, `settings`, `reconciliation`, `resync`, `legal-docs`, `bulk`, `billing`, `cockpit`, `data-export`, `configexport`. Backwards-Compat voll erhalten — alle Aufrufer-Imports aus `@/lib/api` unverändert valid.

`tsc --noEmit` clean, 238/238 Vitest grün, Production-`npm run build` clean.

Damit ist PROJ-105 (api.ts-Split, erste der drei God-Files aus Phase 2) komplett abgeschlossen. Verbleibend in Phase 2: PROJ-106 (registration-form.tsx, 2080 Zeilen) und PROJ-107 (admin.go, 3316 Zeilen).

### God-File-Refactor `src/lib/api.ts` Welle 1B (PROJ-105)

Direkt im Anschluss an Welle 1A wurden 6 weitere End-of-File-Domänen aus dem Bestand-`src/lib/api.ts` extrahiert:

- `reconciliation.ts` — PROJ-69 Reconciliation-Backstop, ~35 Zeilen.
- `resync.ts` — PROJ-70 Stammdaten-Resync + SEPA-Mandate-Resend, ~45 Zeilen.
- `settings.ts` — PROJ-32 EEG-Master-Data-Sync + `fetchEEGLogoBlob` + Intro-Text + PROJ-13 API-Key CRUD, ~105 Zeilen.
- `attachments.ts` — Excel-Export + Approval-PDF + PROJ-76 Joining-Declaration-PDF, ~60 Zeilen.
- `legal-docs.ts` — Legal-Documents CRUD + Reorder, ~50 Zeilen.
- `bulk.ts` — PROJ-25 Bulk-Actions, ~30 Zeilen.

`src/lib/api.ts` geht damit auf **1295 Zeilen (von 2442 in Welle 1A → −47 % gesamt)** und re-exportiert jetzt insgesamt 12 Domain-Module per Barrel. Backwards-Compat bleibt voll erhalten — alle Aufrufer-Imports aus `@/lib/api` sind unverändert valid. `tsc --noEmit` clean, 238/238 Vitest grün, Production-`npm run build` clean.

Verbleibend in `src/lib/api.ts`: Public-Form-Response-Shapes (Lines 27-407), Admin-Application-Types (Lines 408-737), Admin-Application-Functions (CRUD/Status/Field-Config/Settings-CRUD/Recovery/Reset/Rollback/Reassign/Activation-Check/Tariffs/View-Mode, Lines 738-1289). Diese Welle 1C (PROJ-105c) wird komplexer wegen Cross-Deps zu Public-Form-Types — eigene Spec mit grilling-Pflicht.

### God-File-Refactor `src/lib/api.ts` Welle 1A (PROJ-105)

Phase 2 des vor-Prod-Refactors gestartet. Erste Welle extrahiert die fünf sauberen End-of-File-Domänen aus dem monolithischen `src/lib/api.ts` (2442 Zeilen, 178 Exports) in dedizierte Module unter `src/lib/api/`:

- `_internal.ts` — Shared HTTP-/Auth-Helpers (API_URL, adminAuthHeaders, ApiError, ApiResponseError, request, adminRequest, 401-Cooldown-Logic).
- `public.ts` — Public-Registration-3-Functions ohne Auth.
- `billing.ts` — Plattform-Abrechnung (PROJ-104): 9 Types + 12 Functions, ~252 Zeilen.
- `cockpit.ts` — Owner-Cockpit (PROJ-72): 2 Types + 2 Functions, ~50 Zeilen.
- `data-export.ts` — Datenweiterleitung (PROJ-60): 11 Types + 12 Functions + `triggerBrowserDownload`-Helper, ~250 Zeilen.
- `configexport.ts` — Konfigurations-Export/Import (PROJ-61): 13 Types + 3 Functions, ~205 Zeilen.

`src/lib/api.ts` schrumpft von **2442 → 1568 Zeilen (−874 / −36 %)** und re-exportiert alle Module per Barrel, sodass die ~120 Aufrufer-Files unverändert weiterlaufen. Kein API-Vertrags-Change, kein Aufrufer-Side-Change. `tsc --noEmit` clean, 238/238 Vitest grün, Production-`npm run build` clean.

Verbleibende Domänen in `src/lib/api.ts` (Admin-Applications, Settings, Recovery, Activation, Reconciliation, Resync, Stammdaten-Sync, Board-Approval, Legal-Documents, Bulk-Actions, Tariffs) sind komplexer verwoben und kommen in **PROJ-105b** (Welle 1B) als eigene Welle. AC-2 ("api.ts <50 Zeilen") wird mit Welle 1A nicht erfüllt — bewusst aufgeteilt um Big-Bang-Risiko zu vermeiden.

### Owner-Cockpit (PROJ-72)

Phase 1B der vor-Prod-Roadmap implementiert: Superuser-Übersicht aller EEGs unter `/admin/cockpit`. Neue Seite zeigt für jede EEG den Aktivitätsstand, Customer-Onboarding-State (PROJ-71), Anträge-Pipeline (offen vs. erledigt) und Direkt-Links zu Anträgen und Einstellungen. Default-Sortierung nach letzter Aktivität (`MAX(application.updated_at)`), alternativ nach offenen Anträgen oder RC-alphabetisch. Volltextsuche RC/Name läuft clientseitig.

Zwei-Pfade-Auth: Bestand-Superuser-Role und neue Email-Allowlist `COCKPIT_ALLOWED_EMAILS` (Owner-Direktive 2026-06-06 — Keycloak-Realm-Roles können nicht jederzeit angepasst werden). Allowlist gilt ausschließlich für den Cockpit-Endpoint; andere Owner-only-Endpoints (Customer-Onboarding-Approve, Owner-BackOffice) bleiben strikt an `IsSuperuser()`. Vergleich case-insensitive, getrimmt, leere Allowlist heißt Bestand-Verhalten (nur Superuser).

Aggregations-Query als Single-Roundtrip mit zwei CTEs: `DISTINCT ON` für den jüngsten Customer-Onboarding-Status pro RC + `COUNT FILTER` für offen-/erledigt-Counter pro Anwendungs-Status. Status-Klassifizierung gemäß Spec + PROJ-91-Update (kein `awaiting_bank_confirmation` mehr). Performance-Anforderung <300 ms p95 bei 500 EEGs + 5000 Anträgen.

Frontend nutzt shadcn-Table + shadcn-Select + shadcn-Badge, kein Placeholder auf der Suche (Memory `feedback_no_placeholders`). Nav-Link wird per Probe-Endpoint `/api/admin/owner-cockpit/me` conditional gerendert — Tenant-Admins ohne Berechtigung sehen den Link nicht.

15 neue Backend-Tests verifizieren die Sicherheits-Matrix (Superuser-immer-allowed, Email-Match mit Trim+Case, leere Email/Allowlist) und die Allowlist-Normalisierung (CSV-Parser mit Whitespace, Trailing-Komma, leeren Segmenten). 238/238 Frontend-Tests grün, `tsc --noEmit` clean, `govulncheck` und `gosec -severity medium` 0 Issues.

### PROJ-108b FreeFinance-Welle-5b Folge-Wellen (Phase F + G + K)

Direkt nach PROJ-108-Deploy implementiert. PROJ-108 hatte die FreeFinance-API-Inkompatibilitäten gefixt und OIDC eingeführt; die Idempotenz- und Operational-Visibility-Phasen waren deferred und kommen jetzt:

- **Phase F — Pre-Lookup-Pattern:** `scheduler.processEEG` macht jetzt vor jedem Vendor-Pfad einen DB-Lookup via `invoiceRepo.ListByPeriod(period.ID)`. Wenn die Periode schon eine non-credit-note Invoice hat, wird mit Audit-Outcome `skip_already_processed` und neuem `QuarterlyResult.SkippedAlreadyProcessed`-Counter übersprungen. Schützt gegen Doppel-Rechnung bei Cron-Re-Run (Pod-Restart, Manual-Trigger parallel) auch ohne den von FreeFinance ignorierten `Idempotency-Key`-Header. Crash-Window zwischen FreeFinance-POST und unserem DB-Insert bleibt offen und wird in PROJ-108c durch einen Reconciliation-Job geschlossen.

- **Phase K — Cron-Result-Audit + Owner-Alert-Mail:** Drei neue Audit-Kinds (`cron_completed`, `billing_giveup`, `billing_retry_attempt`) mit Whitelist-Drift-Schutz-Test. `RunQuarterly` schreibt am Ende immer einen `cron_completed`-Audit-Eintrag mit kompletter Lauf-Statistik (processed/sent/preview/draft/skipped_trial/skipped_no_active/skipped_carryover/skipped_already_processed/errors). Wenn `Errors > 0` triggert der Scheduler eine async Owner-Mail via neuem `billingCronAlertAdapter` (Pattern identisch zum Bestand-`billingChargebackAdapter`). Neues HTML-Template `billing_cron_alert.html` enthält Direktlink zum `/admin/billing` Audit-Log, damit der Owner pro errored EEG den konkreten Fehlergrund nachschauen kann.

- **Phase G — Pre-Flight-Skeleton:** `PreFlightResult` um `FreefinanceMandantRefsValid bool` erweitert. V1 setzt den Wert pauschal auf `true` (optimistisch — der Helm-Guard erzwingt `freefinanceLayoutSetupId` wenn `globalLiveMode=true`). Das eigentliche Pingen von FreeFinance (`GET /clients/{id}/inv/layout_setups/{id}`) mit 5min-TTL-Cache ist als TODO im Code dokumentiert und kommt in PROJ-108c, sobald der Owner mit dem frisch zurückgesetzten Mandanten Live-Tests fahren kann. UI-Wiring im `/admin/billing`-Frontend ist eigene Folge-Welle.

- **Deferred zu PROJ-108c:** TX1→HTTP→TX2-Refactor des Vendor-Pfads (Reconciliation-Job statt nur DB-Pre-Lookup), Daily-Sync-`import_failed`-Retry-Pass mit 7-Versuche-Counter via `AuditKindBillingRetryAttempt`, Real-Ping in PreFlight, UI-Wiring für die neuen Felder.

Tests grün (Mail-Render + Audit-Kind-Whitelist + Bestand-Suite); `govulncheck` 0 Issues, `gosec -severity medium` 0 Issues. Default `BILLING_GLOBAL_LIVE_MODE=false` bleibt — Tester-Phase ungetriggert.

### FreeFinance-Client-Rewrite (PROJ-108, Welle-5b nach AC-27b-Live-Befunden)

Welle 2 von PROJ-104 hatte den FreeFinance-Client gegen Web-Doku-Annahmen mit camelCase-DTOs gebaut. Die AC-27b-Live-Verifikation im FreeFinance-Trial-Mandanten hat 7 substanzielle Inkompatibilitäten + 1 Hauptbefund (`Idempotency-Key` wird ignoriert) offengelegt. PROJ-108 baut `internal/freefinance/` komplett gegen die echte API neu:

- **snake_case-DTOs** durchgängig: neue `CustomerCreationDtoV2`, `InvoiceCreationDtoV2`, `InvoiceLineCreationDtoV2`, `TaxSetDtoV2`, `BusinessDocumentFinalizationDtoV2`, `CreditMemoCreationDtoV2`. Customer-Felder völlig anders strukturiert (`customer_number`, `company_name`, `street_name`+`street_number` getrennt, `zip_code`, `tax_number`, `ignore_in_bsa` Pflicht-Bool).
- **Modul-Präfixe in Pfaden**: `POST /clients/{id}/mas/customers` (statt `/customers`), `POST /clients/{id}/inv/credit_memos` (eigener Endpoint statt Negativ-Invoice).
- **OIDC Client-Credentials-Flow** (`auth.go` neu) ersetzt das statische Bearer-Token. Realm-Discovery via `GET /auth/issuer` 1× pro Pod-Lifetime, Token-TTL 299s, Auto-Refresh bei <60s remaining, singleflight gegen concurrent Token-Calls, atomic.Value-Cache. `Invalidate()`-Methode für 401-Retry. `ErrAuthEndpointUnavailable` für Hard-Fail bei Discovery/Token-Endpoint-Down.
- **Tax-Klassen + Account via Helm-Config-UUIDs**: 3 neue Pflicht-Helm-Vars (`freefinanceTaxClassEntryId` für ESTD_020 20% USt, `freefinanceRevenueAccountId` für Konto 4000, `freefinanceLayoutSetupId` für Default-Layout) + 2 optionale (`freefinancePaymentTermId`, `freefinanceSequenceGroupId`). Helm-Guards blockieren `globalLiveMode=true` ohne diese UUIDs.
- **Single-Shot Invoice-Finalize**: `finalize:true` Top-Level-Flag + `layout_setup`-UUID im Create-Body spart Roundtrip. `FinalizeInvoice` als Fallback-Pfad behalten.
- **GoBD-Klartext-Verkettung** in `text_top` der Credit-Memos: "Gutschrift zu Rechnung NR vom DATUM". FF-internes Reference-Field als OpenAPI-TODO.
- **Helm-Kalt-Rename**: `secrets.freefinanceApiKey` → `secrets.freefinanceClientSecret`, Env-Var `FREEFINANCE_API_KEY` → `FREEFINANCE_CLIENT_SECRET`. Owner muss beim ersten Helm-Upgrade nach diesem Deploy den neuen Schlüssel verwenden (alter Wert wird nicht mehr gelesen).
- **Idempotency-Key-Header** bleibt im Code-Pfad (kostenlose Defensive), aber Spec-Entscheidung #12 aus PROJ-104 revidiert: DB-`UNIQUE(rc, year, quarter)` auf `billing_period` ist die **alleinige** Idempotenz-Linie.

Phase F (Scheduler-DB-Pre-Lookup-Pattern TX1→HTTP→TX2-Refactor), G (Pre-Flight-Mandant-Refs-Cache), K (Cron-Alert-Mail bei errored>0) sind **PROJ-108b** deferred. Bestand-Scheduler funktioniert mit neuem Client unverändert; DB-UNIQUE schützt schon heute gegen Doppel-Insert.

11 Grilling-Entscheidungen G1-G15 festgenagelt: singleflight + atomic.Value für Token-Cache, Realm-Discovery einmalig persistent, Pattern A TX-Boundary, Crash-Window via Cron-Result-Audit + Owner-Mail, Helm-Config-V1 für Mandant-UUIDs, Kalt-Rename ohne Aliasing, OpenAPI-Pre-Code-Step für unbekannte Field-Namen, Single-Shot Finalize, Mock-Tests in CI + Owner-Manual-Live-Smoke pre-Cutover, In-Memory TTL-Cache 5min pro RC, Daily-Sync `import_failed`-Retry, Standard-System-Trust-Store, K8s default SIGTERM-Handling.

Tests: 5 neue im freefinance-Paket inkl. singleflight-Concurrent-Test + 401-Retry mit multiplexem httptest-Server, plus 8 TokenSource-Tests (Discovery-Caching, TTL-Refresh, singleflight, Issuer/Token-Endpoint-Down → `ErrAuthEndpointUnavailable`, Invalidate). `go build ./...`, `go test ./...`, `govulncheck`, `gosec -severity medium` alle clean. Helm-Template-Tests verifiziert: Preview-OK, Live ohne Pflicht-Felder → Guard-Fail, Live komplett konfiguriert → OK.

Default `BILLING_GLOBAL_LIVE_MODE=false` bleibt — Tester-Phase ungetriggert. Vor Owner-Live-Cutover offen: Mandant-Reset-Bestätigung durch FF-Support, neuer Tech-User, 5 UUIDs aus FF-UI ermitteln + in Helm-Config eintragen, OpenAPI-Verifikation für `MarkAsPaid`-Pfad + `CreditMemoCreationDtoV2.OriginalInvoice`-Field-Name (inline TODOs im Code).

### Security-Fix-Welle PROJ-104 (vor Deploy)

Fünf Findings aus dem dedizierten Security-Review für die Plattform-Abrechnung inline gefixt: XFF-Trust-Gate im Mollie-Webhook (Bestand-Helper `isTrustedProxy` jetzt korrekt verdrahtet — XFF/X-Real-IP wird nur honoriert, wenn der Peer aus einem trusted-proxy-CIDR kommt; bei XFF wird die LETZTE Entry verwendet, nicht die erste); Nil-Payment-Pfad in `ProcessWebhookPayment` (Mollie-NotFound-Webhooks gehen nicht mehr in `applyMollieStatus`, sondern werden direkt als `unknown_payment_webhook` ge-auditet); Credit-Note-Audit-RC-Lookup über neue `BillingPeriodRepository.GetByID` statt Placeholder; Helm-Required-Guard für `mollieAllowedIPs` (Helm-Install fehlt jetzt, wenn `mollieWebhookUrl` gesetzt aber Allowlist leer ist); `MaxBodySize(64 KiB)` um die Webhook-Route. Spec-Verdikt: **BLOCKED → APPROVED**.

### CI-Workflow-Fix

Safety-Check `NEXT_PUBLIC_TEST_AUTH_MODE must not appear in release artifacts` ignoriert YAML-Kommentar-Zeilen (`#`-prefix) jetzt korrekt — Bestand-False-Positive seit 07bac8c.

### Deployment-Vorbereitung God-File-Refactor (Phase 2)

Drei Skeleton-Specs angelegt für PROJ-105 (`src/lib/api.ts` Split), PROJ-106 (`registration-form.tsx` Split), PROJ-107 (`internal/http/admin.go` Split in 3-4 Sub-Wellen mit eigenem Security-Review pro Welle).

## 2026-06-12

### Plattform-Abrechnung (PROJ-104, Wellen 1–5)

**Daten-Modell (Welle 1):** 4 neue Tabellen (`pricing_plan`, `billing_period`, `billing_invoice`, `billing_audit_log`) + 6 Spalten-Erweiterungen auf `registration_entrypoint` + 1 Spalte auf `application`. `pricing_plan` mit harter EXCLUDE-Constraint via `btree_gist`; `billing_period` mit UNIQUE-Idempotenz; `billing_audit_log.payload` als 2. JSONB-Ausnahme. Bestand-Aktivierungen inline auf Edition `'standard'` gebackfillt. Migrations 000079–000087.

**Pricing-Service (Welle 1):** Quarter-Math, Edition-Snapshot-basierter Aktivierungs-Counter, 30-Tage-Trial mit virtuellem Grace-Anker für Bestand-EEGs, Mindestbetrag-Carryover (€10/Quartal). Service-Hooks setzen `edition_at_activation` + `trial_started_at` beim ersten `activated_at`.

**Vendor-Clients (Welle 2):** `internal/freefinance/` (Bearer-Auth, Idempotency-Key, 3-fach-Retry) + `internal/mollie/` (sequenceType=first/recurring, EUR 0,01-Helper) jeweils mit Live- und MockClient. `IsLive` als Effektiv-Check (Global ∧ Pro-EEG). Migration 000088 für Vendor-Customer-IDs.

**Scheduler + Webhook (Welle 3):** Quarterly-Cron, Daily-Status-Sync (Webhook-Backstop), Daily-Overdue-Check mit PROJ-71-Cool-Down-Integration via `ReasonPaymentFailed`. `POST /api/webhooks/mollie` mit IP-Allowlist + Defense-in-Depth Mollie-GET-Lookup. K8s-CronJobs `billing-quarterly` (`"0 4 1 1,4,7,10 *"` + 4h Deadline) und `billing-daily` (`"0 5 * * *"`).

**Backend-UI (Welle 4a):** 11 Owner-Endpoints `/api/admin/billing/*` (Pricing CRUD, EEG-Tabelle, Pre-Flight, Live-Toggle, Edition-Override, Manual-Trigger, Invoice-Liste, Gutschrift, Audit-Log). EEG-Admin Read-Only `GET /api/admin/eeg/{rc}/invoices`. Drei Owner-Mails (Mandate-Setup sync-hard-fail, Chargeback-Alert async, Credit-Note-Notification).

**Frontend (Welle 4b):** `/admin/billing` mit 4 Tabs, Pre-Flight-Dialog mit €0-Bestätigung, Gutschrift-Dialog mit 10-Zeichen-Pflicht-Grund, Edition-Switch-Dialog mit 6-Pro-Feature-Downgrade-Block. EEG-Settings-Tab „Rechnungen".

**Doku + AGB (Welle 5):** Domain-Model + API-Spec + Architecture erweitert; User-Guide-Sektion „Rechnungen" mit Trial-/Live-/Cool-Down-Erklärung; AGB-Datei mit Owner-Cutover-Reminder-Kommentar.

**Live-Bedingung (drei Faktoren):** echte Vendor-Calls fließen nur, wenn `cfg.Billing.GlobalLiveMode=true` UND `registration_entrypoint.billing_live=TRUE` UND `mollie_mandate_active=TRUE`. Sonst Preview-Modus mit Mock-Vendor-Calls — `billing_invoice.status='preview'` zeigt erwartete Rechnungen ohne Geld-Bewegung.

## 2026-06-11

### UX — Public-Header: EEG-Logo größer und rechts (PROJ-102-Folge)

Tester-Feedback 2026-06-11 spät: „das eeg logo beim anmeldeformular ist sehr klein und links aussen. es soll größer und rechts ein."

- `src/components/public-header.tsx`: Layout von `flex items-center gap-3`
  (Logo links, Schriftzug rechts) auf `flex items-center justify-between gap-3`
  (Schriftzug links, Logo rechts ausgerückt). Logo-Größe von `h-10 w-10`
  (40 × 40 Pixel) auf `h-16 w-16` (64 × 64). Fallback-Blitz-SVG bleibt
  links beim Schriftzug, weil er ohne Logo nur generische
  eegFaktura-Brand-Identität trägt.

### Feature — Theme-Vorlagen aus etablierten Design-Systemen (PROJ-103-Folge)

Auf Tester-Frage „gibt es offizielle Farb-Kombinationen die allgemein empfohlen werden?" wurden die selbst-konstruierten 12 Vorlagen durch zwei etablierte Design-Systeme ersetzt:

- **shadcn/ui** (https://ui.shadcn.com/themes) — 6 Source-Hues (Red, Orange, Yellow, Green, Blue, Violet) jeweils in Light + Dark Variante. Tailwind-700er-Tone als primary (Light) bzw. 400er-Tone (Dark). Card vs Background bewusst getrennt (`#fafafa` Light, `#171717` Dark), damit die Card-Schicht im Onboarding-Layout sichtbar bleibt — anders als das ursprünglich versuchte **Material Design 3 Baseline**, das mit Elevation/Schatten arbeitet und in unserem Render-Pfad zu flacher Layer-Trennung führte (Tester-Befund: „warum sind die material design vorlagen teilweise überhaupt nicht passend für das mitglieder formular"). Material 3 wurde ersatzlos entfernt.
- **IBM Carbon Design System** — 3 Brand-Hues (Blue=IBM-Brand, Teal, Magenta) jeweils Light + Dark. Carbon-Tokens via 60er-Tone (Light) bzw. 30/40er-Tone (Dark) auf Gray 100.

Plus die 4 bisherigen Dark-Mode-Klassiker (Teal/Leaf/Sun/Slatey) → 22 Vorlagen insgesamt.

**Drift-Wache:** Vitest-Test `brand-theme-templates.test.ts` jagt jede Vorlage durch `wcag-contrast` und failt bei jedem der drei Pflicht-Paare unter 4,5:1. 66 Test-Fälle (22 × 3). Künftige Vorlagen-Änderungen failen am CI, nicht am Tester (gelernt aus Stahlblau-Fall).

### Feature — Theme-Vorlagen-Listbox + Preset-Tab raus (PROJ-103-Folge)

Owner-Direktive 2026-06-11 spät (zwei Schritte):

1. Neuer `BRAND_THEME_TEMPLATES`-Konstante mit 16 Einträgen — 6 Energie-/Klima-Themen, 3 Corporate, 3 Modern, 4 Dark-Mode-Klassiker (1:1-HEX-Konvertierung der bestehenden `brand_preset`-HSL-Tripel). Alle Vorlagen auf WCAG-AA-Pflicht-Paare designed. Neue Listbox „Vorlage" im Custom-Editor lädt komplette 8-Farben + Schriftart in den Theme-State.
2. AdminBrandEditor rendert nur noch BrandCustomEditor (keine Tabs); Preset-Tab + BrandPresetPreviewCard entfallen. `brand_preset` + `brand_mode` bleiben als Render-Fallback bei NULL-Theme. Sobald der Admin etwas am Theme ändert, wird `brand_mode` automatisch auf `'custom'` geflippt. `onPresetChange`-Prop entfernt.

### Fix — Brand-Custom-Live-Vorschau zeigte keine Custom-Farben (PROJ-103)

`previewStyle`-Werte waren bereits als `hsl(...)`-Strings serialisiert, der `LivePreview`-Konsument wickelte sie aber nochmal in `hsl(${...})` ein → ergab `hsl(hsl(...))` = invalides CSS → Browser ignorierte es → Vorschau fiel auf Bestand-Theme-Farben zurück. Fix: direkter Zugriff auf den fertigen hsl-String via `lookup`-Cast statt doppeltem Wrap.

### Feature — Button „Werte aus Preset übernehmen" (PROJ-103-Folge)

Tester-Wunsch 2026-06-11 spät — schnellerer Einstieg ohne 8 leere Felder.
Outline-Button im Custom-Editor kopiert die 8 HEX-Werte des oben gewählten Presets in den Theme-State. Schriftart bleibt unangetastet. (Mit dem späteren Schritt „16 Theme-Vorlagen" wurde dieser Button durch die umfassendere Vorlagen-Listbox abgelöst — der Button-Code ist zusammen mit dem Preset-Tab entfernt worden.)

### Fix — NULL-brand_theme crash beim Settings-Load nach helm upgrade (PROJ-103)

Stack-Trace: `sql: Scan error on column index 36, name "brand_theme": unsupported Scan, storing driver.Value type <nil> into type *json.RawMessage`.

Wurzel: Migration 000077 hat `brand_theme JSONB NULL` ohne Default eingeführt; Bestand-EEGs haben damit NULL. Go's `database/sql` kann nicht direkt von SQL-NULL in `*json.RawMessage` scannen. Fix: `sql.NullString` als Scan-Zwischentyp + Konvertierung zu `json.RawMessage` nach erfolgreichem Scan.

### Feature — EEG-Kurzform in Stammdaten-Card sichtbar (PROJ-101-Folge)

Die PROJ-101-Kurzform tauchte bisher nur im Drift-Banner und in den drei Listboxen + Antragslisten-Spalte auf, nicht aber als sichtbare Read-Only-Zeile in der Stammdaten-Card. Backend-Response (`/api/admin/settings/eeg`) um `eegShortName` erweitert, Frontend-Type angepasst, neue SyncedField „EEG-Kurzform" zwischen „EEG-Name" und „Kontakt-E-Mail" eingefügt.

### Feature — EEG-Kurzform in Admin-UI-Auswahllisten + Antragsliste (PROJ-101)

**Was sich ändert:** Die drei EEG-Auswahllisten (Settings-Switcher, Antrags-Filter, Reassign-Dialog-Ziel) zeigen ab jetzt das Format `Kurzform • RC-Nummer` statt nur der Referenznummer. Die Antragslisten-Spalte „EEG" zeigt nur die Kurzform mit der RC-Nummer als Tooltip.

- **Schema:** Migration `000078_registration_entrypoint_short_name` führt `eeg_short_name TEXT NULL` ein. Default NULL — Bestand-EEGs zeigen reine RC-Nummer bis zum nächsten Sync.
- **Core-Sync:** `coreclient.EEGMasterData.Name *string` parst das Core-Feld `eeg.name` (eigenständige Kurzform — frühere Annahme „identisch mit rcNumber" war falsch; Code-Kommentar korrigiert). PROJ-32-Sync normalisiert Whitespace-only-Werte über `nilIfBlank` zu NULL. Drift-Banner vergleicht gegen normalisierte Form.
- **Endpoint:** `GET /api/admin/registration-entrypoints` liefert `{rcNumber, eegShortName?, eegName?}[]` — Tenant-Admin filter auf Session-Tenant, Superuser sieht alle. Sort per SQL `ORDER BY eeg_short_name NULLS LAST, rc_number`. Bewusst PII-frei (kein IBAN, kein CreditorID, keine Adresse).
- **Frontend:** Neuer `formatEegLabel`-Helper + `EegDirectoryProvider`-React-Context im AdminLayout — einmaliger Fetch beim Mount, In-Memory-Cache, stillschweigender Fallback auf reine RC-Darstellung bei Fetch-Fehler. Vier Konsumenten migriert: Settings-Switcher, Filter-Panel, Reassign-Dialog, Antragslisten-Spalte.
- **Out-of-Scope (Folge-PROJ wenn nachgefragt):** Excel-Export, Mail-Templates, Beitrittsbestätigungs-PDF. Die Langform (`eeg_name`) bleibt dort wie bisher. `last-used-rc`-Storage bleibt RC-basiert.

### Feature — Individuell anpassbare Brand-Farben (PROJ-103)

Aufbau auf PROJ-102: zusätzlich zum Preset-Switch gibt es jetzt einen Custom-Theme-Modus mit 8 frei wählbaren HEX-Farben, optional Schriftart, Live-Vorschau und WCAG-AA-Hard-Gate.

- **Schema:** Migration `000077_registration_entrypoint_brand_theme_and_mode` führt `brand_theme JSONB NULL` + `brand_mode TEXT NOT NULL DEFAULT 'preset' CHECK IN ('preset','custom')` ein. **Bewusste Ausnahme von der „No-JSON"-Regel** in CLAUDE.md + `.claude/rules/backend.md` für `brand_theme` — reine Präsentations-Konfiguration, nie für Joins/Filter/Reporting. Default `'preset'` bricht kein Bestand-Verhalten.
- **Validator** (`internal/shared/brand_theme.go`): strikt-bei-Werten / tolerant-bei-Keys. Pflicht-Versions-Tag `v:1`, 6-stelliges HEX-Format, Font-Whitelist (4 System-Stacks), WCAG-AA-Hard-Gate (4,5:1) für 3 Pflicht-Paare. Unbekannte Top-Level-Keys werden gedroppt (Forward-Compat). Eigene Luminance/Contrast-Math (~30 Zeilen, kein externes Modul).
- **HSL-Mathematik:** parallel implementiert in Go (`internal/shared/hsl.go`) und TypeScript (`src/lib/hsl.ts`) — gemeinsamer Test-Vektor mit 10 HEX-Werten in beiden Test-Suiten als Drift-Wache.
- **Public-Frontend:** `mergeCustomTheme` als Single-Source-of-Truth für SSR + Live-Vorschau. Render-Schichtung globals.css → Preset → Custom-Theme (selektive Überschreibung + 9 deterministisch abgeleitete CSS-Variablen). Defense-in-Depth: `hexToHsl` wirft bei invalid → Fallback auf Preset-Wert.
- **Admin-Editor:** `AdminBrandEditor` komplett umgebaut auf shadcn-Tabs (Preset + Eigene Farben). Neuer `BrandCustomEditor` mit `react-colorful` Color-Picker (~3 KB gz), Font-Select, Live-Vorschau-Karte, WCAG-Panel mit `wcag-contrast` (~1 KB). Auto-Save blockt PUT nur wenn Brand-Felder geändert UND WCAG-Fail (keine Sperre für andere EEG-Settings).
- **Configexport:** strikt-bei-Werten beim Theme (Reject bei JSON-Parse-Fail / invalid HEX / fehlendem v / WCAG-Fail), tolerant-bei-unbekannten-Keys. Brand-Mode wird tolerant auf `'preset'` defaultet bei unbekannten Werten.
- **PROJ-67-Awareness-Banner:** triggert auch auf `brandMode='custom'` mit non-leerem Theme — Standard-Modus-Admins sehen einheitlich, wenn die Public-Page customised ist.

### Feature — Farbgestaltung der Online-Registrierung (PROJ-102)

Pro-EEG-Theme-Anpassung der Public-Registration-Page über vier vordefinierte Presets (`teal` / `leaf` / `sun` / `slatey`), plus Logo + EEG-Name-Einbindung im Header und Footer-Switch auf „Powered by eegFaktura" bei non-default Brand.

- **Schema:** Migration `000076_registration_entrypoint_brand_preset` führt `brand_preset TEXT NULL CHECK (… IN (…))` ein. Kein Backfill — Bestand bleibt NULL = Default-Theme.
- **Backend:** `RegistrationConfig`-Response (Public-Endpoint) um `brandPreset` + `logoDataUri` (Base64-inline, ~400 KB Worst-Case) + `eegName` erweitert. `SaveEEGSettings`-Handler nimmt `brandPreset` mit `Patch-Semantik` entgegen (nil = nicht touchen, leer → NULL, valid → setzen, sonst 400). Neue Validator-Konstante `IsValidBrandPreset`.
- **Public-Frontend:** Neues Modul `src/lib/brand-presets.ts` mit 4 vollständigen HSL-Variablen-Sets, `normalizeBrandPreset`-Bouncer und `presetStyleBlock`-SSR-Generator. Neue `PublicPageShell` injiziert den Preset-Block via `<style dangerouslySetInnerHTML>`, `PublicHeader` wechselt zwischen Logo/EEG-Name und Bestand-Brand.
- **Admin-Frontend:** Neuer `AdminBrandEditor` (Select + 2x2 Preview-Karten mit Inline-Style-Generator als Single-Source-of-Truth). Nur in PROJ-67-Modus „Alle Optionen" sichtbar. Auto-Save reiht sich in den PROJ-84-Hook ein. `isAdvancedEEGSettingsActive` triggert auf non-default Preset (Awareness-Banner-Integration).
- **Security-Mitigation:** `GET /api/public/registration/{rc_number}` bekommt neue `PublicGetRegistrationRateLimitMiddleware` (60/min/IP) und `Cache-Control: public, max-age=60`, um die Bandbreiten-Amplifikation durch das jetzt ~20× größere Response (Logo inline) abzufangen.

## 2026-06-10

### Feature — Reject-Mail optional

Tester-Wunsch 2026-06-10: bei „Ablehnen" landete bisher zwangsweise
eine Mail beim Antragsteller — bei offensichtlichem Junk oder einem
telefonisch zurückgezogenen Antrag unerwünscht. Der „Antrag ablehnen"-
Dialog zeigt jetzt eine Checkbox „Ablehnung per E-Mail an den
Beitrittswerber übermitteln" (Default: aktiv, identisch zum bisherigen
Verhalten). Bei deaktivierter Box wird die Mail unterdrückt — die
Begründung landet trotzdem im Statusverlauf, der Status springt
normal auf „Abgelehnt".

Backend: `ChangeStatusRequest` um optionales `notifyMember *bool`
erweitert; bei `notifyMember == &false` wird `SendRejectedNotification`
übersprungen. Bulk-Reject behält das Legacy-Verhalten (immer Mail).
Bei „Info anfordern" (needs_info) bleibt die Mail Pflicht — ohne Mail
hat dieser Status semantisch keinen Sinn.

### Fix — PROJ-100 Reset-Validierung + neue Datenweiterleitungs-Spalte „Name"

Zwei Tester-Befunde unmittelbar nach dem v1.27.1-Push:

- **PROJ-100 Reset-Dialoge zeigten „Validation failed":** Der
  „Zurücksetzen"-Button war auch bei zu kurzer Begründung
  klickbar. Beim Klick antwortete das Backend mit 400 + Field-
  Message, das Frontend zeigte aber nur den generischen Top-Level-
  Text. Fix: Button ist jetzt disabled bis 10 Zeichen erreicht
  sind (Bestand `reset_import` bleibt bei 5). Zusätzlich
  `handleActionError` extrahiert bei `apiError.fields.reason`
  die spezifische Field-Message statt der nichtssagenden
  Top-Level-Aussage.
- **Neues Datenweiterleitungs-Feld „Name"** in der Stammdaten-
  Kategorie (`member_name`). Liefert je nach Mitgliedstyp den
  passenden Wert ohne nachgelagertes Zusammenklicken im
  Zielsystem:
  - company / association / municipality → Firmenname
  - private / farmer → Vorname + Nachname (sauber getrimmt,
    Single-Spaces, leere Teile werden ausgelassen)

### Fix — Mitglied-werden-Formular und Beitrittserklärung-PDF

Tester-Befunde 2026-06-10:

- **Reihenfolge der Titel-Felder im „Persönliche Daten"-Block:** Titel
  vor und Titel nach werden jetzt zusammen in der oberen Zeile angezeigt
  (zwei Spalten), darunter Vorname + Nachname. Vorher war Titel nach
  unter den Namen verstreut. Sowohl Public-Registrierung als auch
  Admin-Edit symmetrisch angepasst.
- **Mehr Schreibhöhe für die Vorstands-Unterschrift im
  Beitrittserklärung-PDF:** der Vorstands-Signaturblock am Ende der
  Beitrittserklärung hatte zu wenig Platz zwischen Header und
  Unterschriften-Linie. Linien-Y von +6 mm auf +18 mm erhöht — gibt
  jetzt eine echte Schreibhöhe für eine handschriftliche Signatur.
- **IBAN- und Kontowortlaut-Labels auf gleicher Höhe:** der seit
  PROJ-80 hinzugekommene Hint-Popover beim Kontowortlaut-Label
  erzeugte einen Mini-Versatz gegenüber dem nüchternen IBAN-Label.
  Beide Labels stehen jetzt im gleichen Layout-Wrapper, die Inputs
  liegen pixelgenau auf einer Linie.

### Feature — PROJ-100: Status-Rollback für irrtümlich aktivierte Anträge
Owner-Befund 2026-06-10: ein Antrag konnte irrtümlich im Status
`activated` landen (manueller PROJ-53-Klick oder PROJ-46-Activation-
Check trotz fehlender Core-Aktivität) und war von dort nicht mehr
zurück-zuwerfen — `activated` war ein strict End-State.

PROJ-100 öffnet zwei neue Admin-Rückwärts-Transitionen:

- **`activated → imported`** via dedizierten Endpoint
  `POST /api/admin/applications/{id}/reset-activation`. Cleart nur
  drei Felder (`activated_at`, `activation_notification_sent_at`,
  `board_declaration_sent_at`) — Mitgliedsnummer + Core-Verknüpfung
  bleiben erhalten. Reason-Prefix `[reset-activation]` im status_log.
- **`imported → under_review`** via dedizierten Endpoint
  `POST /api/admin/applications/{id}/reset-to-review`. Cleart 13
  Felder identisch zu `ResetImportTx` (verhindert PROJ-92-style
  Mandate-Drift). Reason-Prefix `[reset-to-review]` plus
  `[system] previous member_number=…` und `target_participant_id=…`
  Suffixes für Audit-Spur.

Beide Endpoints folgen dem PROJ-30-Pattern (NICHT in adminTransitions-
Map — würde /status-Bypass öffnen ohne Field-Cleanup):

- Mandatorischer Reason mit ≥10 Zeichen (höher als ResetImport min=5
  wegen größerer Tragweite).
- SELECT FOR UPDATE + DB-Status-Re-Check gegen Race-Conditions.
- ResetToReview zusätzlich mit In-Flight-Check (refuses während
  laufendem Import).
- Atomare Transaktion mit status_log-Eintrag.
- Keycloak-Auth + `checkTenantAccess` vor Service-Call.

**Admin-UI** (`admin-status-actions.tsx`):

- Im Status *Aktiviert*: neuer destruktiver Button „Aktivierung
  zurücksetzen".
- Im Status *Importiert*: zusätzlicher destruktiver Button „Auf
  Prüfung zurücksetzen" neben dem bestehenden „Import zurücksetzen".
- Confirm-Dialog mit Pflicht-Begründung + amber Warn-Banner: „Mitglied
  ist im Core möglicherweise noch vorhanden / muss separat gelöscht
  werden".
- Bestand-Warntext bei „Import zurücksetzen" angepasst — verweist
  jetzt auf den neuen Aktivierungs-Reset, statt fälschlich zu sagen
  aktivierte Anträge seien nicht resetbar.

**Drift-Wache:** neuer Test
`TestAdminTransitions_PROJ100_RollbackPathsNotInMap` schlägt fehl,
sobald jemand `StatusActivated` oder `StatusImported` versehentlich
in die `adminTransitions`-Map einfügt — das würde den /status-Bypass
ohne Field-Cleanup öffnen.

**Keine DB-Migration**, **keine ENV-Variablen**, **keine
Helm-Wert-Änderungen** — beide Ziel-Stati existieren bereits in
der CHECK-Constraint, status_log-Schema reicht.

### Fix — PROJ-60: Spalten-Editor in Datenweiterleitung respektiert Dialog-Breite
Tester-Befund 2026-06-10: beim Öffnen des „Bearbeiten"-Dialogs einer
Datenweiterleitungs-Konfiguration waren die Spaltenbreiten für wenige
Sekunden korrekt und wurden dann viel zu breit — Format- und
Aktionen-Spalten waren nur per horizontalem Scroll erreichbar.

Ursache: Radix `DialogContent` ist intern ein CSS-Grid mit Default
`min-width: auto` für Grid-Items. Die Live-Preview-Tabelle mit
16 Spalten erzwingt nach dem asynchronen API-Reload eine intrinsische
Mindestbreite, die den Editor-Root und damit den Dialog auf ~1585px
sprengt.

Fixes in `src/components/data-export/excel-editor.tsx`:

- `min-w-0` auf Editor-Root + Name/Format-Grid-Reihe → Grid-Items
  dürfen unter ihre Content-Mindestbreite schrumpfen, `max-w-4xl`
  greift wieder.
- `table-fixed` auf der Spalten-Tabelle mit expliziten Breiten für
  #, Format und Aktionen → Inputs und Selects passen sich an die
  Zellenbreite an statt ihre Default-`min-width: 200px` zu erzwingen.

### Feature — PROJ-99: Datenweiterleitung — neue Felder im Excel-Field-Picker
Tester-Befund Dani Strasser 2026-06-10: vier Felder fehlten in der
Spalten-Auswahl der Datenweiterleitung (Mandatsreferenz,
Jahresverbrauch, PV-Leistung, Speicher).

Neu registriert in `internal/dataexport/excel/fields.go`:

- **Mandatsreferenz** (`mandate_reference`, Kategorie „Bank"): direkter
  Extract aus `application.mandate_reference`.
- **Jahresverbrauch (Summe)** (`consumption_previous_year_sum`):
  SUM-Aggregation über alle Zählpunkte.
- **PV-Leistung (Summe, kWp)** (`pv_power_kwp_sum`): SUM-Aggregation.
- **Speicher-Größe (Summe, kWh)** (`battery_size_kwh_sum`): SUM-
  Aggregation.
- **Speicher vorhanden** (`has_battery`): Bool, true sobald mindestens
  ein Zählpunkt `battery_size_kwh > 0` hat.

NULL-Handling: wenn alle Zählpunkte beim Aggregat-Feld NULL liefern,
bleibt die Excel-Zelle leer (kein „0"). Neue Kategorie „Zählpunkte
(aggregiert)" trennt visuell vom bestehenden Zählpunkte-Bucket.
Bestand-Configs bleiben gültig — keine Migration.

### Refactor — PROJ-98: Anrede-Konditional je Mitgliedstyp
Owner-Korrektur der „überall Du"-Direktive von PROJ-96. Tester-Befund:
bei Unternehmen + Gemeinden ist der konsequente Du-Ton komisch.

Neue Regel:

- Mitglieder-Mails: `company` + `municipality` → Sie. Privat,
  Pauschalierter Landwirt, Verein bleiben Du.
- EEG-Customer-Onboarding-Mails: zurück auf Sie (formaler B2B-
  Kontext).
- Vorstands-Beitrittserklärungs-Mail: zurück auf Sie.

Implementation: neuer Template-Helper `anrede` (Sie- vs. Du-Begrüßung),
neue Funktion `memberUsesFormalAddress` (single source of truth),
`UseFormal bool` in 4 Mail-Data-Structs. Alle 5 Mitglieder-Templates
auf inline-`{{if .UseFormal}}Sie-Block{{else}}Du-Block{{end}}`
umgestellt. PROJ-91-Banner-Helper Member-Variante bekommt zweiten
Param `useFormal`. PROJ-96-Stellen für Customer-Onboarding und
Vorstand zurückgerollt.

### Fix — PROJ-97 Aktionsleisten-Plazierung
Nach dem 3-Dropdown-Refactor sprangen die 4 verbliebenen Aktions-
Buttons im flex-justify-between-Wrapper auf „Zurück zur Liste"-Höhe.
Header-Block schliesst nach den Header-Zeilen; Aktionsleiste sitzt
als eigene Zeile mit justify-end darunter.

### Fix — PROJ-97: Aktions-Reihe im Antrags-Detail aufgeräumt
Tester-Befund: deplazierter „Beitrittserklärung herunterladen"-Button
im blauen Vorstands-Workflow-Hinweisblock direkt unter der bereits
gefüllten Aktionsleiste. Sieben Aktionen flach in einer Reihe sind
optisch überlastet.

Refactor in drei Dropdowns + Top-Level-Buttons:

- **Herunterladen ▾**: Excel, Beitrittsbestätigung, Beitrittserklärung
  (letzteres nur bei `activated` + aktivem Vorstands-Workflow)
- **Erneut senden ▾**: Bestätigungs-Mail (bzw. Bestätigungs-Link), SEPA-Mandat
- **Top-Level**: Stammdaten abgleichen, Datenweiterleitung, Löschen,
  Bearbeiten

Der blaue „Vorstands-Genehmigungs-Workflow aktiv"-Hinweisblock fällt
weg — das Verhalten ist in der User-Guide-Doku beschrieben
(`06-admin-settings.md` + `04-admin-applications.md` Aktions-Tabelle).
Stammdaten-Resync-Popover-Text auf den neuen Mandat-Pfad „Erneut
senden → SEPA-Mandat" aktualisiert.

### Fix — PROJ-96: Du-Konsistenz in allen Mail-Pfaden
Owner-Direktive: „überall Du". Tester-Befund TODO-4 aus dem Vorabend
war kein Owner-Klärungs-Fall, sondern ein konkreter Bug. Code-Audit
fand vier Sie-Stellen — die acht Mitglieder-Templates blieben sauber:

- **PROJ-91-B2B-Vorbereitungs-Banner** (`b2b_notice.go` Member-Variante):
  „Ihrer Hausbank … geben Sie der EEG kurz Bescheid" → Du-Form. Das war
  die vom Tester konkret beobachtete Stelle (Firmen-SEPA-Mail).
- **EEG-Customer-Onboarding-Welcome- + Reject-Mail** (Subjects + zwei
  Templates): Anrede „Guten Tag" → „Hallo", durchgehend Du. Auch wenn
  Empfänger ein EEG-Betreiber ist.
- **Vorstands-Beitrittserklärungs-Mail** (`SendBoardApprovalRequest`):
  „Sehr geehrtes Vorstandsmitglied," → „Hallo,". „Im Anhang finden Sie
  … unterzeichnen Sie" → „findest du … unterschreibe". „Mit freundlichen
  Grüßen" → „Liebe Grüße".

Finale Grep über `internal/mail/` + `internal/pdf/`: 0 Treffer für
`\b(Sie|Ihre|Ihr|Ihnen|Ihren|Ihres)\b`.

### Fix — PROJ-95: Tester-Bundle 2026-06-10 (Anlagenname-Wipe, Mandatsreferenz-Mail, Hallo-Whitespace)
Drei Befunde aus dem Tester-Chat 2026-06-10 morgens nach dem
PROJ-86–94-Deploy in einem Bundle.

**A) Anlagenname verschwindet nach Admin-Edit.** Tester-Bericht
„RC100387-2026-0009 hat die Namen leider wieder verloren". PROJ-93-
Diagnose-Log zeigt `equipment_name=""` im Core-Payload — der Wert
ist bereits vor dem `BuildPayload` leer. Root: `admin-edit-form.tsx`
liess `transformer`, `installationNumber`, `installationName` und
die vier PROJ-39-Zaehlpunkt-Adressfelder komplett aus dem Save-
Payload. Backend `metering_point_repo.CreateBulkTx` macht beim Update
ein `DELETE+INSERT` — fehlende Felder werden auf NULL geschrieben.
Fix: Form-State + Save-Payload reichen jetzt alle sieben Felder durch.

**B) Mail nutzt Mitgliedsnummer trotz manuell vergebener
Mandatsreferenz.** Tester-Bericht „PDF + Faktura zeigen die manuelle
Referenz korrekt, die Mail rendert hardcoded die Mitgliedsnummer".
Root: `mandateAtImportData` hatte nur `MemberNumber`, kein
`MandateReference`-Feld; die Imported-Templates rendern fest
`{{.MemberNumber}}`. Fix: zwei neue Felder `MandateReference` +
`IsCustomMandateReference`, `buildMandateAtImportData` wahlt
`COALESCE(TrimSpace(app.MandateReference), MemberNumber)`. Templates
zeigen den effektiven Wert; bei Admin-Override entfaellt der
„(entspricht deiner Mitgliedsnummer)"-Zusatz, EEG-Mail zeigt
„(vom Admin manuell vergeben)".

**C) „Hallo ," — Leerzeichen vor Komma bei Firmen-Mandat.** Bei
Firmen-Antraegen sind Firstname + Lastname leer; das Template-Pattern
`Hallo {{if .Firstname}}{{.Firstname}} {{end}}{{.Lastname}},` rendert
dann „Hallo ,". Fix: neuer Template-Helper `greetingName` (trimt
+ Fallback auf „zusammen"), fuenf Member-Templates unifiziert.

PDF-Filenamen bleiben `sepa-mandat-{MemberNumber}.pdf` /
`sepa-firmenlastschrift-mandat-{MemberNumber}.pdf` — File-Naming-
Konvention bewusst stabil.

## 2026-06-09

### Fix — PROJ-94: Backfill `sepa_mandate_accepted_at` für Bestand

Owner-Direktive 2026-06-09 (Abend): „Wäre es nicht sinnvoll, bei
Verwendung von Audit-Trail ‚SEPA-Mandat akzeptiert am' durch den
Zeitstempel automatisch auszufüllen?"

Submit- und Admin-Edit-Pfad setzen den Zeitstempel heute bereits
zuverlässig auf NOW. Lücke nur bei Bestand-Anträgen, die mit Migration
000004 ohne Default-Wert erstellt wurden — dort steht das Feld auf NULL,
während `sepa_mandate_accepted=true` ist. Audit-Trail-PDF + Admin-
Detail zeigen leeren Wert.

Fix: Migration `000075` backfilled NULL-Werte mit
`COALESCE(submitted_at, created_at)` — dem tatsächlichen Akzept-
Zeitpunkt aus Member-Sicht. Idempotent.

### Fix — PROJ-93: Diagnose-Log für „Anlagenname kommt nicht in Faktura an"
Tester-Befund 2026-06-09 (Dani Strasser, RC100387-2026-0007):
„Bei der Firmenanmeldung hab ich auch wieder den Anlagennamen versucht
— findet sich auch in ‚Deine Beitrittserklärung wurde eingereicht',
kommt aber nicht in der Faktura an."

Vollständiger Code-Audit ergab: Frontend → Request → DB → Repo →
Payload-Mapping → Core-Model-Tags sind alle korrekt verdrahtet
(`installation_name → InstallationName → EquipmentName → equipmentName`
JSON-Tag matches Core `model.MeteringPoint`).

Statt blind etwas zu fixen, das die Symptomatik nicht erklärt:
strukturiertes `slog.Info` direkt vor `CreateParticipant`, das die
tatsächlichen Equipment-Felder pro Meter im Payload surfact. Nächste
Tester-Reproduktion zeigt im Backend-Log, ob das Wire-Format korrekt
ist (dann Core-Side-Bug) oder leer (dann Onboarding-Drift in PROJ-95
adressieren). Kein PII im Log.

### Fix — PROJ-92: ResetImportTx cleart mandate_reference + mandate_date
Tester-Befund 2026-06-09 Abend: nach Import-Reset + Re-Import mit neuer
Mitgliedsnummer zeigte das angehängte SEPA-PDF noch die alte Referenz vom
ersten Import. Die Mail hatte schon die neue Mitgliedsnummer im Text —
inkonsistent. Operativ ein Compliance-Problem (Mandat referenzierte eine
Mitgliedsnummer, die im Core nach Reset gar nicht mehr existiert).

Root-Cause: `ResetImportTx` cleart neun Spalten (`member_number`,
`target_participant_id`, `bank_confirmed_at`, `activated_at`, Sent-At-
Spalten, …), aber **nicht** `mandate_reference` und `mandate_date`.
Beim Re-Import läuft `SetMandateReferenceIfEmpty` ins Leere (Feld ist
nicht leer), die alte Referenz bleibt im SEPA-PDF stehen.

Fix: `ResetImportTx`-UPDATE cleart jetzt zusätzlich `mandate_reference`
und `mandate_date`. Beim nächsten Re-Import werden beide Felder über die
bestehende Service-Logik mit der neuen Mitgliedsnummer und dem aktuellen
Mandatsdatum sauber neu gesetzt.

Keine Schema-Migration nötig. Eigenständig oder im Bundle mit PROJ-91
über denselben `helm upgrade` deployable.

### Feature — PROJ-91: B2B-Vorbereitungs-Toggle (ersetzt PROJ-79-Heimlich-Mapping + entfernt awaiting_bank_confirmation)
Owner-Direktive 2026-06-09: das heutige b2b→CORE-Heimlich-Mapping (PROJ-79)
und der Marker-Status `awaiting_bank_confirmation` werden durch einen
expliziten Admin-Edit-Toggle „Mitglied für Umstellung auf B2B vorbereiten"
abgelöst. Mitglied wird mit SEPA-CORE im Faktura-Core angelegt, bekommt aber
zusätzlich das B2B-Mandat-PDF zur Hausbank-Vorlage; nach Bank-Bestätigung
stellt der Admin den SEPA-Typ im Faktura-Core manuell um.

**Was sich ändert:**

- Neue Spalte `application.prepare_b2b_documents BOOLEAN NOT NULL DEFAULT FALSE`
  in Migration 000074. Toggle sichtbar im Admin-Edit-Form nur bei
  `einzugsart=core`, mit Popover-Hilfetext. Anzeige als Read-Only-Field
  „B2B-Vorbereitung: Ja/Nein" in der Antrags-Detail-Ansicht
  (Scope-Begrenzung: nicht in Listen/Übersichten/Badges/Filtern — Owner-
  Direktive 2026-06-09).
- Status `awaiting_bank_confirmation` hart entfernt: Konstante, 4
  Transitionen, DB-CHECK-Constraint, Frontend-Badge, Filter-Option und
  „Bank-Bestätigung erhalten"-Button. PROJ-86 Drift-Wache-Test zieht
  automatisch nach; neue Drift-Wache `admin_transitions_test.go`
  verhindert künftiges Wiedereinführen.
- PROJ-79 zurückgerollt: `mapEinzugsart('b2b')` returnt wieder `"B2B"`
  statt `"CORE"`. Faktura-Core bekommt sauberen b2b-Wert, wenn der Admin
  ihn explizit setzt — kein verstecktes Mapping mehr.
- Import-Service: Auto-Trigger zu `awaiting_bank_confirmation` entfernt;
  alle Einzugsarten gehen direkt auf `ready_for_activation` (Owner-
  Direktive D2).
- Mail-Service: `SendMandateAtImportNotification` bekommt 4. Param
  `b2bMandatePDF []byte` — bei aktivem Toggle wird zusätzlich zum CORE-
  Mandat das B2B-Mandat-PDF erzeugt (PROJ-74-Hard-Fail-Pattern: bei PDF-
  Fehler kein Mail-Versand) und mitgesendet. Audit-Variante folgt
  `SEPAMandateB2BAuditEnabled` (saubere Trennung von CORE-Audit-Toggle).
- Banner-Helper-Umbau: `RenderB2BImportNoticeBanner(einzugsart)` ersetzt
  durch `RenderB2BPrepareNoticeBannerMember(bool)` + `…EEG(bool)`.
  Wortlaute Owner-approbiert: Member-Variante mitglied-fokussiert,
  EEG-Variante Workflow-fokussiert.
- Bestand-Migration (atomar via golang-migrate-Wrap): alle Anträge mit
  `einzugsart='b2b'` werden auf `einzugsart='core'` + `prepare_b2b_documents=TRUE`
  umgestellt; alle Anträge im Status `awaiting_bank_confirmation` werden
  auf `ready_for_activation` gesetzt + Audit-Eintrag im `status_log`
  (Actor=`SYSTEM-MIGRATION-PROJ-91`, Reason="PROJ-91: Status entfernt").

**Audit-Trail:**

`status_log` bekommt bei jeder Toggle-Änderung im Admin-Edit einen Eintrag
mit Subject + Compile-Time-Reason („B2B-Vorbereitung aktiviert/deaktiviert").
Innerhalb derselben Transaktion wie das UPDATE, damit Persist + Audit
atomar sind. Defense-in-Depth: bei `einzugsart != 'core'` wird der Toggle
serverseitig auf `false` zurückgesetzt, unabhängig vom Frontend-Request.

**Bekannte V1-Limits (im User-Guide dokumentiert):**

- Externe API (PROJ-13) und Excel-Import nehmen das Feld nicht entgegen
  (Default FALSE bleibt). Eigene spätere PROJs falls Bedarf.
- Submit-Pfad-Erweiterung out-of-scope: bei EEGs mit
  `SEPAMandateAtImport=false` ist der Toggle erst beim Import oder per
  manuellem „SEPA-Mandat erneut senden" wirksam. User-Guide-Empfehlung:
  EEG-Einstellung aktivieren.

19 Owner-Entscheidungen via AskUserQuestion festgenagelt (Q1-Q11 +
T1-T8). 47 ACs (33 Pass / 4 N/A für Deploy / 10 nicht zutreffend),
16 ECs Pass. QA-Fix-Welle 2026-06-09: 5 Findings adressiert (Toggle-
Persistierung im Backend, Defense-in-Depth-Reset, Status-Log bei Diff,
Migration-Smoke-Test, User-Guide-Doku). Security-Review APPROVED — keine
PROJ-91-spezifischen Findings (1 Info-Finding zu Pre-existing
MemberNumber-Filename-Pattern als Hardening-Empfehlung).

Memory-Lessons aus PROJ-90 respektiert: Migration 000074 ist nach erstem
Apply auf irgendeinem Cluster IMMUTABLE. Änderungen kommen als neue
Aufhol-Migration mit nächster Nummer.

### Fix — PROJ-90: customer_onboarding_submission Schema-Drift-Aufholung
Tester-Befund 2026-06-09: PROJ-71-Plattform-Buchung über „Vertrag &
Onboarding-Status" scheiterte mit „An internal error occurred". Pod-Log
auf test zeigte `pq: column "avv_pdf" of relation
"customer_onboarding_submission" does not exist`.

Root-Cause: Migration `000062_create_customer_onboarding_submission.up.sql`
wurde am 2026-06-06 (Commit `2b1d96f`, PROJ-71-Variante-B-Refactor)
inhaltlich umgeschrieben — Stammdaten-Spalten raus, `avv_pdf BYTEA NOT NULL`
rein. Auf test-Cluster stand `schema_migrations.version=62` aber bereits
**vor dem Refactor**, die neue Definition wurde also nie ausgeführt.
Tabelle hatte noch Variante-A-Struktur, Service-Code Variante-B-Erwartung.

Aufhol-Migration `000073_customer_onboarding_submission_schema_realign`:
- `DELETE FROM` Bestand (Buchung lief seit 2026-06-06 nicht durch, keine
  Variante-A-Daten zu erhalten)
- `ADD COLUMN IF NOT EXISTS avv_pdf BYTEA NOT NULL`
- `DROP COLUMN IF EXISTS` für alle 11 Variante-A-Stammdaten-Spalten
  (`legal_form`, `vereinsname`, `uid_number`, `billing_*`, `board_*`)
- `DROP CONSTRAINT IF EXISTS cos_legal_form_valid`

Lessons in Memory `feedback_migration_after_apply_drift`: jede Migration
ist nach ihrem ersten Apply auf irgendeinem Cluster **IMMUTABLE**.
Inhaltliche Änderungen kommen als neue Aufhol-Migration mit nächster
Nummer — niemals durch Re-Editieren der bestehenden Datei.

Owner-Action: `helm upgrade` auf test (Migration-Job läuft), danach
Prod-Schema-Check mit `\d` ob derselbe Drift vorliegt.

## 2026-06-08

### Fix — PROJ-89: B2B-Klassik-PDF Signatur-Layout an CORE angeglichen

Tester-Befund 2026-06-08: im B2B-Klassik-PDF saß der Signatur-Block
visuell gequetscht — vorbefülltes Datum fast auf der Unterschrifts-
linie, Caption „Ort, Datum, Unterschrift" auf einer schmalen
70mm-Linie zusammengedrückt, BIC-Fußnote klebte am Box-Ende. Das
CORE-PDF hatte das identische Problem bereits sauber gelöst.

Fix in `internal/pdf/generator.go` `GenerateCompany`-Klassik-Block:
- Zwei separate Linien: links 70mm „Datum, Ort", rechts ~95mm
  „Unterschrift" — exakt wie im CORE-PDF
- `f.Ln(15)` → `f.Ln(18)` vor dem Block für mehr Höhe
- `f.Ln(4)` → `f.Ln(8)` nach dem Block für Abstand zur BIC-Fußnote

Der Audit-Block-Pfad (`shouldRenderSEPAAuditBlock`) bleibt
unangetastet.

Scope-Reduktion 2026-06-08: ursprünglich war geplant, den
B2B-Klassik-Mail-Klartext gleich mit zu überarbeiten („Was wir von
dir brauchen" als nummerierte 3-Punkte-Liste analog zur CORE-
Klassik-Mail). Owner hat erkannt, dass die Mail-Aussage „erst nach
deiner Rückmeldung schalten wir frei" inhaltlich mit der
PROJ-79-Praxis (b2b sofort als CORE im Faktura anlegen, Aktivierung
ohne Bank-Klärung) kollidiert. Mail-Klartext wurde auf die
`awaiting_bank_confirmation`-Strategie-Klärung vertagt — PROJ-89 =
nur PDF-Layout.

Pure Backend-PDF-Änderung: keine API/DB/Helm-Änderung.

Spec: `features/PROJ-89-b2b-pdf-signature-layout.md`.

### Fix — PROJ-88: Mail-Templates auf Audit-Trail-Variante umgestellt
PROJ-78 hat das PDF-Rendering auf den Audit-Trail-Block umgestellt
(keine Unterschriftslinie mehr), aber die Mail-Templates wurden
nicht mitgezogen — bei aktivem Audit-Toggle bekam das Mitglied
trotzdem „bitte unterschreiben und Hausbank vorlegen" als Anweisung.

Tester-Befund 2026-06-08: trotz aktivem `SEPAMandateB2BAuditEnabled`
sagte die Mail weiter „die druckbare Firmenlastschrift-Mandats-PDF
[…] mit eingedruckter Mandatsreferenz — bitte unterschreiben und
deiner Hausbank vorlegen".

Fix: `mandateAtImportData`-Struct um zwei neue Felder erweitert
(`CoreAuditActive`, `B2BAuditActive`), aus den Per-EEG-Toggles
abgeleitet. Beide Mail-Templates (Member + EEG) auf 4-Branch-Logik
umgestellt:

- **CORE Klassik:** unverändert — „unterschreibe und sende zurück"
- **CORE Audit:** neu — „dein SEPA-Mandat ist mit elektronisch
  dokumentierter Zustimmung beigefügt. Keine weitere Aktion nötig."
  EEG-Kopie sagt „Ablage-Kopie geht separat, du kannst Lastschriften
  sofort einziehen"
- **B2B Klassik:** unverändert — „unterschreiben + Hausbank vorlegen"
- **B2B Audit:** neu — „elektronisch dokumentiert, keine Unterschrift
  mehr nötig" + Pre-Notification-Hinweis an die Hausbank bleibt
  erhalten (B2B-SEPA-Rulebook-Pflicht, unabhängig vom Mandat-Modus)

Owner-approbierte Wortlaute. 4 neue Integration-Tests in
`internal/mail/service_test.go` fixieren die Branches:
- `TestSendMandateAtImport_CoreKlassik_AsksForSignature`
- `TestSendMandateAtImport_CoreAudit_DoesNotAskForSignature`
- `TestSendMandateAtImport_B2BKlassik_AsksForSignatureAndBank`
- `TestSendMandateAtImport_B2BAudit_NoSignatureButKeepBankPreNotification`

Letzter Test verifiziert explizit, dass die B2B-Pre-Notification
auch im Audit-Pfad erhalten bleibt — verhindert ein Edge-Case-Bug
bei zukünftigen Wortlaut-Anpassungen.

Pure Backend-Mail-Änderung: keine API/DB/Helm-Aenderung.

Spec: `features/PROJ-88-mail-audit-trail-spiegel.md`.

### Fix — PROJ-87: USt-Pflicht-Status in der Antrags-Detail-Ansicht sichtbar
Tester-Feedback 2026-06-08: in der Antrags-Detail-Ansicht
(`admin-application-detail.tsx`) war der USt-Pflicht-Status eines
Antragstellers (Kleinunternehmer ja/nein) nicht direkt erkennbar.
Der Admin musste „leere UID-Nummer ⇒ Kleinunternehmer" im Kopf
nachvollziehen — in der Bearbeiten-Maske dagegen zeigte eine
Checkbox den Wert direkt.

Fix: neuer `<Field>`-Eintrag „USt-pflichtig" mit Wert „Ja" oder
„Nein (Kleinunternehmerregelung)" für Mitgliedstyp `company` und
`association`. Position: zwischen UID-Nummer und Firmenbuch-/
Vereinsnummer.

Ableitungs-Logik identisch zum Edit-Form
(`admin-edit-form.tsx:100-102`):
`!!(application.uidNumber && application.uidNumber.trim() !== "")`
Beide Pfade leiten aus demselben DB-Feld ab (PROJ-63-Direktive:
`vatLiable` ist kein DB-Feld, sondern reines UI-Gate).

5-Zeilen-Frontend-Change. Kein API/DB/Helm-Eingriff.

Spec: `features/PROJ-87-vatliable-status-in-admin-detail.md`.

### Fix — PROJ-86: isKnownStatus-Whitelist PROJ-46-Drift-Hotfix
`isKnownStatus()` in `internal/http/admin.go` listete nur 9 von 12
Werten der `shared.ApplicationStatus`-Enumeration. Die drei
PROJ-46-Status (`awaiting_bank_confirmation`, `ready_for_activation`,
`activated`) fehlten seit ihrer Einführung 2026-05-17. Konsequenz:
jeder direkte `POST /api/admin/applications/{id}/status` mit einem
dieser Werte wurde vom Backend mit `400 Validation failed:
toStatus = unrecognised status value` abgelehnt. Das Frontend zeigte
nur die generische Top-Level-Message, nicht den Field-Error — daher
unbemerkt geblieben.

Owner-Befund 2026-06-08: nach `helm upgrade` von PROJ-79/82/83/84
zeigte ein b2b-Antrag im Status „Warte auf Bank-Bestätigung" beim
Klick auf „Bank-Bestätigung erhalten" das rote „Validation failed".
Auto-Modus (Activation-Check-Batch) und Vorstands-Workflow (PROJ-76)
gehen am Endpoint vorbei — dadurch ist der Bug Wochen lang
unauffällig geblieben.

Fix: switch-Liste in `isKnownStatus` um die 3 fehlenden Status
erweitert. Doc-Kommentar dokumentiert die Drift-Geschichte.

Drift-Wache: neuer Go-Test `TestIsKnownStatus_CoversAllApplicationStatuses`
iteriert über alle `shared.Status*`-Konstanten und prüft, dass jeder
Wert von `isKnownStatus` akzeptiert wird. Eine
`adminUnreachableStatuses`-Map ist vorbereitet für künftige
internal-only-Status mit Begründungs-Eintrag. Plus
`TestIsKnownStatus_RejectsUnknownStrings` als Strict-Mode-Anker.

Pure Backend-Änderung: keine API-Vertragsänderung, keine
Migration, keine Helm-Werte-Änderung.

Sekundär-Befund (außerhalb PROJ-86-Scope): `admin-status-actions.tsx`
zeigt bei Nicht-Conflict-Fehlern nur die generische Top-Level-
`err.message` statt die Field-Errors. Bekannt, separater Fix wenn
Owner es priorisiert.

Spec: `features/PROJ-86-isknownstatus-proj46-drift-hotfix.md`.

### Feature — PROJ-84: EEG-Stammdaten-Editor auf Auto-Save mit Cross-Field-Gate
Der `AdminEEGSettingsEditor` (Tab „Stammdaten & SEPA" unter
`/admin/settings`) hatte als einziger Settings-Editor noch einen
expliziten „Konfiguration speichern"-Button — weil drei
Cross-Field-Validierungen (PROJ-37 Genossenschaftsanteile,
PROJ-80 SEPA-CORE-Audit-Coupling, PROJ-81 SEPA-Wahl-Whitelist)
serverseitig greifen, die einen naiven Auto-Save mit Halb-Zuständen
torpediert hätten.

Owner-Beobachtung 2026-06-08: „Es ist unintuitiv, dass bei den
Formular-Feldern automatisch gespeichert wird, bei den Stammdaten aber
nicht."

Fix: die drei Backend-Regeln werden client-seitig in
`src/lib/eeg-settings-validation.ts` gespiegelt (`validateCooperativeShares`,
`validateSEPACoreAuditCoupling`, `validateSEPAOptionalWhitelist`, plus
Aggregat `validateEEGSettingsForAutoSave`). Vor jedem
`autoSave.schedule()` läuft der Aggregat-Validator; bei einem
unvollständigen Bündel wird der Schedule übersprungen und ein amber
Hint-Banner direkt unter dem zugehörigen Master-Toggle gerendert.

Owner-approbierter Wortlaut: „Änderungen werden gespeichert, sobald die
folgenden Pflichtfelder ausgefüllt sind:" + bullet-Liste der konkret
fehlenden Felder.

Owner-Entscheidungen aus /grill-me 2026-06-08:
- Toggle-OFF blendet Sub-Felder vollständig aus und resetet den State
  (Validation wird dadurch automatisch grün, Backend cleart die
  DB-Spalten beim nächsten Save)
- Kein Feature-Flag — Roll-back via Git-Revert
- Last-Write-Wins (kein Optimistic-Lock)
- `onSaved`-Callback Editor → Parent verhindert Stale-Cache analog
  PROJ-82

Backend-Validation bleibt unverändert als Defense-in-Depth. Drift-Schutz
via Vitest-Permutationstest (23 Test-Cases in
`src/lib/eeg-settings-validation.test.ts`); bei Backend-Regel-Änderung
ohne Frontend-Update bleibt CI rot und Deploy blockiert.

Pure Frontend-Änderung: keine API/DB/Migration/Helm-Änderung.

Spec: `features/PROJ-84-eeg-settings-auto-save.md`.

### Feature — PROJ-83: Letzte EEG-Auswahl im Admin-Settings persistieren
`/admin/settings` initialisierte `selectedRc` bisher immer auf
`rcNumbers[0]`. Bei 10+ EEGs war das jedes Mal ein Mehrklick im
Listbox-Auswahlmenü.

Fix via `localStorage`-Persistenz (Owner-Direktive — Variante B aus
der Analyse). Neuer Helper `src/lib/last-used-rc.ts` mit `readLastUsedRc`/
`writeLastUsedRc`/`clearLastUsedRc`. Sicherheits-Eigenschaften:
- Storage-Inhalt ist nur die RC-Nummer als String — kein Token, kein
  PII, kein JSON-Wrapper mit Extras (verifiziert per Vitest-Test)
- Tenant-Scope-Validation beim Lesen: wenn die persistierte RC nicht
  mehr in den aktuellen `rcNumbers` (JWT-Claim) enthalten ist, wird
  der Wert still verworfen und aus dem Storage entfernt — kein Risiko
  einer 403-Schleife oder „komischen Auswahl"
- LocalStorage-Fehler (Privat-Modus, Quota) werden geschluckt, der
  UI-Pfad fällt auf das heutige Default-Verhalten

Namespaced Storage-Key `eegfaktura-onboarding:settings:lastRc` —
kein Konflikt mit anderen Anwendungen oder zukünftigen
Settings-Persistenzen.

Tests: 9 neue Vitest-Cases (Verhalten + Sicherheits-Anker). Build clean.

Spec: `features/PROJ-83-last-used-eeg-persistence.md`.

### Fix — PROJ-82: Settings-Formular-Editor — UI-Staleness bei Tab-Wechsel
`AdminFieldConfigEditor` persistierte Konfigurationsänderungen korrekt in
der DB, aber der Parent-State `fieldConfig` in
`src/app/admin/settings/page.tsx` wurde nicht aktualisiert. Bei Tab-Wechsel
auf einen anderen Settings-Tab und zurück unmountet Radix-`TabsContent`
den inaktiven Editor; beim Re-Mount initialisierte
`useState(() => mergeWithDefaults(initialConfig))` aus dem alten
Parent-Snapshot. Folge: Tab-Wechsel zurück zeigt den alten Stand, obwohl
in der DB der neue Wert steht. Hard-Refresh fixte es, weil der
Parent-Load-`useEffect` neu lief.

Fix: neuer `onSaved`-Callback auf den Editor-Props. Nach erfolgreichem
Auto-Save meldet der Editor den persistierten Stand zurück an den
Parent, der sein `fieldConfig`-State synchronisiert. Beim nächsten
Tab-Re-Mount kommt der frische Stand. Kein zusätzlicher API-Call,
keine Backend-Änderung, keine Migration.

Owner-Direktive 2026-06-08 (Variante B aus der Analyse).

Spec: `features/PROJ-82-fieldconfig-editor-staleness-fix.md`.

### Feature — PROJ-79: B2B-Import als CORE in eegFaktura-Core
`mapEinzugsart` in `internal/importing/payload.go` mappt jetzt
`einzugsart=b2b` auf `"CORE"` (statt `"B2B"`) im Core-API-Payload.
Hintergrund: das SEPA-B2B-SDD-Rulebook verlangt eine separate
Bank-Mandatsvereinbarung, die typischerweise Tage bis Wochen dauert.
Bis dahin würde eine sofortige B2B-Abbuchung von der Hausbank des
Mitglieds abgelehnt — der CORE-Pfad überbrückt diese Klärungs-Phase
risikolos. `application.einzugsart` in der Onboarding-DB bleibt
unverändert auf `b2b`; das Status-Modell läuft weiter über
`awaiting_bank_confirmation` (PROJ-46).

Beide Aktivierungs-Mail-Pfade (Auto-Modus aus PROJ-53 und
Vorstands-Modus aus PROJ-76) rendern bei b2b-Anträgen einen gelben
Hinweis-Banner mit der Aufforderung an die EEG-Kontaktperson, die
B2B-Aktivierung mit der Hausbank des Mitglieds zu klären und nach
Bestätigung den Core-SEPA-Typ manuell auf B2B umzustellen. Banner-HTML
lebt zentral in `internal/mail/b2b_notice.go`
(`RenderB2BImportNoticeBanner`) — Single source of truth für beide
Pfade, bewusste Verbesserung gegenüber der PROJ-81-Doppelverdrahtung
des kein_sepa-Banners.

Hartkodierte globale Regel, kein Per-EEG-Toggle, keine DB-Migration,
kein Helm-Eingriff. Bestandsanträge im Core bleiben unangetastet —
laufende B2B-Lastschriften mit aktivem Mandat dürfen nicht gestört
werden. Owner-Direktive 2026-06-08.

In der heutigen Production-Codebase entsteht `einzugsart=b2b`
ausschließlich durch manuellen Admin-Edit; Public-Submit und Externe
API erzeugen nur `core` oder `kein_sepa`. Das Mapping bleibt aber
konsistent für zukünftige b2b-Pfade.

Tests:
`TestBuildPayload_EinzugsartMapping` umgestellt + neuer
`TestBuildPayload_B2B_IntentionallyMappedToCORE`-Regressions-Wache;
Helper-Unit-Tests (`TestRenderB2BImportNoticeBanner` mit 7 Permutationen
+ `TestRenderB2BImportNoticeBanner_ContainsKeyPhrases`);
Mail-Integration-Tests für beide Pfade
(`TestSendActivationNotification_B2B_ShowsBanner_InEEGCopy`,
`TestSendBoardApprovalRequest_B2B_ShowsBanner` + Negativ-Tests für
einzugsart=core).

Doku-Updates: neue Sektion `3.1 SEPA-Typ-Mapping beim Core-Import` in
`docs/import-mapping.md`; neuer Subblock „Firmenlastschrift im
Faktura-Core" in `docs/user-guide/06-admin-settings.md` (PROJ-frei,
anonymisiertes Beispiel mit Musterbetrieb GmbH); Eintrag in
`docs/user-guide/changelog.md`.

Spec: `features/PROJ-79-b2b-import-as-core.md` (16 Owner-Entscheidungen
aus /requirements + /grill-me).

### Feature — PROJ-81: SEPA-Einwilligung optional pro Mitgliedstyp
Per-EEG-Toggle „SEPA-Feld für ausgewählte Mitgliedstypen auf optional setzen" mit konfigurierbarer
Mitgliedstyp-Whitelist. Wenn aktiv, ist die SEPA-Einwilligungs-Checkbox
im Public-Form für die gelisteten Mitgliedstypen optional. Bei nicht
angekreuzter Checkbox wird `einzugsart=kein_sepa` gesetzt, kein
Mandat-PDF erzeugt. Bankdaten bleiben IMMER Pflicht (eegFaktura-Core
verlangt sie für jedes Mitglied — Owner-Direktive 2026-06-08).

`company` darf nie in der Whitelist sein (B2B-Pflicht-Lastschrift) —
Backend rejected, Configexport-Importer filtert und loggt.

**Datenmodell:**
- Migration `000072` ergänzt zwei Spalten auf
  `member_onboarding.registration_entrypoint`:
  - `sepa_optional_enabled BOOLEAN NOT NULL DEFAULT FALSE`
  - `sepa_optional_member_types TEXT[] NOT NULL DEFAULT '{}'`

**Backend:**
- Zentraler Helper `shared.IsSEPAOptional(ep, memberType)` als Wahrheit
  für Public-Submit, externe API und Admin-Service.
  `IsValidSEPAOptionalMemberType()` als Whitelist-Check (private/farmer/
  association/municipality — company nie).
- `CreateApplicationRequest.SepaMandateAccepted` ohne `required`-Tag.
  IBAN/AccountHolder bleiben `required` (Owner-Direktive: Bankdaten
  immer Pflicht).
- `application_service.CreateApplication`: Defense-in-Depth-Check und
  server-side `einzugsart`-Entscheidung (`kein_sepa` wenn Checkbox aus
  + Toggle/Mitgliedstyp passt).
- `internal/http/external.go`: harter SEPA-Check entfernt, durchgereicht
  an Service-Helper.
- `internal/http/admin.go`: GET/PUT-Body um beide Felder erweitert,
  Cross-Field-Validation (Toggle on ⇒ Liste nicht leer; `company` in
  Liste → 400; ungültige Mitgliedstypen → 400).
- `RegistrationEntrypointRepository.SaveEEGSettings` + `SaveAllEEGSettingsTx`
  + `EEGSettingsForImport` um beide Felder erweitert.
- Configexport: Schema/Exporter/Importer/Diff um beide Felder erweitert.
  Importer filtert `company` defensiv aus der Liste und loggt via
  `slog.Warn`.

**Mail-Hinweis bei kein_sepa (alle drei EEG-Mail-Pfade):**
- `application_submitted_eeg.html`, `application_activated_eeg.html`,
  PROJ-76-Beitrittserklärung-Mail bekommen einen gelben Hinweis-Banner
  bei `app.einzugsart=="kein_sepa"`: „Kein SEPA-Lastschriftmandat
  erteilt — die Abrechnung muss über einen alternativen Zahlungsweg
  direkt mit dem Mitglied vereinbart werden."
- Single source of truth über `NoSepaMandate bool` auf den Mail-Daten-
  Structs (`eegSubmissionData`, `activationTemplateData`) und inline
  im `SendBoardApprovalRequest`-Body.
- `application_imported_eeg.html` braucht keinen Eingriff (Mail geht
  bei `kein_sepa` nicht raus).

**Frontend:**
- `EEGSettings`, `EEGSettingsSavePayload`, `RegistrationConfig` und
  `ConfigEEGSettings` um beide Felder erweitert.
- Neuer Helper `src/lib/sepa-optional.ts` (`isSepaOptional()` +
  `isValidSepaOptionalMemberType()`) als TS-Pendant des Go-Helpers,
  inklusive Mitgliedstyp-Labels und -Reihenfolge.
- `src/components/admin-eeg-settings-editor.tsx`: Master-Toggle +
  4er-Checkbox-Liste (eingerückt, sichtbar nur bei aktivem Toggle).
  Pre-Save-Validation für „Toggle on + leere Liste" (UX-Komfort,
  Backend ist die Wahrheit).
- `src/components/registration-form.tsx`: `buildFormSchema` bekommt
  Sepa-Optional-Subset; Sternchen am Checkbox-Label + zod-`required`-
  Check konditional. Live-Re-Evaluation bei `memberType`-Wechsel über
  `form.watch`. Bei optionaler Variante zusätzlich Inline-Hint unter
  der Checkbox.
- `src/components/admin-application-detail.tsx`: blauer Info-Banner
  über der Bankverbindungs-Karte bei `einzugsart=kein_sepa`.
- `src/lib/settings-mode.ts`: `sepaOptionalEnabled=true` löst
  Advanced-Mode aus (analog PROJ-76/78 — Toggle bleibt nach Reload
  sichtbar).
- `src/components/admin-legal-documents-editor.tsx`: vollständiger
  Snapshot beim Toggle-Save um die beiden neuen Felder ergänzt
  (verhindert versehentliches Reset auf Default).

**Beifang-Fixes (im selben Commit):**
- `internal/dataexport/excel/fields.go`: `EinzugsartLabels` korrigiert
  — vor PROJ-81 kannte die Map nur `basis` und `b2b`, während die DB
  seit PROJ-23 `core`/`b2b`/`kein_sepa` speichert. Map hat jetzt alle
  drei Werte mit Labels. PROJ-81 macht den Bug sichtbarer (mehr
  `kein_sepa`-Anträge im Public-Form).
- `internal/application/application_service.go`: veralteter Block-
  Kommentar in `buildSEPAMandateData` aktualisiert (PROJ-80 hatte
  `SEPAMandateEnabled` entfernt, der Kommentar zog nicht nach).

**Tests:**
- `internal/shared/sepa_optional_test.go`: 8 Permutationen für den
  Go-Helper + Whitelist-Check.
- `internal/configexport/sanitize_sepa_optional_test.go`: 6 Cases
  inkl. company-Filter.
- `internal/dataexport/excel/fields_test.go`: fixiert das gefixte
  `EinzugsartLabels`-Mapping.
- `internal/mail/service_test.go`: zwei neue Tests für `NoSepaMandate`-
  Flag-Mapping (kein_sepa vs. core).
- `src/lib/sepa-optional.test.ts` (Vitest): Spiegel der Go-Helper-
  Permutationen, dient als Drift-Schutz zwischen Backend und Frontend.
- `src/lib/settings-mode.test.ts`: Advanced-Mode-Trigger-Test für
  `sepaOptionalEnabled=true`.

**Doku:**
- `docs/api-spec.md`: GET/PUT `/api/admin/settings/eeg` um die zwei
  Felder erweitert; Public-Submit- und Externe-API-Validation-Regeln
  ergänzt.
- `docs/domain-model.md`: zwei neue Spalten auf
  `registration_entrypoint` dokumentiert.
- `docs/user-guide/06-admin-settings.md`: neuer Abschnitt „SEPA-Wahl
  im Formular zulassen" mit Beispiel (Max Mustermann), Hinweis auf
  abweichenden Abrechnungsweg, Bankdaten-Pflicht.
- `docs/user-guide/changelog.md`: Eintrag 2026-06-08 (PROJ-frei).

### Feature — PROJ-80: SEPA-Settings-Vereinfachung
Der EEG-Toggle „SEPA-Mandat als Datei dem Antragsteller übermitteln"
(`sepa_mandate_enabled`) ist entfernt. Das System erzeugt jetzt für jedes
SEPA-Mitglied (`einzugsart != kein_sepa`) automatisch ein Mandat-PDF; die
Variante (Audit-Trail vs. Unterschriftenfeld) wird durch die zwei
nachgelagerten Toggles aus PROJ-78 gesteuert.

**Neue Konstanten** (vorher konfigurierbar, jetzt Pflicht):
- Online-Zustimmung-Checkbox im Mitgliederformular ist immer Pflicht.
- SEPA-Mandat-PDF wird für jedes SEPA-Mitglied automatisch erzeugt
  (sofern die EEG-Stammdaten reichen).
- Bankverbindungs-Block im Public-Form bleibt konditional auf
  `einzugsart != kein_sepa` (unverändert).

**Cross-Field-Coupling (CORE-Audit ⇒ Timing):** wenn
`sepa_mandate_core_audit_enabled = TRUE`, ist `sepa_mandate_at_import = TRUE`
zwingend. Bei Audit-Pfad hat das Mitglied keine Aktion mehr — das PDF darf
beim Submit-Zeitpunkt nicht raus, weil noch keine Mitgliedsnummer als
Mandatsreferenz vorhanden ist (Mandat wäre unvollständig). Drei Schichten
erzwingen das: Migration-Backfill, Backend-Validation (400 bei
Unstimmigkeit), Frontend-UI (Timing-Toggle wird auto-aktiviert + disabled,
wenn Audit aktiv).

**Verhaltens-Matrix (3 gültige Kombinationen):**

| CORE-Audit | Timing | Verhalten |
|---|---|---|
| aus | aus | PDF beim Submit, mit Unterschriftenfeld, Mandatsreferenz bleibt leer (Platzhalter „wird von der EEG ausgefüllt"). Mitglied unterschreibt + sendet zurück; EEG trägt die Mandatsreferenz später nach. |
| aus | an | PDF erst beim Import, mit Unterschriftenfeld, Mandatsreferenz = Mitgliedsnummer. Mitglied unterschreibt + sendet zurück. |
| an | an | PDF erst beim Import, mit Audit-Trail-Block, Mandatsreferenz = Mitgliedsnummer. Mitglied muss nichts mehr tun. |

**EEG-Kopie des SEPA-Mandat-PDF bei Audit-Pfad:** bei aktivem CORE-Audit-
Toggle (resp. B2B-Audit-Toggle) bekommt die EEG-Kontaktadresse eine
separate Ablage-Kopie der Mandat-PDF — Mitglied muss nichts zurücksenden,
EEG hätte sonst keinen Beleg. Subject: „Ablage-Kopie: SEPA-Mandat — {Name},
Antrag {Referenznummer}". Best-effort (Member-Mail ist sync hart-fail,
EEG-Kopie ist nachgelagert und blockiert den Import nicht). Bei
Klassik-Pfad keine EEG-Kopie (Mitglied sendet Original zurück).

**Backend:**
- Migration 000071: Backfill `UPDATE … SET sepa_mandate_core_audit_enabled = TRUE, sepa_mandate_at_import = TRUE WHERE sepa_mandate_enabled = FALSE`, dann `ALTER TABLE … DROP COLUMN sepa_mandate_enabled`
- `shared.RegistrationEntrypoint.SEPAMandateEnabled` entfernt
- `registration_entrypoint_repo.go` SELECT + `SaveEEGSettings`-Signatur ohne den Parameter
- `registration_entrypoint_repo_tx.go` `EEGSettingsForImport.SEPAMandateEnabled` raus
- `application_service.go` `buildSEPAMandateData` CORE-Pfad ohne Toggle-Check (nur noch Stammdaten-Check)
- `mail/service.go`:
  - `ResolveSepaMandateType` ohne den Toggle (nur noch `kein_sepa`/`!Accepted`/`b2b`/`core`-Vier-Fall-Logik)
  - `memberTemplateData.SEPAMandateEnabled` raus, Template `application_submitted_member.html` vereinfacht
  - `SendMandateAtImportNotification`: EEG-Kopie nur bei aktivem Audit-Toggle der jeweiligen einzugsart; Subject „Ablage-Kopie"; best-effort
  - `buildActivationData` Hint-Logik ohne den Toggle
- `http/admin.go`:
  - GET-Response-Map + PUT-Body-Struct ohne `sepaMandateEnabled`
  - Cross-Field-Validation: `sepaMandateCoreAuditEnabled && !sepaMandateAtImport` → 400 mit Feld-Hinweis
- `pdf/approval_pdf.go` `SEPAMandateEnabled` raus, Zustimmungs-Liste vereinfacht
- `configexport`: Schema-Feld `LegacySEPAMandateEnabled *bool, omitempty` (Pattern wie PROJ-73 `LegacyUseCompanySEPAMandate`); Exporter setzt nichts; Importer ignoriert und loggt `slog.Info`; Diff zeigt das Feld nicht mehr
- `resync_service.go` `!entrypoint.SEPAMandateEnabled`-Guard entfällt
- `registration_service.go` + `shared.RegistrationConfig` ohne `SEPAMandateEnabled`-Public-Field

**Frontend:**
- `EEGSettings.sepaMandateEnabled` + `EEGSettingsSavePayload.sepaMandateEnabled` + `RegistrationConfig.sepaMandateEnabled` raus
- `admin-eeg-settings-editor.tsx`:
  - Toggle-Block + State + Snapshot + Save-Payload + reload/discard ohne `sepaMandateEnabled`
  - Warn-Banner vereinfacht (kein Toggle-abhängiger Wortlaut mehr)
  - CORE-Audit-Toggle + Timing-Toggle aus dem `{isAdvanced && sepaMandateEnabled && …}`-Block in ein eigenständiges `{isAdvanced && …}` herausgezogen
  - Cross-Field-Coupling im UI: CORE-Audit aktivieren → Timing-Toggle wird auto-gesetzt + disabled, mit Erklärungs-Popover
  - Timing-Toggle umbenannt: „SEPA-Mandat erst beim Import senden (Mandatsreferenz = Mitgliedsnummer)"
  - Kurz-Erklärungen unter allen drei SEPA-Toggles (Konsistenz mit anderen Settings — Tester-Bitte 2026-06-08)
- `admin-legal-documents-editor.tsx` Save-Payload-Anpassung
- `registration-form.tsx`:
  - `buildFormSchema`-Signatur ohne den Parameter; Online-Zustimmung-Validation immer aktiv
  - Hinweis-Absatz bei Timing-Toggle ohne `sepaMandateEnabled`-Vorbedingung
  - Online-Zustimmung-Checkbox immer sichtbar (vorher conditional auf `!sepaMandateEnabled`)
  - **Label-Wechsel** (Tester-Bitte 2026-06-08): „Kontoinhaber:in *" → **„Kontowortlaut *"** mit neuem Hint-Popover (Erklärung gemeinsame Haushaltskonten). Hintergrund: SEPA-Lastschriften wurden abgelehnt, weil bei gemeinsamen Konten nur ein Name eingetragen war
- `settings-mode.test.ts` ohne `sepaMandateEnabled`-Property

**Doku:**
- `docs/api-spec.md` GET/PUT-Beispiele + Beschreibung ohne `sepaMandateEnabled`, mit Coupling-Erklärung
- `docs/domain-model.md` `sepa_mandate_enabled` als „entfernt durch PROJ-80" markiert mit Backfill-Beschreibung
- `docs/user-guide/06-admin-settings.md` SEPA-Sektion umgeschrieben (Drei-Permutationen-Matrix statt Vier; neue Konstanten; PROJ-frei)
- `docs/user-guide/changelog.md` 2026-06-08-Eintrag

**Tests:**
- `internal/application/application_service_test.go`:
  - `baseEntrypoint`-Helper ohne Parameter
  - `TestBuildSEPAMandateData_ReturnsNilWhenDisabled` entfällt
  - `TestBuildSEPAMandateData_Core_StillRequiresSEPAMandateEnabled` ersetzt durch `TestBuildSEPAMandateData_PROJ80_CoreAlwaysReturnsMandate` (positiver Test)
  - alle `baseEntrypoint(true|false)`-Aufrufe auf `baseEntrypoint()` umgestellt
- `internal/mail/service_test.go`:
  - `ResolveSepaMandateType`-Tests ohne `SEPAMandateEnabled`; `_OnlineConsentOnly`-Test entfällt
  - `BuildActivationData`-Tests umgebaut; `_OnlineConsent_KeinMandateHint` entfällt

## 2026-06-07

### Feature — PROJ-78: Toggle „Elektronisches SEPA-Mandat" (B2B + CORE separat)

Zwei unabhängige Per-EEG-Schalter steuern, ob das SEPA-Mandat-PDF den
elektronischen Audit-Trail-Block (§ 76 (3) EIWOG 2010) oder den klassischen
Datum/Unterschrift-Block rendert — getrennt für Basislastschrift (CORE)
und Firmenlastschrift (B2B). **Default beide FALSE** (klassische Variante),
weil die Rechtsbewertung der elektronischen Willenserklärung derzeit
geklärt wird; bis dahin soll kein EEG unbemerkt in die fragliche Variante
laufen. Die heute mittag mit PROJ-77 deployte B2B-Audit-Variante ist
damit bis zum aktiven Opt-in eines EEG faktisch stillgelegt.

**Toggles getrennt**, weil die Rechtsbewertung für Geschäftsleute (B2B)
anders ausfallen kann als für Verbraucher (CORE). Ein EEG könnte z. B.
B2B-Audit zulassen, weil hier ohnehin höhere Sorgfaltsannahme gilt,
während CORE weiterhin physisch unterschrieben werden muss.

**Backend:**
- Migration 000070: zwei neue Spalten `registration_entrypoint.sepa_mandate_core_audit_enabled BOOLEAN NOT NULL DEFAULT FALSE` und `…b2b_audit_enabled BOOLEAN NOT NULL DEFAULT FALSE` (eine kombinierte Migration, beide Spalten zusammen)
- Audit-Block-Render-Logik aus `pdf.GenerateCompany` in einen geteilten Helper `renderSEPAAuditBlock` extrahiert; klassischer Unterschriftsblock bleibt inline pro Generator (B2B + CORE haben unterschiedliche Layouts)
- CORE-SEPA-PDF (`pdf.Generate`) erhält den Audit-Block-Pfad neu — selbe Wortlaut-Variante wie B2B, mit derselben Gate-Bedingung `Toggle && AuditDaten vollständig`
- `buildSEPAMandateData` wählt anhand `app.Einzugsart` den passenden Toggle aus dem EEG und übergibt das Ergebnis als `SEPAMandateData.ElectronicMandateEnabled` an den Renderer
- Renderer-Check (Short-Circuit): `if data.ElectronicMandateEnabled && AuditTenant != "" && !AcceptedAt.IsZero() && AuditIP != ""`
- `SaveEEGSettings`-Signatur um beide Booleans erweitert; `PUT /api/admin/settings/eeg` akzeptiert die neuen Felder; `GET /api/admin/settings/eeg` liefert sie zurück
- Configexport-Schema erweitert (`*bool, omitempty`); Importer setzt nil → FALSE (konservativer Default für Pre-PROJ-78-Bundles); Diff zeigt beide Felder als separate Zeilen
- Resend (PROJ-70) und Activate-Mail-Trigger (PROJ-46/53) übernehmen automatisch den aktuellen Toggle-Stand der EEG — Toggle ist EEG-Policy, kein Antrags-Snapshot

**Frontend:**
- Zwei neue Toggles im Admin-Settings-Editor, jeweils im **Advanced-Modus** sichtbar:
  - **CORE-Audit-Toggle** im bestehenden `{isAdvanced && sepaMandateEnabled && (…)}`-Block neben „SEPA-Mandat erst beim Import senden" — nur sinnvoll wenn CORE-PDF überhaupt erzeugt wird
  - **B2B-Audit-Toggle** in einem **separaten** `{isAdvanced && (…)}`-Block direkt darunter — **NICHT** an `sepaMandateEnabled` gekoppelt (B2B-Mandate-PDFs werden unabhängig vom CORE-Toggle erzeugt, PROJ-74)
- Hint-Popover je Toggle erklärt § 76 (3) EIWOG-Hintergrund und die Wahlfreiheit pro Mandat-Typ
- `isAdvancedEEGSettingsActive` triggert auf jeden TRUE-Wert eines der beiden Toggles
- TypeScript-Typen: `EEGSettings.sepaMandateCoreAuditEnabled?`, `EEGSettings.sepaMandateB2BAuditEnabled?`, `EEGSettingsSavePayload.sepaMandateCoreAuditEnabled` (required), `…B2BAuditEnabled` (required)

**Tests:**
- PDF-Snapshot-Tests (`internal/pdf/generator_test.go`):
  - PROJ-77 B2B-Tests um `ElectronicMandateEnabled=true` ergänzt (Regression-Schutz)
  - NEU `Generate_AuditBlock_RenderedWhenAllFieldsSet` (CORE-Pendant)
  - NEU `Generate_AuditBlock_FallbackOnMissingIP` (CORE-Pendant)
  - NEU `Generate_AuditBlock_VerifyVerbToggle` (CORE-Pendant)
  - NEU `Generate_AuditBlock_IPv6` (CORE-Pendant)
  - NEU `GenerateCompany_ToggleFalse_FallsBackToClassic` (B2B-Toggle-Übersteuerung)
  - UMGEBAUT `Generate_ToggleFalse_IgnoresAuditFields` (ersetzt PROJ-77 `Generate_Core_IgnoresAuditFields`)
- Service-Layer-Tabellen-Test `TestBuildSEPAMandateData_PROJ78_ToggleMapping` mit 6 Permutationen `{core,b2b} × CoreToggle × B2BToggle`
- Frontend-Unit-Tests in `settings-mode.test.ts` für CORE-Toggle, B2B-Toggle und beide-Toggles-gleichzeitig

**Owner-Entscheidungen festgehalten:**
- Default beide FALSE für ALLE EEGs (Test-Betrieb erlaubt abrupten Cut; keine Backward-Compat-Sonderlogik für PROJ-77-Bestands-Audits)
- Spalten-Namenskonvention `sepa_mandate_*_audit_enabled` (innerhalb der `sepa_mandate_*`-Gruppe; nicht `electronic_*`)
- Service-Layer wählt pro `einzugsart`; Renderer bleibt mandatstyp-agnostisch
- Audit-Render-Helper geteilt, klassischer Block inline pro Generator (Layout-Unterschiede CORE/B2B)
- Service-Layer-Test als Tabelle, PDF-Tests als individuelle Funktionen mit klaren Failure-Lokationen

### Feature — PROJ-77: B2B-Mandat-Audit-Block (§ 76 (3) EIWOG 2010)
Im SEPA-Firmenlastschrift-Mandat-PDF (`einzugsart=b2b`) ersetzt ein
Audit-Trail-Text den klassischen Datum/Unterschrift-Block. Der Text
dokumentiert die elektronische SEPA-Zustimmung als formfreie
Willenserklärung gemäß § 76 (3) EIWOG 2010 — das Mitglied muss nicht
mehr physisch unterschreiben.

**Audit-Text** mit drei Platzhaltern:
- EEG-Name (`registration_entrypoint.eeg_name`)
- Zustimmungs-Zeitpunkt (`application.sepa_mandate_accepted_at`)
- IP-Adresse (`application.sepa_mandate_accepted_ip`, neu)

**Wortlaut-Variante** je nach `require_email_confirmation` der EEG:
„nach Verifizierung" (Bestätigungs-Link aktiv) vs. „nach Eingabe"
(ohne Bestätigung).

**Backend:**
- Migration 000069: neue Spalte `application.sepa_mandate_accepted_ip INET NULL`
- Public-Submit erfasst IP via bestehender `realIP`-Middleware
- Externe API erweitert um optionalen `submitterIp`-Body-Param
  (Server-zu-Server-Pattern: EEG-Integrator gibt End-User-IP mit)
- Validierung via `net.ParseIP`; ungültig → 400 mit Feld-Hinweis
- B2B-PDF-Renderer (`GenerateCompany`): Variant-Switch mit Kopfzeile
  „Elektronisch erteiltes Mandat (gem. § 76 (3) EIWOG 2010)" und
  `MultiCell`-Auto-Umbruch für IPv6-Adressen
- `UpdateTx` schützt die IP via `COALESCE` (Erst-Submit gewinnt)
- ResetImport behält den Audit-Trail (kein Cleanup)
- PROJ-70-Resync rendert das PDF mit der ursprünglichen Member-IP

**Excel-Export:** neues Field `sepa_mandate_accepted_ip` registriert;
Default per EEG-FieldConfig-Pattern hidden (DSGVO-minimal).

**Datenschutz-Erklärung** (`/datenschutz`) um expliziten EIWOG-Hinweis
ergänzt.

**Backward-Compat:** Bestandsanträge ohne IP fallen auf den klassischen
Datum/Unterschrift-Block zurück. Core-Mandat-PDF (`einzugsart=core`)
bleibt vollständig unverändert — Audit-Block ist B2B-spezifisch.

**Tests:** 5 neue PDF-Snapshot-Tests (Audit gerendert, IPv6, langer
Tenant-Name, Wortlaut-Wechsel, Fallback, Core-Regression). Alle 12
Pakete grün.

### Feature — PROJ-76: Vorstands-Genehmigungs-Workflow für Beitrittserklärung
Per-EEG-Toggle, der den Aktivierungs-Mail-Pfad umstellt. Hintergrund:
manche EEGs wollen die Beitrittsbestätigung nicht automatisch ans Mitglied
versenden, sondern durch den Vorstand formell genehmigen lassen
(Statuten-Anforderung Aufnahmebeschluss, Bedarf an unterschriebener
Bestätigung).

**Bei aktivem Toggle:**
- Beim Wechsel auf „Aktiviert" entfällt die Member-Beitrittsbestätigungs-
  Mail über die Plattform komplett.
- Stattdessen geht eine **Beitrittserklärung** (mit Vorstands-
  Signaturblock am Ende) an den EEG-Kontakt. Vorstand unterschreibt
  manuell und leitet ans Mitglied weiter.
- Das Mitglied wird über die reguläre eegFaktura-Core-Aktivierungs-Mail
  über seinen Status informiert (Core-Pfad, läuft unabhängig).
- **Sync hard-fail vor Commit**: bei fehlendem `contact_email` oder
  SMTP-Outage rollt der Status-Wechsel zurück, der Antrag bleibt im
  vorherigen Status. Admin sieht aussagekräftige Fehlermeldung.

**Download-Knopf im Antrags-Detail:** ein blauer Info-Block mit
Versand-Datum + „Beitrittserklärung herunterladen" macht das PDF
jederzeit on-demand verfügbar. Nützlich, wenn der Vorstand das
Dokument verlegt hat.

**Technisches:**
- Single PDF-Renderer mit Variant-Parameter (kein Code-Duplikat).
- Separate Spalte `application.board_declaration_sent_at` neben
  `activation_notification_sent_at` — saubere semantische Trennung der
  Mail-Events; bei ResetImport werden beide Spalten synchron auf NULL
  gesetzt.
- Bug-Fix als Beifang: `activation_notification_sent_at` war im
  ResetImport-Pfad bisher **nicht** zurückgesetzt — Re-Aktivierungen im
  Auto-Modus hätten keine Mail mehr versandt. Mit PROJ-76 mitgefixed.
- Toggle ist Teil des PROJ-67-Awareness-Triggers (Erweitert-Modus).
- Configexport (PROJ-61) toleriert Pre-PROJ-76-Bundles (Schema-Feld
  ist `*bool, omitempty`).
- Migrations 000067 + 000068 (zwei `ALTER ADD COLUMN`, beide
  nicht-blocking auf PostgreSQL).

PROJ-65 (Vorstands-Signaturblock im bestehenden PDF, Planned) wird
durch PROJ-76 vollständig abgedeckt und ist auf **Superseded** gesetzt.

## 2026-06-06

### UX — PROJ-75: SEPA-Einwilligungs-Checkbox in der Bankverbindungs-Card

Tester-Wunsch 2026-06-06: Die SEPA-Einwilligungs-Checkbox im öffentlichen
Anmeldeformular saß bisher im allgemeinen Einwilligungsblock — weit weg
von den Konto-Eingabefeldern. Neuer Platz: direkt unter den
Eingabefeldern IBAN/Kontoinhaber:in/Bankname in der Bankverbindungs-Card.

Außerdem zeigt der neue Text den konkreten EEG-Namen und die Creditor-ID,
die aus dem Public-Registration-Config-Payload kommen (Backend liefert
`eegName` und `creditorId` neu im
`GET /api/public/registration/{rc_number}`-Endpoint).

Fallback-Verhalten: wenn EEG noch keinen PROJ-32-Sync gemacht hat,
greift ein generischer Text ohne Namen; die Creditor-Zeile wird
ausgeblendet, wenn die ID leer ist. Sichtbarkeits-Bedingung der Checkbox
bleibt unverändert (`sepaMandateEnabled=false` = Online-Zustimmungs-
Lösung).

### Fix — PROJ-74: B2B-Mandate trotz `SEPAMandateEnabled=false` + Hart-Fail-Schutz
Aufgedeckt durch Tester-Befund 2026-06-06: bei `SEPAMandateEnabled=false`
sperrte `buildSEPAMandateData` ALLE PDF-Generierungspfade — auch B2B.
Das war für Core korrekt (Online-Zustimmung als Fallback), für B2B aber
ein rechtswidriger Zustand: SEPA-Regelwerk erlaubt für die Firmenlastschrift
keine reine Online-Zustimmung.

Gate-Logik in `buildSEPAMandateData`:
- `einzugsart="b2b"` → Toggle wird ignoriert, nur Stammdaten-Vollständigkeit zählt.
- `einzugsart="core"` → heutiges Verhalten unverändert (Toggle muss aktiv sein).
- `einzugsart="kein_sepa"` oder leer → kein Mandat.

`MissingMandateFields` ist seit dem Fix ein reiner Daten-Check (frühere
Frühe-Rückgabe bei `!SEPAMandateEnabled` entfällt) und ist als exportierte
Helper-Funktion auch im `importing`-Package verfügbar.

**Hart-Fail im Pre-Import-Check** (Status-Wechsel `approved → imported`):
fehlen für einen B2B-Antrag EEG-Stammdaten, lehnt
`POST /api/admin/applications/{id}/import` den Status-Wechsel mit
`409 Conflict` ab und nennt die fehlenden Felder. Der Antrag bleibt im
vorherigen Status, bis die Stammdaten gepflegt sind. Für Core-Anträge
bleibt es bei Skip+Warn (Online-Zustimmung als Fallback). Der Resync-Pfad
(PROJ-70) erhält dieselbe Hart-Fail-Logik mit präziserer Fehlermeldung.

**Settings-UI-Klarstellung:**
- Hint-Popover am Toggle „SEPA-Mandat von der EEG bereitstellen": klärt,
  dass der Schalter nur Core-Mandate (Privat) steuert und B2B-Mandate
  unabhängig davon erzeugt werden.
- Hint-Popover am Toggle „SEPA-Mandat erst beim Import senden": klärt,
  dass das Versand-Timing nur Core-Anträge betrifft.
- Warn-Banner „Stammdaten unvollständig" erscheint künftig auch bei
  `SEPAMandateEnabled=false`, sofern Pflichtfelder fehlen — mit
  Konjunktiv-Text „Falls Sie B2B-Anträge bearbeiten…".

### Cleanup — PROJ-73: Verwaisten EEG-Toggle `use_company_sepa_mandate` entfernt
PROJ-14 hatte den Toggle eingeführt, um pro EEG zu entscheiden, ob
Unternehmen/Vereine das B2B-Mandat-PDF statt des Core-Mandats erhalten.
PROJ-48 ersetzte diese Auto-Mapping-Logik durch das per-Antrag-
`einzugsart`-Modell — der EEG-Toggle blieb seither funktionslos im
Settings-UI und verwirrte Admins, die ihn umlegten und beobachteten,
dass nichts passierte.

**Migration 000066** droppt `registration_entrypoint.use_company_sepa_mandate`.
Bestehende `=true`-Werte gehen verloren — verlustfrei, weil der Toggle
keine Domain-Wirkung hatte. Der Schalter ist aus dem Settings-UI und
allen Backend-/Frontend-Schichten entfernt. Backup-Imports aus
PROJ-61 (Config-Export-Bundles) tolerieren das alte Feld weiterhin —
es wird beim Decoder ignoriert. `PROJ-14`-Spec auf **Superseded**
markiert mit Verweis auf das aktuelle `einzugsart`-Modell.

## 2026-05-29

### Feature — PROJ-64: Faktura-Handover-Billing-Trigger

Schließt die Lücke zwischen dem geplanten Quartals-Verrechnungs-Modell
(zählt neu an eegFaktura übergebene Anträge) und dem Excel-Export, der
1:1 das eegFaktura-Import-Template liefert. Ein Admin, der das xlsx
nutzt statt unseren `POST /import`-Endpoint, wäre bisher nicht
verrechnet worden.

Neue Spalte `application.faktura_handover_at TIMESTAMPTZ` (Migration
`000057_add_faktura_handover_at`). Wird vom ersten der beiden Wege
gesetzt — erfolgreicher Core-Import ODER Download des Faktura-Format-
Excel — und ist idempotent (`SetFakturaHandoverAtIfEmpty`). Spätere
Downloads oder Re-Imports lassen den Wert unverändert; jeder Antrag
zählt im Billing maximal einmal. Backfill in der Migration: bestehende
`imported_at IS NOT NULL`-Anträge bekommen denselben Timestamp, damit
Pre-PROJ-64-Imports nicht versehentlich als neu billbar gewertet
werden. Partial-Index `idx_application_faktura_handover_at` optimiert
die geplante Quartals-Billing-Query.

Code-Pfade:

- `internal/importing/import_service.go::Import()` setzt
  `faktura_handover_at = importFinishedAt` nach erfolgreichem Core-POST.
  Best-effort: ein Persist-Fehler bricht den Import nicht ab — ein
  späterer Trigger holt den Wert nach.
- `internal/application/admin_service.go::ExportApplicationExcel()` setzt
  `faktura_handover_at = NOW()` nach erfolgreicher xlsx-Generierung,
  bevor die Datei an den Caller geht.

`imported_at` bleibt für die Status-Logik (Reset-Erkennung, Audit,
Mail-Templating) unverändert; es spiegelt nur noch den Onboarding-
Workflow, nicht mehr den Billing-Trigger. Die geplante Quartals-Cron
schwenkt von `imported_at IS NOT NULL` auf
`faktura_handover_at IS NOT NULL`.

Frontend (`admin-application-detail.tsx`):

- Marker-Zeile im Detail-Header („An eegFaktura übergeben am …, für
  die Verrechnung berücksichtigt"), sichtbar wenn `fakturaHandoverAt`
  gesetzt ist.
- Confirmation-AlertDialog vor dem ERSTEN Excel-Download. Klärt den
  Admin auf, dass der Download als Übergabe vermerkt wird und
  verweist auf die Datenweiterleitung (PROJ-60) als nicht-billbare
  Alternative für reine Backup-/Audit-Use-Cases. Bei wiederholten
  Downloads (`fakturaHandoverAt != null`) wird der Dialog
  übersprungen.

Specs: `features/PROJ-64-faktura-handover-billing-trigger.md`.

### Feature — `approved → rejected` Transition
Tester-Wunsch: „Ein Mitglied das genehmigt wurde kann ich ja nicht löschen!
Kann man es einbauen das wenn ein Import zurückgesetzt wurde die Option
Ablehnen angeboten wird?" — Genau. Vorher hatte `adminTransitions` gar keinen
`approved`-Key auf der Ausgangsseite; nach einem `POST /reset-import` saß der
Antrag in `approved` ohne Möglichkeit, ihn final abzulehnen.

Neu in `internal/application/admin_service.go::adminTransitions`:
`approved → rejected` mit Pflicht-Grund (greift den vorhandenen
`requiresReason`-Hook ab). `member_number` muss nicht gesondert geleert
werden — `ResetImportTx` nullt sie schon beim Reset, und vor dem ersten
Import ist sie ohnehin NULL.

Frontend: `admin-status-actions.tsx` zeigt im `approved`-Block jetzt einen
destructive „Ablehnen"-Button neben „In eegFaktura importieren" und
„Manuell aktivieren …". Klick öffnet den bestehenden Rejection-Dialog mit
Pflicht-Grund.

Vier Regression-Guards in `application_service_test.go::TestAdminTransition_*`
decken `approved → rejected` (erlaubt), `approved → approved` (verboten,
keine versehentliche Self-Transition), `approved → imported` (bleibt dem
dedizierten Import-Endpoint vorbehalten) und `rejected → *` (terminal) ab.

## 2026-05-28

### Fix — Import-Pfad: Mandatsreferenz + Mandatsdatum fehlten im Core

Tester-Befund: „Sepa Daten muss man aber in EEGFaktura Händisch nachtragen. Is
aber so gedacht oder?" Antwort: nein, war ein Bug. Bei den at-import-Mandat-
Pfaden (`einzugsart=b2b` und `einzugsart=core` mit `sepa_mandate_at_import=true`)
hat das Onboarding die Mandatsreferenz aus der Mitgliedsnummer und das Datum
aus dem Importzeitpunkt zwar korrekt für das lokale SEPA-Mandat-PDF abgeleitet,
aber **erst nach** dem `POST /participant`-Call. Im Core landeten leere Werte;
der Admin musste sie händisch in eegFaktura nachtragen.

Reihenfolge vorher:

1. `Import()` baut Payload aus DB-Stand → mandate_reference + mandate_date sind NULL.
2. Core erhält das Payload mit leerem `accountInfo.mandateReference` / `mandateDate`.
3. Async-Goroutine `SendPostImportNotification` setzt **danach** die Werte lokal,
   baut das PDF, schickt die Mail. Keine Re-Sync in den Core.

Fix:

- Neuer Helper `shouldDeriveMandateAtImport(app, ep)` in
  `internal/importing/import_service.go` zentralisiert das Gate. Trigger ist
  `(einzugsart=b2b OR core+SEPAMandateAtImport)` und `SepaMandateAccepted=true`.
- `Import()` ruft das Gate jetzt VOR `BuildPayload`. Bei Treffer werden
  mandate_reference (= MemberNumber) und mandate_date (= `importStartedAt`)
  via `SetMandateReferenceIfEmpty` und neuem `SetMandateDateIfEmpty`
  persistiert und in den in-memory `app` gespiegelt — `BuildPayload` reicht sie
  durch in `accountInfo`.
- `SetMandateDateIfEmpty` ist neu; bisheriges `SetMandateDate` setzte unbedingt
  `NOW()` und hätte den Import-Wert sofort wieder überschrieben.
  `SendPostImportNotification` nutzt jetzt die IfEmpty-Variante → idempotent.
- Submit-Pfad (`core + sepa_mandate_at_import=false`, PROJ-12) bleibt unverändert:
  Der Member bekommt die Referenz erst beim activated-Übergang via
  Hinweis-Block in der Beitrittsbestätigungs-Mail kommuniziert; persistiert
  wird sie erst, wenn der signierte Papier-Mandat zurückkommt und der Admin
  sie selbst einträgt. Das ist by-design.

Bestandsanträge, die VOR diesem Fix importiert wurden: die Werte sind in der
Onboarding-DB, fehlen aber im Core. Korrektur entweder via `reset-import +
re-import` (überschreibt den Core-Datensatz vollständig), oder durch
manuelles Eintragen im eegFaktura-Frontend.

Fünf Regression-Guards in `payload_test.go::TestShouldDeriveMandateAtImport_*`
decken alle Trigger-Kombinationen ab.

### Fix — Admin-Edit: „Zusatzangaben"-Karte fehlte komplett
Tester-Befund: „beim editieren in Admin kann man Zusatzdaten — Beitritts-
Datum als Admin nicht bearbeiten?" Korrekt — und nicht nur das
Beitrittsdatum: die gesamte Zusatzangaben-Karte (membership_start_date,
persons_in_household, heat_pump, electric_vehicle inkl. Count/Km,
electric_hot_water, cooperative_shares_count, network_operator_authorization)
war in der Admin-Detail-Ansicht sichtbar, aber im Edit-Formular gar nicht
vorhanden. Backend-DTO (`AdminUpdateApplicationRequest`) hatte die Felder
ebenfalls nicht; `UpdateAdminTx` schrieb sie nicht in die DB. Drei Schichten
hatten denselben blinden Fleck.

Follow-up am gleichen Tag: Erstversion zeigte ALLE Felder unabhängig von
der EEG-Field-Config. Tester hat zurecht reklamiert, dass eine EEG mit
`membership_start_date = hidden` das Feld im Edit-Dialog trotzdem sah —
inkonsistent zum Public-Form. Folgekorrektur: AdminEditForm zieht jetzt
`getRegistrationConfig(rcNumber)` und rendert ein Feld nur, wenn dessen
state ≠ `hidden` ist. `admin_only` zählt als sichtbar (das ist genau der
Sinn dieses States: nur im Admin editierbar). Hidden-Felder werden im
Payload nicht mitgesendet — Bestandswerte bleiben erhalten.

Fix:

- **Backend** (`internal/shared/requests.go`,
  `internal/application/admin_service.go`,
  `internal/application/application_repo.go`): Felder zum DTO ergänzt;
  Pointer-Sentinel-Semantik (omittet = unverändert, explizit = setzen).
  `AdminUpdateApplication` ruft jetzt `clearEVDetailsIfDisabled(app)` wie
  der Public-Update-Pfad, sodass E-Auto-Count/Km serverseitig genullt
  werden, wenn der Toggle aus ist. `network_operator_authorization_at`
  wird wie im Public-Pfad nur beim First-Grant-Übergang gesetzt
  (false→true), nicht beim Wieder-Entfernen — Audit-Spur bleibt.
  `UpdateAdminTx` schreibt jetzt 11 zusätzliche Spalten.

- **Frontend** (`src/lib/api.ts`, `src/components/admin-edit-form.tsx`):
  TS-Typen ergänzt; neue „Zusatzangaben"-Section zwischen Adresse und
  Zählpunkte mit Date-Input, Number-Inputs und Checkboxes. E-Auto-Sub-
  Felder werden nur gerendert, wenn der Toggle aktiv ist. Popover-Hinweis
  zur Audit-Semantik der Netzbetreiber-Vollmacht.

Bekannter pre-existing Gap (nicht in diesem Fix gelöst):
`cooperative_shares_count` wird auch vom Public-Update-Pfad
(`UpdateApplication`/`UpdateTx`) nicht geschrieben — nur Create + (jetzt)
Admin-Update setzen ihn. Wenn ein Member im `needs_info`-Status seine
Anteilszahl ändern soll, müsste das auch dort nachgezogen werden.

### Fix — Aktivierungs-Mail: Mandatsreferenz-Hinweis fälschlich bei Online-Zustimmung
Tester-Befund: Nach Status „aktiv" bekam ein Mitglied die Beitritts-
bestätigungs-Mail mit dem Hinweis-Block „SEPA-Lastschriftmandat —
Mandatsreferenz: 395. Bitte ergänze diese auf dem Mandatsformular, das
wir dir bei der Eingangsbestätigung zugeschickt haben." — obwohl die
EEG keinerlei Papier-Mandat ausstellt (`sepa_mandate_enabled = false`)
und das Mitglied online zugestimmt hatte. Es gibt also gar kein
Mandatsformular, auf dem etwas zu ergänzen wäre.

Root cause in `internal/mail/service.go::buildActivationData`: die
Hint-Gate vergaß den `SEPAMandateEnabled`-Check und triggerte für
jede Submit-Pfad-Mandatsannahme im `einzugsart=core`-Fall.

Fix: zusätzliches Gate `ep.SEPAMandateEnabled` ergänzt. Der Hinweis
erscheint nun nur noch, wenn (a) Mandat erteilt, (b) die EEG ein
Papier-Mandat-PDF ausstellt, (c) es per Submit-Pfad ohne Referenz
versendet wurde, (d) jetzt eine Mitgliedsnummer als Referenz vergeben
ist. Drei neue Regression-Guards in `service_test.go` decken die
Online-Consent-, Papier-Mandat- und AtImport-Variante ab.

## 2026-05-27

### Fix — PROJ-61 Bundle-Import: UI-Refresh nach Apply

Tester-Befund: ein Bundle-Import schrieb 30 fieldConfig-Einträge
sauber in die DB (Backend-Log bestätigt: `input=30 inserted=30`),
aber die Settings-Page zeigte weiter die alten Werte —
„jungfräuliche Formularfelder", obwohl die DB den neuen Stand hatte.

Root cause war rein UI-seitig: `settings/page.tsx` lud die FieldConfig
nur einmal beim EEG-Select (`useEffect [selectedRc, accessToken]`).
Nach einem Apply gab es keinen Refresh-Trigger; offene Tabs hielten
ihren bereits geladenen Pre-Apply-Snapshot fest. Dass der Tester
Einleitungstext + Rechtsdokumente als „übernommen" sah, lag
vermutlich daran, dass er diese Tabs zum ersten Mal nach dem Apply
öffnete — die Fetches passierten beim Tab-Mount mit den neuen Daten.

Fix in `src/app/admin/settings/page.tsx`:
- Neuer `applyEpoch`-Counter (init 0), nach Apply um 1 erhöht.
- `useEffect`-Dependency für fieldConfig erweitert um `applyEpoch`
  → Re-Fetch ohne Tab-Wechsel.
- Jede Tab-Inhalt-Komponente (`AdminEEGSettingsEditor`,
  `AdminIntroTextEditor`, `AdminFieldConfigEditor`,
  `AdminLegalDocumentsEditor`, `DataExportSection`) bekommt
  `key={'<tag>-${applyEpoch}'}` → React remounted nach Apply, jeder
  Sub-Editor lädt seine Daten frisch.
- `ConfigImportExportSection` erweitert um optionalen `onApplied`-
  Callback, von `handleApplied` nach Toast aufgerufen.

Backend-Diagnose-Logging aus `6c9fea2` bleibt drin — hat hier den
entscheidenden Hinweis gegeben („persisted: 30") und ist auch für
zukünftige Drift-Befunde gegen `knownConfigurableFields` nützlich.

### Fix — Tester-Feedback-Bundle 2026-05-27

Vier Befunde aus dem nächsten Test-Lauf, alle wieder zurück auf das
Anti-Pattern „parallele Code-Pfade die in Sync bleiben sollten"
(Memory `feedback_shared_helpers_for_parallel_paths`).

**1. „Verbrauch Prognose" verschwand nach Aktivierung im Admin-Tool.**
Tatsächliche Ursache: jede Admin-Edit-Speicherung wischte stillschweigend
**neun** Meter-Felder. `AdminUpdateApplication` baute ein Meter-Struct-
Literal ohne PROJ-45-Felder (GenerationType, BatterySizeKwh,
InverterManufacturer, InverterPowerKw) UND ohne PROJ-49-Energie-Felder
(Verbrauch Vorjahr/Prognose, Einspeisung Prognose, PV-Leistung,
Einspeiselimit + Wert, Speichersteuerung-akzeptabel). Da `CreateBulkTx`
die Meter komplett ersetzt, war ein einziger Save genug. Dieselbe
Lücke im public `UpdateApplication` (etwas kleinere Felder-Schnittmenge).

**2. „Verbrauch Prognose" auch im Beitrittsbestätigungs-PDF weg.**
Gleiche Ursache wie 1 — der Wipe war in der DB. Nach Re-Edit erscheinen
die Werte wieder.

**3. Beitrittsbestätigungs-Mail wurde nach Aktivierung nicht versendet.**
Wenn die Aktivierung über den **Activation-Check-Batch** (PROJ-46 Stage D,
EEG-Mode `participant_active` oder `any_meter_registration_started`)
lief, transitionierte `ImportService.markActivated` nur den DB-Status
plus Status-Log — **rief `SendActivationNotification` nie auf**. Nur
der Admin-Klick-Pfad in `admin_service.go:643` machte den Send.

  Fix: `CheckActivations` liefert jetzt `ActivatedIDs` (internal-only,
  JSON-`-`). Der HTTP-Handler dispatcht `SendActivationNotification`
  per ID nach dem Batch-Lauf. Idempotent auf
  `activation_notification_sent_at`, also keine Doppel-Sends bei
  wiederholten Batches.

**4. PDF: „SEPA-Ermächtigung: Per E-Mail" obwohl online zugestimmt.**
`approvalSepaMandateType` und `resolveSepaMandateType` (zwei identische
Funktionen — das Anti-Pattern wieder) mappten `!SEPAMandateEnabled` auf
„Per E-Mail" ohne Rücksicht auf `SepaMandateAccepted`. Aber: wenn die
EEG kein Onboarding-PDF-Mandat anbietet UND das Mitglied die Online-
Checkbox angekreuzt hat, sollte „Online-Zustimmung erteilt" stehen.

  Fix: beide Duplikate ersetzt durch `mail.ResolveSepaMandateType` (eine
  Funktion, exported). Logik in der korrekten Reihenfolge:
  - `einzugsart=kein_sepa` → „Kein SEPA"
  - `!SepaMandateAccepted` → „Per E-Mail" (ausstehend)
  - `!SEPAMandateEnabled && Accepted` → „Online-Zustimmung erteilt" (NEU)
  - `Enabled && Accepted && b2b` → „Firmenlastschrift"
  - sonst → „Basislastschrift"

**Nachhaltige Prävention (zentraler Helper):** neuer
`BuildMeteringPointFromRequest(req, normalized, now)` in
`internal/application/application_service.go` ist jetzt die einzige
Stelle, an der ein `shared.MeteringPoint` aus dem Request gebaut wird.
Alle drei Pfade (CreateApplication, UpdateApplication,
AdminUpdateApplication) routen dadurch. Neue persistierte Meter-Felder
müssen genau einmal ergänzt werden; Drift ist strukturell unmöglich.
Analog `mail.ResolveSepaMandateType` für die SEPA-Variante.

Tests: 5 × `TestResolveSepaMandateType_*` decken jede Wire-Variante;
2 × `TestBuildMeteringPointFromRequest_*` sweepen alle persistierten
Felder (Regression-Guard) und prüfen den Participation-Factor-Default.

### Fix — Tester-Feedback-Bundle 2026-05-26

Drei eng verwandte Befunde aus dem Test-Feedback, alle ausgelöst von
parallelen Code-Pfaden, die dieselbe Datenstruktur bauen sollten und
mit der Zeit auseinanderdrifteten.

**1. Admin-Detail zeigte konfigurierbare Felder nicht.**
Beitrittsdatum, Personen im Haushalt, Wärmepumpe, E-Auto (+ Anzahl /
Jahres-km), Warmwasser elektrisch — die Mitglieds-Submit-Mail rendert
sie, das Admin-Detail-UI nicht. Backend liefert sie auch in der
Detail-Response (`shared.Application` mit json-Tags), aber das
TypeScript-`AdminApplicationDetail`-Interface listete sie nicht. Neue
„Zusatzangaben"-Karte rendert nur die Felder mit Werten (so bleibt
sie für EEGs ohne diese Konfiguration unsichtbar).

**2. Resend-Bestätigungsmail rendert „nur den Namen".**
`SendMemberConfirmation` (Admin-Button „Bestätigung erneut senden")
befüllte 12 von ~25 `memberTemplateData`-Feldern — die initiale
`SendSubmissionEmails` befüllt alle 25. Der Drift war über mehrere
PROJ-Iterationen entstanden.

  Fix: `buildMemberMailData(app, mps, ep, hasAttach, consents, url)`
  als Single-Source-of-Truth; beide Pfade routen dadurch. Neue Felder
  am Template müssen jetzt nur an einer Stelle ergänzt werden;
  zukünftiger Drift ist strukturell unmöglich.

  Signatur-Erweiterung: `SendMemberConfirmation(app, meteringPoints,
  entrypoint, consents)`. Das SEPA-PDF wird beim Resend bewusst NICHT
  neu generiert (würde eine neue Mandatsreferenz vergeben, was wir
  post-submit nie wollen). `ResendMemberConfirmation` in
  `admin_service.go` lädt MeteringPoints + Consents zusätzlich.

**3. Beitrittsbestätigung-PDF nicht mehr herunterladbar nach
Aktivierung.** Selber Befund wie Commit `3aa3444` (gleicher Tag) —
PROJ-46-Post-Import-States waren nicht in der Status-Allow-Map.
Bereits gefixt, wartet auf Helm-Upgrade.

**Erkenntnis (Memory `feedback_shared_helpers_for_parallel_paths.md`):**
Wenn zwei Code-Pfade dieselbe Datenstruktur bauen sollen, IMMER über
einen gemeinsamen Helper. Drei Bugs an drei Tagen (Generation-Label,
Resend-Mail-Felder, PDF-Status-Map) — alle aus dem gleichen Anti-
Pattern „zwei Struct-Literale die in Sync bleiben sollten".

## 2026-05-25

### Fix — Stammdaten-Sync: EEG-Name aus `description` statt `name`

Im Admin-Bereich „Stammdaten" zeigte das Feld **EEG-Name** den kurzen
internen Handle aus dem Core (z.B. `EEG-TEST`) statt der
beschreibenden Bezeichnung (`Testenergiegemeinschaft EEG 1234`).
Ursache: der GraphQL-Sync hat `eeg.name` gelesen — dieses Feld ist
aber im Core ein technischer Handle ≙ `rcNumber`. Die Klar-Bezeichnung
liegt in `eeg.description`.

- `internal/coreclient/eeg_master_data.go` — `EEGMasterData.Name` →
  `Description` (DTO-Feld umbenannt, JSON-Tag `description`).
- `internal/http/admin.go` — beide Konsumenten umgezogen:
  - `SyncFromCore` persistiert `core.Description` in
    `registration_entrypoint.eeg_name`.
  - `buildEEGSettingsComparison` (Synchron-Banner / Diff) vergleicht
    ebenfalls gegen `Description`.
- `docs/domain-model.md` — Quell-Feld auf `eeg.description` aktualisiert.

Bestandsdaten in `eeg_name` werden beim nächsten Klick auf „Aus
eegFaktura aktualisieren" automatisch korrigiert.

### Fix — Core-Import: Netzbetreiber pro Zählpunkt
Im `POST /participant`-Payload an den eegFaktura-Core fehlten die
Netzbetreiber-Felder pro Zählpunkt komplett. Im Core-UI hatten die
Zählpunkte des importierten Mitglieds keine Operator-Zuordnung; das
nachgelagerte EDA-Routing hatte keine Adressierung.

Auflösung folgt dem E-Control-Standard: `gridOperatorId` sind die
ersten 8 Zeichen der Zählpunktnummer (`AT` + 6-stelliger Code, z.B.
`AT003000` = Netz Oberösterreich). `gridOperatorName` wird im
Import-Moment gegen den neuen `GET /api/eeg/gridoperators`-Lookup
des Cores aufgelöst. **Jeder Zählpunkt wird unabhängig aufgelöst** —
zwingend für BEGs (Bürgerenergie­gemeinschaften), deren Zählpunkte
über mehrere Netzgebiete verteilt sein können.

Weder ID noch Name werden lokal persistiert; beide werden pro Import
neu abgeleitet. Best-effort-Lookup: wenn `/eeg/gridoperators` nicht
erreichbar ist, läuft der Import mit Id-only weiter (Name bleibt
leer), statt den Import abzubrechen.

Touchpoints:
- `internal/importing/payload.go` — `GridOperatorID/Name`-Felder +
  `deriveGridOperatorID`-Helper auf `CoreMeteringPoint`.
- `internal/coreclient/core_client.go` — `ListGridOperators` auf
  `CoreClient`-Interface + `HTTPCoreClient`-Implementierung gegen
  `GET /api/eeg/gridoperators`.
- `internal/importing/import_service.go` — Operator-Map einmal pro
  Import vor `BuildPayload` ziehen.
- `internal/importing/payload_test.go` — neue Tests für
  GridOperator-Ableitung über mehrere Netzgebiete (inkl.
  malformed-Meter) und nil-Map-Fallback.

Feature-Idee notiert (Backlog `docs/FEATURE-IDEAS.md`): bei regionalen
EEGs prüfen, ob die Operator-ID des Zählpunkts überhaupt im Netzgebiet
der EEG liegt — verhindert Fehl-Anmeldungen. BEGs bleiben ausgenommen.

#### Sackgasse: Meter-Tarif-Casing — snake_case war richtig

Parallel wurde der JSON-Tag `tariff_id` (snake_case) auf
`CoreMeteringPoint.TariffID` kurzzeitig auf camelCase `tariffId`
umgestellt, weil der lokale Core-Mirror (`model.MeteringPoint`)
camelCase deklariert. Der deployte Core nimmt aber tatsächlich
snake_case auf Meter-Ebene (verifiziert via Prod-Payload des Owners
nachträglich) — die Änderung hat den Meter-Tarif beim Import gedroppt
und wurde noch am selben Tag revertiert.

Lesson learnt: der lokale Core-Mirror weicht vom deployten Core ab
(siehe Memory `project_myeegfaktura_source.md`). Bei Wire-Feldern
zählt eine echte Prod-Payload mehr als die Mirror-Struct-Tags.

## 2026-05-24

### PROJ-63 — Follow-up: Firmenbuchnummer-/UID-Label-Alignment

Owner-Beobachtung im Test-Deploy: die Firmenbuchnummer-Zelle saß ein
paar Pixel über der UID-Zelle. Ursache war der `flex items-center gap-1`-
Wrapper um das UID-Label (für den Info-Icon-Popover) — die Nachbar-
Zelle ohne Wrapper hatte minimal andere Vertikal-Metriken.

Fix: Firmenbuchnummer-Label in dieselbe Flex-Struktur gewickelt (ohne
Icon-Slot), damit beide Grid-Cells strukturgleich rendern und pixelgenau
alignen. Spec PROJ-63 um „Open Follow-ups" (Screenshots nachziehen)
ergänzt.

### PROJ-63 — USt-Pflicht-Checkbox bei Unternehmen + Verein
Frontend-only Refactor als saubere Lösung für den PROJ-62-Follow-up:
„leere UID = Kleinunternehmer" ist mehrdeutig, weil auch Firmen mit
UID Kleinunternehmer sein können. Statt einer DB-Spalte gating eine
UI-Checkbox das UID-Eingabefeld:

- **`src/components/registration-form.tsx`**: Checkbox „Das Unternehmen
  / Der Verein ist umsatzsteuerpflichtig (Regelbesteuerung)" für
  `memberType ∈ {company, association}`. Default unchecked
  (Kleinunternehmer). UID-Feld nur sichtbar wenn Checkbox aktiv;
  dann Pflicht (Zod-superRefine). `onMemberTypeChange` resettet
  Toggle bei Wechsel auf Nicht-Org-Typ oder auf `municipality`.
- **`src/components/admin-edit-form.tsx`**: Spiegel-Verhalten via
  lokales `useState`, initialisiert aus `application.uidNumber` (truthy
  ⇒ Toggle an). Backwards-kompatibel zu Bestandsanträgen.
- **Gemeinde bewusst ausgeschlossen**: dort wird USt pro Zählpunkt
  (Hoheitsbereich vs. BgA, PROJ-59) differenziert; ein pauschaler
  Toggle wäre irreführend.
- **Kein DB-Touchpoint, kein Backend-Touchpoint, keine Migration.**
  Status „Kleinunternehmer" bleibt implizit aus `uid_number IS NULL`
  ableitbar wie heute. Externe API-Aufrufer unverändert.
- **`tests/PROJ-7-member-types.spec.ts`** AC-13..AC-15: Default-Hidden-
  Zustand, Toggle reveals + macht UID pflicht, Untick cleart UID.

`tsc --noEmit` und `go build ./...` grün.

### PROJ-62 — Follow-up: USt-Hints aus Mitgliedstyp-Dropdown entfernt
Owner-Feedback: USt-Sätze in der Auswahlbox sind irreführend, da
Kleinunternehmerregelung und UID-Vorhandensein orthogonal sind (auch
Firmen mit UID können Kleinunternehmer sein). Die tatsächliche USt-
Einordnung ergibt sich aus den Folgefeldern und wird in der Abrechnung
geklärt.

- **`src/components/registration-form.tsx`**: `MEMBER_TYPE_OPTIONS`
  liefert nur noch `value` + `label` (kein `hint` mehr). `SelectItem`-
  Render zeigt nur das Label, ohne den `(… % USt.)`-Suffix.
- **`tests/PROJ-7-member-types.spec.ts`** AC-3: Assertion auf „13 %
  USt." / „20 % USt." im Listbox entfernt — stattdessen Prüfung, dass
  alle 5 erwarteten Mitgliedstyp-Labels als Options sichtbar sind.
- **`docs/user-guide/02-member-registration.md`**: USt.-Hinweis-Spalte
  aus der Mitgliedstyp-Tabelle entfernt, erklärender Satz angepasst.
- **`docs/user-guide/changelog.md`**: Eintrag „USt.-Hinweise im Dropdown
  vereinheitlicht" auf „… entfernt" reformuliert.

### PROJ-62 — Frontend: sole_proprietor entfernt
Build-Failure-driven Refactor analog zum Backend, gesteuert über
`tsc --noEmit`. 5 Frontend-Touchpoints aus AC-FE6:

- **`src/lib/api.ts`**: `MemberType`-Union von 6 auf 5 Werte reduziert
  (sole_proprietor raus). `CONFIGURABLE_FIELDS`-Hint für
  `persons_in_household` aktualisiert (Kleinunternehmer aus der
  Organizations-Liste entfernt).
- **`src/components/registration-form.tsx`**:
  - `MEMBER_TYPE_OPTIONS`-Konstante: sole_proprietor-Eintrag raus,
    Reihenfolge auf Privat → Landwirt → Unternehmen → Gemeinde → Verein.
    USt-Hint für Unternehmen auf „0 % oder 20 % USt." erweitert.
  - Zod-Enum auf 5 Werte reduziert.
  - Org-Label-Branch: sole_proprietor → „Firmenbezeichnung" entfernt;
    company nutzt Default „Firmenname".
  - UID-Pflicht-Validierung bei company entfernt — UID + Firmenbuch-
    nummer sind beide optional.
  - UID-Form-Label: `*`-Markierung entfernt.
  - UID-Hilfe-Text-Popover erweitert um „Leer lassen, wenn unter die
    Kleinunternehmerregelung nach § 6 Abs 1 Z 27 UStG (umsatzsteuer-
    befreit)".
- **`src/components/admin-edit-form.tsx`**: `SelectItem` für
  sole_proprietor entfernt, Reset-Branch in `onMemberTypeChange` zur
  Org-Default-Logik konsolidiert.
- **`src/components/admin-application-detail.tsx`**:
  - `MEMBER_TYPE_LABELS`-Eintrag entfernt + Reihenfolge umgestellt.
  - UID-Field-Conditional entfernt (wird jetzt für alle Org-Typen
    angezeigt, auch wenn leer = Kleinunternehmer).
- **Tests** (`tests/PROJ-7-member-types.spec.ts`):
  - AC-2-Label „Privatperson / Kleinunternehmer" → „Privatperson"
  - AC-3-USt-Hint-Erwartung: „0 % USt." einzelner Check entfernt
    (jetzt im kombinierten „0 % oder 20 % USt."-Hint enthalten)
  - AC-11 invertiert: company mit leerer UID + leerer Firmenbuch-
    nummer muss jetzt **erfolgreich** submitten (Kleinunternehmer-Pfad)

`npm run build` läuft sauber durch. `tsc --noEmit` ohne Fehler.

### PROJ-62 — Backend: Mitgliedstypen Kleinunternehmer + Unternehmen zusammenführen
`sole_proprietor` (PROJ-28) wird mit `company` verschmolzen. UID-Nummer
wird optional — leer impliziert Kleinunternehmerregelung
(§ 6 Abs 1 Z 27 UStG). Frontend folgt im nächsten Commit.

- **Migration `000056_drop_sole_proprietor_member_type.up.sql`**:
  einfaches `UPDATE application SET member_type='company' WHERE
  member_type='sole_proprietor'`. Kein CHECK-Constraint (es gab keinen),
  keine down.sql (Test-Phase, harte Bereinigung).
- **`internal/shared/models.go`**: Konstante `MemberTypeSoleProprietor`
  entfernt.
- **`internal/shared/requests.go`**: `oneof`-Validator an 3 Stellen auf
  5 Werte reduziert (private/farmer/municipality/company/association).
- **`internal/http/external.go`**: Externe API rejected
  `memberType="sole_proprietor"` jetzt mit 400 statt es zu akzeptieren.
- **`internal/application/application_service.go`**:
  - `clearTypeIrrelevantFields`: sole_proprietor-Branch entfernt
    (Org-Branch deckt das Verhalten ab)
  - `validateMemberTypeFields`: sole_proprietor-Case entfernt; bei
    `company` ist UID-Nummer jetzt **optional** (Kleinunternehmer-Pfad)
  - `isOrgMemberType`-Kommentar aktualisiert
- **`internal/application/admin_service.go::approvalMemberTypeLabel`**:
  Kleinunternehmer-Label-Eintrag entfernt.
- **`internal/importing/payload.go::mapPersonName`**: sole_proprietor-
  Sonderpfad entfernt. Org-Default-Pfad behandelt ex-Kleinunternehmer
  korrekt (firstname leer + companyName gesetzt → firstName=companyName).
  Wenn ein company-Antrag explizit firstname gesetzt hat (z. B. via
  Admin-Edit), wird der **beibehalten** statt überschrieben.
- **`internal/dataexport/excel/fields.go::MemberTypeLabels`**:
  `sole_proprietor`-Eintrag entfernt.
- **Tests**:
  - 4 PROJ-28-spezifische sole_proprietor-Tests entfernt (Verhalten
    existiert nicht mehr)
  - `Company_MissingUID`-Test umgedreht: erwartet jetzt KEINEN Fehler
    bei leerer UID (`Company_MissingUIDAllowed`)
  - 2 payload-Tests umgeschrieben: ex-sole_proprietor läuft als
    `company`, plus neuer Test: firstname-Beibehaltung bei company
  - `TestBuildPayload_BusinessRoleAndRole`-Tabelle: sole_proprietor-
    Zeile entfernt (BusinessRole für company bleibt EEG_BUSINESS)
- **Swagger** regeneriert via `swag init` — sole_proprietor aus
  `docs/{docs.go,swagger.json,swagger.yaml}` entfernt.

Alle Go-Tests grün. Frontend-Refactor (5 Komponenten + 1 Type) folgt
im nächsten Commit via /frontend-Skill.

### PROJ-61 — Security-Review-Findings gefixt
Fünf Findings aus dem /security-review umgesetzt; PROJ-61 ist jetzt
deploy-ready ohne offene Sub-Tickets aus dem Review.

- **Finding #1 (Medium)**: Längen-Limits für `legal_document.title`
  (500 Zeichen) und `data_export_config.name` (200 Zeichen) als
  Konstanten in `internal/configexport/limits.go` + Check in
  `validateAndSanitize`.
- **Finding #2 (Medium)**: Error-Log-Hygiene in
  `internal/http/configexport.go`. Raw DB-Fehler werden mit
  `error_class`-Kategorie + `.Error()`-String geloggt — verhindert
  Schema-/Query-Leaks in Pod-Logs.
- **Finding #3 (Low)**: Defense-in-Depth-Limit auf
  `?sections=`-Query-Param: max 20 Items (`MaxSectionsQueryItems`).
- **Finding #4 (Info)**: Audit-Log-Key `source_eeg` →
  `claimed_source_eeg`. Markiert klar, dass der Wert User-controlled
  ist; echte verifizierte Ziel-EEG bleibt in `rc_number`.
- **Finding #5 (Info)**: Go-Toolchain `go.mod` `1.26.2` → `1.26.3`.
  Schließt 6 Stdlib-CVEs (XSS in html/template, HTTP/2-Loop,
  quadratic net/mail, NUL-Byte net/Dial). `govulncheck` nach Bump:
  0 Vulnerabilities im eigenen Code.

3 neue Unit-Tests (LegalDocumentTitleTooLong/AtLimitOK,
DataExportConfigNameTooLong).

### PROJ-61 — Bug-Fixes nach QA-Run
Drei Bugs aus dem /qa-Run gefixt; PROJ-61 ist jetzt Production-Ready.

- **Bug #1 (High, AC-I10)**: Field-Catalog-Drift blockte mit 400 statt
  zu verwerfen + warnen wie spezifiziert. Fix:
  - Neues optionales Capability-Interface `dataexport.DriftFilter` in
    `internal/dataexport/plugin.go`. Plugins, die Config-References auf
    katalog-globale Field-Sets enthalten, implementieren es.
  - Excel-Plugin implementiert `FilterUnknownFields`: filtert
    `columns[].field`-Einträge, die nicht in `AvailableFields` stehen,
    gibt verworfene Field-Keys für die Diff-Warning zurück.
  - `internal/configexport/importer.go::validateAndSanitize` ruft per
    Type-Assertion `DriftFilter` auf, bevor `plugin.ValidateConfig`
    läuft. Gefilterte Config wird in das File-Struct zurückgeschrieben
    (Apply speichert die gefilterte Variante). Warning erscheint im
    Diff-Preview.
- **Bug #2 (Low)**: `intro_text` ohne Längenlimit. Fix:
  - Neue Konstante `MaxIntroTextLength = 50 KB` in `limits.go`.
  - `validateAndSanitize` prüft die Länge nach Sanitisierung; bei
    Überschreitung 400 mit klarer Fehlermeldung. Carry-over im
    UI-Save-Pfad bleibt — eigenes Sub-Ticket zum Konsolidieren.
- **Bug #3 (Low, AC-I14)**: Lock-Error-Message zu generisch. Fix:
  - Neue Helper-Funktion `isLockTimeoutErr` erkennt SQLSTATE `55P03`
    via SQLState()-Interface + Fallback-String-Match.
  - Nur bei echtem lock_timeout → 409 mit „EEG wird gerade konfiguriert";
    andere Lock-Erwerbs-Fehler → 500 mit generischer Meldung. Verhindert
    irreführende UX bei DB-Connection-Problemen.

**Architektur-Verbesserung als Nebeneffekt**: `validateAndSanitize`
gibt jetzt `(warnings []string, err error)` zurück statt nur `error`.
Die alte `collectDriftWarnings`-Funktion ist obsolet (Compat-Pfad
bleibt für externe Aufrufer).

Tests: 8 neue Unit-Tests in `importer_validate_test.go`:
- intro_text-Längenlimit (Reject + Just-Under-OK)
- Excel-DriftFilter (drops + warns + Config-Re-Marshal)
- ValidateConfig rejected weiterhin invalid format
- Plugin-Type-Drift-Warning via validateAndSanitize-Return
- isLockTimeoutErr (nil, String-Match, SQLState 55P03, other-SQLState)

Side-Effect-Import des Excel-Plugins im Test-File, damit Plugin-Registry
für DriftFilter-Tests gefüllt ist.

### PROJ-61 — Konfigurations-Export & -Import pro EEG (Frontend)
5 React-Komponenten unter `src/components/config-import-export/` +
neuer Tab „Import / Export" in `/admin/settings`. Frontend nutzt die
3 Backend-Endpoints unter `/api/admin/config/*`.

- **`ExportButtons`**: 4 Per-Sub-Typ-Buttons + 1 Komplett-Bundle-Button.
  Pro Klick: `GET /export?sections=...` → JSON-Blob → Browser-Download
  via dynamisches `<a download>`-Element.
- **`ImportDropzone`**: File-Drop-Zone + File-Picker mit
  Client-Side-Validation (`.json`-Extension + ≤ 1 MB). Lädt das File
  zweimal — einmal als FormData für `POST /import/preview`, einmal als
  parsed JSON für späteren Apply-Body (Stateless-Apply).
- **`DiffTable`** (vier Spezialisierungen):
  - `EEGSettingsDiffTable` — 12 Felder; ZP-Prefix mit Network-Icon-
    Tooltip „Netzbetreiber-spezifisch", Cooperative-Shares mit
    Euro-Icon und Cents-zu-EUR-Formatierung
  - `FieldConfigDiffTable` — Name + alt/neu State + Change-Badge
  - `DataExportConfigDiffTable` — Name + Plugin + Change-Badge
  - `LegalDocumentsDiffPanel` — zwei-Spalten-Layout
    „Werden entfernt | Werden hinzugefügt" (kein Match-Key, weil title
    nicht UNIQUE)
  - `WholeSectionDeletionWarning` — rote Box für AC-I4b
- **`DiffPreviewPanel`**: Sektion-Checkboxes (Default: UNAUSGEWÄHLT),
  pro Sektion eine Diff-Card, Apply-Button mit Section-Count-Label,
  Warnings-Block für Drift-Hinweise (Unknown plugin_type).
- **`ConfirmApplyDialog`**: AlertDialog mit Sektion-Liste +
  Irreversibilitäts-Hinweis. Apply läuft erst nach explizitem Klick.
- **`ConfigImportExportSection`** (Top-Level): Tipp-Box „Vor Import
  absichern" + Export-Card + Import-Card mit Drop-Zone-oder-Diff-State.

API-Layer in `src/lib/api.ts` erweitert um:
- TypeScript-Interfaces, die das Backend-Schema spiegeln
  (`ConfigExportFile`, `ConfigDiff`, `ConfigApplySummary`, …)
- `downloadConfigExport`, `previewConfigImport`, `applyConfigImport`
- `triggerBrowserDownload`-Helper (für File-Blob → Browser-Download)

Tab-Integration: 7. Tab „Import / Export" in `/admin/settings/page.tsx`
(Sub-Seiten-Idee aus Tech-Design durch Tab ersetzt — bewusst, weil das
das etablierte UX-Pattern ist und keine parallele Route nötig wird).

`npm run build` läuft sauber durch.

### PROJ-61 — Konfigurations-Export & -Import pro EEG (Backend)
Neues Feature: Tenant-Admin kann die Konfig einer EEG als versionierte
JSON-Datei exportieren und auf eine andere EEG (für die er auch
Admin-Rechte hat) importieren. Vier Sub-Typen: EEG-Einstellungen,
Field-Config, Legal-Documents, Data-Export-Configs. Replace-Semantik
mit Diff-Preview und Cross-Section-Atomarität.

**Refactoring (Schritt 1):**
- Neues Paket `internal/sanitize/` extrahiert die bluemonday-Policy
  + URL-Format-Validator + ENUM-Checks aus `internal/http/admin.go`.
  Sowohl HTTP-Handler-Pfad als auch der neue Import-Pfad nutzen
  denselben Code (kein Drift-Risiko).
- 16 Unit-Tests für sanitize-Paket.

**Repo-Erweiterungen (Schritt 2):**
- 7 Tx-Variant-Methoden für Cross-Section-Atomarität:
  - `RegistrationEntrypointRepository.SaveAllEEGSettingsTx`
    (konsolidiert: 12 Felder in 1 UPDATE statt 6 separater Save-Aufrufe)
  - `FieldConfigRepository.SaveTx`
  - `LegalDocumentRepository.DeleteByRCNumberTx` + `CreateTx`
  - `dataexport.ConfigRepository.CreateTx` + `SoftDeleteByRCNumberTx`
    + `MarkObsoleteTx`
- Bestehende non-Tx-Methoden bleiben unverändert für UI-Pfade.

**Neues Paket `internal/configexport/`:**
- `schema.go` — versionierte JSON-Strukturen, SchemaVersion=1 strict
- `limits.go` — Per-Sektion-Item-Limits (100/50/50), MaxFileSize 1 MB
- `exporter.go` — assembliert Snapshot aus 4 Repos
- `diff.go` — Diff-Engine: per-Name-Match für field_config +
  data_export_configs, Komplett-Replace-Diff für legal_documents
  (kein UNIQUE auf title), per-Feld-Diff mit Warning-Types für
  EEG-Settings (network_region_specific, financial)
- `importer.go` — Validate + Sanitize + Diff + Apply in Tx mit
  `pg_advisory_xact_lock(hashtext(rc_number))` (10 s Timeout → 409),
  Stateless-Apply (Re-Validation statt Preview-Token), Drift-Warnings
  für unknown plugin_type
- 25 Unit-Tests (Parse, Diff-Engine, Validator-Pipeline)

**HTTP-Handler `internal/http/configexport.go`:**
- `GET /api/admin/config/export?rcNumber=...&sections=...` — JSON-
  Download mit Content-Disposition-Filename
- `POST /api/admin/config/import/preview` — Multipart-Upload,
  Response: strukturierter Diff
- `POST /api/admin/config/import/apply` — JSON-Body mit
  `sectionsToApply`, Response: ApplySummary mit Counts pro Sektion
- Tenant-Auth via existierende KeycloakAuthMiddleware +
  per-Handler-rcNumber-Check
- 1 MB File-Size-Limit (auch via MaxBodySize-Middleware)
- UTF-8-BOM beim Parse stripped (manche Editoren fügen es hinzu)
- Kategorisierte Fehler-Responses (ValidationError mit section + field)

**Bewusst NICHT implementiert:**
- Keine neue DB-Tabelle, keine Migration (Owner-Entscheidung:
  Minimal-Audit nur via slog, kein DB-Audit-Log)
- Keine Pre-State-Auto-Backup (Admin-Verantwortung)
- Keine Preview-Token-State (Apply re-validiert komplett, stateless)
- Keine HEAD-Request-URL-Validation (SSRF-Vermeidung)
- Keine Frontend-Komponenten — kommen im nächsten Schritt

**Bleibt für /qa und /frontend:**
- Integration-Tests gegen Test-DB (Apply-Pfad mit Tx + Advisory-Lock)
- Frontend-UI unter `/admin/settings/import-export`
- E2E-Roundtrip-Tests (Export → Upload → Preview → Apply)

### PROJ-60 — EEG-Stammdaten als exportierbare Spalten
Eigentümer-Anforderung: Mitglieder-Backup-Liste außerhalb des Systems
braucht EEG-Stammdaten (Name, Adresse, Creditor-ID, …) als Spalten —
diese leben auf `registration_entrypoint` und waren bisher in PROJ-60
nicht exportierbar.

- `ApplicationSnapshot` (`internal/dataexport/plugin.go`) bekommt
  `Entrypoint *shared.RegistrationEntrypoint`-Feld; Loader lädt die
  Entrypoint-Zeile einmal pro Job (1 RC = 1 Entrypoint) und teilt den
  Pointer auf alle Snapshots — keine N-Roundtrips.
- `AppLoader`-Konstruktor erwartet jetzt zusätzlich
  `*RegistrationEntrypointRepository` (Aufruf in `cmd/server/main.go`
  angepasst).
- Neue Field-Kategorie **„EEG-Stammdaten"** mit 8 Spalten in
  `internal/dataexport/excel/fields.go` + Mirror in
  `src/lib/data-export-fields.ts`:
  - `eeg_name`, `eeg_street`, `eeg_street_number`, `eeg_zip`, `eeg_city`
  - `eeg_id` (Core-Referenz)
  - `eeg_creditor_id` (SEPA-Gläubiger-ID)
  - `eeg_contact_email`
- Helper `entrypointStr()` fängt nil-Entrypoint sauber ab — Plugin-
  Vertrag bleibt defensive auch ohne Loader-Hilfe nutzbar.
- 3 neue Go-Unit-Tests in `internal/dataexport/excel/plugin_test.go`
  (Happy-Path, nil-Entrypoint, NULL-Optionalfelder).

### Welle 11 — Severity-Drift + Tot-Code in metrics
Sub-Tickets **3d + 3e** aus AUDIT-TODO. Reine Cleanup-Welle.

- `internal/metrics/metrics.go`: `statusClassFromString()` (toter Helper
  mit `var _ = ...`-Suppressor) gelöscht; ungenutzten `strconv`-Import
  mit entfernt.
- 3 `slog.Error` → `slog.Warn` umgestellt, wo der Caller noch
  Kontext-/Recovery-Möglichkeit hat:
  - `internal/dataexport/worker.go:135` (Pickup-DB-Fehler, retried im
    nächsten Tick)
  - `internal/mail/service.go:603` (EEG-Template-Render-Fail, Member-Mail
    läuft separat weiter)
  - `internal/application/admin_service.go:993` (PDF-Gen-Fail wird per
    Flag an SendActivationNotification gereicht, Mail geht ohne Attachment)
- Konvention etabliert: `slog.Error` nur für Pfade ohne weiteren
  Caller-Kontext.

§4b (composite-Index) bewusst nicht angefasst — Audit-Eintrag sagt
selbst „nicht ohne EXPLAIN-Daten"; verschärft §4c (Write-Amplification
auf der 14-Index-Tabelle). Wandert in §4a-Folge (Operator-Action).

### Welle 10 — E2E-Auth-Fixture (Header-basierte Test-Claims)
Sub-Ticket **5h** aus AUDIT-TODO. Schaltet authenticated-Pfade in
CI-Tests frei, ohne dass Keycloak in CI laufen muss.

- **Backend** (`internal/http/auth_middleware.go`): neue Middleware
  `TestHeaderAuthMiddleware()` liest synthetische Claims aus
  Request-Headern:
  - `X-Test-Tenant: RC123,RC456` → Tenant-Admin
  - `X-Test-Superuser: true` → Superuser-Realm-Rolle
  - `X-Test-Subject: <id>` → optionaler Subject
  - Beide leer → 401 (Tests können auth-required asserten)
  - Nur ein Tenant ohne Superuser → 403 (genau wie produktiv-Middleware)
- **`cmd/server/main.go`**: aktiviert die Test-Middleware wenn
  `TEST_AUTH_MODE=headers`, ersetzt dann `KeycloakAuthMiddleware`.
  Sicherheitsguard: `log.Fatalf` wenn `ENVIRONMENT=production` mit
  diesem Flag — die `X-Test-*`-Header sind triviale Forgery.
  `slog.Warn` zum Startup, damit der Modus im Audit-Log sichtbar ist.
- **Tests** (`internal/http/test_header_auth_test.go`): 4 Go-Unit-Tests
  decken alle Modi ab (ohne Header → 401, Tenant-Header → 200, Superuser
  → 200, Custom-Subject).
- **Frontend** (`tests/helpers/auth.ts`): `adminAuthHeaders()`,
  `tenantAdminHeaders()`, `superuserHeaders()`-Conveniences. Smoke-Spec
  `tests/helpers-auth.spec.ts` mit 3 Tests gegen den neuen Mode.
- **CI** (`.github/workflows/ci.yml`): `TEST_AUTH_MODE: headers`
  env-Var im `e2e`-Job; aktiviert damit die Test-Middleware.
- **PROJ-17** AC-BE1 und AC-BE5: `test.skip(CI)` entfernt — die Tests
  prüfen jetzt korrekt 401 ohne Header.

### Welle 9 — Playwright in CI + `skipIfBackendDown`-Konsolidierung
Sub-Ticket **5a + 5i** aus AUDIT-TODO (Audit-Marathon-Restschuld).

- `.github/workflows/ci.yml`: neuer `e2e`-Job mit Postgres-17-Service,
  `migrate -direction=up`, `dev_seed.sql`, Backend (Go) + Frontend
  (Next.js production-build) als Background-Prozesse mit `/health`- bzw.
  `/`-Polling, Playwright-Browser-Cache und Report-Artifact-Upload bei
  Failure.
- PR-CI läuft Chromium-only über neue `PLAYWRIGHT_BROWSERS=chromium`
  ENV-Variable (124 statt 496 Tests); Multi-Browser-Matrix (Firefox +
  WebKit + Mobile Safari) bleibt lokal Default und wandert in einen
  zukünftigen nightly-Workflow (eigenes Sub-Ticket).
- `playwright.config.ts`: `webServer` deaktiviert wenn `process.env.CI`,
  weil der Workflow Backend + Frontend selbst startet; Reporter in CI
  zusätzlich `list` (Stream-Output).
- Acht duplizierte `skipIfBackendDown`-Helper in den Spec-Dateien
  (PROJ-11 bis -17, PROJ-25) durch konsolidierten Import aus
  `tests/helpers/backend.ts::ensureBackendUp` ersetzt. Akzeptiert sowohl
  `Page` als auch `APIRequestContext`. In CI (`process.env.CI === 'true'`)
  hart-fail statt skip — verhindert grüne Test-Runs bei totem Backend.
- 12 latent-brittle Tests in 6 Spec-Files mit
  `test.skip(process.env.CI === "true", "AUDIT-TODO §5b/5h: …")`
  getaggt. Failure-Modi:
  - **§5b (Seed-Inadequacy)**: PROJ-7/8/9/11/12/14 — Tests setzen
    reichere Settings/Configs voraus, die der minimal-seed
    (`RC123456 / is_active=TRUE`) nicht liefert. UI rendert nicht
    wie erwartet (z.B. Combobox "Mitgliedstyp" fehlt).
  - **§5h (Auth-Fixture)**: PROJ-17 (AC-BE1/BE5) — erwarten 401,
    bekommen in CI 200, weil `KEYCLOAK_JWKS_URL` leer ist.
  Lokal mit echtem Backend laufen die Tests weiterhin.
- Verbliebene Sub-Tickets: 5b–5f (fehlende E2E-Specs +
  Seed-Erweiterung), 5g (MailHog), 5h (Auth-Fixture / Test-Token),
  5j (`networkidle` → `waitForResponse`),
  Nightly-Multi-Browser-Workflow.

## 2026-05-23

### PROJ-60 — Datenweiterleitung an externe Systeme (async Plugin-Framework + Excel/CSV-Plugin)

Komplett neues asynchrones Framework für die Weitergabe importierter
Mitglieder an externe Systeme. V1 ships das Excel/CSV-Export-Plugin;
Phase 2 (Zoho, HubSpot, …) baut ohne Framework-Eingriff auf.

**DB-Schema (Migration 000052):**
- `data_export_config` — Plugin-Konfigurationen pro EEG, Soft-Delete via `deleted_at`, UNIQUE auf `(rc_number, name)` WHERE non-deleted
- `data_export_job` — Async-Job-Queue + langlebiger Audit-Trail, mit `config_snapshot` (immune gegen Config-Edits zur Laufzeit) und 4 spezialisierten Partial-Indizes (Pickup, Concurrency-Check, BackOffice-Liste, Zombie-Scan)
- `data_export_result` — Datei-BLOBs mit 24 h TTL, FK CASCADE auf Job

**Backend:**
- Plugin-Registry mit Side-Effect-Import (`sql.Driver`-Pattern) — neue Plugins via einem Import in `cmd/server/main.go`
- In-App-Worker-Pool (3 Goroutines, 5 s Polling) mit `SELECT ... FOR UPDATE SKIP LOCKED` — multi-replica-safe
- Worker-Shutdown vor HTTP-Shutdown (`Worker.Stop(ctx)` mit 60 s Budget) — keine Zombie-Jobs mehr bei Rollouts; Helm-Template `terminationGracePeriodSeconds: 120`
- K8s-CronJob `data-export-cleanup` (`*/10 * * * *`): Zombie-Recovery + BLOB-TTL + DSGVO-Hard-Delete nach 7 J
- 12 neue Admin-Endpoints unter `/api/admin/data-export/*` (Plugins-Liste, Configs CRUD, Preview, Jobs CRUD inkl. Listing, Download, Retry)
- DSGVO: `slog.Info classification=sensitive-export` bei IBAN/Geburtsdatum-Exports; CSV/Excel-Injection-Defense für Werte mit Prefix `=+-@\t\r` (auch nach Leading-Whitespace/NBSP/BOM)
- Filename-Schema `{rc_number}-{config_name}-{YYYY-MM-DD}.{xlsx|csv}` mit Path-Traversal-Sanitization
- FailureMailer-Adapter sendet Plain-Text-Mail an `registration_entrypoint.contact_email` mit Job-Details + BackOffice-Link
- Batch-Loader (`GetByIDs` / `GetByApplicationIDs`) — N+1 eliminiert für 1000-Apps-Bulks
- 30 Unit-Tests im Excel-Plugin (ValidateConfig, formatValue, Renderer, Process, sanitiseSpreadsheetValue inkl. Whitespace-Bypass-Edge-Cases)

**Frontend:**
- Settings-Page jetzt mit shadcn Tabs (6 Sektionen statt langer Liste): Stammdaten | Einleitungstext | Formular-Felder | Rechtsdokumente | Externe API | Datenweiterleitung
- Excel-Editor mit Spalten-Mapping (Header/Feld/Format/Up-Down-Remove), Live-Preview (debounced, skipped bei unvollständigen Spalten), 3 Standard-Vorlagen (Newsletter, CRM-Stammdaten, Buchhaltung), DSGVO-Popover bei IBAN/Geburtsdatum, alphabetische Sortierung pro Kategorie im Feld-Dropdown
- Trigger-Dialog (einstufige Plugin-Konfig-Liste), Bulk-Action in Antragsliste mit Cross-EEG-Schutz, Single-Action im Antrags-Detail
- Polling-Modal (2 s/5 s) mit Progress-Bar, Download bei Done, Retry bei Failed (Retry-Polling re-subscribed via `onRetried`-Callback)
- BackOffice-Jobs-Tab mit Failed-Badge (7 Tage), Status-Filter, Cursor-Pagination
- Aussagekräftige Fehlermeldungen via `formatValidationError` (Backend-`fields`-Map wird ausgepackt, Pfade wie `columns[1].header` prettifiziert zu „Spalte 2 → Spaltenkopf")

**Bugfix-Welle parallel zu PROJ-60:**
- `persons_in_household` ist konzeptuell nur für `private` und `farmer` sinnvoll → Backend `clearMemberTypeFields` cleart bei Org-Typen, Required-Check zusätzlich auf `isNaturalPerson` gegated, Public-Form rendert das Feld nicht mehr für Org-Typen, Admin-Field-Config-Editor zeigt zwei Badges (`consumption` + `natural_person`)
- Verein-Submit funktioniert wieder bei EEGs, die `persons_in_household` als Pflichtfeld konfiguriert hatten
- `jobs-list` functional setState verhindert Race bei „Mehr laden" + Filter-Wechsel
- Placeholder-Verstoß im Bulk-Reject-Dialog entfernt (Label trägt jetzt den Hinweis)

**Audit-Welle 2 (Re-Audit-Findings, 2026-05-23):**
- Worker-Shutdown ohne TriggerJob-Race: neuer `JobService.MarkShuttingDown()` (atomic.Bool) wird in `main.go` vor `workerCancel()` gerufen; TriggerJob/Retry returnen 409 während Drain — keine Zombie-Jobs mehr durch hastige Admins
- `LoadForExport` hard-failt jetzt wenn alle Apps via Tenant-Filter rausfliegen (vorher: silent leerer Export wurde als „done" markiert)
- ListJobs N+1 eliminiert: neue Repo-Methode `GetMetadataByJobIDs` reduziert ein 1+N-Listing-Query-Pattern auf 1+1
- Retry-Modal: `onRetried`-Prop ist jetzt required (TypeScript-enforced) — Tech-Debt-Trap (silent polling-freeze nach Retry) geschlossen
- K8s-Hardening auf den zwei PROJ-60-Templates: `automountServiceAccountToken: false` + `seccompProfile: RuntimeDefault` (lateral movement bei Container-Compromise blockiert)
- 12 Swag-Annotationen für `internal/http/dataexport.go` (vorher: `swag init` skippte PROJ-60 silent)
- Doku-Hygiene: domain-model.md Section-Nummern §3.6/3.7/3.8 → §3.9/3.10/3.11 (Kollision mit `document_consent`/`external_api_key`/`reference_number_counter` aufgelöst); CHANGELOG/TODO „11 Endpoints" → „12"

**Audit-Welle 3 (Re-Re-Audit-Folge, 2026-05-24):**
- `CountFailedSince`-Fehler im Jobs-Listing wird jetzt geloggt (vorher silent geswallowed → Badge zeigte stille 0)
- `LoadForExport`-Fehlermessage entfernt die RC-Nummer aus dem User-Error (defensiver gegen Cross-Tenant-Info-Leak)
- TODO-docs-sync.md-Drift gefixt (alte §3.6/3.7/3.8-Referenz)

**Helm-Deep-Audit-Welle 4 (2026-05-24):**
- **Produktiver Bug behoben**: `data-export-cleanup`-CronJob (PROJ-60) war nicht in der Postgres-NetworkPolicy-Allowlist → wäre bei strikten CNIs (Calico/Cilium) bei jedem Run gescheitert. Vierter `podSelector`-Eintrag ergänzt.
- Konsistente Härtung über alle 8 Pod-Workloads: `seccompProfile: RuntimeDefault`, `automountServiceAccountToken: false` (wo möglich), `readOnlyRootFilesystem: true`, drop-ALL-capabilities, `allowPrivilegeEscalation: false` (vorher nur backend + data-export-cleanup gehärtet)
- Postgres: livenessProbe (höheres `failureThreshold` als readiness), `terminationGracePeriodSeconds: 60` für sauberen smart-shutdown, cpu-Limit
- Frontend: startupProbe für Next.js Cold-Start (failureThreshold 30 × 2 s), tmp-emptyDir für readOnlyRootFilesystem
- Ingress: `ssl-redirect` + HSTS (180 d) + X-Content-Type-Options + Referrer-Policy + X-Frame-Options + proxy-body-size 10 MB
- Namespace: PSA `restricted` enforced + audit + warn (defensive: zukünftige nicht-konforme Workloads werden vom API-Server rejected)
- seed-job: SQL-Injection-Vektor geschlossen — `values.seed.*` werden jetzt als Env-Vars in psql gesetzt + `\set` + `:'name'`-Safe-Quoting statt Template-Inline-Interpolation
- restart-cronjob: `startingDeadlineSeconds: 300`, Pod- und Container-Security-Context
- `_helpers.tpl`: `app.kubernetes.io/version`-Label auf `.Chart.AppVersion` statt Backend-Image-Tag (war für Postgres/Frontend/CronJob irreführend)
- **Resource-Requests minimiert** (Owner-Entscheidung): backend 50→10 m, postgres 100→25 m, frontend 100→25 m, jobs 10→5 m. Cluster-Sizing-Kosten gering halten solange wir noch nicht produktiv sind. Limits bleiben großzügig für Peak.

Bewusst aufgeschoben in `docs/AUDIT-TODO.md` 5a–5f: TLS-Block (cert-manager), SealedSecrets-Migration, Egress-NetPol, HA + PDB, HPA, Postgres-Backup-Doku.

**Observability-Audit-Welle 5 (2026-05-24):**
- **CRITICAL — PII-Leak in Logs gefixt**: `internal/mail/service.go` loggte `app.Email` + `entrypoint.ContactEmail` voll an 5 Stellen (Verstoß gegen `.claude/rules/security.md`: „IBAN, email, phone, name must not appear in application logs"). Neue `emailDomain()`-Helper-Funktion gibt nur den `@suffix` zurück; alle 5 Stellen umgestellt auf Log-Key `to_domain`.
- Neues Paket `internal/logfields/` zentralisiert slog-Field-Keys (`RCNumber`, `JobID`, `ApplicationID`, `Classification`, `AdminUserID`, …) plus fixiertes `classification`-Vokabular (`pii-read`, `pii-export`, `sensitive-export`). Verhindert Drift (`"rc"` vs `"rc_number"`, `"user_id"` vs `"admin_user_id"`); neue Code-Stellen sollen importieren statt Strings tippen.
- DSGVO-Audit-Trail-Marker auf zwei weitere PII-Pfade ausgeweitet: `GetApplicationDetail` (`classification=pii-read`) und `ExportApplicationExcel` (`classification=pii-export`). Pendant zu PROJ-60 `sensitive-export`. Log-Shipper können auf `classification=`-Vokabular filtern und an die Compliance-Archivierung routen.
- `internal/dataexport/worker.go` Sensitive-Export-Marker nutzt jetzt die `logfields`-Konstanten statt Literals.

Bewusst aufgeschoben in `docs/AUDIT-TODO.md` 3a–3e (eigene PROJs):
- 3a: 10 neue Prometheus-Metrics (`coreclient_request_duration`, `dataexport_jobs_total`, `_job_duration`, `_queue_depth`, `_workers_busy`, `_blob_bytes_total`, `_cleanup_runs_total`, `turnstile_verifications_total`, `applications_submitted_by_type_total`, `smtp_send_duration_seconds`)
- 3b: OpenTelemetry-Tracing-Bootstrap mit 4 Stufen (CoreClient, DataExport-Pipeline, Trace-Log-Correlation, K8s-Collector)
- 3c: Logger-Context-Middleware (`slog.With("request_id", ...)` im ctx, Helper `log.FromCtx`)
- 3d: Tot-Code `metrics/metrics.go:statusClassFromString` aufräumen
- 3e: Severity-Drift bereinigen (3 Stellen `slog.Error` → `slog.Warn` für transiente/Caller-Kontext-Pfade)

**Data-Model-Slimming-Audit-Welle 8 (2026-05-24, Migrationen 000054 + 000055):**
- **DROP `application.reviewed_by_user_id`** (Migration 000054) — echtes Tot-Datum, war via COALESCE in `UpdateStatusAdminTx` gesetzt + ins JSON serialisiert, aber nirgends im Code konsumiert. Audit-Quelle für „wer hat Status geändert" ist `status_log.changed_by_user_id`. Begleitend: `UpdateStatusAdminTx`-Signatur entfernt den `reviewedByUserID`-Parameter; 3 Caller in `admin_service.go` + `importing/import_service.go` angepasst (system-actor landet weiterhin in `status_log`).
- **DROP `application.email_confirmation_used_at`** (Migration 000055) — 100 % redundant zu `email_confirmed_at` (`MarkEmailConfirmedTx` setzte beide auf denselben NOW(); Idempotenz-Check `application_service.go:825` funktional identisch, wurde auf `EmailConfirmedAt != nil` umgestellt). Down-Migration backfillt aus `email_confirmed_at`.
- Doku-Patches in `docs/domain-model.md` für zwei bewusste Trade-offs: §3.10 `application_ids UUID[]` als bewusste Ausnahme zur „no JSON columns"-Regel (Snapshot-Charakter) + §3.9 `is_obsolete` als bewusst materialisiertes Cache-Boolean (Registry runtime-only).

**Bestätigt OK, nicht angefasst** (waren TODO-Verdacht, alle legitim): `accuracy_confirmed`, `privacy_version`, `has_contact_person`/`has_billing_email`, `processed_count`/`total_count`/`retry_count` als INT, `field_config` als sparse-table, alle PROJ-46-Lifecycle-Timestamps.

**E2E-Test-Coverage-Audit-Welle 7 (2026-05-24):**
- Browser-Matrix erweitert in `playwright.config.ts`: Desktop-Firefox + Desktop-WebKit (Safari-Engine) ergänzt; vorher nur Chromium + Mobile-Safari.
- Neue Helper `tests/helpers/test-data.ts` mit `uniqueEmail()`/`uniqueRef()`/`TEST_RC_NUMBER`. Verhindert Akkumulations-Flakes durch fixed-string-Collisions (`test@example.at` etc.) und nutzt `@e2e.local` (RFC 6761-reserviert, kann nicht resolven).
- API-Vertrag-Drift in `tests/PROJ-12-sepa-mandate-pdf.spec.ts:156` gefixt: Backend liefert `active` (per `shared.RegistrationConfig`), Spec hatte `isActive` → `toHaveProperty` lief silent grün gegen nicht-existente Property.

Coverage-Score nach Audit: 11 von ~50 Deployed/Approved-PROJs haben eine Spec; 4 davon mit Voll-Coverage (PROJ-7/8/9/11/15), Rest sind Smoke/Auth-Wand-Tests. Top-5-Lücken: PROJ-1 Happy-Path, PROJ-31 Email-Confirmation, PROJ-46/53 Post-Import-Stati, PROJ-60 Data-Export, PROJ-2 Status-Transition-Matrix.

Bewusst aufgeschoben in `docs/AUDIT-TODO.md` 5a–5j (eigene PROJs):
- 5a **CRITICAL** — Playwright in CI aktivieren (eigener Job mit Postgres-Service-Container + globalSetup); ohne den verrotten Specs ungemerkt
- 5b–5f: die fünf priorisierten fehlenden Top-Specs
- 5g: MailHog/Mock-SMTP für Mail-Assertions
- 5h: Auth-Fixture (Test-Token / NODE_ENV=test-Bypass)
- 5i: `skipIfBackendDown` → hart-fail in CI
- 5j: `waitForLoadState("networkidle")` → `waitForResponse(...)` an 10 Stellen

**DB-Performance-Audit-Welle 6 (2026-05-24, Migration 000053):**
- **HIGH**: fehlender Index auf `external_api_key.key_hash` → jeder externe API-Call (Bearer `moak_*`) machte Seq-Scan. Neuer Partial-Index `WHERE revoked_at IS NULL` (widerrufene Keys werden ohnehin 401 abgewiesen).
- **LOW-Cleanup**: zwei redundante Plain-B-Tree-Indizes gedroppt — `idx_application_reference_number` und `idx_registration_entrypoint_rc_number` waren Duplikate von UNIQUE-Constraints (Postgres legt für UNIQUE automatisch einen Index an). Spart Write-Amplification.
- `docs/domain-model.md` §3.7 ergänzt um den neuen Partial-Index.

Bewusst aufgeschoben in `docs/AUDIT-TODO.md` 4a–4c:
- 4a: EXPLAIN-ANALYZE gegen Prod-DB für 6 Hot-Path-Queries (Operator-Action) + `pg_stat_user_indexes`-Auswertung nach 30 Tagen Prod-Laufzeit (DROP-Index-Kandidaten finden)
- 4b: `idx_application_submitted_at` ggf. durch composite `(rc_number, submitted_at DESC)` ersetzen, falls EXPLAIN das nahelegt
- 4c: Write-Amplification auf `application` (14+ Indizes) im Auge behalten

## 2026-05-21

### PROJ-57 v3 — Ansprechperson ohne Master-Switch, drei Felder einzeln steuerbar

Vereinfachung des Konfigurations-Modells: der separate
`contact_person`-Master-Switch entfällt. Stattdessen werden alle drei
Felder (`contact_person_name`, `contact_person_email`,
`contact_person_phone`) einzeln per field_config konfigurierbar
(hidden/optional/required). Die Ansprechperson-Checkbox im Public-
Formular erscheint automatisch, sobald mindestens eines der drei
Felder nicht hidden ist.

- field_config: `contact_person` entfernt; neuer Eintrag
  `contact_person_name`; Defaults aller drei Felder = hidden
  (Feature aus, bis EEG aktiv konfiguriert)
- Backend: neuer Helper `contactPersonEnabled(fieldConfig)`,
  `clearContactPersonIfDisabled` cleart bei allen-drei-hidden,
  Required-Validierung pro Feld nur bei state=required
- Public-Formular: Checkbox-Sichtbarkeit aus den drei Sub-Feldern
  abgeleitet; Name-Feld auch konditional renderbar; Pflicht-Marker
  dynamisch
- Admin-Field-Config-Editor: zeigt jetzt drei Org-Typen-Einträge
  statt vier (Master-Switch + 2). Die Reihenfolge folgt der
  natürlichen Form-Reihenfolge (Name → Email → Telefon).

Hinweis für bestehende Konfiguration: alte EEGs mit `contact_person`-
Eintrag in der DB werden vom System ignoriert. Sie müssen die drei
Subfelder neu konfigurieren, um das Feature wieder zu aktivieren.

### PROJ-58 — Abweichende Rechnungs-E-Mail für Org-Mitgliedstypen
Bei Unternehmen, Vereinen und Gemeinden kann jetzt eine separate
E-Mail-Adresse für den Rechnungsversand angegeben werden. Per
Checkbox in der Bankverbindungs-Sektion aktivierbar.

- Zwei neue Spalten auf `application` (Migration 000051):
  `has_billing_email` (BOOL) + `billing_email` (TEXT)
- field_config-Eintrag `billing_email` (Default `hidden`,
  per-EEG konfigurierbar)
- Public-Form: Checkbox + Input in Bankverbindungs-Card, nur bei
  Org-Mitgliedstypen UND field_config != hidden. Required bei
  aktivem Toggle + Email-Format-Check.
- Admin-Detail-View + Admin-Edit-Form: Toggle + Email editierbar
  für Org-Mitgliedstypen
- Beitritts-PDF: zusätzliche Zeile „Rechnungs-E-Mail:" in der
  Bankverbindungs-Sektion, wenn gesetzt
- Server-Side-Cleanup: `clearBillingEmailIfDisabled` cleart die
  Felder auf NULL bei Toggle-off, nicht-Org-Mitgliedstyp oder
  field_config=hidden

Vorbereitung für das künftige eigene Rechnungsmodul. Versand-Logik
folgt mit dem Billing-Modul, kein automatischer Mail-Versand jetzt.

### PROJ-57 v2 — feiner steuerbare Ansprechperson-Pflichtigkeit
Erweiterung der Ansprechperson-Logik aus PROJ-57: Email und Telefon
können seit dieser Version pro EEG einzeln auf `hidden | optional |
required` gestellt werden. Name bleibt fix Pflicht wenn Toggle aktiv
(ohne Name keine sinnvolle Ansprechperson).

- Zwei neue field_config-Einträge: `contact_person_email` und
  `contact_person_phone`, beide Default `required` (= bisheriges
  Verhalten unverändert für bereits konfigurierte EEGs)
- Im Admin-Field-Config-Editor mit „Org-Typen"-Badge sichtbar
- Public-Form rendert das jeweilige Feld nur, wenn nicht hidden,
  und passt Pflicht-Marker (*) dynamisch an
- Server-Cleanup in `clearContactPersonIfDisabled` setzt das Detail-
  Feld auf NULL, wenn der EEG-State `hidden` ist — Schutz vor
  forged Clients
- Email-Format wird auch bei `optional` geprüft, falls Wert da
- Admin-Edit-Form sieht weiterhin alle drei Felder durchgehend
  (Admin-Korrektur-Pfad nicht eingeschränkt; Backend cleart bei hidden)

### PROJ-57 — Ansprechperson für Org-Mitgliedstypen
Optionale Ansprechperson für Unternehmen, Vereine und Gemeinden. Toggle-
Checkbox aktiviert drei zusätzliche Felder (Name, E-Mail, Telefon), die
in PDF, Submission-Mail und Admin-UI durchlaufen.

Eckdaten:

- **Vier neue Spalten** auf `application` (Migration 000050):
  `has_contact_person` (BOOL), plus `contact_person_name/email/phone` (TEXT).
- **field_config-Eintrag** `contact_person` (Default hidden, per-EEG
  konfigurierbar). Single-Switch für den ganzen Block; Mitgliedstyp-
  Filterung im Code (nur company/association/municipality).
- **Public-Formular**: Checkbox unter UID/Vereinsnummer. Wenn aktiv:
  Name + E-Mail + Telefon (alle drei Pflicht). Required-Validierung
  gegated auf Toggle-aktiv (verhindert Submit-Hänger-Bug-Pattern).
- **Admin-UI**: Detail-View zeigt Ansprechperson-Block wenn gesetzt;
  Edit-Form erlaubt Toggle umschalten und Werte editieren (sichtbar
  nur bei Org-Mitgliedstypen).
- **Beitritts-PDF**: neuer Block „Ansprechperson" zwischen
  Mitgliedsdaten und Bankverbindung, gerendert wenn Toggle aktiv.
- **EEG-Submission-Mail** (PROJ-20): neuer Block in
  `application_submitted_eeg.html` zwischen Adresse und Bankverbindung.
- **Server-Side-Cleanup**: `clearContactPersonIfDisabled` cleart die
  drei Felder auf NULL, wenn Toggle aus oder Mitgliedstyp nicht in der
  Org-Liste — schützt gegen forged Clients.
- **Excel-Export** (PROJ-17) wurde bewusst NICHT erweitert.

### PROJ-56 — Netzbetreiber-Info-Seite im Beitrittsbestätigungs-PDF
Zusätzliche PDF-Seite mit allen Daten, die die EEG-Verwaltung für die
Netzbetreiber-Korrespondenz braucht. Wird konditional gerendert: nur
wenn das Mitglied die Netzbetreiber-Vollmacht aktiv erteilt hat
(PROJ-44).

Eckdaten:

- **Zwei neue per-Mitglied-Felder** auf `application`:
  `network_operator_customer_number` und `meter_inventory_number`
  (Migration 000049). Beide TEXT NULL.
- **Conditional Rendering** im Public-Formular: erscheinen direkt
  unter der Vollmachts-Checkbox, sobald sie aktiviert wird. Jedes Feld
  einzeln per `field_config` ein-/ausblendbar; Required-Status pro EEG
  konfigurierbar.
- **Admin-UI**: zwei Felder im Detail-View (Anzeige) und im Edit-Form
  (editierbar) — beide nur sichtbar wenn Vollmacht aktiv.
- **PDF-Seite** (`approval_pdf.go`) mit:
  - Überschrift "Informationen für den Netzbetreiber"
  - Kundennummer + Inventarnummer
  - [X]-Box mit Volltext der Vollmacht + Timestamp
    ("Vollmacht erteilt am `<submitted_at>`")
  - Tabelle aller Zählpunkte (Nr / Adresse zwei-zeilig / Typ CNSM-GNRT / TF)
  - 33-stellige AT-Zählpunkt-Nummern werden in 5 Gruppen (2-6-5-10-10)
    gruppiert dargestellt für bessere Lesbarkeit.
- **Validierung**: Required-Check der zwei Felder läuft nur wenn die
  Vollmacht aktiv ist — sonst Submit-Hänger-Falle wie beim Geburtsdatum
  vermieden (vgl. Commit `72d380b`).
- **Server-Side-Cleanup**: `clearNetworkAuthIfHidden` setzt die zwei
  Felder auf NULL, wenn die Vollmacht nicht (mehr) erteilt ist oder
  die EEG die Felder versteckt hat.

### Bug-Fixes 2026-05-21

- **Beitrittsbestätigungs-PDF**: Netzbetreiber-Vollmacht wurde sowohl
  in „Erteilte Zustimmungen" als auch in „Weitere Angaben" gerendert.
  Der Duplikat-Eintrag in „Weitere Angaben" wurde entfernt; der voll-
  formulierte Block in „Erteilte Zustimmungen" bleibt.
- **Beitrittsbestätigungs-PDF**: Format der Zustimmungs-Zeile geändert
  von `- Statuten — Zugestimmt am …` auf `- Statuten zugestimmt am …`
  (Gedankenstrich entfernt, klein geschrieben).
- **Public-Formular**: Hinweis „SEPA-Mandat erhältst du per E-Mail …"
  wandert aus der Einwilligungs-Box in die Bankverbindung-Box —
  kontextnah am IBAN-Feld statt versehentlich wie eine weitere
  Einwilligung wirkend.
- **Public-Formular**: Submit-Hänger bei Mitgliedstyp `sole_proprietor`,
  `company`, `municipality`, `association` behoben — Geburtsdatum-
  Validierung lief unbedingt, obwohl das Feld nur für isPerson-Typen
  gerendert wird. Selbe Falle für consumption-only-Felder
  (`persons_in_household`, `heat_pump`, …) zusätzlich gefixt.

## 2026-05-20

### PROJ-54 — Repo-Split: privates Hauptrepo + öffentlicher Mirror

Aktive Entwicklung läuft ab sofort im privaten Repo
`Marki4711/eegfaktura-member-onboarding-private`; der öffentliche Repo
`Marki4711/eegfaktura-member-onboarding` wird via GitHub-Action-Mirror
auf jeden Push automatisch aktualisiert.

Eckdaten:

- **Whitelist** (`.github/mirror-whitelist.txt`): definiert was im
  Public-Mirror erscheint. `private/` und alle `.github/`-Inhalte sind
  ausgeschlossen.
- **Frontmatter-Filter**: einzelne Markdown-Dateien mit YAML-Frontmatter
  `visibility: private` werden zusätzlich aus dem Mirror entfernt.
- **CI/CD-Verteilung**: Snyk, EOL-Check, Docker-Publish, Dependabot, CI
  Build & Test laufen nur im privaten Repo. Public hat keine Actions.
- **Git-Hooks** (`.githooks/pre-commit`, `pre-push`): defensive Schicht,
  blockt direkten Push aufs Public-Repo + warnt bei `private/`-Pfaden.
- **Smoke-Build** (Go + Node) auf dem gefilterten Output: schlägt fehl,
  bricht Mirror ab (kein Public-Push).
- **Mirror-Lag**: ~80–90 s pro Push.

Sensible Bereiche (Pricing, Verträge, DPIA, Pen-Test-Reports,
Anbieter-Setups, eigenes Rechnungsmodul) landen ab sofort unter
`private/` und werden nicht öffentlich gespiegelt.

### Optionales UID-Feld für Verein im Public-Form
Mitgliedstyp `association` zeigt im öffentlichen Registrierungsformular jetzt
zusätzlich zur (Pflicht-) Vereinsnummer ein **optionales UID-Nummer-Feld** —
analog zur bereits vorhandenen Umsetzung bei `municipality` (Gemeinde).

Backend, Admin-Edit-Form, Mail/PDF/Excel und der Core-Payload-Mapper kannten
das Feld bereits für `association` (kein Nullen in `clearMemberTypeFields`,
kein Required-Check); reines Frontend-Rendering-Gap geschlossen
(`src/components/registration-form.tsx`).

## 2026-05-19

### Teilnahmefaktor pro EEG konfigurierbar

Das Feld `participation_factor` (Teilnahmefaktor in %) ist jetzt über die
PROJ-8-Field-Config pro EEG ein-/ausblendbar:

- Neu in `knownConfigurableFields` (Backend) + `CONFIGURABLE_FIELDS.meteringPoint`
  (Frontend) mit Default `optional` — heutiges Verhalten bleibt erhalten.
- Bei `hidden` oder `admin_only` rendert das Public-Formular kein Eingabefeld;
  der Wert wird serverseitig automatisch auf **100 %** defaulted
  (`defaultParticipationFactor` in `application_service.go`).
- Bei `optional` oder `required` ist das Feld sichtbar und mit 100 % vorbelegt —
  das Mitglied kann ändern oder den Default beibehalten.
- Validate-Tag von `required,min=1,max=100` auf `min=0,max=100` gelockert,
  damit das Frontend bei `hidden` einen 0er-Submit machen kann (Service
  mappt 0 → 100).
- **PDF, Mail und Excel-Export zeigen den Teilnahmefaktor in allen Modi
  unverändert** — der Toggle steuert nur die Public-Form-Sichtbarkeit, nicht
  die Render-Pfade. Der Core-Import (`partFact` = Mitglied-Wert) bleibt
  unverändert.

Docs: `docs/user-guide/06-admin-settings.md` Abschnitt „Spezielle
konfigurierbare Felder" um den neuen Toggle ergänzt.

### PROJ-53 — Aktivierungs-Modus pro EEG + Beitrittsbestätigung erst bei `activated` + manueller `approved → activated`-Skip
Drei zusammenhängende Änderungen am Activation-/Mail-Lifecycle:

**1. Beitrittsbestätigung wandert von `imported` nach `activated`**
- `SendImportedNotification` (volle Beitrittsbestätigung + PDF + optional Mandat) entfällt.
- Neue Funktion `SendMandateAtImportNotification` (schlank, nur Mandat-Anlage)
  läuft beim Wechsel auf `imported` — und auch nur dann, wenn überhaupt ein
  Mandat zu versenden ist (b2b oder `sepa_mandate_at_import=true`).
- Neue Funktion `SendActivationNotification` (volle Beitrittsbestätigung mit
  PDF an Member + EEG-Contact) läuft beim Wechsel auf `activated`.
- Templates: `application_imported_*.html` umgeschrieben auf "Anlage Mandat —
  Beitrittsbestätigung folgt"; `application_activated_member.html` enthält
  jetzt die volle Beitrittsbestätigung; neues `application_activated_eeg.html`.
- Alte kurze `SendActivatedNotification`-Welcome-Mail entfällt (war Funktion
  mit identischem Auslöser, aber dünnerem Inhalt — wird durch die volle
  Beitrittsbestätigungs-Mail abgelöst).
- **Idempotenz:** neue Spalte `application.activation_notification_sent_at`
  speichert den Sendetag. Wird beim erfolgreichen Versand gesetzt; mehrfache
  Aktivierungen schicken nicht doppelt.
- **Hartes Cut-off für Bestandsanträge:** Migration 047 setzt das Flag
  retrospektiv für alle Anträge in `imported/ready_for_activation/
  awaiting_bank_confirmation/activated` auf `updated_at`. So bekommen
  Mitglieder, die schon eine "alte" Beitrittsbestätigung beim Import erhalten
  haben, beim Übergang auf activated keine zweite.

**2. Aktivierungs-Kriterium pro EEG konfigurierbar**
- Neue Spalte `registration_entrypoint.activation_mode` (Default
  `participant_active`, alternativ `any_meter_registration_started`).
  Migration 048 inkl. DB-CHECK.
- `CoreParticipantSummary` um `Meters []CoreMeterSummary{MeteringPoint, Status, ProcessState}`
  erweitert — die nötigen Felder lieferte das deployed Core-Endpoint
  `GET /api/participant` schon, wurden bisher nur weggeworfen
  (verifiziert am 2026-05-19 gegen RC101294).
- `ImportService.CheckActivations` evaluiert pro EEG den `activation_mode`:
  - `participant_active`: heutige Logik — `participant.status == ACTIVE`
  - `any_meter_registration_started`: min. ein Zählpunkt mit
    `processState ∈ {PENDING, APPROVED, ACTIVE}` (Netzbetreiber hat
    EDA-Online-Registrierung mindestens bestätigt)
- Admin-Settings-Editor: Radio-Block "Aktivierungs-Kriterium" mit Erklärtexten
  zu beiden Varianten.
- API: `GET/PUT /api/admin/settings/eeg` um `activationMode` erweitert
  (Patch-Semantik, Enum-Validation).
- Default ist rückwärtskompatibel — kein Bestands-EEG kippt ungewollt um.

**3. Manueller `approved → activated`-Skip-Import (Ausnahmefall)**
- Neue Transition `approved → activated` (zusätzlich zu `approved → imported`
  und `approved → import_failed`). NICHT über generisches `/status` zugänglich
  — nur über dedizierten Endpoint.
- Use-case: Mitglied existiert im eegFaktura-Core bereits (Faktura erlaubt
  kein Löschen) und wurde dort manuell mit den Onboarding-Daten
  überschrieben. Der Onboarding-Antrag muss trotzdem zu `activated` kommen.
- Neuer Endpoint `POST /api/admin/applications/{id}/mark-activated` mit
  Pflicht-Body `{"memberNumber": "..."}`. Validiert: Status muss `approved`
  sein, Mitgliedsnummer muss frei sein (kein Konflikt in der EEG).
- Triggert dieselbe `SendActivationNotification` wie der reguläre Pfad
  (Flag-Check verhindert doppelten Versand).
- Admin-UI: Button "Manuell aktivieren …" auf der Detailansicht einer
  `approved`-Anwendung, öffnet Dialog mit Pflichtfeld Mitgliedsnummer und
  deutlichem Warnhinweis "Nur verwenden wenn Core-Member bereits manuell
  überschrieben".

**Tests:** neue Unit-Tests `TestShouldActivate` (11 Cases: A/B-Modus,
Edge-Cases inkl. Fallback bei unbekanntem Mode-Wert) und
`TestIsValidActivationMode` (Enum-Validator als Source-of-Truth-Gate
zwischen HTTP-Layer und DB-CHECK).

**Docs:** `docs/architecture-diagram.md` (State-Diagramm + Legende),
`CLAUDE.md` (Transitionsliste), `docs/domain-model.md` (neue Spalten),
`docs/api-spec.md` (neues Endpoint, Activation-Modus-Tabelle, EDA-Mapping,
`activationMode` in EEG-Settings-Beispielen).

## 2026-05-18

### Docs — Audit aller `docs/` und `docs/user-guide/`

Vollständiger Durchgang aller Top-Level-Dokumente und der User-Guide nach
heute deployed Features. Befunde und Fixes:

**User-Guide:**
- `04-admin-applications.md` + `05-admin-status.md`: 5× „In Prüfung" /
  „Zur Prüfung" / „In Prüfung nehmen" → „In Bearbeitung" / „In Bearbeitung
  nehmen" / „Zurück in Bearbeitung" (Status-Filter, Button-Labels,
  Section-Titel). PDF und Feature-Specs bewusst nicht angefasst.
- `06-admin-settings.md`: Neuer Abschnitt **„Zählpunkt-Prefixes (PROJ-52)"**
  mit Beschreibung von Verbraucher-/Einspeisungs-Prefix, Format-Regeln,
  Live-Vorschau, Auto-Pad und Backend-Match-Validation. `bank_name` in der
  Liste „Spezielle konfigurierbare Felder" ergänzt.
- `02-member-registration.md`: Member-Type-Tabelle um `Kleinunternehmer`
  ergänzt + USt.-Hinweis-Spalte. Schritt 5 (Zählpunkte) um neues Layout
  (Richtung+Faktor zuerst, Zählpunkt full-width darunter), Mask-Lock und
  Auto-Pad-Verhalten erweitert. Schritt 7 ergänzt um die heutige
  PROJ-31-Success-Variante („Bitte E-Mail-Postfach prüfen").
- `05-admin-status.md`: Hinweis zur Mail-Footer-Änderung (mailto-Link statt
  Postadresse) und zum vorbefüllten SEPA-Mandat-Datum ergänzt.

**Top-Level-Docs:**
- `PRD.md`: 17 Features (PROJ-33 bis PROJ-49 ohne PROJ-43-Duplikat) +
  PROJ-52 von „In Review" / „Planned" → „Shipped to production".
  PROJ-26 + PROJ-50 in den „On Hold"-Block verschoben.
- `security.md`: `validateMeteringPointPrefixMatch` (PROJ-52) zu den
  security-sensitive Bereichen unter `internal/application/` ergänzt.
- `api-spec.md`, `domain-model.md`, `architecture.md`, `import-mapping.md`,
  `operations.md`, `open-questions.md`, `keycloak-setup.md`: keine
  Anpassungen nötig — wurden bei den jeweiligen Feature-Commits mitgepflegt.

**Mail-Templates + PDF-Generatoren:**
- Audit bestätigt: alle `{{.Field}}`-Referenzen matchen die Go-Structs,
  Footer-Texte zeigen `EEGContactEmail` als mailto-Link, Zählpunkte werden
  in der 2-6-5-20-Gruppierung gerendert, SEPA-MandateDate wird in beiden
  PDF-Varianten oberhalb der Unterschriftslinie vorbefüllt. Keine Fixes
  erforderlich.

**Screenshots in `docs/user-guide/images/`:**
- Folgende Screenshots zeigen veraltete UI-Texte und sollten bei nächster
  Gelegenheit neu aufgenommen werden (manuell, kein Headless-Setup im
  CI): `admin-filter-panel.png` („In Prüfung"), `admin-status-actions.png`
  („In Prüfung nehmen" / „Zurück in Prüfung"), `admin-application-detail-1.png`
  („zur Prüfung bereit"), `admin-settings-eeg.png` (fehlender Zählpunkt-
  Prefix-Block), `register-form-metering-points.png` (neues Layout +
  Prefix-Lock).

### Reviews — Code-Review + Security-Review
Nach dem Docs-Audit zusätzlich:

- **Code-Review**: Cross-Check aller Mail-Templates, PDF-Generatoren und
  HTTP-Handler gegen api-spec.md, domain-model.md und die heute deployed
  Features. Vier parallele Explore-Agents (Mail+PDF, API, User-Guide,
  Top-Level-Docs) — alle Mail-Felder konsistent, kein undokumentierter
  Endpoint, keine veralteten Surface-Definitionen. Einziger Hinweis:
  `docs/docs.go` (Swagger-UI-Generierung) ist seit PROJ-28 nicht regeneriert
  — `api-spec.md` ist Source of Truth und aktuell, Swagger-UI hinkt
  nach. Vor nächstem Release `swag init -g cmd/server/main.go` ausführen
  (nicht-blockierend, optional).
- **Security-Review**: PROJ-52 Prefix-Match-Validation greift als
  defense-in-depth zusätzlich zur Frontend-Mask, DB-CHECK-Constraint
  (`^AT[0-9A-Z]{0,31}$`) schließt den letzten Layer. Normalisierung
  (Whitespace + Dots + Hyphens, uppercase) wird vor Validierung
  ausgeführt — kein Bypass via Eingabe-Tricks. Keine Auth-Boundaries
  geändert, keine neuen öffentlichen Endpoints, kein Geheimnis im Code.
  `app.MandateDate` ist eine reine Tagesinformation (keine PII-Eskalation).
  Bestehende Snyk-Scans + govulncheck weiter grün.

## 2026-05-17

### Geändert — Zählpunkt-Mask auf offizielle Gruppierung 2-6-5-20

Recherche zur E-Control / MeteringCode-Spec ergab, dass die offizielle
vierteilige Struktur der Zählpunktbezeichnung in Österreich
`AT | Netzbetreibernummer (6) | PLZ (5) | Zählpunktnummer (20)` lautet.
Die bisherige UI-Mask `2-6-5-12-8` war willkürlich.

Mask im Mitgliederformular auf die offizielle Aufteilung umgestellt
(`AT 000000 00000 [20 Stellen]`). Visuelle Änderung, keine Auswirkung
auf Validierung oder gespeicherte Daten (33 Stellen unverändert).

Vorbereitung für PROJ-52 (konfigurierbarer Prefix pro Richtung + Auto-Pad
+ alphanumerischer letzter Block — Spec angelegt, Implementierung folgt).

### Geändert — Speichersteuerung-Frage + Batterie-Gruppierung (PROJ-49 follow-up)
Neue Mitglied-Frage „Speichersteuerung im Sinne der EEG vorstellbar?" auf
PV-Erzeuger-Zählpunkten. Gleichzeitig UI-Refactoring: die bisher einzeln
sichtbaren Speicher-Felder werden hinter einer Master-Checkbox gruppiert.

**Datenmodell (Migration 000044):**
- `metering_point.battery_control_acceptable` BOOLEAN NULL — Mitglied-Antwort
  Ja/Nein. Service-Layer cleart das Feld, wenn kein PV-Zählpunkt oder wenn
  das Mitglied keine Batterie-Parameter angegeben hat.

**Sichtbarkeitsregeln:**
- Nur bei `direction='PRODUCTION'` + `generation_type='pv'`
- Nur wenn `battery_size_kwh` ODER `inverter_manufacturer` befüllt ist
- PROJ-8-konfigurierbar via field_config (`battery_control_acceptable`,
  Default `hidden`)

**API:**
- `meteringPoints[].batteryControlAcceptable` in Public-, Admin-,
  Externe-API (Request + Response).
- Required-Validierung greift nur, wenn das Mitglied tatsächlich Batterie-
  Daten gesetzt hat — sonst entfällt die Frage komplett.

**Frontend (UX-Verbesserung):**
- Neuer `BatteryBlock` in `metering-point-fields.tsx` mit Master-Checkbox
  „Batteriespeicher vorhanden". Nach Aktivieren erscheinen drei gruppierte
  Felder darunter: Größe Batterie (kWh), Hersteller Wechselrichter,
  Speichersteuerung im Sinne der EEG vorstellbar?.
- Deaktivieren der Master-Checkbox cleart alle drei Felder.
- Beim Reload wird der Toggle-Zustand aus dem Vorhandensein eines der drei
  Werte abgeleitet (Pattern aus `DeviatingAddressBlock`).
- `GenerationBlock` schlanker: Batterie-Felder dort entfernt, jetzt nur
  noch generation_type + PV-Leistung + Einspeise-Forecast + Einspeiselimit.

**Mail-Templates:** `FormatGenerationLine` rendert die Antwort wenn gesetzt
als zusätzliches Segment, z. B. `…, Speichersteuerung im Sinne der EEG: Ja`.

### Geändert — Energie-Felder pro Zählpunkt (PROJ-49)
Refactoring: 4 Energie-Felder wandern von `application` auf `metering_point`,
1 neues Feld kommt dazu.

**Datenmodell (Migration 000043):**
- `metering_point` bekommt 6 neue Spalten:
  `consumption_previous_year`, `consumption_forecast`, `feed_in_forecast`,
  `pv_power_kwp`, `feed_in_limit_present`, `feed_in_limit_kw`.
- `application` verliert 4 Spalten:
  `consumption_previous_year`, `consumption_forecast`, `feed_in_forecast`, `pv_power_kwp`.
- Bestandswerte werden verworfen (Entscheidung Owner 2026-05-17: nur In-Review-Anträge betroffen).
- Alte `field_config`-Einträge mit den 4 Namen werden gelöscht — EEGs reaktivieren bewusst.

**Sichtbarkeit (Service-Layer enforced):**
- `consumption_*` nur bei `direction='CONSUMPTION'`.
- `feed_in_forecast` nur bei `direction='PRODUCTION'` (alle Erzeugungsformen).
- `pv_power_kwp` / `feed_in_limit_*` nur bei `direction='PRODUCTION'` + `generation_type='pv'`.
- `feed_in_limit_kw` nur wenn `feed_in_limit_present=TRUE`.

**Neues Feld:** Einspeiselimit (Bool „vorhanden" + optional kW-Wert).
Manche Netzanschlüsse sind leistungstechnisch beschränkt (z. B. „nur 70 % der PV einspeisbar"); EEG braucht diese Info für die Planung.

**API:**
- `POST /api/public/applications` Request: 4 Felder wandern von Top-Level in `meteringPoints[]`-Einträge; 2 neue `feedInLimitPresent` / `feedInLimitKw`.
- `GET /api/admin/applications/{id}` Response: gleiche Bewegung in der Antwort.
- `PUT /api/admin/applications/{id}` Body: 4 Top-Level-Felder werden ignoriert.
- Externe API (`POST /api/external/v1/applications`) analog.

**Mail-Templates + PDF:**
- `FormatGenerationLine` rendert pro Zählpunkt jetzt:
  - CONSUMPTION: `Verbrauch Vorjahr X kWh, Prognose Y kWh`
  - PRODUCTION + pv: `PV 9,9 kWp, Prognose 6000 kWh/J, Speicher 10,5 kWh (Fronius), Einspeiselimit 7,0 kW`
- Die 4 Application-Level-Felder erscheinen nicht mehr im „Zusätzliche Informationen"-Block.

**Frontend:**
- `metering-point-fields.tsx`: 6 neue Felder mit Sichtbarkeitsbedingungen + neuer `ConsumptionDetailsBlock`.
- `registration-form.tsx`: 4 Application-Level-Felder + zugehörige Defaults/Validation/Payload entfernt; per-MP-Payload um die neuen Felder erweitert.
- `admin-eeg-settings-editor.tsx`: Felder wandern automatisch in die „Zählpunkt-Felder"-Sektion (via `CONFIGURABLE_FIELDS.meteringPoint`).

### Geändert — Register-Dialog + Admin-Settings: Audit-Fixes
Vollständiger Inhalts-Audit analog zum Mail-Template-Audit. 51 Findings
in drei Wellen abgearbeitet.

**Welle A (kritisch):**
- `admin-legal-documents-editor.tsx` `handlePolicyToggle` Payload-Fix:
  vollständiger Settings-Snapshot wird mitgesendet — vorher fehlten
  `sepaMandateAtImport` (PROJ-48), `cooperativeSharesEnabled`,
  `cooperativeRequiredShares`, `cooperativeShareAmountCents` (PROJ-37),
  d.h. der Datenschutz-Toggle überschrieb diese Settings stillschweigend
  mit Defaults. **Echter Datenverlust-Pfad behoben.**
- `admin-eeg-settings-editor.tsx` B2B-Label-Korrektur: „für Unternehmen
  und **Gemeinden**" (vorher „Unternehmen und Vereine" — fachlich falsch
  nach PROJ-48; Vereine bekommen kein B2B-Auto-Mandat).
- `admin-eeg-settings-editor.tsx` SEPA-Haupt-Toggle umformuliert auf
  „SEPA-Mandat von der EEG bereitstellen" (vorher: „dem Willkommensmail
  anhängen", was nach PROJ-48 nicht mehr stimmt). Beim
  at-import-Sub-Toggle ausführlicher Hilfetext.
- `registration-form.tsx`: Neuer Hinweistext bei
  `sepaMandateEnabled=true` UND `sepaMandateAtImport=true` — Member
  weiß nun, dass das Mandat erst mit der Beitrittsbestätigung kommt.
  `RegistrationConfig` (Backend + Frontend-Type) um
  `sepaMandateAtImport` erweitert.
- Veraltete Texte „Die zentrale Datenschutzerklärung wird über
  Servereinstellungen konfiguriert" in `app/admin/settings/page.tsx`
  und `admin-legal-documents-editor.tsx` korrigiert — der per-EEG
  Toggle existiert seit PROJ-18.
- Superuser-URL-Hinweis (`/admin/settings?rc=…`) in `settings/page.tsx`
  ersetzt — Code las den URL-Param nie aus, die Anleitung funktionierte
  nicht.

**Welle B (Konsistenz):**
- **`NETWORK_OPERATOR_AUTH_TEXT`** als Konstante in `src/lib/api.ts`
  extrahiert. Public-Form rendert nun aus der Konstante (Single Source
  of Truth, Spec/UI-Drift verhindert).
- `SyncedField` jetzt mit echtem disabled `<Input>` statt visuell
  ähnlichem `<div>` — A11y-Fix für Screen Reader.
- Genossenschaftsanteile-Sichtbarkeits-Bug: Block wird jetzt gerendert,
  sobald `cooperativeSharesEnabled=true` (auch wenn `amountCents=null`).
  Vorher wurde der ganze Block stillschweigend ausgeblendet — Member
  scheiterte beim Submit am Backend-400.
- Du→Sie im Admin-Editor (zwei Stellen in
  `admin-eeg-settings-editor.tsx` mit „Klicke" → „Klicken Sie").
- „Bestätigungs-Mail" → „Eingangsbestätigung" (PROJ-31-Erläuterung).
- Mitglieds­typ-Label „Gemeinde / öffentl. Körperschaft" → ausgeschrieben.
- `orgLabel` für Kleinunternehmer ergänzt („Firmenbezeichnung" statt
  fallback „Firmenname").
- `Aktiv am (Beitrittsdatum)`-Hilfetext: `<p>` → Popover (Frontend-
  Regel-Compliance, Pattern aus `.claude/rules/frontend.md`).

**Welle C (Kosmetik):**
- Unicode-Pfeile `▲`/`▼`/`▴`/`▾` → lucide `ChevronUp`/`ChevronDown`
  in `admin-legal-documents-editor.tsx` + `admin-eeg-settings-editor.tsx`.
- „+ Dokument hinzufügen" → lucide `PlusCircle`-Icon-Pattern.
- Placeholder `"Richtung"` aus `metering-point-fields.tsx` entfernt
  (wurde nie sichtbar, Wert ist immer initial gesetzt).
- `z.B.` → `z. B.` Typografie-Fix in `admin-api-key-editor.tsx`.
- Doppelter Kommentar zur Metering-Points-Karte in `registration-form.tsx`
  entfernt.

Backend + Tests grün.

### Geändert — Mail-Templates: Audit-Fixes + Orphan-Cleanup
Vollständiger Inhalts-Audit aller 8 Mail-Templates + Behebung der
gefundenen Inkonsistenzen.

**Welle 1 (kritisch):**
- `application_imported_member.html` um PROJ-48-Pfad erweitert: neuer
  `HasMandateAttachment`-Flag in `importedTemplateData` triggert einen
  zusätzlichen Block „Ihr SEPA-Lastschriftmandat" mit Signatur-Anleitung
  (Ausdruck oder ID-Austria-App) — wird gerendert, wenn beim Import ein
  Basis-Mandat angehängt wurde (PROJ-48-`sepa_mandate_at_import=true`-
  Pfad für `einzugsart=core`). B2B-Block (PROJ-47) bleibt parallel.
- `application_imported_eeg.html` analog: zusätzlicher Hinweis-Block,
  wenn das Mitglied das Basis-Mandat mit ausgefüllter Mandatsreferenz
  bekommen hat — Admin weiß, dass auf unterschriebene Rücksendung
  gewartet werden muss, bevor Lastschriften eingezogen werden.
- `approvalSepaMandateType` und `resolveSepaMandateType` an PROJ-48
  angepasst: SEPA-Variante richtet sich jetzt allein nach
  `app.einzugsart` (Auto-Logik via Mitgliedstyp + useCompanySEPAMandate
  entfernt — entsprach nicht mehr dem neuen Default-Core-Workflow).
- `application_approved_eeg.html` **gelöscht** (Orphan seit PROJ-46
  Stage B). `SendApprovalEmail`-Method aus MailService-Interface,
  NoOpMailService und SMTPMailService entfernt. Zugehörige Tests
  (`TestSendApprovalEmail*`, `TestApprovalTemplate*`) entfernt.
  Auch der `approvalTpl`-Field und `approvedEEGTemplateData`-Typ weg.

**Welle 2 (Inhalte + Konsistenz):**
- `application_submitted_member.html`:
  - SEPA-Tabellenzeile vereinfacht (vorher mit verschachtelter
    SEPAMandateEnabled/Accepted-Logik): zeigt jetzt klare drei
    Varianten — „Mandat als PDF-Anhang", „Mandat wird mit
    Beitrittsbestätigung übermittelt" (PROJ-48-Pfad), oder
    „Online-Zustimmung erteilt"
  - Redundanter Schluss-Text entfernt (war doppelt mit
    Confirmation-Box am Anfang)
- `application_submitted_eeg.html`: zusätzliche Zeile
  „E-Mail bestätigt am: …" wenn PROJ-31 aktiv ist — macht den
  Zeitversatz zwischen Submit und EEG-Mail-Versand transparent.
  `EmailConfirmedAt`-Feld in `eegTemplateData` ergänzt.
- `application_needs_info_member.html`: Anleitung erweitert um den
  Hinweis, dass die EEG den ursprünglichen Antragslink erneut zusenden
  kann, wenn das Mitglied Angaben direkt im Form korrigieren möchte
  (vorher nur „E-Mail antworten").
- `application_activated_member.html`: realistischere Formulierung —
  „formal aktiv, tatsächliche Teilnahme startet sobald der
  Netzbetreiber freigeschaltet hat" (vorher überoptimistisch
  „ab sofort am Sharing teil"). Plus erste-Abrechnungs-Hinweis.
- **Konsistente Signaturen quer durch alle Member-Templates**:
  „Ihr Team von {EEG-Name}" mit Fallback „Ihre Energiegemeinschaft"
  (vorher mal „Ihr eegFaktura-Team"). Der eegFaktura-Brand bleibt
  nur im Footer als Erzeuger-Hinweis.
- Alle Member-Templates beginnen einheitlich mit
  „Sehr geehrte/r {Vorname} {Nachname}".

### Neu — PROJ-48: SEPA-Default-Core + konfigurierbares Mandat-Timing + B2B-Hinweis
Drei zusammenhängende Änderungen am SEPA-Workflow:

1. **Default-Einzugsart immer `core`.** Die Auto-Logik „Firmenlastschrift
   bei Mitgliedstyp company/association mit useCompanySEPAMandate=true"
   im Submit-Pfad **entfällt ersatzlos**. Submit-Mail enthält jetzt
   immer das Basis-Mandat (oder kein PDF, je nach Setting 3). Admin
   kann die Einzugsart per Antrags-Edit weiterhin auf `b2b` umstellen.
2. **B2B-Hinweis-Block in der Submit-Mail** bei Mitgliedstyp
   `company` und `municipality` — kurzer Satz: „Falls statt der
   Basislastschrift eine Firmenlastschrift (SEPA B2B) notwendig ist,
   meldet sich {EEG-Name} mit den notwendigen Unterlagen bei Ihnen."
   (Verein bewusst ausgenommen — User-Wunsch.)
3. **Neues EEG-Setting `sepa_mandate_at_import`** (Default `FALSE` =
   heutiges Verhalten). Bei `TRUE` wird das SEPA-Mandat-PDF NICHT
   beim Submit, sondern erst beim Import mit eingedruckter
   Mandatsreferenz = Mitgliedsnummer versendet — auch für `core`
   (bislang nur PROJ-47-Pfad für `b2b`).

Architektur-Hintergrund: PROJ-48-Setting löst den Konflikt „digital
signiertes Dokument darf nicht mehr modifiziert werden". Wenn die EEG
digitale Mandate verwendet und Mandatsreferenz im Dokument verlangt
wird, ist der at-import-Pfad der einzige saubere Weg. Volltext zur
Digital-Signatur-Diskussion: `docs/open-questions.md` OQ-6 (neu).

- Migration `000042_sepa_mandate_at_import`
- `RegistrationEntrypoint.SEPAMandateAtImport` + Repo + Settings-Endpoint
- Submit-Mail-Logik: kein PDF bei `sepa_mandate_at_import=true`,
  ansonsten immer Basis-Variante (Firmenlastschrift-Auto-Wahl entfernt)
- Import-Mail-Logik: zusätzlicher Basis-Mandat-Anhang bei
  `einzugsart=core` + `sepa_mandate_at_import=true` (PROJ-47-B2B-Pfad
  unverändert)
- Mail-Template (`application_submitted_member.html`): B2B-Hinweis-
  Block conditional auf neuem `ShowB2BHint`-Flag
- Frontend Admin-Settings-Editor: neuer Switch „SEPA-Mandat erst beim
  Import senden" inkl. Tooltip-Hinweis auf Digital-Signatur-Use-Case
- OQ-6 in `docs/open-questions.md` ergänzt: vollständige Behandlung der
  Architektur-Implikationen einer digitalen Mandat-Signatur

### Neu — PROJ-47: B2B-SEPA-Firmenlastschrift-Mandat mit Mandatsreferenz beim Import
Schließt die in PROJ-46 erkannte Lücke: ein B2B-Antragsteller bekam
zwar bei Submission ein Firmenlastschrift-PDF, aber ohne die später
vergebene Mitgliedsnummer als Mandatsreferenz — die B2B-Bank verlangt
diese aber ausdrücklich. Mit PROJ-47 wird beim Import ein **zweites
Firmenlastschrift-Mandat-PDF mit eingedruckter Mandatsreferenz =
Mitgliedsnummer** generiert und an die Member-Mail (+ EEG-Kopie)
angehängt, das der Member ausdrucken und an seine Hausbank
weiterreichen kann.

- `pdf.SEPAMandateData`: neues optionales Feld `MandateReference`.
  Beide PDF-Renderer (Generate / GenerateCompany) drucken den Wert
  inline statt des Platzhalters „wird von … ausgefüllt".
- `mail.Sender` erweitert um `Attachment`-Struct +
  `SendWithAttachments(...)` für Multi-Anhang-Versand. Bestehende
  Single-Attachment-API bleibt und delegiert intern.
- `SendImportedNotification` nimmt zusätzlich `b2bMandatePDF []byte`;
  bei non-empty wird das B2B-Mandat als zweiter PDF-Anhang verschickt
  (Dateiname `sepa-firmenlastschrift-mandat-<Mitgliedsnr>.pdf`).
- `AdminApplicationService` bekommt
  `sepaMandateGenerator pdf.SEPAMandateGenerator` als Dependency.
  Beim Post-Import-Notification wird bei `einzugsart=b2b` der B2B-
  Mandat-Generator aufgerufen, Debtor-Name aus CompanyName,
  Mandatsreferenz aus MemberNumber, Logo aus EEG-Cache.
- Mail-Template `application_imported_member.html` ergänzt um Hinweis
  auf den zweiten PDF-Anhang im b2b-Block.
- Best-Effort bei B2B-PDF-Fehlern (Log + ohne 2. Anhang weiter); die
  Hauptmail mit Beitrittsbestätigung geht in jedem Fall raus.

### Neu — PROJ-46 Stage D: Activation-Check via Core
Admin-getriggerter Batch-Check ersetzt das ursprünglich geplante Cron-
Polling (User-Entscheidung B). Button „Aktivierung im Core prüfen" in
der Antrags-Übersicht (`/admin/applications`) ruft einen neuen Endpoint
auf, der alle `ready_for_activation`-Anträge der eigenen Tenants gegen
den eegFaktura-Core abgleicht und ACTIVE-Mitglieder automatisch auf
`activated` setzt.

- Neuer Endpoint `POST /api/admin/applications/check-activation` (kein
  ID, batch). Tenant-Scope kommt aus den JWT-Claims (Superuser ohne
  Filter, sonst nur eigene RCs).
- `coreclient.CoreParticipantSummary` um `Status string` erweitert
  (Werte: `NEW`, `PENDING`, `ACTIVE`).
- `ImportService.CheckActivations`: gruppiert Kandidaten per Tenant,
  ruft Core `GET /participant` einmal pro Tenant, mappt per
  `target_participant_id`, transitioniert bei `Status == "ACTIVE"`
  via guarded UpdateStatusAdminTx + Status-Log-Eintrag mit Actor
  `system:activation-check`.
- `ApplicationRepository.ListReadyForActivation(allowedRCNumbers)`
  liefert die minimalen Felder für den Cross-Reference.
- Frontend-Button in `applications-page-content.tsx`: zeigt Toast mit
  Ergebnis (`X von Y auf Aktiviert gesetzt`), refresht danach die Liste.
  Bei 0 Treffern oder Fehlern entsprechende Info/Warning-Toasts.

### Neu — PROJ-46 Stage C: Admin-UI für Post-Import-Stati
- `ApplicationStatus`-Typ um drei neue Werte erweitert
  (`awaiting_bank_confirmation`, `ready_for_activation`, `activated`)
- `AdminStatusBadge`: neue Farben — Amber für „Warte auf Bank-Bestätigung",
  Cyan für „Bereit zur Aktivierung", tiefes Smaragd für „Aktiviert"
- `admin-filter-panel`: die drei neuen Stati erscheinen als Filter-Option
- `admin-status-actions`: drei neue Block-Layouts:
  - `awaiting_bank_confirmation`: prominente Amber-Hinweisbox „Warte auf
    Bank-Bestätigung" + Buttons „Bank-Bestätigung erhalten", „Zurück in
    Prüfung", „Import zurücksetzen"
  - `ready_for_activation`: Buttons „Als aktiv markieren" (grün),
    „Zurück in Prüfung", „Import zurücksetzen"
  - `activated`: rein informativer Text — keine weiteren Aktionen
    (strikter Endzustand)
- Reset-Import-Dialog-Warning erweitert: erwähnt jetzt explizit, dass
  `activated`-Anträge nicht resetbar sind und dass Mitgliedsnummer +
  Bank-Bestätigung mitgelöscht werden

### Neu — PROJ-46 Stage B: PDF-Timing + Member-Mails nach Import + Aktivierung
PDF-Generierung wandert von `→ approved` zum Import-Zeitpunkt (wenn die
Mitgliedsnummer steht — Voraussetzung für die B2B-SEPA-Mandatsreferenz):

- Drei neue Mail-Templates: `application_imported_member.html`,
  `application_imported_eeg.html`, `application_activated_member.html`
- Neue MailService-Methoden `SendImportedNotification` (Member + EEG)
  und `SendActivatedNotification` (Member only). NoOpMailService und
  Interface entsprechend erweitert.
- `SendImportedNotification` schickt PDF-Anhang an Member und Kopie an
  EEG-Contact. Beide Templates zeigen bei `einzugsart=b2b` einen
  Zusatz-Hinweis: Member bekommt die Anleitung zur Hausbank-Pre-
  Notification, EEG sieht den Hinweis „Auf Bank-Bestätigung warten —
  bitte auf ready_for_activation weiterschalten".
- Neue Service-Methode `AdminApplicationService.SendPostImportNotification(appID)`
  bündelt die heavy-Loads (App, MPs, Status-Log, Consents, Entrypoint,
  FieldConfig, Logo) + PDF-Build + Mail-Send. Aus dem HTTP-Import-
  Handler nach `importService.Import()`-Erfolg in Goroutine aufgerufen
  (best-effort, blockiert nicht die HTTP-Response).
- `→ approved`-Trigger im `ChangeStatus` entfernt — die alte
  Approval-Mail an EEG (ohne Mitgliedsnummer im B2B-Mandat) entfällt
  komplett, ersetzt durch den Import-Trigger.
- `→ activated`-Trigger ergänzt: schickt Welcome-Mail an Member über
  `SendActivatedNotification` in Goroutine.
- `SendApprovalEmail` bleibt auf dem MailService-Interface (für Test-
  Kompatibilität), wird aus Produktiv-Code aber nicht mehr aufgerufen
  (Deprecation-Kommentar gesetzt). `application_approved_eeg.html`
  bleibt vorerst im Repo (kein aktiver Send-Pfad mehr).
- Prometheus-Counter neu: `eeg_imported`, `member_imported`,
  `member_activated` (success/failed-Labels wie bei bestehenden Mails).

### Neu — PROJ-46 Stage A: Stati für Import-Nachbereitung
Erste Stage: DB + Backend-Übergänge + Reset-Erweiterung. Mails (Stage B),
Admin-UI (Stage C) und Activation-Check-Button (Stage D) folgen separat.

- Migration `000041_post_import_statuses`: drei neue Status-Werte
  (`awaiting_bank_confirmation`, `ready_for_activation`, `activated`),
  CHECK-Constraint erweitert, zwei neue Audit-Timestamps
  (`bank_confirmed_at`, `activated_at`)
- Import-Service: nach erfolgreichem `→ imported` läuft automatisch
  ein Branch — `einzugsart=b2b` ⇒ `awaiting_bank_confirmation`,
  sonst direkt `ready_for_activation`. Status `imported` existiert
  nur Millisekunden als Landing-Zone für die Import-Bookkeeping.
- `adminTransitions`-Map: neue Übergänge für die zwei mittleren
  Stati (manuelle Weiterschaltung + Rückwärts auf `under_review`).
  `activated` ist strikter Endzustand, keine Transitions hinaus.
- `UpdateStatusAdminTx`: COALESCE-Pattern um `bank_confirmed_at`
  und `activated_at` erweitert; Service stempelt die Timestamps
  beim jeweiligen Übergang.
- Reset-Import (PROJ-30) erweitert: Reset ist jetzt auch aus
  `awaiting_bank_confirmation` und `ready_for_activation` möglich
  (zurück auf `approved`). Aus `activated` **nicht** — strikter
  Endzustand, Deaktivierung muss im Core erfolgen. Reset cleart
  zusätzlich `bank_confirmed_at` + `activated_at` für sauberen Retry.
- CLAUDE.md Status-Sektion aktualisiert (3 neue Stati + 7 neue
  Transition-Einträge dokumentiert).

### Neu — PROJ-45: Erzeugungsform + Batterie + typabhängige Sichtbarkeit
Drei zusammenhängende Erweiterungen rund um Erzeugungs-Zählpunkte:

1. **Erzeugungsform pro PRODUCTION-Zählpunkt** — neues Pflichtfeld
   `generation_type` mit den Werten `pv`/`hydro`/`wind`/`biomass`,
   Default `pv`. Bestandsdaten werden migrationsweise auf `pv` gesetzt.
   DB-CHECK erzwingt: CONSUMPTION ⇒ NULL, PRODUCTION ⇒ einer der vier Werte.
2. **Batterie + Wechselrichter pro PV-Zählpunkt** — zwei neue PROJ-8-
   konfigurierbare Felder `battery_size_kwh` (NUMERIC) und
   `inverter_manufacturer` (Freitext). Default `hidden`; werden nur
   gerendert wenn EEG-Konfig aktiv UND `generation_type='pv'`.
3. **Typabhängige Sichtbarkeit der App-Level-Energie-Felder** —
   Verbrauchs-Felder (Wärmepumpe, E-Auto, Verbrauch …) erscheinen nur
   wenn der Antrag mindestens einen CONSUMPTION-Zählpunkt hat;
   Erzeugungsfelder (PV-Leistung, Einspeisung Prognose) nur bei
   PRODUCTION-Zählpunkten. Frontend rendert live; Backend cleart die
   Felder beim Speichern (`clearAppFieldsByMpTypes`) und gated den
   required-Check entsprechend.

Migration `000040_generation_type_and_battery` läuft als Pre-Upgrade-
Job automatisch beim nächsten Deploy.

- Service-Layer-Normalisierung (`normalizeMeteringPointGeneration`):
  CONSUMPTION ⇒ generation_type/battery/inverter NULL; PRODUCTION ohne
  expliziten Typ ⇒ `pv`; non-pv ⇒ battery/inverter NULL — Schutz gegen
  forged Clients und konsistente Persistenz
- Admin-Edit-Form (`admin-edit-form.tsx`): Erzeugungsform-Select pro
  PRODUCTION-Zählpunkt + Batterie/Hersteller-Inputs bei PV
- Admin-Detail-Tabelle: neue Spalte „Erzeugung" mit kompakter
  Darstellung „PV, Speicher 10,5 kWh (Fronius)"
- Approval-PDF: zusätzliche Zeile pro PRODUCTION-Zählpunkt
  („Erzeugung: PV, Speicher 10 kWh (Fronius)")
- Mail (Member + EEG): Erzeugungs-Zeile in der Zählpunkt-Tabelle
- Excel-Export: drei neue Spalten am Ende der Zeile
  (`Erzeugungsform`, `Größe Batterie (kWh)`, `Hersteller WR`) —
  eegFaktura-Importer ignoriert unbekannte Spalten, kein Import-Risiko
- `validateConfigurableRequiredFields` neue Signatur mit `mps`-Parameter
  für typabhängiges Gating; Unit-Tests passen `nil` (kein Gating).

### Neu — PROJ-44: Netzbetreiber-Vollmacht (per-EEG konfigurierbar)
Manche Netzbetreiber (z.B. Netz OÖ) verlangen eine separate Vollmacht
des Mitglieds, damit die EEG in dessen Namen mit dem Netzbetreiber
verhandeln darf. Die Vollmacht ist nicht Teil der EEG-Mitgliedschafts­
zustimmung und nicht bei jeder EEG nötig — daher als neues
konfigurierbares Feld (PROJ-8-Pattern, Default `hidden`).

- Migration `000039_network_operator_authorization`: zwei Spalten auf
  `application` — `network_operator_authorization BOOLEAN NOT NULL DEFAULT FALSE`
  + `network_operator_authorization_at TIMESTAMPTZ NULL`
- Neues konfigurierbares Feld `network_operator_authorization` —
  EEGs mit Anforderung setzen es auf `required`, Bestands-EEGs bleiben
  auf `hidden` (kein Sichtbarkeitswechsel ohne Admin-Aktion)
- Verbindlicher Wortlaut der Vollmacht im Frontend (Checkbox-Label),
  Wortlaut versioniert über Code-Commit (keine DB-Versionierung — YAGNI)
- Service-Layer: `_at` wird automatisch auf `NOW()` gesetzt, wenn das
  Flag von FALSE auf TRUE wechselt; `clearNetworkAuthIfHidden` schützt
  vor forged Clients, die das Flag für EEGs mit `hidden`-Config setzen
- Approval-PDF + Member-/EEG-Mail: rendern „Netzbetreiber-Vollmacht
  erteilt: Ja" über bestehenden `buildConfigurableFields`-Pfad;
  FALSE wird unterdrückt (Default für Bestandsanträge)
- Admin-Detail: zeigt Vollmacht + Erteilungs-Timestamp, wenn erteilt
- Excel-Export: bewusst **nicht** befüllt — eegFaktura-Importer­spalten­
  struktur kennt das Feld nicht, Audit-Trail liegt in DB + PDF + Mail

### Geändert — Node-Runtime auf Node 22 LTS gebumpt + automatischer EOL-Check
Node 20 ist seit 30. April 2026 End-of-Life — keine neuen Security-Patches
mehr. Aktualisiert auf Node 22 LTS (Support bis April 2027), minimaler
Versions-Sprung mit geringstem Regressions-Risiko.

- `Dockerfile.frontend`: 3× `node:20-alpine` → `node:22-alpine`
- `.github/workflows/ci.yml` + `snyk.yml`: `node-version: '20'` → `'22'`
- `package.json`: `@types/node ^20` → `^22` (npm install regeneriert das Lock)
- `dependabot.yml`: Filter für `@types/node` Major-Bumps bleibt aktiv —
  bei nächstem Runtime-Sprung manuell nachziehen
- Neuer Workflow `.github/workflows/eol-check.yml`: läuft monatlich
  (`cron: '0 6 1 * *'`), fragt endoflife.date für **Node**, **Go**,
  **PostgreSQL** und öffnet GitHub-Issues sobald eine Komponente
  innerhalb von 60 Tagen EOL erreicht oder bereits EOL ist. De-dupliziert
  via offene `eol-check`-Issues, sodass kein monatliches Spamming
- Nach jedem Upgrade muss der `cycle`-Eintrag im EOL-Workflow auf die
  neue Major-Version nachgezogen werden (siehe Inline-Kommentar)

### Neu — PROJ-40: EEG-Umzuordnung eines Antrags im Review
Wenn ein Mitglied über den falschen RC-Link der EEG A registriert hat,
aber eigentlich zur EEG B gehört, kann der Admin den Antrag direkt
umordnen — ohne Re-Submit durch das Mitglied.

- Neuer Endpoint `POST /api/admin/applications/{id}/reassign-eeg`
- **Tenant-Check beidseitig:** Admin muss für Quelle UND Ziel autorisiert
  sein (oder Superuser); sonst 403
- **Reassignable nur in aktiver Review-Phase:** `submitted`,
  `email_confirmed`, `under_review`, `needs_info`. Anything else → 409
- **Neue Referenznummer** wird über den per-EEG-Counter (PROJ-35) der
  Ziel-EEG vergeben, damit die Member-facing-ID zur neuen EEG passt
- **Audit-Trail:** status_log-Entry mit Status unverändert + Reason +
  `[system] previous rc_number=...` + `[system] previous reference_number=...`
- **Repo-Guard** (defense-in-depth): `UpdateRCNumberTx` validiert
  `WHERE id=$ AND rc_number=$expected AND status IN (...)` — bei 0 Rows
  ErrConflict
- **Frontend**: Button „EEG umzuordnen" im Statusaktionen-Block, sichtbar
  nur wenn der Admin ≥ 2 EEGs verwaltet. Dialog mit Dropdown der Ziel-EEGs +
  Begründung + Hinweis-Block auf die neue Referenznummer
- **Out-of-Scope (V1):** Bulk-Reassign, Member-Mail, Re-Validierung von
  Cooperative-Shares / Field-Config / Email-Confirmation-Setting

### Neu — PROJ-42: E-Fahrzeug-Detailerfassung
Das bestehende `electric_vehicle`-Ja/Nein wird ergänzt um zwei optionale
Detail-Felder, die für die EEG-Lastprofil-Optimierung relevant sind:

- `electric_vehicle_count` (INT) — Anzahl der E-Fahrzeuge im Haushalt
- `electric_vehicle_annual_km` (INT) — geschätzte Gesamt-Jahreskilometer

Beide Felder folgen dem PROJ-8-Configurable-Fields-Pattern: pro EEG
einstellbar (default `hidden`). Im Public-Form werden sie **nur**
angezeigt, wenn (a) die EEG sie aktiviert hat UND (b) der Bewerber
„Ja" beim E-Auto angekreuzt hat. Service-Layer cleart beide Werte
serverseitig auf NULL falls `electric_vehicle != true` (kein DB-CHECK,
sondern Service-Gate `clearEVDetailsIfDisabled`).

Mail (Member + EEG), Approval-PDF, Excel-Export, Admin-Detail werden
über die bestehende Configurable-Fields-Pipeline automatisch versorgt
— sobald die Felder konfiguriert sind, erscheinen sie im
„Zusätzliche Informationen"-Block.

Migration: `db/migrations/000038_ev_details.up.sql`.

### Geändert — PROJ-41 + PROJ-43: Mail-Versand jetzt hard-fail
Der initiale Best-Effort-Goroutine-Versand wurde umgestellt auf:

- **Synchron + pre-commit**: rejected/needs_info-Mail wird gerendert und
  versendet, BEVOR `tx.Commit()` läuft. Bei Fehler greift `defer tx.Rollback()`
- **Hard-fail**: Mail-Fehler → Statuswechsel wird NICHT persistiert + API
  antwortet 500 mit Fehlermeldung → Admin sieht das Problem sofort im Dialog
  („Mail konnte nicht versendet werden"), kein stilles Scheitern im Log
- Approval-Mail bleibt vorerst best-effort (PDF-generation macht Sync teurer)
- Submission-Mails bleiben unverändert (public-facing, würde Antrags-Submit
  blocken)

### Neu — PROJ-41 + PROJ-43: Status-Change-Mails an Mitglied
Bisher erfuhr der Beitrittswerber nichts, wenn der EEG-Admin den Antrag
ablehnte oder Rückfragen stellte — der Antrag stand einfach still. Jetzt
löst jeder Wechsel auf `rejected` (PROJ-41) bzw. `needs_info` (PROJ-43)
automatisch eine E-Mail an `application.email` aus.

- Zwei neue Mail-Templates (`application_rejected_member.html`,
  `application_needs_info_member.html`) übernehmen die vom Admin
  eingegebene Begründung/Rückfrage **1:1** in den Mail-Body
- Reply-To = EEG-Kontakt-E-Mail, damit Antworten direkt an die EEG gehen
- Admin-Dialog zeigt einen blauen Hinweis-Block: „Der hier eingegebene
  Text wird per E-Mail an den Beitrittswerber übermittelt"
- Best-Effort + async: scheitert der Versand, wird der Statuswechsel nicht
  zurückgerollt — Fehler landet im Log + Prometheus-Metric
  `mail_sent_total{kind="member_rejection|member_needs_info"}`
- Out of scope: BulkChangeStatus löst (vorerst) keine Mails aus

### Neu — PROJ-39: Titel-Nach + Bankname im Public-Form + abweichende Adresse je Zählpunkt
Drei unabhängige Erweiterungen am öffentlichen Antragsformular.

- **„Titel nach"** als zusätzliches optionales Personenfeld (z.B. BSc, MSc, MBA). Bestehende `titel`-Spalte bleibt erhalten und repräsentiert implizit „Titel vor". Migration 000037 fügt `application.titel_nach` hinzu. Sichtbar in Mail, PDF und Excel-Export
- **„Bankname"** ist jetzt direkt vom Mitglied eingebbar (war bisher admin-only). Spalte `application.bank_name` existierte schon, nur neue Frontend- und API-Pfade
- **Abweichende Adresse je Zählpunkt** (Bricht V1-Architekturentscheidung!): Migration 000037 fügt 4 Adress-Spalten auf `metering_point` hinzu. UI zeigt eine Checkbox „Abweichende Adresse" pro Zählpunkt; bei Aktivierung werden Straße, Hausnummer, PLZ, Ort eingeblendet. Checkbox-State wird **nicht** persistiert — der Zustand ergibt sich beim Reload daraus, ob die vier Adressfelder gefüllt sind. Server enforciert die All-or-Nothing-Regel (entweder alle vier leer oder alle vier gesetzt)
- Mail (Member + EEG), Approval-PDF, Excel-Export, Admin-Detail-View berücksichtigen alle drei neuen Felder
- CLAUDE.md + docs/architecture.md aktualisiert: alte „all metering points use the same address as the member"-Klausel entfernt

### Behoben — Reset-Import: Mitgliedsnummer wird gelöscht
Beim Zurücksetzen eines Imports (`imported → approved`) blieb bisher die
Mitgliedsnummer am Antrag stehen, obwohl die zugehörige Participant-Zeile
in eegFaktura nicht mehr existiert. Resultat: stale Anzeige im Admin-Detail
+ Konflikt-Vorschlag beim nächsten Import-Versuch (selbe Mitgliedsnummer
würde wieder vorgeschlagen).

- **Backend** (`ResetImportTx`): zusätzlich `member_number = NULL`
- **Audit-Trail** (`AdminApplicationService.ResetImport`): die vorherige
  Mitgliedsnummer wird wie schon zuvor die `target_participant_id` an die
  Begründung angehängt (`[system] previous member_number=<x>`), damit sie
  nach dem Reset im Statusverlauf nachvollziehbar bleibt
- **Doku**: `docs/api-spec.md` 6.5.3 ergänzt um die zusätzliche Spalte +
  erweiterten Log-Reason

## 2026-05-16

### Behoben — PROJ-31 Constraint-Lücke + Helm-Fix

- **DB**: Migration 000036 ergänzt `email_confirmed` im `application_status_check`-CHECK-Constraint. Davor lief jeder `confirm-email`-POST in einen Postgres-23514-Fehler → HTTP 500 „An internal error occurred". Ursache: PROJ-31 hatte die Status-Konstante + Transition-Map gepflegt, die DB-Constraint aber nie angepasst (Tests liefen gegen Go-Fake-Store, nicht gegen echtes Postgres)
- **Helm**: Backend-Deployment bekommt `PUBLIC_BASE_URL` aus `frontend.nextauthUrl` (single source of truth für die öffentliche App-URL). Vorher war die Env-Var im Chart gar nicht definiert → der PROJ-31-Confirm-Link wurde nie generiert (silent fallback auf Legacy-Flow ohne Bestätigungs-Block in der Mail)
- **Doku**: `docs/architecture.md` dokumentiert das Status-Set als 3-place-Invariant (Code-Konstanten + adminTransitions-Map + DB-CHECK-Constraint)

### Neu — PROJ-38: Status-Modell-Hygiene & Audit-Fixes
Code-Audit nach der PROJ-31-Constraint-Regression. Drei Findings umgesetzt, zwei als False-Positive verworfen.

- **`UpdateStatusAdminTx`** mit guarded `WHERE status = $expected_from` — bei 0 betroffenen Rows kommt `ErrConflict` (HTTP 409). Damit ist der admin-seitige Status-Schreibpfad auf dem gleichen Schutz-Niveau wie alle anderen `Mark*Tx`-Methoden. Vergisst ein Caller die Transition-Map oder mutiert ein paralleler Prozess parallel den Status, schlägt die UPDATE jetzt sauber fehl statt still durchzulaufen
- **`isKnownStatus`** deckt jetzt alle 9 Status-Werte ab (`email_confirmed` fehlte). Defensiv — der `adminTransitions`-Layer hatte die Konsequenz bereits korrekt abgefangen
- **`ResetImport`** dokumentiert, warum der PROJ-31-Confirmation-Gate hier intentional fehlt (Antrag bereits einmal vetted via `approved → imported`)
- Out of scope für separate Specs: Submit-Mail-Retry, Auto-Reject-Doppel-Metrik bei parallelen Pods

## 2026-05-15

### Neu — PROJ-37: Genossenschaftsanteile

EEG-Admins können pro EEG aktivieren, ob Mitglieder bei der Registrierung Genossenschaftsanteile zeichnen müssen. Die Pflichtanzahl und der Wert je Anteil sind per EEG konfigurierbar; das Formular zeigt eine Live-Berechnung des Gesamtbetrags, die Beitrittsbestätigung weist die Anteile als eigene Sektion aus.

- **DB**: Migration 000035 fügt `registration_entrypoint.cooperative_shares_enabled` + `cooperative_required_shares` + `cooperative_share_amount_cents` und `application.cooperative_shares_count` hinzu (Integer-Cents für Geld, keine Float-Drift)
- **Admin-Settings**: neuer Abschnitt „Genossenschaftsanteile" mit Toggle + zwei conditional sichtbaren Inputs (Pflichtanteile + €-Wert). Validierung: enabled=true ⇒ beide Werte Pflicht, positiv
- **Public-Form**: konditioneller Block „Genossenschaftsanteile" zwischen Zählpunkten und Bankverbindung mit Hinweistext „Pflichtanteil je Standort: N", Eingabe (min=N, prefilled=N), Live-Berechnung Wert × Anzahl = Gesamtbetrag
- **Submit-Validierung**: `count >= required_shares` (Pflicht wenn EEG enabled). Konfig-Änderungen wirken **prospektiv** — bestehende Anträge bleiben unverändert
- **Admin-Detail**: eigene Mini-Box „Genossenschaftsanteile: N × X € = N·X €" mit Orange-Hinweis falls Bestand unter aktuellem Pflichtmaß
- **Beitrittsbestätigungs-PDF**: neue Sektion „GENOSSENSCHAFTSANTEILE" mit Anzahl × Wert = Gesamtbetrag
- **Nicht in Excel-Export, nicht in Core-Payload** — rein im Onboarding (eegFaktura hat keine Spalte dafür)
- **Bekannte V1-Lücke**: Admin-Edit-Form kennt das Feld noch nicht. Korrektur über needs_info-Flow möglich; Direkt-Edit folgt in V1.1 falls häufig benötigt

### Neu — PROJ-36: Optionale Rechtsdokumente als Info-Dokumente
Beta-Feedback: optionale Checkboxen waren verwirrend (Mitglieder wussten nicht, ob ihr fehlendes Häkchen rechtlich relevant ist). Der Toggle pro Rechtsdokument ist jetzt binär — **Pflicht-Zustimmung** oder **Nur zur Information**.

- **DB**: Migration 000034 fügt `document_consent.consent_type` (`explicit` | `informational`) hinzu, Default `explicit` für Bestandsdaten
- **Public-Form**: Pflicht-Dokumente bleiben Checkboxen; Info-Dokumente landen in einem eigenen „Zur Information"-Block mit Top-Border-Separator unterhalb aller Pflicht-Häkchen
- **Backend** (`ApplicationService.SubmitApplication`): schreibt automatisch `informational`-Consent-Einträge für jedes nicht-required `legal_document` der EEG — Audit-Trail bleibt vollständig auch ohne Häkchen
- **Admin-Detail + Beitrittsbestätigungs-PDF**: zwei separate Blöcke „Zugestimmte Dokumente · Zugestimmt am …" / „Zur Kenntnis genommene Dokumente · Kenntnis genommen am …"
- **Admin-Settings**: Toggle-Label kontextsensitiv („Mitglied muss zustimmen" / „Nur zur Information"), erklärender Hilfetext darunter, Listen-Badge sagt „Pflicht-Zustimmung" bzw. „Nur zur Information"

## 2026-05-14

### Neu — PROJ-35: Per-EEG-Referenznummern

Antrags-Referenznummer im Format **`<RC>-<Jahr>-<NNNN>`** (z.B. `RC105720-2026-0001`) statt der bisherigen globalen `MO-YYYY-NNNNNN`-Sequenz. Counter resettet pro EEG und pro Jahr.

- Migration 000033 mit Counter-Tabelle `reference_number_counter (rc_number, year, last_value)`; atomare Increment via `INSERT … ON CONFLICT DO UPDATE … RETURNING`
- Bestehende Anträge behalten ihre alten Refs (Links in bereits verschickten Mails bleiben gültig)
- 4-stelliger Counter reicht für 9 999 Anträge/EEG/Jahr — Overflow gibt sprechenden Fehler statt Format zu erweitern

### Neu — PROJ-34: Robuste Import-Recovery
Behebt den „stuck-in-flight"-Fehlerklasse, die heute im Test-Cluster sichtbar wurde (Antrag bleibt nach DB-UNIQUE-Verletzung dauerhaft in `approved + in-flight`-Zustand).

- **Orphan-Fallback**: Wenn das Bookkeeping nach erfolgreichem Core-Insert fehlschlägt (UNIQUE-Index aus Migration 28 etc.), wechselt der Antrag in einer zweiten Transaktion auf `import_failed` mit `target_participant_id` und sprechender Fehlermeldung. Der bestehende Reset-Import-Flow (PROJ-30) wird damit zur Recovery-Route.
- **Lokaler Pre-Check** vor dem Core-Aufruf: `MemberNumberUsedLocally` blockiert duplikate `member_number` im selben EEG mit 409, bevor irgendetwas an den Core geht — kein Orphan-Teilnehmer mehr aus diesem Fehlerpfad
- **Stuck-Detection**: `AdminApplicationDetailResponse.importStuck` (server-side berechnet: `approved + import_started_at > 2 min + finished_at NULL`)
- **Zwei neue Admin-Endpoints**:
  - `POST /api/admin/applications/{id}/mark-imported-manually` — Admin gibt Core-UUID + Mitgliedsnummer ein, sauberer Übergang nach `imported`
  - `POST /api/admin/applications/{id}/clear-import-lock` — Lock raus, Status bleibt `approved` (Duplikatsrisiko, sprechender Warntext)
- **Admin-UI**: oranger Banner über der Statusaktions-Card mit zwei Recovery-Buttons inkl. Bestätigungsdialogen

### Neu — PROJ-33: EEG-Logo aus Core *(2026-05-14, Phase 2 von PROJ-32)*

EEG-Logo aus eegfaktura-billing-Service ziehen und in die Beitrittsbestätigung + SEPA-Mandat einbetten.

- **Endpoints**: `GET /cash/api/billingConfigs/tenant/{rc}` → `headerImageFileDataId` als Indikator, dann `GET /cash/api/billingConfigs/{billingConfigId}/logoImage` → Bytes
- **DB**: Migration 000032 mit `eeg_logo_bytes BYTEA`, `eeg_logo_mime TEXT`, `eeg_logo_synced_at TIMESTAMPTZ`
- **Caps**: 256 KB Hard-Limit via `io.LimitReader`, MIME-Whitelist `image/png|jpeg|gif` (gofpdf-kompatibel)
- **Best-effort**: Logo-Fetch-Fehler bricht den Stammdaten-Sync nicht ab; `logoSyncWarning` landet in der Response (Frontend rendert orangen Hinweis unter der Logo-Vorschau)
- **PDFs**: `embedLogoTopRight` rendert 30 mm hoch top-right, max 50 mm breit; korrupt-Bild oder fpdf-Fehler werden geloggt und übersprungen, PDF rendert weiter ohne Logo
- **Admin-UI**: Logo-Vorschau als 9tes Synced-Field in der Stammdaten-Card; Object-URL über `fetchEEGLogoBlob` (Bearer-Header), Cache-Bust via `eegLogoSyncedAt`-Timestamp
- **Neuer Endpoint**: `GET /api/admin/settings/eeg/logo?rc_number=…` liefert die Bytes mit korrektem `Content-Type` + 5-Min-Private-Cache

### Neu — PROJ-32: EEG-Stammdaten-Sync aus Core
Acht EEG-Stammdaten-Felder (Gemeinschafts-ID, Name, vier Adressfelder, Creditor-ID, Kontakt-E-Mail) werden direkt aus eegFaktura gespiegelt und sind im Onboarding **schreibgeschützt**.

- **GraphQL-Endpoint**: `POST {base}/api/query` mit `query { eeg }` (scalar `Eeg` — kein Selection-Set, returnt vollständiges JSON)
- **DB**: Migration 000031 mit `last_synced_from_core_at`; bestehende Stammdaten-Spalten werden vom Sync überschrieben
- **Architektur**: Single source of truth = `registration_entrypoint`; Auth = User-Context-Bearer-Forwarding (kein Service-Account); Microcache 30s auf `CompareEEGSettingsWithCore`
- **URL-Modell**: `CORE_BASE_URL` ist jetzt nur der Hostname (z.B. `https://eegfaktura.at`); Pfad-Prefixe (`/api/...`, `/cash/api/...`) sind im coreclient hardcoded — der frühere `CORE_GRAPHQL_URL`-env-var ist weg
- **UI**: Drift-Banner (grün/orange/grau) mit per-Feld-Diff; „Aus eegFaktura aktualisieren"-Button verwendet das Admin-JWT
- **Performance-Fix nebenbei**: `ListParticipants`-Body-Cap von 1 MiB auf 4 MiB hochgezogen (verhindert silent Truncation bei großen EEGs)

### Neu — PROJ-31: E-Mail-Adresse-Bestätigung (Anti-Abuse)
Pro EEG aktivierbar: Mitglieder müssen den Link in der Bestätigungs-Mail klicken, bevor der Antrag in den Admin-Review-Zustand wechselt.

- **Status-Modell**: neuer `email_confirmed`-Zustand zwischen `submitted` und `under_review`
- **DB**: Migration 000030 mit `email_confirmation_token_hash` (SHA-256), `email_confirmation_token_expires_at`, `email_confirmed_at`, `email_confirmation_used_at`, `registration_entrypoint.require_email_confirmation`
- **Security**: Token im URL-Fragment (`#token`) statt im Pfad → bleibt aus Server-Logs raus; Referrer-Policy `no-referrer`; idempotente Re-Clicks („Bereits bestätigt"-Seite statt 400)
- **Resend-Endpoint** für die Admin-Detail-Page; **30-Tage-Auto-Reject** via Background-Job
- **Admin-Guards**: `/status`-Endpoint refuses `submitted → under_review|needs_info|approved` mit 409 solange die Bestätigung aussteht — `submitted → rejected` bleibt als Anti-Spam-Override verfügbar

### Geändert — sonstige UX/Stabilität
- **B2B-Toggle-Label**: „Firmenlastschrift (B2B) für Unternehmen und **Vereine** verwenden" (zuvor „Verbände" — die Antrags-Auswahl kennt nur `Verein`)
- **Admin-Conflict-Messages**: Server-spezifische 409-Meldungen werden statt eines generischen „Aktion nicht mehr gültig"-Texts angezeigt (z.B. „E-Mail-Adresse des Bewerbers ist noch nicht bestätigt …")
- **Core-HTTP-400-Hint**: Opake `core returned HTTP 400: {}` wird auf eine handlungsorientierte Meldung übersetzt („Wahrscheinlichste Ursache: einer der Zählpunkte ist im Core bereits einem aktiven Teilnehmer zugeordnet")
- **Health-Probe-Spam**: K8s-Liveness/Readiness-Pings (`/livez`, `/readyz`) werden nicht mehr im Request-Log aufgezeichnet (Metric-Histogramm bekommt sie weiterhin)
- **CI**: `update-helm`-Job führt Retry-with-Rebase aus, behebt Race wenn manuelle Pushes mit dem Auto-Tag-Bump kollidieren

### Neu — PROJ-27: Tarif-Auswahl beim Import

Beim Klick auf „Importieren" öffnet sich ein Dialog, in dem Admin Tarif für Mitglied und je Zählpunkt wählt. Tarife werden zum Klick-Zeitpunkt live aus dem Core gelesen (`GET /eeg/tariff`), keine Persistierung im Onboarding.

- **Backend**: `coreclient.ListTariffs` + neuer Admin-Endpoint `GET /api/admin/tariffs?rcNumber=…`
- **Import-Flow**: Mitgliedstarif via `PUT /participant/v2/{id}` nach `POST /participant` (Core `EegParticipantBase.TariffId` ist `goqu:skipinsert`), Meter-Tarife direkt im `POST`-Body
- **Frontend**: `import-tariff-dialog.tsx` ersetzt den `confirm()`-Dialog
- Failure-Mode: schlägt das nachgelagerte Mitglieds-Tarif-Update fehl, wird Warnung in der Response zurückgegeben (Import gilt aber als erfolgreich)

### Neu — PROJ-28: Trennung Privat / Kleinunternehmer

Eigener `member_type` `sole_proprietor` (Kleinunternehmer). Privatperson zeigt Vor-/Nachname, Kleinunternehmer nur Firmenname (wird intern als `firstname` im Core eingestellt, weil dort NOT NULL).

- **Backend**: neue Konstante `MemberTypeSoleProprietor`, oneof-Validatoren erweitert (4 Stellen), Member-Type-Validation passt UID/Register-Felder an
- **Frontend**: zusätzlicher SelectItem; Admin-Edit-Form blendet UID/Register je nach Typ ein/aus
- **Salutation-Fix als Side-Effect**: leere `Sehr geehrte/r ,` für alle Org-Typen behoben (`application_submitted_member.html` mit `{{if .Firstname}}…{{else}}Sehr geehrte Damen und Herren{{end}}`)

### Neu — PROJ-29: IBAN-Eingabe mit visueller Gruppierung

IBAN-Feld nutzt `MaskedInput` (react-imask) mit Block-Gruppierung pro 4 Stellen.

- **Initiale Umsetzung**: feste Mask `aa00 0000 …` (AT/DE/ES/BE/LU/SI — alle Länder mit reinen Ziffern im BBAN)
- **Erweiterung (2026-05-13)**: **dynamische landesabhängige Mask** — `src/lib/iban-mask.ts` generiert pro Land aus `ibantools.countrySpecs.bban_regexp` die exakte Mask-Struktur (Ziffern vs. Buchstaben vs. alphanumerisch). ~80 IBAN-Länder werden ohne Mapping-Wartung unterstützt
- **Validierungs-Bugfix**: `zod`-Transform strippt jetzt `[^A-Z0-9]` (vorher nur `\s`), entfernt iMask-Platzhalter `_` aus dem submitted value bevor `isValidIBAN` prüft

### Neu — PROJ-30: Reset eines importierten Antrags auf `approved`

Wenn ein importiertes Mitglied im Core wieder gelöscht wird, kann der Admin den Antrag jetzt auf `approved` zurücksetzen, um ihn erneut zu importieren.

- **Endpoint**: `POST /api/admin/applications/{id}/reset-import` (Body: `{ "reason": "…" }`)
- **Repo**: `ResetImportTx` setzt `import_*`-Felder + `target_participant_id` zurück auf NULL; alte Participant-ID wird im `status_log.reason` archiviert
- **Status-Modell**: Die Transition `imported → approved` ist bewusst **nicht** im generischen `adminTransitions`-Map — sie geht ausschließlich über den dedizierten Endpoint (Security-relevant, siehe CLAUDE.md)
- **Frontend**: „Import zurücksetzen"-Button mit Bestätigungsdialog inkl. Hinweis auf vorherige Core-Löschung

### Neu — Approval-PDF: Einheitliche Zustimmungs-Timestamps

PDF-Bereich „ERTEILTE ZUSTIMMUNGEN" zeigt jetzt überall Datum **und** Uhrzeit:

- Datenschutz: `privacy_accepted_at`
- Richtigkeit der Angaben: `submitted_at` (Validierung erfolgt im Submit-Moment, keine eigene Spalte nötig — keine Migration)
- SEPA-Mandat: `sepa_mandate_accepted_at` (Format `am DD.MM.YYYY HH:MM`)
- Dokument-Zustimmungen: erweitert um Uhrzeit

### Geändert

- **PDF + Mail: SEPA-Mandat-Beschriftung korrigiert (zuvor invertiert).** Bei `SEPAMandateEnabled=true` (Admin-Setting „SEPA-Lastschriftmandat dem Willkommensmail anhängen") zeigt PDF und Member-Mail jetzt **„Per E-Mail übermittelt"**, bei `false` **„Erteilt"**. Vorher andersrum gelabelt.
- **Zählpunkt-Feld**: schmalere Darstellung am Desktop (Default-Sans + `tabular-nums` + `tracking-tighter` + `px-2`), damit die 37-stellige Mask in einer Zeile passt. Mobile-Optik bleibt identisch.
- **Zählpunkt-Label**: Info-Popover beim Label erklärt was die Zählpunktnummer ist und wo sie zu finden ist (Stromrechnung / Kundenportal).

### Behoben — Zeitzone: alle sichtbaren Timestamps jetzt Europe/Vienna

PostgreSQL speichert UTC; vorher rendete PDF / Mail / Admin-Web jeweils unterschiedlich (UTC vs. Browser-Zone). Vereinheitlicht auf Europe/Vienna mit CET/CEST-Umstellung:

- **Backend**: neuer Helper `internal/shared/timezone.go` (`DisplayLocation`, `FmtDateTime`, `FmtDate`). PDF und Mail-Service nutzen ihn; Mail-Templates über `template.Funcs` (`{{fmtDateTime …}}`)
- **Frontend**: neuer Helper `src/lib/datetime.ts` (`formatDateTime`, `formatDate`, `formatPlainDate` — alle mit `timeZone: "Europe/Vienna"`). Ersetzt 4 inline-Implementierungen in `admin-application-detail`, `admin-application-table`, `admin-api-key-editor`, `admin-status-log`
- **DATE-Felder** (`birth_date`, `membership_start_date`) bleiben TZ-unaware, da ohne Zeitkomponente

### Strenge Zählpunktnummer-Validierung

Frontend (Zod) und Backend (Regex + struct tag `len=33,startswith=AT`) lehnen Eingaben außerhalb von `^AT[0-9]{31}$` ab. Eingabe wird automatisch ge-uppercased und whitespace-bereinigt.

### Sonstiges

- Favicon hinzugefügt (`src/app/icon.svg`, Next.js App-Router Auto-Detect)
- Mobile-Optik: Zählpunkt-Input nutzt `text-xs font-mono tracking-tight` auf engen Viewports

### Neu — Click-to-Sort in der Admin-Liste

Spalten-Header der Antrags-Tabelle sind klickbar und sortieren server-seitig:

- Frontend: Pfeil-Icon (↕ inaktiv · ↑ ASC · ↓ DESC) je Spalte; Default `submittedAt DESC`. Status in URL-Params `?sort=…&order=…` persistiert, Filter-Reset bewahrt die Sortierung.
- Backend: `sort` + `order` Query-Parameter auf `GET /api/admin/applications`. Strict-Whitelist im Repo (`allowedSortColumns`) — kein SQL-Injection-Risiko. Name-Sort nutzt `COALESCE(NULLIF(firstname+lastname), company_name)`, damit Privat- und Firmen-Einträge in einer alphabetischen Reihenfolge erscheinen.

### Behoben — Architektur-Review-Sweep (Chart 1.6.16 → 1.7.7)

Bündel kleinerer und kritischer Verbesserungen, motiviert durch einen umfassenden Architektur-Review vor dem Ramp-up auf mehr User:

#### Datenintegrität / silent-data-loss

- **AdminNoteEditor schickte einen vollen `PUT /applications/{id}` mit nur dem Notiz-Feld** — Backend macht für `meteringPoints` einen REPLACE, sodass jedes Notiz-Speichern auf einem Firmen-/Vereins-Antrag die `participationFactor`-Werte aller Zählpunkte auf `0` zurücksetzte. Neuer dedizierter Endpoint `PATCH /api/admin/applications/{id}/admin-note` schreibt nur die `admin_note`-Spalte; Frontend nutzt `setAdminNote()` aus dem API-Client.
- **Duplicate-Draft-Falle**: `createApplication` → `submitApplication`-Flow ohne ID-Cache produzierte bei Submit-Fehler + Retry einen zweiten Draft. App-ID + Form-Values-Snapshot werden jetzt in `useRef` gespeichert; Retry ohne Edits überspringt `create`. 404-Response invalidiert den Cache.
- **Superuser-Bulk-Delete löschte 0 Anträge**: Der Handler ließ `rcNumbers` für Superuser leer, das Repo machte daraus einen Early-Return mit 0 Löschungen. Eigene `DeleteAllDrafts()` ohne Scope für Superuser, alte `DeleteDraftsByRCNumbers()` weiterhin für Tenant-Admins. Log-Line zeigt `superuser=true/false`.
- **Frontend `adminRequest` überschrieb Authorization**: Bei Aufrufen, die eigene `headers: {...}` mitgaben, wurde der Bearer-Token verschluckt → 401 `duration_ms=0`. Headers werden jetzt explizit gemerged statt gespreaded.

#### Security-Härtung

- **Body-Size-Limits per Route-Gruppe** via neuer `MaxBodySize`-Middleware: 256 KiB für `/api/public` und `/api/external`, 1 MiB für `/api/admin`. Schließt unbounded-Body-DoS-Surface.
- **Trusted-Proxy-CIDR für `realIP()`**: Header `X-Real-IP` / `X-Forwarded-For` werden nur akzeptiert, wenn `r.RemoteAddr` aus den konfigurierten CIDRs kommt (env `TRUSTED_PROXY_CIDRS`, default in Helm: typische K8s-Pod/Service-CIDRs). Verhindert Spoofing des per-IP-Rate-Limits.
- **NetworkPolicies** (opt-in via `networkPolicies.enabled`, default true): `backend ← frontend + ingress`, `frontend ← ingress`, `postgres ← backend + migrate + seed` (NICHT Frontend). Defense-in-Depth gegen kompromittierte NPM-Transitives im Frontend-Pod.
- **Status-Transition `imported → approved`** bereits in PROJ-30 ausschließlich über dedizierten Endpoint (`POST /reset-import`) erreichbar, nie über die generische `/status`-Route.

#### Resilience

- **Health-Probes gesplittet**: Backend bekommt `/livez` (always 200, kein DB-Touch) und `/readyz` (DB-Ping). Frontend bekommt `/api/health` (always 200, kein Backend-Call). Helm-Probes umgestellt — DB-Blip kann nicht mehr per `livenessProbe` einen Restart-Loop auslösen, Backend-Outage kaskadiert nicht in Frontend-NotReady.
- **AbortController** in Admin-Web-Fetches (Liste, Detail, Tariff-Dialog): `useEffect`-Cleanup mit `AbortController`, `signal` durch `adminRequest`. Race-Condition bei schneller Navigation / Tariff-Dialog-EEG-Wechsel beseitigt.
- **Zentrales 401-Handling**: `adminRequest` emittiert `auth:expired`-Event auf 401; `SessionRefreshGuard` triggert `signIn("keycloak")`. User landen auf Keycloak-Login statt rote Error-Banner bei abgelaufenen JWTs.
- **`tzdata` in Go-Binary**: `_ "time/tzdata"` Blank-Import in `internal/shared/timezone.go`. `time.LoadLocation("Europe/Vienna")` funktionierte im Alpine-Container nicht, weil Alpine standardmäßig kein `tzdata`-Paket hat → Helper fiel still auf UTC zurück trotz aller PDF/Mail/Frontend-TZ-Migration. ~450 KB Binary-Overhead.

#### Operations

- **Velero-Pre-Backup-Hook am Postgres-StatefulSet** (`pre.hook.backup.velero.io/command: psql -c CHECKPOINT;`) — Cluster-Velero macht jetzt konsistente CSI-Snapshots statt Crash-Recovery-Restore.
- **`docs/operations.md`** als App-spezifisches Runbook: Backup-Scope + RPO/RTO, Restore-Verfahren (Namespace-only, PVC-only, Full-Cluster), 7-Punkte Post-Restore-Checklist, 4 Incident-Szenarien (Core-Outage, SMTP-Down, Lastspitze, Velero-Alert), Deployment + Rollback, bekannte Einschränkungen.
- **Slim `checkTenantAccess`**: Neue `GetRCNumberByID`-Query statt voller `GetApplicationDetail` (sparte ~4 Round-Trips pro Admin-Click).

#### Mail / Spam-Deliverability

Bestätigte Analyse einer realen Production-Mail: DKIM=pass (`postal-TA3f2w._domainkey.eegfaktura.at`), SPF=pass (via `psrp.eegfaktura.at`-Subdomain-Delegation), DMARC=pass. **Authentication ist bereits korrekt** — keine DNS-Änderungen erforderlich. Content-/Header-seitige Optimierungen:

- **From-Header mit Display-Name**: `"eegFaktura Mitglieder-Onboarding" <noreply@eegfaktura.at>` via neuer Env `SMTP_FROM_NAME` und `msg.FromFormat()`. Legitimitäts-Signal für Inbox-Provider.
- **Reply-To pro Mail-Typ**: Member-Bestätigung → EEG-Contact-Email; EEG-Notification + Approval → Antragsteller-Email. Replies auf `noreply@` haben damit ein sinnvolles Ziel.
- **`Auto-Submitted: auto-generated`** (RFC 3834) auf allen Mails. Transaktional-Indikator für Gmail; bricht Out-of-Office-Loops.
- **`User-Agent` + `X-Mailer`** via `SetUserAgent()` beide auf `"eegFaktura Member Onboarding"` (statt gomail-Default `go-mail v0.7.2 // github…`, der manche Filter triggert).
- **`Message-ID`**: `<random-hex>@eegfaktura.at` statt `<…@member-onboarding-test-backend-9df68fbc9-wlsq4>` (Pod-Hostname).
- **Plain-Text-Alternative verbessert**: `htmlToText` rendert Tabellen als `Label: Wert`, Links als `text (url)`, strippt `<head>`/`<style>`/`<script>` vor Tag-Entfernung. Schließt die HTML-vs-Plain-Divergenz, die klassische Spam-Filter flaggen.
- **Identification-Footer** in allen 3 Templates: Grund der Mail, Sender-Identifikation, Hinweis dass Reply-Path funktioniert.

#### Tests + Doku

- `internal/mail/mailer_test.go` neu: 4 Tests gegen Multipart-Struktur, Headers, User-Agent-Branding, Message-ID-Domain.
- `docs/architecture.md` ergänzt um Time/Timezone-Konvention und (siehe oben) Resilience-Bausteine.

### Neu — Mitgliedsnummer wird beim Import vergeben (statt beim Submit)

Die Mitgliedsnummer ist im Core-System die Quelle der Wahrheit. Das Onboarding kennt erst zum Import-Zeitpunkt den aktuellen höchsten Wert. Die Pflege im Onboarding (`registration_entrypoint.member_number_start` + Auto-Assign in `AssignMemberNumberTx`) wird durch eine Live-Abfrage am Core ersetzt.

- **Neuer Endpoint** `GET /api/admin/applications/{id}/next-member-number` — ruft Core `GET /participant`, ermittelt nächste freie Nummer
- **Pattern-aware Vorschlag**: Algorithmus erkennt dominantes Muster (Präfix + Padding). `A001, A002, A005` → Vorschlag `A006`. `M-12, M-13` → `M-14`. Reine Ziffern: `1, 2, 3` → `4`. Padding wächst (`01, 99` → `100`). Bei gemischten Mustern gewinnt die Gruppe mit den meisten Einträgen.
- **String-typed**: Migration 000027 promoted `application.member_number` von `INT` auf `TEXT`, weil Core `participantNumber` `VARCHAR` ist. Models, Repo, Payload, PDF, Excel, Frontend-Types durchgängig string.
- **Pre-Import-Duplikat-Check** im Backend: vor `POST /participant` wird die gewählte Nummer gegen die Core-Teilnehmerliste verglichen; bei Doppelvergabe 409.
- **Tariff-Dialog erweitert** um „Mitgliedsnummer"-Input (Pflichtfeld, max 50 Zeichen, mit Vorschlag-Prefill).
- **AdminEditForm**: Mitgliedsnummer-Feld entfernt.
- **AdminEEGSettingsEditor**: „Mitgliedsnummer Startwert"-Feld entfernt; Spalte `registration_entrypoint.member_number_start` bleibt im Schema (unbenutzt).
- **`AssignMemberNumberTx`** Call beim Submit ist raus. `application.member_number` ist von Submit bis Import `NULL`; das Approval-PDF rendert die Spalte erst nach erfolgreichem Import.

### Neu — Click-to-Sort, Auth-Loop-Cooldown, Import-Robustheit

#### Click-to-Sort auf der Admin-Liste
- Server-seitige Sortierung mit strict Allowlist (`allowedSortColumns`); URL-persistierte `sort`/`order`-Parameter; Pfeil-Icons (↕/↑/↓) im Header
- „Name"-Sortierung nutzt `COALESCE(NULLIF(TRIM(CONCAT_WS(' ', firstname, lastname)), ''), company_name)` — Privatpersonen und Firmen mischen alphabetisch korrekt

#### Auth-Loop nach Deploy
- 401 → `signIn("keycloak")` → Keycloak-Roundtrip → 401 (neuer Pod noch nicht ready) → Loop. Behoben mit sessionStorage-basiertem 30s-Cooldown der die Page-Navigation überlebt. Zweite 401 innerhalb des Cooldowns triggert keinen erneuten Redirect; Banner „Anmeldung erforderlich, aber automatische Weiterleitung wurde unterdrückt".

#### Import-Robustheit-Bündel
- **Import-Context detachen**: nach `MarkImportInFlight` läuft der Core-Call auf `context.WithTimeout(context.Background(), 2*time.Minute)`. Browser-Close oder Network-Drop unterbricht den Core-Call nicht mehr → keine Orphan-Participants im Core + Duplikat bei Retry.
- **ResetImportTx mit `SELECT ... FOR UPDATE`**: explizite Row-Lock + Pre-Check `(import_started_at NOT NULL AND import_finished_at IS NULL)`. Reset während laufenden Imports = 409 statt Race.
- **Migration 000028**: partial UNIQUE Index `(rc_number, member_number) WHERE NOT NULL` als Defense-in-Depth gegen Doppelvergabe.

### Neu — Observability: Prometheus /metrics

Counter (Namespace `eegfaktura_mo`): `applications_submitted_total`, `imports_total{result}`, `mail_sent_total{kind,result}`, `rate_limit_hits_total`, `member_number_lookups_total{result}`, `http_request_duration_seconds{method,status_class}`. Bundled `go_*` + `process_*`.

- **Separater HTTP-Server auf :9090** (env `METRICS_PORT`, default `9090`), bewusst NICHT durch den Public-Ingress geroutet
- **Helm**: dedizierter ClusterIP-Service (`backend-metrics`) mit `prometheus.io/scrape`-Annotationen; optional `ServiceMonitor` (`metrics.serviceMonitor.enabled`) für prometheus-operator-Stacks; NetworkPolicy erlaubt Ingress aus `networkPolicies.prometheusNamespace` (Default `cattle-monitoring-system` für Rancher)
- **Counter-Overhead vernachlässigbar** (Nanosekunden pro `Inc()`); deaktivierbar via `metrics.enabled: false`

### Performance — Quickwins-Bündel

- **Migration 000029**: composite indexes `(application_id, created_at)` auf `status_log`, `document_consent`, `metering_point`. Admin-Detail-View liest jetzt ohne heap-fetch + sort.
- **Deep-Pagination-Cap**: `page > 10_000` wird gedeckelt — kein OFFSET-Scan über Millionen Zeilen durch Buggy-Clients.
- **„Alle Entwürfe löschen"-Dialog respektiert `rc_number`-Filter**: Count + Delete-Call führen den aktiven Filter mit. Multi-EEG-Admin kann nicht mehr versehentlich über alle EEGs hinweg löschen.

### External-API Scope-Review (Befund)

Audit: `/api/external/*` exponiert ausschließlich `POST /v1/applications` mit API-Key-Auth. Keine Liste/Detail-Endpoints, keine RC-Number-Enumeration, keine Admin-Operations. **Scope ist bereits minimal**, keine Cleanup-Arbeit notwendig.

---

## [v1.10.0] - 2026-05-09

### Neu — PROJ-4: Core Import

Synchroner Import genehmigter Anträge in das eegFaktura-Core-System.

- **Backend**: `POST /api/admin/applications/{id}/import` ruft den Core-Endpoint `POST /participant` auf. Bearer-Token des angemeldeten Admins wird durchgereicht, `tenant`-HTTP-Header wird auf die RC-Nummer der Application gesetzt.
- **Architektur**: neue Pakete `internal/coreclient` (HTTP-Wrapper) und `internal/importing` (Orchestrierung + Payload-Mapping)
- **Concurrency-Sperre**: `MarkImportInFlight` verhindert Duplikate im (nicht-idempotenten) Core durch parallele Klicks
- **Defense-in-Depth**: Service-Level-Tenant-Check zusätzlich zum Handler-Check
- **Frontend**: Status-Aktionen-Box zeigt „In eegFaktura importieren" für `approved`-Anträge, „Import erneut versuchen" + Error-Banner für `import_failed`, sowie die Participant-ID nach erfolgreichem Import
- **Konfig**: `CORE_BASE_URL` (mit `/api`-Suffix) und `CORE_TIMEOUT_SECONDS` als neue Env-Vars; via Helm-Values `backend.coreBaseUrl` durchgereicht

### Erkenntnisse aus dem Live-Rollout

- **Keycloak Tenant-Mapper**: muss `Claim JSON Type: JSON` haben (nicht `String`), sonst lehnt der Core mit 401 leerem Body ab
- **businessRole** muss gesetzt werden (`EEG_PRIVATE` / `EEG_BUSINESS`), sonst Privat-Tab im UI auch für Firmen
- **firstname** der Core-Tabelle ist NOT NULL — für Firmen/Vereine/Gemeinden wird der Organisationsname dort eingestellt
- **Meter-Direction**: Onboarding `PRODUCTION` → Core `GENERATION`

Details siehe `features/PROJ-4-core-import.md` und `docs/import-mapping.md` §7–§9.

### Geändert

- `coreclient`: UTF-8-sichere Truncation, erkennt zusätzlich `context.Canceled` und `net.Error.Timeout()`, klare Sentinel-Errors
- `ImportService`: Bookkeeping-Failure nach Core-Erfolg loggt Participant-ID + surface in Result (Operator kann manuell aufräumen)
- Handler nutzt `errors.Is`/`errors.As` für robuste Error-Routing über Wrapping hinweg

### Infrastruktur

- Helm-Chart erweitert um `backend.coreBaseUrl` und `backend.coreTimeoutSeconds`
- `values-env.yaml.example` dokumentiert beide Werte mit Beispiel inkl. `/api`-Suffix

---

## [v1.9.0] - 2026-04-30

### Neu
- **Admin-GUI**: Button „Beitrittsbestätigung herunterladen" in der Antragsdetailansicht (`GET /api/admin/applications/{id}/approval-pdf`) für Status `approved`, `imported`, `import_failed`
- **Mitglieds-Bestätigungs-E-Mail**: Enthält jetzt alle eingegebenen Antragsdaten (Persönliche Daten, Adresse, Bankverbindung, Zählpunkte) und alle erteilten Zustimmungen

### Geändert
- **Beitrittsbestätigung PDF**: Mitgliedsnummer wird als erster Eintrag in MITGLIEDSDATEN angezeigt (kein leeres Leerfeld mehr)
- **Beitrittsbestätigung PDF**: Zustimmungen vollständig — Datenschutz (mit Version), Richtigkeit, SEPA (Checkbox oder „Per E-Mail übermittelt"), Dokumentzustimmungen mit Datum
- **Beitrittsbestätigung PDF**: Statusverlauf-Labels auf Deutsch (z. B. „Eingereicht" statt „submitted")
- **SEPA-Mandat**: Kontoinhaber-Feld wird ausschließlich aus `AccountHolder` befüllt — kein automatischer Fallback auf Vorname/Nachname mehr

### Infrastruktur
- Vitest-Konfiguration auf `.mts` umgestellt (behebt `ERR_REQUIRE_ESM`-Fehler bei `npm test`)
- Dokumentation aktualisiert: `docs/domain-model.md`, `docs/api-spec.md`, Feature-Specs PROJ-21 und PROJ-6

---

## [v1.8.0] - 2026-04-29

### Neu — PROJ-25: Bulk-Aktionen im Admin
- Mehrere Anträge gleichzeitig genehmigen, ablehnen oder zur Prüfung setzen
- Checkboxen pro Zeile + „Alle auswählen"-Checkbox mit indeterminate-State
- Aktionsleiste erscheint bei aktiver Auswahl mit Bestätigungsdialog
- Ergebnis-Zusammenfassung nach Ausführung (X erfolgreich, Y übersprungen)
- Backend: `POST /api/admin/applications/bulk-action` mit Tenant-Isolation; max. 200 Anträge pro Request; ungültige Transitionen werden übersprungen (kein Fehler)

### Neu — PROJ-24: OpenAPI/Swagger Dokumentation
- Interaktive Swagger UI unter `/swagger/` verfügbar
- Alle Admin- und Public-Endpunkte vollständig annotiert (Swaggo)
- Automatische Swagger-Generierung via `swag init` in CI

---

## [v1.7.0] - 2026-04-26

### Neu — PROJ-20: Vollständige Antragsdaten in EEG-Einreichungsbenachrichtigung
- EEG-Betreiber erhält bei jeder Neueinreichung alle Antragsdaten per E-Mail
- Felder: Mitgliedstyp, Name/Firma, Adresse, Kontakt, IBAN, SEPA-Ermächtigung, Zählpunkte, konfigurierbare Felder
- Konfigurierbare Felder werden nur angezeigt wenn nicht `hidden` und befüllt
- Optionaler Admin-Link zur Detailansicht (via `ADMIN_BASE_URL`-Umgebungsvariable)

### Neu — PROJ-21: Genehmigungs-Benachrichtigung mit Beitrittsbestätigung PDF
- Bei Status-Übergang → `approved` erhält die EEG automatisch eine E-Mail mit PDF-Anhang
- PDF „Beitrittsbestätigung" enthält: Mitgliedsdaten, Bankverbindung, Zählpunkte, Zustimmungen, Statusverlauf, konfigurierbare Felder
- PDF-Generierung schlägt fehl → E-Mail wird trotzdem gesendet (mit Hinweistext); Status-Übergang bleibt gültig
- Re-Approval (`import_failed → approved`) sendet erneut eine E-Mail

---

## [v1.6.0] - 2026-04-25

### Neu — PROJ-9: EEG-spezifische Rechtsdokumente
- Admin kann beliebige Rechtsdokumente pro EEG konfigurieren (Satzung, AGB usw.)
- Mitglied muss Pflichtdokumente vor Einreichung bestätigen
- Zustimmungen werden als unveränderliche Snapshots gespeichert (`document_consent`)
- Max. 10 Dokumente pro EEG; sortierbar per Drag-and-Drop

### Neu — PROJ-16: Cloudflare Turnstile Spam-Schutz
- Öffentliches Registrierungsformular mit Turnstile-CAPTCHA geschützt
- Aktivierung via `TURNSTILE_SECRET_KEY`-Umgebungsvariable (fehlt → deaktiviert)

### Neu — PROJ-17: Excel-Export für eegFaktura-Import
- Admin kann Antrag als `.xlsx`-Datei exportieren (`GET /api/admin/applications/{id}/export/excel`)
- Datei im eegFaktura-Importformat (36 Spalten, eine Zeile pro Zählpunkt)
- Nur für Status `approved`, `imported`, `import_failed`

### Neu — PROJ-18: Datenschutzerklärung & Central Policy Toggle
- Zentrale Datenschutzerklärung (Betreiber-Policy) über Umgebungsvariablen konfigurierbar (`CENTRAL_POLICY_TITLE`, `CENTRAL_POLICY_URL`)
- Pro EEG einstellbar, ob die zentrale Policy im Formular angezeigt wird (`showCentralPolicy`)
- EEGs mit eigener Datenschutzerklärung können die zentrale Policy ausblenden

### Neu — PROJ-19: Manuelle Aktivierung der Registrierung
- Neue EEGs sind standardmäßig inaktiv (`is_active = false`)
- Admin kann Registrierung pro EEG aktivieren/deaktivieren (Settings-Seite)
- Inaktive EEGs: öffentliches Formular liefert `410 Gone`

---

## [v1.5.0] - 2026-04-24

### Neu — PROJ-12: SEPA-Lastschriftmandat PDF
- Automatische Generierung eines SEPA-Lastschriftmandats als PDF-Anhang in der Mitglieds-Bestätigungs-E-Mail
- Aktivierung pro EEG via `sepaMandateEnabled`-Einstellung
- Unterstützt CORE- und B2B-Mandat
- Kann auch per E-Mail zugesandt werden (`sepa_mandate_enabled = false`): Hinweis im PDF und in der Bestätigungs-E-Mail

### Neu — PROJ-13: Externe Registrierungs-API
- `POST /api/external/v1/applications` — Anträge direkt aus externen Systemen einreichen
- API-Key-Authentifizierung (kein Keycloak); Key pro EEG generierbar/widerrufbar in den Admin-Settings
- Rate Limiting: 10 Requests / 60 Sekunden (Burst) + 200 Einreichungen / Tag (Quota)

### Neu — PROJ-14: SEPA-Firmenlastschriftmandat
- Für Mitglieder vom Typ `company` / `association` kann ein SEPA-B2B-Mandat statt des Standard-CORE-Mandats generiert werden
- Steuerbar über EEG-Einstellung `useCompanySEPAMandate`

### Neu — PROJ-15: Konfigurierbare Felder Erweiterungen
- Neuer Feld-Status `admin_only`: Feld ist im öffentlichen Formular verborgen, wird aber mit einem konfigurierten Admin-Standardwert automatisch befüllt
- Zählpunktfelder konfigurierbar: `transformer`, `installation_number`, `installation_name`

---

## [v1.4.0] - 2026-04-23

### Neu — PROJ-11: Konfigurierbarer Einleitungstext
- Admin kann pro EEG einen Einleitungstext für das Registrierungsformular hinterlegen (HTML, sanitisiert)
- Wird im öffentlichen Formular über dem Antragsformular angezeigt

---

## [v1.3.0] - 2026-04-22

### Neu — PROJ-8: Konfigurierbare Felder pro EEG
- Admin kann pro EEG konfigurieren, welche optionalen Felder im Registrierungsformular sichtbar, versteckt oder Pflicht sind
- Konfigurierbare Felder: `phone`, `birth_date`, `uid_number`, `membership_start_date`, `persons_in_household`, `consumption_previous_year`, `consumption_forecast`, `feed_in_forecast`, `pv_power_kwp`, `heat_pump`, `electric_vehicle`, `electric_hot_water`

---

## [v1.2.0] - 2026-04-21

### Neu — PROJ-6: E-Mail-Benachrichtigungen
- Mitglieds-Bestätigungs-E-Mail nach erfolgreicher Einreichung
- EEG-Benachrichtigungs-E-Mail an `contact_email` der EEG
- Asynchroner Versand (kein Blockieren der Einreichung bei SMTP-Fehler)
- Resend-Funktion im Admin: „Bestätigung erneut senden"
- Konfiguration via `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`

---

## [v1.1.0] - 2026-04-20

### Neu — PROJ-5: Keycloak-gesicherte Admin-Oberfläche
- Admin-Bereich erfordert Keycloak-Login (JWT Bearer Token)
- Tenant-Isolation: Admins sehen nur Anträge ihrer eigenen EEGs
- Superuser-Flag für EEG-übergreifenden Zugriff

### Neu — PROJ-7: Mitgliedstypen
- Unterstützung für fünf Mitgliedstypen: Privatperson, Landwirt, Gemeinde, Unternehmen, Verein
- Typenspezifische Felder (Firmenname, UID-Nummer, Firmenbuchnummer)
- Kompakte Select-UI im Registrierungsformular

---

## [v1.0.0] - 2026-04-19

### Neu — PROJ-1: Öffentliche Registrierung
- Öffentliches Registrierungsformular unter `/register/{rc_number}`
- Antragstellung mit Personendaten, Adresse, IBAN, Zählpunkten
- Mehrschrittiges Formular mit Validierung (Frontend + Backend)
- Antragsstatus: `draft` → `submitted`

### Neu — PROJ-2: Admin-Review
- Admin kann Anträge einsehen, bearbeiten und Status ändern
- Status-Workflow: `submitted → under_review → approved / rejected / needs_info`
- Admin-Notiz und Rückfrage-Grund pro Antrag

### Neu — PROJ-3: Admin-Frontend-UI
- Antragsübersicht mit Filter und Pagination
- Detailansicht mit vollständigen Antragsdaten
- Status-Aktionen direkt aus der Detailansicht
