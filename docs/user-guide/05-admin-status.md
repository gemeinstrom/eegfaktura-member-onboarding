# Statusverwaltung

## Statusübergänge

Der Status zeigt, wo ein Antrag gerade steht, und bestimmt, was du damit tun kannst. Was jeder Status bedeutet, steht im [Überblick](index.md#antragsstatus-im-uberblick).

```mermaid
stateDiagram-v2
    direction LR
    state "Eingereicht" as submitted
    state "In Bearbeitung" as under_review
    state "Info benötigt" as needs_info
    state "Genehmigt" as approved
    state "Abgelehnt" as rejected
    state "Import fehlgeschlagen" as import_failed
    state "Bereit zur Aktivierung" as ready_for_activation
    state "Aktiviert" as activated

    submitted --> under_review
    under_review --> approved
    under_review --> needs_info: Rückfrage
    needs_info --> submitted: Mitglied ergänzt
    under_review --> rejected
    approved --> rejected
    approved --> ready_for_activation: Import
    approved --> import_failed
    import_failed --> approved: neuer Versuch
    ready_for_activation --> activated
```

Zurück geht es auch:

- **Aktiviert → Bereit zur Aktivierung** mit [Aktivierung zurücksetzen](#aktivierung-zurucksetzen-activated-ready_for_activation)
- **Bereit zur Aktivierung → Genehmigt** mit [Import zurücksetzen](#import-zurucksetzen-imported-ready_for_activation-approved)
- **Bereit zur Aktivierung → In Bearbeitung** mit [Auf Prüfung zurücksetzen](#auf-prufung-zurucksetzen-imported-ready_for_activation-under_review)

Ein aktivierter Antrag geht immer zuerst auf „Bereit zur Aktivierung“ zurück, erst danach sind die anderen beiden Schritte möglich. Hakt es irgendwo, hilft die Seite [Wenn etwas nicht klappt](08-troubleshooting.md).

## Status ändern

In der Detailansicht eines Antrags findest du den Bereich **Status-Aktionen**.

![Status-Aktionen](images/admin-status-actions.png)

Klicke auf die gewünschte Aktion. Je nach aktuellem Status stehen unterschiedliche Aktionen zur Verfügung:

| Aktueller Status | Mögliche Aktionen |
|-----------------|-------------------|
| **Eingereicht** | In Bearbeitung nehmen, Ablehnen *(bei aktiver E-Mail-Bestätigung nur „Ablehnen", bis das Mitglied bestätigt)* |
| **E-Mail bestätigt** | In Bearbeitung nehmen *(danach stehen Genehmigen, Informationen anfordern und Ablehnen bereit)* |
| **In Bearbeitung** | Genehmigen, Informationen anfordern, Ablehnen |
| **Info benötigt** | Normalerweise nichts, der Antrag wartet auf das Mitglied. **Erneut einreichen**, wenn du die Angaben selbst über **Bearbeiten** ergänzt hast: Der Antrag steht dann wieder auf „Eingereicht“ |
| **Genehmigt** | In eegFaktura importieren, Manuell aktivieren …, Ablehnen |
| **Import fehlgeschlagen** | Import erneut versuchen, Auf „Genehmigt“ zurücksetzen |
| **Importiert** | Import zurücksetzen, Auf Prüfung zurücksetzen *(diesen Status siehst du nur, wenn der automatische Wechsel auf „Bereit zur Aktivierung“ nicht geklappt hat)* |
| **Bereit zur Aktivierung** | **Als aktiv markieren**, Zurück in Bearbeitung, Import zurücksetzen, Auf Prüfung zurücksetzen *(oder „Aktivierung im Core prüfen" in der Liste)* |
| **Aktiviert** | Aktivierung zurücksetzen |

Bei einem genehmigten Antrag nimmst du normalerweise **In eegFaktura importieren**. **Manuell aktivieren …** ist nur für den [Ausnahmefall](#ausnahmefall-approved-activated-manueller-skip-import), dass das Mitglied in eegFaktura schon existiert.

**Keine Knöpfe, sondern ein Hinweis zu AGB und AVV?** Hat deine EEG den neuen AGB und AVV noch nicht zugestimmt, sind Statusänderungen ab 1. Jänner 2027 gesperrt. Mit **Jetzt bestätigen** hebst du die Sperre auf, siehe [Neue AGB und AVV bestätigen](06-admin-settings.md#neue-agb-und-avv-bestatigen).

Betreust du mehrere EEGs, steht bis zum Genehmigen auch **Anderer EEG zuordnen** bereit: Damit verschiebst du den Antrag in eine andere EEG, siehe [unten](#eeg-umzuordnen).

## E-Mail-Bestätigung {#e-mail-bestatigung-email_confirmed}

Wenn in den EEG-Einstellungen **„E-Mail-Adresse bestätigen"** aktiviert ist, erscheinen neue Anträge zuerst als „Eingereicht“ mit dem Hinweis **„E-Mail-Adresse noch nicht bestätigt"**. Solange der Bewerber den Link in der Bestätigungs-Mail nicht angeklickt hat, kannst du den Antrag nur ablehnen (für offensichtlichen Spam).

Sobald der Bewerber klickt:

- Der Status wechselt automatisch auf „E-Mail bestätigt“
- Du bekommst die Mail „Neuer Antrag“ mit den Antragsdaten
- Mit **In Bearbeitung nehmen** beginnst du die Prüfung; danach stehen Genehmigen, Informationen anfordern und Ablehnen bereit

**Bestätigungs-Link erneut senden**: Sollte das Mitglied den Link nicht finden (z. B. Spam-Ordner), nutze im Antrag oben rechts **Erneut senden → Bestätigungs-Link**. Das Mitglied bekommt einen neuen Link, der alte wird ungültig. Zwischen zwei Sendungen müssen 5 Minuten liegen.

**Automatische Ablehnung**: Bleibt die Bestätigung 30 Tage lang aus, lehnt das System den Antrag automatisch ab. Im Verlauf steht dann „E-Mail-Bestätigung ausgeblieben (Auto-Reject nach 30 Tagen)".

Schaltest du „E-Mail-Adresse bestätigen“ aus, werden unbestätigte Anträge nicht mehr automatisch abgelehnt, und du prüfst sie wie alle anderen.

!!! warning "Derzeit nur in der Test-Umgebung"
    In der Produktiv-Umgebung werden unbestätigte Anträge auch nach dem Ausschalten noch nach 30 Tagen abgelehnt, und **In Bearbeitung nehmen** bleibt bei ihnen gesperrt.

## In Bearbeitung nehmen {#in-bearbeitung-nehmen-under_review}

Mit **In Bearbeitung nehmen** beginnst du die Prüfung. Erst danach kannst du genehmigen oder Informationen anfordern. Andere Admins deiner EEG sehen so auch, dass der Antrag schon bearbeitet wird.

## Rückfragen stellen {#ruckfragen-stellen-needs_info}

Wenn Angaben fehlen oder unklar sind:

![Dialog „Informationen anfordern“](images/admin-dialog-needs-info.png)

1. Klicke auf **Informationen anfordern**
2. Gib den Grund / die Rückfrage ein — der blaue Hinweis im Dialog erinnert daran: **„Der hier eingegebene Text wird per E-Mail an den Beitrittswerber übermittelt"**
3. Das Mitglied erhält eine E-Mail mit genau diesem Text und einem Button **„Antrag online bearbeiten"**. Damit öffnet das Mitglied seinen Antrag vorausgefüllt, korrigiert die gewünschten Stellen selbst und reicht ihn erneut ein; es entsteht kein zweiter Antrag. Alternativ kannst du die Korrektur selbst über **Bearbeiten** vornehmen und den Antrag danach mit **Erneut einreichen** weiterschicken. Reagiert das Mitglied nicht, schickst du die Rückfrage [noch einmal](04-admin-applications.md#detailansicht).
4. Kann die Mail nicht verschickt werden, siehst du die Fehlermeldung direkt im Dialog und der Status bleibt unverändert. Versuch es dann später noch einmal

Nach der Ergänzung durch das Mitglied steht der Antrag automatisch wieder auf „Eingereicht“. Dabei gehen **dieselben Mails wie beim ersten Einreichen** raus: Das Mitglied bekommt erneut die Bestätigungs-Mail mit der Übersicht seiner Angaben, und **du als EEG wirst per E-Mail informiert**, dass der Antrag aktualisiert wurde und wieder auf deine Prüfung wartet.

## Genehmigen {#genehmigen-approved}

Wenn alle Angaben korrekt und vollständig sind:

1. Klicke auf **Genehmigen**
2. Der Antrag steht auf „Genehmigt“ und ist bereit für den Import in eegFaktura

## Ablehnen {#ablehnen-rejected}

Wenn ein Antrag nicht genehmigt werden kann:

![Dialog „Antrag ablehnen“](images/admin-dialog-reject.png)

1. Klicke auf **Ablehnen**
2. Gib einen Ablehnungsgrund an
3. Die Checkbox **„Ablehnung per E-Mail an den Beitrittswerber übermitteln"** ist vorausgewählt: Das Mitglied erhält eine E-Mail mit genau deiner Begründung. Nimmst du den Haken weg (z. B. bei offensichtlichem Spam), geht keine Mail raus; die Begründung steht nur im Statusverlauf
4. Kann die Mail nicht verschickt werden, bleibt der Status wie bei der Rückfrage unverändert

Auch einen schon genehmigten Antrag kannst du noch ablehnen, zum Beispiel wenn das Mitglied zurückzieht.

## Import in eegFaktura

Nach der Genehmigung kann der Antrag in eegFaktura importiert werden:

1. Öffne den genehmigten Antrag
2. Klicke auf **In eegFaktura importieren**
3. Es öffnet sich der Dialog **Import vorbereiten — Tarife zuweisen**:
   * **Mitglieds-Tarif** und **Zählpunkt-Tarife** (je Zählpunkt) — Auswahl aus den in eegFaktura hinterlegten Tarifen der EEG
   * **Mitgliedsnummer** — Vorbelegt mit der nächsten freien Nummer (nach dem Muster eurer bisherigen Nummern, z. B. nach `A005` kommt `A006`). Buchstaben und Ziffern sind erlaubt, höchstens 50 Zeichen. Du kannst den Vorschlag übernehmen oder überschreiben.
4. Klicke auf **In eegFaktura importieren**
5. Bei Erfolg steht der Antrag gleich danach auf „Bereit zur Aktivierung"
6. Klappt es nicht, steht der Antrag auf „Import fehlgeschlagen“. Du kannst den Import wiederholen; Mitgliedsnummer und Tarife werden erneut abgefragt. Die Fehlermeldung steht im Antrag bei den Status-Aktionen unter „Letzter Import fehlgeschlagen"

![Import-Aktion](images/admin-import-action.png)

**Abweichende Rechnungs-E-Mail:**

Hat ein Unternehmen, ein Verein oder eine Gemeinde eine abweichende Rechnungs-E-Mail angegeben, überträgt der Import beide Adressen in das E-Mail-Feld des Mitglieds in eegFaktura, getrennt durch „;“ — zuerst die Haupt-E-Mail, dann die Rechnungs-E-Mail. eegFaktura schickt Rechnungen und andere Mails dann an beide Adressen. Der Import-Dialog zeigt vorher, was übertragen wird. Eine Rechnungs-E-Mail, die eegFaktura nicht annimmt (zum Beispiel mit Umlaut), lässt der Import weg; der Dialog weist darauf hin, und du kannst sie in eegFaktura in angepasster Form nachtragen. Soll nur eine der beiden Adressen Mails bekommen, passe das E-Mail-Feld nach dem Import in eegFaktura an.

**Beitrittsdatum („Aktiv am“):**

Hat das Mitglied ein Beitrittsdatum angegeben (Feld **Aktiv am (Beitrittsdatum)**), überträgt der Import dieses Datum nach eegFaktura: als **Aktiv am** des Mitglieds und als Registrierungsdatum aller Zählpunkte. Das gilt auch rückwirkend: Ein Datum in der Vergangenheit steht dann als **Aktiv am** in eegFaktura. Beim Bestätigen des Mitglieds in eegFaktura fordert eegFaktura die Anmeldung beim Netzbetreiber zu diesem Datum an, zum Beispiel zum 01. des Monats. Ist das Datum beim Bestätigen schon erreicht oder vorbei, setzt eegFaktura für die Anmeldung den nächsten Tag ein. Ohne Beitrittsdatum gilt der Tag des Imports. Ein schon importiertes Mitglied ändert sich dadurch nicht; dort das Datum bei Bedarf in eegFaktura korrigieren.

> **Hinweis:** Die Mitgliedsnummer wird erst beim Import vergeben. Vorher ist sie im Antrag leer.

## Hängengebliebener Import

Selten bricht ein Import mittendrin ab, zum Beispiel weil die Verbindung wegfällt. Dann steht der Antrag weiter auf „Genehmigt“, und ein neuer Import meldet, dass schon einer läuft. Nach zwei Minuten erscheint im Antrag ein **oranger Hinweis** mit zwei Knöpfen.

**Sieh zuerst in eegFaktura nach, ob das Mitglied angelegt wurde.** Davon hängt ab, welcher Knopf der richtige ist:

- **Das Mitglied ist da:** Klicke **Als importiert markieren** und trage die Teilnehmer-ID (UUID) und die Mitgliedsnummer aus eegFaktura ein. Kennt das Onboarding die Teilnehmer-ID schon, steht sie im Hinweis. Der Antrag geht danach normal weiter.
- **Das Mitglied ist nicht da:** Klicke **Import-Lock räumen (Retry)**. Damit hebst du die Sperre auf und kannst neu importieren.

!!! warning "Nicht auf Verdacht neu importieren"
    Ist das Mitglied in eegFaktura schon angelegt und du importierst noch einmal, hast du es dort doppelt.

## Import zurücksetzen {#import-zurucksetzen-imported-ready_for_activation-approved}

![Import zurücksetzen](images/admin-reset-import.png)

War ein Import falsch, löschst du das Mitglied zuerst in eegFaktura. Danach setzt du hier den Import zurück und importierst neu.

1. Öffne den Antrag (Status „Bereit zur Aktivierung“)
2. Klicke auf **Import zurücksetzen**
3. Gib eine Begründung an (Pflichtfeld, wird im Statusverlauf protokolliert)
4. Der Antrag steht wieder auf „Genehmigt“. Mitgliedsnummer, Mandatsreferenz, Mandatsdatum und die Verknüpfung mit eegFaktura sind geleert; die alten Werte stehen im Statusverlauf

> **Wichtig:** In eegFaktura ändert dieser Schritt nichts. Ist das Mitglied dort noch angelegt, hast du es nach dem neuen Import doppelt.

## Aktivierung zurücksetzen {#aktivierung-zurucksetzen-activated-ready_for_activation}

Wurde ein Antrag versehentlich aktiviert (z. B. weil das Mitglied in eegFaktura noch gar nicht aktiv ist), kannst du die Aktivierung zurücknehmen.

![Dialog „Aktivierung zurücksetzen“](images/admin-dialog-reset-activation.png)

1. Öffne den Antrag (Status „Aktiviert“)
2. Klicke bei den Status-Aktionen auf **Aktivierung zurücksetzen**
3. Gib eine Begründung an (Pflichtfeld, mindestens 10 Zeichen, wird im Statusverlauf protokolliert)
4. Der Antrag steht wieder auf „Bereit zur Aktivierung“. Mitgliedsnummer und Verknüpfung mit eegFaktura bleiben erhalten

Du kannst den Antrag jederzeit wieder aktivieren. Dann geht die Beitrittsbestätigung **noch einmal** raus. In eegFaktura ändert das Zurücksetzen nichts.

## Auf Prüfung zurücksetzen {#auf-prufung-zurucksetzen-imported-ready_for_activation-under_review}

Willst du einen schon importierten Antrag neu prüfen oder doch ablehnen, holst du ihn an den Anfang der Bearbeitung zurück.

![Dialog „Auf Prüfung zurücksetzen“](images/admin-dialog-reset-to-review.png)

1. Öffne den Antrag (Status „Bereit zur Aktivierung“)
2. Klicke bei den Status-Aktionen auf **Auf Prüfung zurücksetzen**
3. Gib eine Begründung an (Pflichtfeld, mindestens 10 Zeichen)
4. Der Antrag steht wieder auf „In Bearbeitung“. Mitgliedsnummer und Verknüpfung mit eegFaktura sind geleert; die alten Werte stehen im Statusverlauf. Du kannst jetzt genehmigen, Informationen anfordern oder ablehnen

> Auch dieser Schritt ändert in eegFaktura nichts. Lösche das Mitglied dort zuerst selbst.

## Nach dem Import {#post-import-stati}

Nach dem Import steht der Antrag automatisch auf „Bereit zur Aktivierung“, egal welche Einzugsart das Mitglied hat. Bereitest du ein Mitglied auf B2B vor, stellst du nach der Bestätigung der Hausbank den SEPA-Typ direkt in eegFaktura um; im Onboarding ist dafür nichts zu tun.

> **Hinweis:** Beide SEPA-Mandate (Basislastschrift und Firmenlastschrift) zeigen im Unterschriftsfeld das **Datum der Übermittlung** als vorbefülltes „Datum". Das Mitglied trägt nur noch Ort + Unterschrift ein. Das gleiche Datum wird im Antrags-Detail unter „Mandatsdatum" angezeigt und beim Import zusammen mit der Mandatsreferenz nach eegFaktura übertragen.

### Bereit zur Aktivierung {#ready_for_activation-bereit-zur-aktivierung-in-der-eeg}

Das Mitglied ist in eegFaktura angelegt. Sobald du es dort bestätigt hast und es aktiv ist, schließt du hier den Antrag ab.

**Zwei Wege zur Aktivierung:**
1. **Einzeln:** im Antrag auf **„Als aktiv markieren"** klicken.
2. **Alle auf einmal:** Klick auf **„Aktivierung im Core prüfen"** in der [Antragsübersicht](04-admin-applications.md#toolbar-aktionen). Das prüft alle wartenden Anträge deiner EEG(s) in eegFaktura und aktiviert die, bei denen das Kriterium erfüllt ist.

**Wann ein Mitglied dabei als aktiv gilt, stellst du pro EEG ein:**
- **Variante A** (Standard): Das Mitglied ist in eegFaktura aktiv.
- **Variante B**: Mindestens ein Zählpunkt des Mitglieds ist beim Netzbetreiber fertig angemeldet. Eine nur gestartete Anmeldung reicht nicht.

Umschalten in den EEG-Einstellungen im Tab **Aktivierung** (Edition Pro) unter [„Aktivierungs-Kriterium“](06-admin-settings.md#aktivierungs-kriterium).

In beiden Fällen bekommt das Mitglied beim Aktivieren die **Beitrittsbestätigung mit PDF** per Mail, außer du hast in den Einstellungen festgelegt, dass sie [über die EEG](06-admin-settings.md#beitrittsdokumente) läuft.

### Aktiviert {#activated-endzustand}

Das Mitglied ist aktiv, der Antrag abgeschlossen. Die Daten pflegst du ab jetzt in eegFaktura. Eine irrtümliche Aktivierung nimmst du mit **Aktivierung zurücksetzen** zurück (siehe oben). Ändert sich später etwas an den Daten, helfen zwei Aktionen im Antrag:

#### Stammdaten aus eegFaktura abgleichen

Der Knopf **Stammdaten abgleichen** holt die aktuellen Daten des Mitglieds aus eegFaktura und überschreibt im Antrag die Felder, die in eegFaktura inzwischen einen anderen Wert haben.

**Abgeglichen werden:**

- Vorname, Nachname, Titel (vor und nach), UID-Nummer
- Wohnort-Adresse (Straße, Hausnummer, PLZ, Ort)
- E-Mail-Adresse, Telefon
- IBAN, Kontoinhaber, Bankname

**Nicht abgeglichen werden:**

- Mitgliedstyp, Geburtsdatum, Beitrittsdatum
- Zählpunkte (die pflegst du in eegFaktura)
- Anteile-Anzahl
- Status, Mandat-Felder, Einzugsart

**So geht es:**

1. Klick auf **Stammdaten abgleichen**. Der Knopf zeigt während des Abgleichs „Wird abgeglichen…".
2. Gibt es keine Unterschiede, erscheint „Stammdaten sind bereits synchron".
3. Sonst zeigt der Antrag gleich die neuen Werte, und eine Meldung nennt die geänderten Felder (z. B. „geänderte Felder: Telefon, PLZ (Wohnort), IBAN").
4. Im Statusverlauf steht danach „Stammdaten aus eegFaktura abgeglichen (geänderte Felder: …)".

**Zu lange Werte:** Ist ein Wert in eegFaktura länger, als das Bearbeiten-Formular erlaubt (z. B. Straße oder Ort über 100 Zeichen), wird er nicht übernommen. Eine Warnung nennt das Feld („Nicht übernommen, weil der Wert in eegFaktura zu lang ist: …"). Kürze den Wert in eegFaktura und gleiche erneut ab. Die übrigen Felder werden normal übernommen.

**Ohne Import aktiviert?** Dann ist der Knopf ausgegraut: Der Antrag ist nicht mit einem Mitglied in eegFaktura verknüpft, ein Abgleich ist nicht möglich.

#### SEPA-Mandat erneut senden

Wenn der Abgleich eine geänderte IBAN oder einen geänderten Kontoinhaber-Namen erkannt hat, ist das bestehende SEPA-Mandat **rechtlich nicht mehr gültig für die neue Bankverbindung** — ein neues Mandat muss vom Mitglied unterschrieben werden, bevor Lastschriften auf das neue Konto eingezogen werden dürfen.

**Erneut senden → SEPA-Mandat** erzeugt ein neues Mandat mit der aktuell hinterlegten IBAN und schickt es an das Mitglied. Betreff und Text der Mail passen dazu („deine Bankverbindung wurde aktualisiert, hiermit erhältst du ein neues SEPA-Mandat-Formular").

**So geht es:**

1. Klick auf **Erneut senden → SEPA-Mandat**. Der Knopf zeigt „Mandat wird versandt…".
2. Hat es geklappt, erscheint „SEPA-Mandat-Mail an Mitglied versandt", und im Statusverlauf steht „SEPA-Mandat-Mail erneut versandt".
3. Kommt die Meldung „Mandat-Mail-Versand fehlgeschlagen", versuch es später noch einmal. Im Statusverlauf steht dann nichts.

**Wann benutzen?**

- Nach einem Abgleich, der eine geänderte IBAN oder einen geänderten Kontoinhaber gemeldet hat.
- Wenn das Mitglied das Original-Mandat verloren hat und eine neue Kopie braucht.

Das geht nur bei Mitgliedern mit Lastschrift (Einzugsart Core oder B2B). Bei „Kein SEPA" erscheint eine Fehlermeldung.

### Ausnahmefall: ohne Import aktivieren {#ausnahmefall-approved-activated-manueller-skip-import}

Manchmal gibt es das Mitglied in eegFaktura schon, etwa weil es früher dabei war und sich neu anmeldet. Dann überschreibst du es dort von Hand mit den neuen Daten und schließt den Antrag hier ohne Import ab:

1. Klicke im genehmigten Antrag auf **Manuell aktivieren …**
2. Trage die **Mitgliedsnummer** aus eegFaktura ein. Sie wird auf die Beitrittsbestätigung gedruckt.
3. Bestätige. Der Antrag wechselt direkt auf „Aktiviert“, und das Mitglied bekommt dieselbe Beitrittsbestätigung wie sonst auch.

Im Statusverlauf steht danach, dass der Antrag manuell aktiviert und der Import übersprungen wurde.

## Antrag einer anderen EEG zuordnen {#eeg-umzuordnen}

!!! warning "Derzeit nur in der Test-Umgebung"
    Der neue Name des Knopfs ist noch nicht in der Produktiv-Umgebung verfügbar. Dort heißt er **EEG umzuordnen** und der Knopf im Dialog **Umzuordnen**.

Hat sich ein Mitglied über den Link der falschen EEG angemeldet, verschiebst du den Antrag mit **Anderer EEG zuordnen** in die richtige. Das Mitglied muss nichts neu ausfüllen.

![Dialog „Antrag einer anderen EEG zuordnen“](images/admin-dialog-reassign.png)

Den Knopf siehst du, wenn du mindestens zwei EEGs betreust und der Antrag noch nicht genehmigt oder abgelehnt ist.

**Ablauf**:

1. Klicke auf **Anderer EEG zuordnen**
2. Wähle die Ziel-EEG aus der Liste
3. Gib eine Begründung an (Pflichtfeld, mindestens 5 Zeichen)
4. Bestätige mit **Zuordnen**

**Was passiert**:
- Der Antrag bekommt eine neue **Referenznummer** der Ziel-EEG; die alte steht im Statusverlauf
- Der Status bleibt **unverändert**
- Der Antrag erscheint ab sofort in der Liste der Ziel-EEG, nicht mehr unter der alten EEG
- Es wird **keine E-Mail** an das Mitglied verschickt — die nächste Status-Mail (Rückfrage / Ablehnung / Zustimmung) kommt automatisch von der neuen EEG

**Wichtig**: Genossenschaftsanteile, Pflichtfelder und E-Mail-Bestätigung der Ziel-EEG werden **nicht** neu geprüft. Hat die Ziel-EEG andere Pflichtfelder, nutze danach bei Bedarf **Informationen anfordern**, um fehlende Daten nachzufordern.

## Statusverlauf

Jede Statusänderung wird automatisch im **Statusverlauf** protokolliert:

- Zeitpunkt der Änderung
- alter und neuer Status
- wer die Änderung vorgenommen hat
- Optionaler Grund (bei Rückfragen, Ablehnung und Import-Reset)

![Statusverlauf](images/admin-status-log.png)
