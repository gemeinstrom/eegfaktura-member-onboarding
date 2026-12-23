# Statusverwaltung

## Statusübergänge

Der Status eines Antrags steuert den Bearbeitungsablauf. Das Diagramm
zeigt die wichtigsten Übergänge für den Bearbeitungsalltag — die
zwei-Phasen-Übersicht (Review + Post-Import) steht im
[Überblick](index.md#antragsstatus-im-uberblick).

```mermaid
stateDiagram-v2
    direction LR
    submitted --> under_review
    under_review --> approved
    approved --> imported: Millisek.
    approved --> import_failed
    import_failed --> approved: erneut versuchen

    under_review --> needs_info: Rückfragen
    needs_info --> submitted: Mitglied ergänzt
    under_review --> rejected

    imported --> ready_for_activation: auto (alle Einzugsarten)
    ready_for_activation --> activated: Admin manuell ODER<br/>„Aktivierung im Core prüfen"

    approved --> activated: Skip-Import<br/>(manuell aktivieren)
    approved --> rejected

    ready_for_activation --> approved: Import zurücksetzen
    imported --> approved: Import zurücksetzen
    activated --> ready_for_activation: Aktivierung zurücksetzen
    ready_for_activation --> under_review: Auf Prüfung zurücksetzen
```

> **Skip-Import:** Der direkte Weg `approved → activated` ist ein
> Ausnahmefall — der Admin verwendet ihn, wenn das Mitglied im
> eegFaktura-Core bereits manuell angelegt/überschrieben wurde und der
> reguläre Import-Pfad übersprungen werden soll.

* `import_failed → approved`: nach Fehlerbehebung kann der Import erneut versucht werden.
* `imported` ist **transient** — der Server transitioniert sofort weiter (siehe Diagramm oben). Wenn ein Antrag in `imported` „hängen" bleibt, ist der Auto-Branch fehlgeschlagen → über **Import zurücksetzen** lösen.
* `imported / ready_for_activation → approved`: über die Aktion **Import zurücksetzen** (siehe unten). Aus `activated` geht das nicht direkt: zuerst **Aktivierung zurücksetzen**, dann **Import zurücksetzen**.

## Status ändern

In der Detailansicht eines Antrags findest du den Bereich **Status-Aktionen**.

![Status-Aktionen](images/admin-status-actions.png)

Klicke auf die gewünschte Aktion. Je nach aktuellem Status stehen unterschiedliche Aktionen zur Verfügung:

| Aktueller Status | Mögliche Aktionen |
|-----------------|-------------------|
| `submitted` | In Bearbeitung nehmen, Ablehnen *(bei aktiver E-Mail-Bestätigung nur „Ablehnen", bis das Mitglied bestätigt)* |
| `email_confirmed` | In Bearbeitung nehmen *(danach stehen Genehmigen, Informationen anfordern und Ablehnen bereit)* |
| `under_review` | Genehmigen, Informationen anfordern, Ablehnen |
| `needs_info` | Normalerweise nichts, der Antrag wartet auf das Mitglied. **Erneut einreichen**, wenn du die Angaben selbst über **Bearbeiten** ergänzt hast: Der Antrag steht dann wieder auf `submitted` |
| `approved` | In eegFaktura importieren, Manuell aktivieren …, Ablehnen |
| `import_failed` | Import erneut versuchen, Auf „Genehmigt“ zurücksetzen |
| `imported` | Import zurücksetzen, Auf Prüfung zurücksetzen *(nur sichtbar wenn die Auto-Transition fehlgeschlagen ist)* |
| `ready_for_activation` | **Als aktiv markieren**, Zurück in Bearbeitung, Import zurücksetzen, Auf Prüfung zurücksetzen *(oder „Aktivierung im Core prüfen" in der Liste)* |
| `activated` | Aktivierung zurücksetzen |

Bei `approved` gibt es zwei Buttons: **„In eegFaktura importieren"** (Standard) und **„Manuell aktivieren …"** (Ausnahmefall — überspringt den Import, falls das Mitglied in eegFaktura bereits manuell überschrieben wurde; siehe unten).

**Keine Knöpfe, sondern ein Hinweis zu AGB und AVV?** Hat deine EEG den neuen AGB und AVV noch nicht zugestimmt, sind Statusänderungen ab 1. Jänner 2027 gesperrt. Mit **Jetzt bestätigen** hebst du die Sperre auf, siehe [Neue AGB und AVV bestätigen](06-admin-settings.md#neue-agb-und-avv-bestatigen).

Zusätzlich verfügbar in allen Review-Stati (`submitted` / `email_confirmed` / `under_review` / `needs_info`) für Admins mit Zugriff auf ≥ 2 EEGs:

| Aktion | Wirkung |
|--------|---------|
| **EEG umzuordnen** | Verschiebt den Antrag in eine andere EEG (siehe Abschnitt unten) |

## E-Mail-Bestätigung (`email_confirmed`)

Wenn in den EEG-Einstellungen **„E-Mail-Adresse bestätigen"** aktiviert ist, erscheinen neue Anträge zunächst im Status `submitted` mit dem Hinweis **„E-Mail-Adresse noch nicht bestätigt"**. Solange der Bewerber den Link in der Bestätigungs-Mail nicht angeklickt hat, ist der einzig verfügbare Status-Schritt **„Ablehnen"** (für offensichtlichen Spam).

Sobald der Bewerber klickt:

- Status wechselt automatisch auf `email_confirmed`
- Du erhältst die EEG-Benachrichtigungs-Mail mit den Antragsdaten
- Mit **In Bearbeitung nehmen** beginnst du die Prüfung; danach stehen Genehmigen, Informationen anfordern und Ablehnen bereit

**Bestätigungs-Link erneut senden**: Sollte das Mitglied den Link nicht finden (z. B. Spam-Ordner), nutze im Antrag oben rechts **Erneut senden → Bestätigungs-Link**. Das Mitglied bekommt einen neuen Link, der alte wird ungültig. Min. 5 Minuten Wartezeit zwischen zwei Sendungen.

**Automatische Ablehnung**: Anträge, deren Bestätigung 30 Tage lang ausbleibt, werden vom System automatisch auf `rejected` gesetzt mit dem Grund „E-Mail-Bestätigung ausgeblieben (Auto-Reject nach 30 Tagen)".

## In Bearbeitung nehmen (`under_review`)

Mit **In Bearbeitung nehmen** beginnst du die Prüfung. Erst danach kannst du genehmigen oder Informationen anfordern. Andere Admins deiner EEG sehen so auch, dass der Antrag schon bearbeitet wird.

## Rückfragen stellen (`needs_info`)

Wenn Angaben fehlen oder unklar sind:

![Dialog „Informationen anfordern“](images/admin-dialog-needs-info.png)

1. Klicke auf **Informationen anfordern**
2. Gib den Grund / die Rückfrage ein — der blaue Hinweis im Dialog erinnert daran: **„Der hier eingegebene Text wird per E-Mail an den Beitrittswerber übermittelt"**
3. Das Mitglied erhält eine E-Mail mit deiner Rückfrage 1:1 im Body — inklusive eines Buttons **„Antrag online bearbeiten"**. Damit öffnet das Mitglied seinen Antrag vorausgefüllt, korrigiert die gewünschten Stellen selbst und reicht ihn erneut ein (kein Duplikat). Alternativ kannst du die Korrektur selbst über **Bearbeiten** vornehmen und den Antrag danach mit **Erneut einreichen** weiterschicken. Reagiert das Mitglied nicht, schickst du die Rückfrage [noch einmal](04-admin-applications.md#detailansicht).
4. Kann die Mail nicht verschickt werden, siehst du die Fehlermeldung direkt im Dialog und der Status bleibt unverändert. Versuch es dann später noch einmal

Nach der Ergänzung durch das Mitglied wechselt der Status automatisch zurück auf `submitted`. Dabei läuft **dieselbe Verständigung wie beim Erstantrag**: Das Mitglied bekommt erneut die Bestätigungs-Mail mit der Übersicht seiner Angaben, und **du als EEG wirst per E-Mail informiert**, dass der Antrag aktualisiert wurde und wieder auf deine Prüfung wartet.

## Genehmigen (`approved`)

Wenn alle Angaben korrekt und vollständig sind:

1. Klicke auf **Genehmigen**
2. Der Antrag wechselt auf `approved` und ist bereit für den Import in eegFaktura

## Ablehnen (`rejected`)

Wenn ein Antrag nicht genehmigt werden kann:

![Dialog „Antrag ablehnen“](images/admin-dialog-reject.png)

1. Klicke auf **Ablehnen**
2. Gib einen Ablehnungsgrund an
3. Die Checkbox **„Ablehnung per E-Mail an den Beitrittswerber übermitteln"** ist vorausgewählt: Das Mitglied erhält eine E-Mail mit deiner Begründung 1:1 im Body. Nimmst du den Haken weg (z. B. bei offensichtlichem Spam), geht keine Mail raus; die Begründung steht nur im Statusverlauf
4. Kann die Mail nicht verschickt werden, bleibt der Status wie bei der Rückfrage unverändert

Auch einen schon genehmigten Antrag kannst du noch ablehnen, zum Beispiel wenn das Mitglied zurückzieht.

## Import in eegFaktura

Nach der Genehmigung kann der Antrag in eegFaktura importiert werden:

1. Öffne den genehmigten Antrag
2. Klicke auf **In eegFaktura importieren**
3. Es öffnet sich der Dialog **Import vorbereiten — Tarife zuweisen**:
   * **Mitglieds-Tarif** und **Zählpunkt-Tarife** (je Zählpunkt) — Auswahl aus den in eegFaktura hinterlegten Tarifen der EEG
   * **Mitgliedsnummer** — Vorbelegt mit der nächsten freien Nummer (basierend auf dem dominanten Muster in eegFaktura, z. B. `A005 → A006` oder `12 → 13`). Maximal 50 Zeichen, alphanumerisch erlaubt. Du kannst den Vorschlag übernehmen oder überschreiben.
4. Klicke auf **In eegFaktura importieren**
5. Bei Erfolg steht der Antrag gleich danach auf „Bereit zur Aktivierung"
6. Bei Fehler wechselt der Status auf `import_failed` — der Import kann wiederholt werden (Mitgliedsnummer und Tarife werden erneut abgefragt). Die Fehlermeldung steht im Antrag bei den Status-Aktionen unter „Letzter Import fehlgeschlagen"

![Import-Aktion](images/admin-import-action.png)

**Abweichende Rechnungs-E-Mail:**

Hat ein Unternehmen, ein Verein oder eine Gemeinde eine abweichende Rechnungs-E-Mail angegeben, überträgt der Import beide Adressen in das E-Mail-Feld des Mitglieds in eegFaktura, getrennt durch „;“ — zuerst die Haupt-E-Mail, dann die Rechnungs-E-Mail. eegFaktura schickt Rechnungen und andere Mails dann an beide Adressen. Der Import-Dialog zeigt vorher, was übertragen wird. Eine Rechnungs-E-Mail, die eegFaktura nicht annimmt (zum Beispiel mit Umlaut), lässt der Import weg; der Dialog weist darauf hin, und du kannst sie in eegFaktura in angepasster Form nachtragen. Soll nur eine der beiden Adressen Mails bekommen, passe das E-Mail-Feld nach dem Import in eegFaktura an.

**Beitrittsdatum („Aktiv am“):**

Hat das Mitglied ein Beitrittsdatum angegeben (Feld **Aktiv am (Beitrittsdatum)**), überträgt der Import dieses Datum nach eegFaktura: als **Aktiv am** des Mitglieds und als Registrierungsdatum aller Zählpunkte. Das gilt auch rückwirkend: Ein Datum in der Vergangenheit steht dann als **Aktiv am** in eegFaktura. Beim Bestätigen des Mitglieds in eegFaktura fordert eegFaktura die Anmeldung beim Netzbetreiber (ANFORDERUNG_ECON) zu diesem Datum an, zum Beispiel zum 01. des Monats. Ist das Datum beim Bestätigen schon erreicht oder vorbei, setzt eegFaktura für die Anmeldung den nächsten Tag ein. Ohne Beitrittsdatum gilt der Tag des Imports. Ein schon importiertes Mitglied ändert sich dadurch nicht; dort das Datum bei Bedarf in eegFaktura korrigieren.

> **Hinweis:** Die Mitgliedsnummer wird erst beim Import vergeben. Im Status `submitted` / `under_review` / `approved` ist sie noch leer — das ist beabsichtigt, weil nur eegFaktura die endgültige Nummern­vergabe steuert.

> **Hinweis:** Der Import kann bei technischen Problemen mit eegFaktura fehlschlagen. In diesem Fall prüfe den Fehlerhinweis und wiederhole den Import, sobald das Problem behoben ist.

## Hängengebliebener Import

Wenn ein Import-Versuch nicht sauber abschließt — z.B. weil eine Datenbank-Eindeutigkeitsverletzung den Bookkeeping-Schritt nach dem Core-Aufruf scheitern lässt, oder weil das Onboarding-Backend mitten im Import abstürzt — bleibt der Antrag im Status `approved`, kann aber nicht erneut importiert werden (das System meldet 409 „Import läuft bereits").

In diesem Fall erscheint im Antrags-Detail ein **oranger Banner** mit zwei Recovery-Aktionen:

- **„Als importiert markieren"** — wenn der Teilnehmer im Core trotzdem angelegt wurde (im eegFaktura-Core nachschauen, Teilnehmer-UUID und vergebene Mitgliedsnummer notieren). Trage beides im Dialog ein; der Antrag wechselt sauber auf `imported`.
- **„Import-Lock räumen (Retry)"** — wenn du sicher bist, dass im Core kein Teilnehmer angelegt wurde (oder du ihn vorher manuell gelöscht hast). Setzt den Lock zurück, der Antrag bleibt auf `approved`, ein erneuter Import wird möglich. **Achtung**: Bei vorhandenem Core-Teilnehmer entsteht beim Retry ein Duplikat.

Der Banner erscheint automatisch, sobald der Import-Versuch älter als 2 Minuten ist und nicht sauber abgeschlossen wurde — du musst nicht raten, ob „nochmal probieren" sicher ist.

## Import zurücksetzen (`imported / ready_for_activation → approved`)

![Import zurücksetzen](images/admin-reset-import.png)

Wenn ein bereits importierter Teilnehmer im eegFaktura-Core gelöscht wurde (z. B. weil das Mitglied seine Teilnahme widerrufen hat oder der Import fehlerhaft war), kann der Antrag in den Status `approved` zurückgesetzt werden, um einen Neu-Import zu ermöglichen.

1. Öffne den Antrag (Status `imported` oder `ready_for_activation`)
2. Klicke auf **Import zurücksetzen**
3. Gib eine Begründung an (Pflichtfeld, wird im Statusverlauf protokolliert)
4. Der Antrag wechselt auf `approved`; die alte `target_participant_id`, die Mitgliedsnummer, Mandatsreferenz, Mandatsdatum und alle Audit-Timestamps werden geleert und im Statusverlauf archiviert

> **Wichtig:** Diese Aktion kontaktiert den eegFaktura-Core *nicht*. Bevor du sie nutzt, musst du den Teilnehmer im Core manuell gelöscht haben.

## Aktivierung zurücksetzen (`activated → ready_for_activation`)

Wurde ein Antrag versehentlich aktiviert (z. B. durch einen manuellen Klick oder den Batch „Aktivierung im Core prüfen", obwohl das Mitglied im Core noch nicht aktiv ist), kannst du die Aktivierung zurücknehmen.

![Dialog „Aktivierung zurücksetzen“](images/admin-dialog-reset-activation.png)

1. Öffne den Antrag (Status `activated`)
2. Klicke im Status-Block auf **Aktivierung zurücksetzen**
3. Gib eine Begründung an (Pflichtfeld, mindestens 10 Zeichen, wird im Statusverlauf protokolliert)
4. Der Antrag wechselt zurück auf `ready_for_activation` („Bereit zur Aktivierung"). Die Aktivierungs-Vermerke (Aktivierungs-Zeitpunkt, Versand-Markierungen der Beitrittsbestätigung) werden geleert. Aktivierst du später erneut, geht die Beitrittsbestätigung deshalb **noch einmal** raus. Die **Mitgliedsnummer**, die Core-Teilnehmer-ID und der Import-Zeitpunkt **bleiben** erhalten.

> Von „Bereit zur Aktivierung" aus lässt sich der Antrag jederzeit **erneut aktivieren** — manuell über **Als aktiv markieren** oder automatisch, sobald der Batch „Aktivierung im Core prüfen" das Mitglied im Core als aktiv erkennt. Diese Aktion ändert **nichts** im eegFaktura-Core; das Mitglied existiert dort weiterhin mit derselben Nummer. Es ist reine Onboarding-Buchhaltung — gedacht, um eine irrtümliche Aktivierung zu korrigieren.

## Auf Prüfung zurücksetzen (`imported` / `ready_for_activation` → `under_review`)

Soll ein bereits importierter Antrag komplett neu bewertet werden, kannst du ihn ganz an den Anfang der Bearbeitung zurückholen — sowohl aus `imported` als auch aus `ready_for_activation` (z. B. nachdem du gerade eine Aktivierung zurückgesetzt hast).

![Dialog „Auf Prüfung zurücksetzen“](images/admin-dialog-reset-to-review.png)

1. Öffne den Antrag (Status `imported` oder `ready_for_activation`)
2. Klicke im Status-Block auf **Auf Prüfung zurücksetzen**
3. Gib eine Begründung an (Pflichtfeld, mindestens 10 Zeichen)
4. Der Antrag wechselt auf `under_review`. Import- **und** Aktivierungs-Vermerke (Mitgliedsnummer, Core-Teilnehmer-ID, alle zugehörigen Timestamps) werden vollständig geleert und im Statusverlauf archiviert. Von `under_review` aus kannst du den Antrag erneut genehmigen, Informationen anfordern oder ablehnen.

> Wie beim Import-Zurücksetzen kontaktiert auch diese Aktion den Core **nicht** — einen bereits importierten Teilnehmer musst du bei Bedarf zuerst manuell im eegFaktura-Core löschen.

## Post-Import-Stati

Nach erfolgreichem Import wechselt der Antrag automatisch auf `ready_for_activation` — unabhängig von der Einzugsart. Bereitest du ein Mitglied auf B2B vor, stellst du nach der Bestätigung der Hausbank den SEPA-Typ direkt in eegFaktura um; im Onboarding ist dafür nichts zu tun.

> **Hinweis:** Beide SEPA-Mandate (Basislastschrift und Firmenlastschrift) zeigen im Unterschriftsfeld das **Datum der Übermittlung** als vorbefülltes „Datum". Das Mitglied trägt nur noch Ort + Unterschrift ein. Das gleiche Datum wird im Antrags-Detail unter „Mandatsdatum" angezeigt und beim Import zusammen mit der Mandatsreferenz nach eegFaktura übertragen.

### `ready_for_activation` — bereit zur Aktivierung in der EEG

Das Mitglied ist in eegFaktura angelegt. Sobald du es dort bestätigt hast und es aktiv ist, schließt du hier den Antrag ab.

**Zwei Wege zur Aktivierung:**
1. **Per Antrag manuell** — Klick auf **„Als aktiv markieren"** im Detail.
2. **Per Batch im Core prüfen** — Klick auf **„Aktivierung im Core prüfen"** in der [Antragsübersicht](04-admin-applications.md#toolbar-aktionen). Das prüft alle wartenden Anträge deiner EEG(s) in eegFaktura und aktiviert die, bei denen das Kriterium erfüllt ist.

**Welches Kriterium dabei gilt, stellst du pro EEG ein:**
- **Variante A** (Standard): Das Mitglied ist in eegFaktura aktiv.
- **Variante B**: Mindestens ein Zählpunkt des Mitglieds ist beim Netzbetreiber fertig angemeldet. Eine nur gestartete Anmeldung reicht nicht.

Umschalten in den EEG-Einstellungen im Tab **Aktivierung** (Edition Pro) unter [„Aktivierungs-Kriterium“](06-admin-settings.md#aktivierungs-kriterium).

In beiden Fällen erhält das Mitglied beim Wechsel auf `activated` die **volle Beitrittsbestätigungs-Mail mit PDF**.

### `activated` — Endzustand

Aktives Mitglied. Die Daten pflegst du ab jetzt in eegFaktura. Eine irrtümliche Aktivierung nimmst du mit **Aktivierung zurücksetzen** zurück (siehe oben). Im Antrags-Detail stehen zwei Aktionen zur Verfügung, um die Onboarding-Kopie konsistent zu halten:

#### Stammdaten aus eegFaktura abgleichen

Der Knopf **Stammdaten abgleichen** holt die aktuellen Daten des Mitglieds aus eegFaktura und überschreibt im Antrag die Felder, die in eegFaktura inzwischen einen anderen Wert haben.

**Abgeglichen werden:**

- Vorname, Nachname, Titel (vor und nach), UID-Nummer
- Wohnort-Adresse (Straße, Hausnummer, PLZ, Ort)
- E-Mail-Adresse, Telefon
- IBAN, Kontoinhaber, Bankname

**Nicht abgeglichen werden:**

- Mitgliedstyp, Geburtsdatum, Beitrittsdatum
- Zählpunkte (die werden im Kernsystem eigenständig gepflegt)
- Anteile-Anzahl
- Status, Mandat-Felder, Einzugsart

**Klick-Flow:**

1. Klick auf **Stammdaten abgleichen**. Der Knopf zeigt während des Abgleichs „Wird abgeglichen…".
2. Wenn nichts unterschiedlich ist: Toast „Stammdaten sind bereits synchron".
3. Wenn Felder unterschiedlich sind: Antrags-Detail wird sofort neu geladen mit den neuen Werten. Ein Toast bleibt 8 Sekunden sichtbar und nennt die geänderten Felder (z. B. „geänderte Felder: Telefon, PLZ (Wohnort), IBAN").
4. Im Status-Verlauf erscheint ein neuer Eintrag „Stammdaten aus eegFaktura abgeglichen (geänderte Felder: …)".

**Zu lange Werte:** Ist ein Wert in eegFaktura länger, als das Bearbeiten-Formular erlaubt (z. B. Straße oder Ort über 100 Zeichen), wird er nicht übernommen. Eine Warnung nennt das Feld („Nicht übernommen, weil der Wert in eegFaktura zu lang ist: …"). Kürze den Wert in eegFaktura und gleiche erneut ab. Die übrigen Felder werden normal übernommen.

**Wenn ein Antrag manuell aktiviert wurde (ohne Import):** der Knopf ist ausgegraut mit Hinweis „Antrag wurde manuell aktiviert ohne Import — kein Faktura-Mitgliederlink, Abgleich nicht möglich".

#### SEPA-Mandat erneut senden

Wenn der Abgleich eine geänderte IBAN oder einen geänderten Kontoinhaber-Namen erkannt hat, ist das bestehende SEPA-Mandat **rechtlich nicht mehr gültig für die neue Bankverbindung** — ein neues Mandat muss vom Mitglied unterschrieben werden, bevor Lastschriften auf das neue Konto eingezogen werden dürfen.

**Erneut senden → SEPA-Mandat** erzeugt ein neues Mandat mit der aktuell hinterlegten IBAN und schickt es an das Mitglied. Betreff und Text der Mail passen dazu („deine Bankverbindung wurde aktualisiert, hiermit erhältst du ein neues SEPA-Mandat-Formular").

**Klick-Flow:**

1. Klick auf **Erneut senden → SEPA-Mandat**. Der Knopf zeigt „Mandat wird versandt…".
2. Bei Erfolg: Toast „SEPA-Mandat-Mail an Mitglied versandt". Im Status-Verlauf erscheint „SEPA-Mandat-Mail erneut versandt".
3. Bei Mail-Fehler: roter Toast „Mandat-Mail-Versand fehlgeschlagen — bitte später erneut versuchen". Der Status-Verlauf bleibt leer (kein Eintrag bei Fehler).

**Wann benutzen?**

- Nach einem Abgleich, der eine geänderte IBAN oder einen geänderten Kontoinhaber gemeldet hat.
- Wenn das Mitglied das Original-Mandat verloren hat und eine neue Kopie braucht.

Das geht nur bei Mitgliedern mit Lastschrift (Einzugsart Core oder B2B). Bei „Kein SEPA" erscheint eine Fehlermeldung.

### Ausnahmefall: `approved → activated` (manueller Skip-Import)

In seltenen Fällen existiert das Mitglied im eegFaktura-Core bereits (etwa weil ein altes Mitglied seinen Antrag erneuert hat — Faktura erlaubt kein Löschen von Mitgliedern). Wenn du das Core-Mitglied dort manuell mit den Onboarding-Daten überschrieben hast, fehlt im Onboarding noch der Statuswechsel.

In einem genehmigten Antrag erscheint dafür neben „In eegFaktura importieren" ein zweiter Button **„Manuell aktivieren …"**:

1. Klick öffnet einen Dialog mit Warnhinweis „Nur verwenden, wenn das Mitglied im eegFaktura bereits manuell überschrieben wurde".
2. Pflichtfeld **Mitgliedsnummer** — die in eegFaktura hinterlegte Nummer wird auf die Beitrittsbestätigung gedruckt.
3. Bestätigen → der Antrag wechselt direkt von `approved` auf `activated`. Der Import in den Core wird übersprungen. Es geht **dieselbe** Beitrittsbestätigungs-Mail mit PDF raus wie beim regulären Pfad.

Der Status-Log enthält den Eintrag „manuell aktiviert (Core-Member bereits vorhanden, Import übersprungen)" mit der gesetzten Mitgliedsnummer.

## EEG umzuordnen

Wenn ein Mitglied über den falschen RC-Link der EEG A registriert hat, aber eigentlich zur EEG B gehört (z. B. weil das Versorgungsgebiet woanders hingehört), kannst du den Antrag direkt einer anderen EEG zuordnen — ohne dass das Mitglied neu einreichen muss.

![Dialog „Antrag einer anderen EEG zuordnen“](images/admin-dialog-reassign.png)

**Verfügbarkeit**: der Button **„EEG umzuordnen"** erscheint im Status-Aktionen-Block nur, wenn:
- der Status `submitted`, `email_confirmed`, `under_review` oder `needs_info` ist (nicht bei `approved` / `imported` / `rejected`)
- du als Admin Zugriff auf mindestens 2 EEGs hast

**Ablauf**:

1. Klicke auf **EEG umzuordnen**
2. Wähle die Ziel-EEG aus dem Dropdown (deine anderen EEGs). Das Dropdown zeigt — sobald die Stammdaten synchronisiert wurden — die EEGs im Format `Kurzform • RC-Nummer` (z. B. `EEG-Test • RC0001`); EEGs ohne hinterlegte Kurzform erscheinen am Ende der Liste mit reiner RC-Nummer.
3. Gib eine Begründung an (Pflichtfeld, mindestens 5 Zeichen)
4. Bestätige mit **Umzuordnen**

**Was passiert**:
- Eine neue **Referenznummer** wird vom per-EEG-Counter der Ziel-EEG vergeben (Format `<neue-RC>-<Jahr>-<NNNN>`)
- Die alte Referenznummer und die alte RC-Nummer stehen danach im Statusverlauf
- Der Status bleibt **unverändert** (kein Status-Wechsel)
- Der Antrag erscheint ab sofort in der Liste der Ziel-EEG, nicht mehr unter der alten EEG
- Es wird **keine E-Mail** an das Mitglied verschickt — die nächste Status-Mail (Rückfrage / Ablehnung / Zustimmung) kommt automatisch von der neuen EEG

**Wichtig**: Genossenschaftsanteile, Pflichtfelder und E-Mail-Bestätigung der Ziel-EEG werden **nicht** neu geprüft. Hat die Ziel-EEG andere Pflichtfelder, nutze danach bei Bedarf **Informationen anfordern**, um fehlende Daten nachzufordern.

## Statusverlauf

Jede Statusänderung wird automatisch im **Statusverlauf** protokolliert:

- Zeitpunkt der Änderung (Anzeige in Europe/Vienna mit CET/CEST-Umstellung)
- Von-Status und An-Status
- Benutzer der die Änderung vorgenommen hat
- Optionaler Grund (bei Rückfragen, Ablehnung und Import-Reset)

![Statusverlauf](images/admin-status-log.png)
