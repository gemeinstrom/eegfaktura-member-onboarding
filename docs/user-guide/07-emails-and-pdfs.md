# E-Mails & PDF-Anhänge — Übersicht

Diese Übersicht zeigt, **wann** das
Onboarding welche E-Mails versendet, **wer** sie bekommt und **welche
PDFs** angehängt sind. Sortiert nach typischer Reihenfolge im Lebenszyklus
eines Antrags.

> Die Inhalte und Auslöser-Zeitpunkte ändern sich je nach EEG-Einstellungen
> — die Spalten „Auslöser" und „Voraussetzungen" geben das jeweils an.

---

## Mails an das Mitglied

| # | Mail | Auslöser | PDF-Anhang | Voraussetzungen / Variante |
|---|------|----------|------------|----------------------------|
| 1 | **Eingangsbestätigung** | direkt nach Einreichung | SEPA-Mandat (Basislastschrift) | wenn das Mitglied dem Einzug zugestimmt hat, die EEG-Stammdaten vollständig sind (Name, Adresse, Creditor-ID) und „Mandat erst beim Import" ausgeschaltet ist |
| 1' | **Eingangsbestätigung** mit Hinweis „Mandat folgt beim Import" | direkt nach Einreichung | — kein Anhang | wenn „Mandat erst beim Import" eingeschaltet ist. Hat das Mitglied keinen Einzug gewählt oder fehlen EEG-Stammdaten, kommt die Eingangsbestätigung ebenfalls ohne Mandat |
| 2 | **E-Mail-Bestätigungs-Link** | als Bestandteil der Eingangsbestätigung (gleiche Mail wie #1) | — | nur wenn EEG „E-Mail-Adresse bestätigen" aktiviert hat. Bestätigungs-Button im Mailtext, Link 30 Tage gültig |
| 3 | **Rückfrage** („Wir brauchen noch Informationen") | Admin setzt Status auf `needs_info` | — | Dein Text steht wörtlich in der Mail |
| 4 | **Ablehnung** | Admin setzt Status auf `rejected` | — | Dein Text steht wörtlich in der Mail. Nimmst du beim Ablehnen den Haken weg, geht keine Mail raus |
| 4' | **Erinnerung zur Datenfreigabe** | Admin klickt „Erinnerung senden" (nach „Aktivierung im Core prüfen" oder im Antrag) | — | nur wenn eegFaktura noch Zählpunkte des Antrags als „wartet auf Zustimmung" meldet; höchstens 3-mal, 7 Tage Abstand. Text der EEG oder Standardtext, siehe [Anträge verwalten](04-admin-applications.md#erinnerung-zur-datenfreigabe) |
| 5 | **Anlage SEPA-Mandat** („Beitrittsbestätigung folgt") | nach erfolgreichem Import in eegFaktura | SEPA-Mandat mit eingedruckter Mitgliedsnummer als Mandatsreferenz | nur wenn einzugsart = B2B ODER EEG-Einstellung „Mandat erst beim Import" aktiv. Sonst geht beim Import **keine** Mail. |
| 6 | **Beitrittsbestätigung** (die formale Mitgliedschafts-Bestätigung) | beim Wechsel auf Status „Aktiviert" | Beitrittsbestätigungs-PDF (alle Antragsdaten + Mitgliedsnummer) | sowohl beim regulären `ready_for_activation → activated` als auch beim manuellen Skip-Import `approved → activated`. Geht **pro Aktivierung einmal** raus: Setzt du die Aktivierung zurück und aktivierst erneut, bekommt das Mitglied sie noch einmal. **Entfällt, wenn die EEG den Vorstands-Genehmigungs-Workflow aktiviert hat** — dann gibt es stattdessen Mail-Nr. C′ an den EEG-Kontakt. **Entfällt ebenso, wenn die EEG „Beitrittsbestätigung an die EEG senden" aktiviert hat** — dann geht die Beitrittsbestätigung als Mail-Nr. C″ an den EEG-Kontakt zum Weiterleiten. In beiden Fällen wird das Mitglied über die reguläre eegFaktura-Aktivierungs-Mail vom Core informiert. |

---

## Mails an den EEG-Kontakt

| # | Mail | Auslöser | PDF-Anhang |
|---|------|----------|------------|
| A | **Neuer Antrag** | direkt nach Einreichung — oder, wenn das Mitglied seine E-Mail erst bestätigen muss, erst nach dem Klick auf den Bestätigungs-Link | — |
| B | **Ablage-Kopie: SEPA-Mandat** | beim Import, zusammen mit Mitglieder-Mail #5 — nur wenn für diesen Mandatstyp der elektronische Audit-Trail eingeschaltet ist | gleiche Mandat-PDF wie das Mitglied bekommen hat. Die Mail nennt die E-Mail-Adresse des Mitglieds; eine Antwort geht an die EEG-Kontaktadresse. |
| C | **Mitglied aktiviert** | parallel zu Mitglieder-Mail #6 (Wechsel auf „Aktiviert") | gleiche Beitrittsbestätigungs-PDF wie das Mitglied. Die Mail nennt die E-Mail-Adresse des Mitglieds; eine Antwort geht an die EEG-Kontaktadresse. |
| C′ | **Beitrittserklärung zur Unterzeichnung** | beim Wechsel auf „Aktiviert", wenn die EEG den Vorstands-Genehmigungs-Workflow aktiviert hat | Beitrittserklärungs-PDF mit Vorstands-Signaturblock am Ende. Vorstand unterschreibt und schickt sie in einer **neuen** E-Mail ans Mitglied (die Mail nennt dessen Adresse). Nicht über „Antworten“ oder „Weiterleiten“, denn die Mail enthält interne Hinweise; eine Antwort geht an die EEG-Kontaktadresse. Mail-Nr. 6 an das Mitglied entfällt; das Mitglied wird über die reguläre eegFaktura-Aktivierungs-Mail informiert. **Pflicht-Bedingung:** EEG-Kontakt-Mail muss gepflegt sein, sonst bricht der Aktivierungs-Übergang ab. |
| C″ | **Beitrittsbestätigung – bitte ans Mitglied senden** | beim Wechsel auf „Aktiviert", wenn die EEG „Beitrittsbestätigung an die EEG senden" aktiviert hat | Beitrittsbestätigungs-PDF (dasselbe, das sonst das Mitglied bekäme), mit Vorspann, sie in einer neuen E-Mail ans Mitglied zu schicken (die Mail nennt dessen Adresse; eine Antwort geht an die EEG-Kontaktadresse). Das Mitglied bekommt vom System **nichts** (auch keine Aktivierungs-Mail #6). Fehlt die Kontakt-E-Mail, bekommt das Mitglied die Bestätigung direkt. **Ist zusätzlich der Vorstands-Workflow eingeschaltet, geht nur Mail C′ raus**, diese hier nicht. |

> EEG-Kontakt = die E-Mail-Adresse, die in den EEG-Stammdaten als
> Kontaktadresse hinterlegt ist. Wenn keine Kontaktadresse gepflegt ist,
> entfällt diese Kopie still (das Mitglied bekommt seine Mail trotzdem).

---

## PDFs in der Übersicht

| PDF | Wann erzeugt | Was steht drin |
|-----|--------------|----------------|
| **SEPA-Basislastschrift-Mandat** | beim Einreichen (Default) ODER beim Import (EEG-Einstellung „Mandat erst beim Import") | Mitglieder-Daten, IBAN, Bank-Daten, Mandatsreferenz (Mitgliedsnummer, sofern beim Import erzeugt), Datum der Übermittlung als Unterschriftsdatum |
| **SEPA-Firmenlastschrift-Mandat (B2B)** | beim Import, bei Einzugsart B2B oder bei Einzugsart Core mit dem Schalter „Mitglied für Umstellung auf B2B vorbereiten" | wie Basis-Mandat, aber Firmen-Daten + Hinweise zur Hausbank-Pre-Notification, Mandatsreferenz = Mitgliedsnummer |
| **Beitrittsbestätigung** | beim Wechsel auf „Aktiviert" | volles Antrags-Detail (Stammdaten, Zählpunkte, Adresse, erteilte Zustimmungen, Netzbetreiber-Vollmacht), Mitgliedsnummer |

Alle PDFs tragen das EEG-Logo (sofern in den EEG-Einstellungen synchronisiert)
und werden mit Europe/Vienna-Zeitstempel versehen.

### Mehrfachteilnahme in Mails und PDFs

Hat das Mitglied die Frage zur Mehrfachteilnahme beantwortet, steht die Zeile
**Mehrfachteilnahme: Ja** bzw. **Nein** in der Mail „Neuer Antrag" (A), in der
Eingangsbestätigung (1) — auch beim erneuten Einreichen nach einer Rückfrage und
beim erneuten Senden — sowie im Mitglieder-Block der Beitrittsbestätigung und
der Beitrittserklärung. Ohne Antwort entfällt die Zeile. Das gilt unabhängig
davon, ob die Frage bei der EEG gerade eingeschaltet ist.

### Zusatzinformation in Mails und PDFs

Hat der Antrag eine Zusatzinformation, steht sie als eigener Abschnitt **Zusatzinformation** mit allen Zeilenumbrüchen in der Eingangsbestätigung (1) — auch beim erneuten Senden —, in der Mail „Neuer Antrag“ (A) sowie in Beitrittsbestätigung und Beitrittserklärung (bei der Beitrittserklärung vor dem Unterschriftsblock des Vorstands). Ohne Text sehen Mails und PDFs aus wie bisher. Das gilt unabhängig davon, ob das Feld im Beitrittsformular eingeblendet ist.

Ändert ein Admin die Zusatzinformation im Dialog **Bearbeiten**, bekommt das Mitglied zusätzlich die Mail **„Zusatzinformation zu deinem Antrag geändert“** mit dem neuen Text oder dem Hinweis, dass sie entfernt wurde. Die EEG-Kontaktadresse bekommt eine Kopie; „Antworten“ geht bei beiden Mails an die EEG. Ohne EEG-Kontaktadresse entfällt die Kopie. Ändert das Mitglied den Text selbst über den Rückfrage-Link, geht diese Mail nicht raus — ebenso nicht, solange das Mitglied seine E-Mail-Adresse noch nicht bestätigt hat (bei EEGs mit E-Mail-Bestätigung).

### Beitrittserklärung zum Unterschreiben

Hat die EEG [Beitrittserklärung vom Mitglied unterschreiben lassen](06-admin-settings.md#beitrittserklarung-vom-mitglied-unterschreiben-lassen) eingeschaltet, hängt an der Eingangsbestätigung (1) bzw. an der Mail beim Import (5) zusätzlich die **Beitrittserklärung** als eigenes PDF (`Beitrittserklaerung-<Antragsnummer>.pdf`) — immer in derselben Mail wie das SEPA-Mandat. Mitglieder ohne SEPA-Mandat bekommen sie mit der Eingangsbestätigung, ebenso alle Mitglieder, wenn in den EEG-Stammdaten Angaben für das Mandat fehlen. Die Mail nennt die angehängten Dokumente und bittet, sie unterschrieben an die EEG zurückzuschicken. Beim erneuten Senden der Eingangsbestätigung ist die Beitrittserklärung dabei, sofern sie zur Eingangsbestätigung gehört; das SEPA-Mandat wie bisher nicht. Die EEG-Ablage-Kopie des Mandats (Mail B) enthält die Beitrittserklärung nicht.

Den **Vertragstext der Beitrittserklärung** aus den Einstellungen druckt die Plattform als Abschnitt **Vereinbarungen** in jede Beitrittserklärung und Beitrittsbestätigung.

### PDFs nachträglich herunterladen

In der Antrags-Detailansicht kannst du die erzeugten Dokumente jederzeit über
das Menü **Herunterladen ▾** erneut abrufen — ohne eine Mail auszulösen:

- **Beitrittsbestätigung** — sobald der Antrag genehmigt/importiert/aktiviert ist.
- **SEPA-Mandat** — bei Anträgen mit Lastschriftmandat (Basislastschrift bzw.
  B2B-Firmenlastschrift). Ist für den Antrag kein Mandat hinterlegt (kein SEPA
  gewählt) oder fehlen EEG-Stammdaten wie die Gläubiger-ID, erscheint stattdessen
  ein Hinweis, was ergänzt werden muss.
- **Beitrittserklärung** — in jedem Status und für jede EEG, auch ohne Vorstands-Genehmigungs-Workflow. Vor der Genehmigung steht als Datum das Einreichungsdatum; solange keine Mitgliedsnummer vergeben ist, fehlt diese Zeile.

Das SEPA-Mandat wird beim Download unverändert reproduziert; vor dem Import trägt
es noch keine Mandatsreferenz, danach die Mitgliedsnummer.

Nach dem Import kannst du dieselben PDFs auch direkt beim Mitglied
in eegFaktura ablegen: Menü **Nach eegFaktura hochladen ▾**, siehe
[Dokumente nach eegFaktura hochladen](04-admin-applications.md#dokumente-nach-eegfaktura-hochladen).

---

## Wann das Mitglied *nichts* bekommt

Bewusste Übergänge ohne Mail an das Mitglied:

- **`submitted → email_confirmed`** (Mitglied klickt Bestätigungs-Link) — keine zweite Mail, der Klick selbst ist die Bestätigung. Stattdessen wird _jetzt_ die aufgeschobene EEG-Notification verschickt.
- **`submitted → under_review`**, **`under_review → approved`** — interne Statuswechsel des Admins, ohne Mitglied-Information.
- **`approved → imported` ohne Mandat** (z. B. Einzugsart „Kein SEPA"): kein Mandat zu versenden, also keine Import-Mail; die Beitrittsbestätigung folgt erst beim Wechsel auf „Aktiviert".
- **Reset-Import** (`imported → approved` über „Import zurücksetzen"): rein admin-seitig, keine Mitteilung ans Mitglied.

---

## Wenn eine Mail nicht verschickt werden kann

Bei diesen Mails siehst du sofort eine Fehlermeldung, und der Status bleibt unverändert. Versuch es später noch einmal:

- **Ablehnung**
- **Rückfrage**
- **Beitrittserklärung zur Unterzeichnung** an den EEG-Kontakt (C′)

So bleibt kein Antrag in einem Status hängen, von dem das Mitglied oder der Vorstand nichts weiß.

Bei allen anderen Mails wechselt der Status auch dann, wenn der Versand scheitert. Hat ein Mitglied eine Mail nicht bekommen, schickst du Eingangsbestätigung, Rückfrage oder SEPA-Mandat im Antrag über **Erneut senden** noch einmal. Die Beitrittsbestätigung holst du über **Herunterladen** und schickst sie selbst.

---

## Im Mailprogramm wiederfinden

Damit Mitglieder die Mails leichter zuordnen können, sind die Betreffzeilen
einheitlich konstruiert:

- `Deine Beitrittserklärung wurde eingereicht ([Antragsnummer])`
- `Rückfragen zu deinem Beitrittsantrag ([Antragsnummer])`
- `Dein Beitrittsantrag wurde abgelehnt ([Antragsnummer])`
- `Zusatzinformation zu deinem Antrag geändert ([Antragsnummer])`
- `Dein SEPA-Mandat – Mitgliedsnummer [Nummer]`, beim erneuten Senden `Aktualisiertes SEPA-Mandat – Mitgliedsnummer [Nummer]`
- `Deine Beitrittsbestätigung – Mitgliedsnummer [Nummer]`

Die EEG-Kontaktadresse erhält Mails mit diesen Betreffzeilen:

- `Neuer Beitrittsantrag: [Name] ([Antragsnummer])`
- `Ablage-Kopie: SEPA-Mandat — [Name], Antrag [Antragsnummer]`
- `Antrag aktiviert – [Name] ([Antragsnummer])`
- `Beitrittserklärung zur Unterzeichnung – [Name] (Antrag [Antragsnummer])`
- `Beitrittsbestätigung für [Name] – bitte ans Mitglied senden`
