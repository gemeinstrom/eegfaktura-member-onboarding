# Anmeldung in der Admin-Oberfläche

## Voraussetzungen

Du brauchst nur deinen **eegFaktura-Zugang**. Das Onboarding verwendet dieselbe Anmeldung wie eegFaktura, einen eigenen Zugang gibt es nicht.

Der Zugang muss deiner EEG zugeordnet sein. Siehst du deine EEG in eegFaktura, ist das bereits der Fall.

Hast du noch keinen eegFaktura-Zugang oder fehlt darin deine EEG, wende dich an die Stelle, die deinen eegFaktura-Zugang eingerichtet hat. Technisch steht die Zuordnung im Attribut `tenant` deines Benutzers, mit den RC-Nummern deiner EEGs.

## Anmeldung

1. Öffne die Admin-Oberfläche unter <https://member-onboarding.eegfaktura.at/admin/applications>
2. Du wirst automatisch zur Anmeldeseite von eegFaktura (Keycloak) weitergeleitet. Bist du im selben Browser schon bei eegFaktura angemeldet, kann dieser Schritt entfallen

![Keycloak-Anmeldeseite](images/admin-login-keycloak.png)

3. Gib den Benutzernamen und das Passwort deines eegFaktura-Zugangs ein
4. Nach erfolgreicher Anmeldung wirst du zur Antragsübersicht weitergeleitet

## Welche EEGs sehe ich?

Als EEG-Betreiber siehst du ausschließlich die Anträge jener EEGs, die deinem eegFaktura-Zugang zugeordnet sind. Es ist nicht möglich, Anträge anderer EEGs einzusehen.

## Sitzungsablauf

Aus Sicherheitsgründen läuft deine Anmelde-Sitzung nach einiger Zeit ab. Wenn du nach Ablauf eine Aktion ausführst (z. B. einen Antrag öffnen), wirst du automatisch zur Keycloak-Anmeldeseite zurückgeleitet, um deine Sitzung zu erneuern. Nach erfolgreicher Re-Authentifizierung landest du wieder in der Admin-Oberfläche.

Sollte die automatische Re-Anmeldung selbst fehlschlagen (z. B. weil das Backend gerade einen Neustart durchführt), wird die Weiterleitung für 30 Sekunden ausgesetzt, um Endlos-Schleifen zu vermeiden. Versuche es danach erneut oder lade die Seite neu.

## Abmeldung

Klicke oben rechts auf **Abmelden**, um dich sicher aus der Admin-Oberfläche abzumelden.

![Abmelden-Button](images/admin-logout.png)
