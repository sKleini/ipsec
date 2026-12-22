# IPSec VPN

Die App fürs VPN zur FRITZ!Box (IPSec Xauth PSK), das Android seit Version 12
nicht mehr selbst einrichten kann. Kostenlos, ohne Werbung und ohne Konto.

Verteilpunkt der Android-App **IPSec VPN**. Hier liegt immer nur die aktuelle
Fassung: `ipsec.apk`, daneben
`ipsec-version.txt` mit der Versionsnummer.

**Herunterladen:** [ipsec.apk](https://github.com/sKleini/ipsec/raw/main/ipsec.apk)

## Einrichten

In der FRITZ!Box unter *System → FRITZ!Box-Benutzer → (Benutzer) → VPN-Einstellungen
anzeigen* stehen alle Angaben. In der App ein Profil anlegen:

| In der App | In der FRITZ!Box |
|---|---|
| Server | MyFRITZ!-Adresse (oder öffentliche IPv4-Adresse) |
| IPSec-Kennung | IPSec-Kennung / Gruppenname / Konto |
| Pre-Shared Key | IPSec-Pre-shared-Key / Shared Secret |
| Benutzername | Benutzername / Konto |
| Passwort | Kennwort des FRITZ!Box-Benutzers |

Kennung und Benutzername sind bei der FRITZ!Box meist gleich. Eine unbekannte
Kennung beantwortet die Box gar nicht – dann meldet die App „Keine Antwort“.

Dieses Repo wird bei jedem Release automatisch neu aufgesetzt; bitte
nichts von Hand ändern.

## Datenschutzerklärung

Diese Datenschutzerklärung gilt für die Android-App „IPSec VPN“ (Paket `de.skleini.ipsec`). Stand: 21. Dezember 2026.

Die App hat keinen eigenen Server. Es gibt keine Werbung, keine Nutzungsstatistik und keine
Absturzberichte – der Entwickler bekommt keine Daten.

**Was das Gerät verlässt:**

| Gegenstelle | Was | Wann |
|---|---|---|
| Der eingetragene VPN-Server (die eigene FRITZ!Box) | Anmeldung (IPSec-Kennung, Benutzername, Passwort) und danach der Datenverkehr, den Android durch das VPN schickt, verschlüsselt | solange das VPN verbunden ist |
| GitHub (öffentliches Repo `sKleini/ipsec`) | nur die Anfrage selbst (IP-Adresse, Zeitpunkt) | Update-Prüfung beim Start und über *Nach Update suchen* |

Wohin der Verkehr ab der FRITZ!Box geht, bestimmt deren Betreiber. Die App selbst schaut nicht
hinein und protokolliert ihn nicht.

**Auf dem Gerät** liegen die Profile; Pre-Shared Key und Passwort sind mit einem Schlüssel aus dem
Android-Keystore verschlüsselt (AES-GCM). Die Android-Sicherung ist abgeschaltet.

### Speicherdauer und Löschung

- **Auf dem Gerät:** die Profile, bis Sie sie löschen (Papierkorb im Profil) oder die App
  deinstallieren. Das Protokoll des Verbindungsaufbaus liegt nur im Arbeitsspeicher; *Kopieren*
  legt es ohne Schlüssel und Passwort in die Zwischenablage.
- **Auf dem VPN-Server:** Was die FRITZ!Box über Verbindungen aufzeichnet, regelt deren
  Betreiber.

### Verantwortlicher

Stefan Kleini\
E-Mail: [kleini@gfbbb.de](mailto:kleini@gfbbb.de)

An diese Adresse gehen auch alle Fragen zum Datenschutz und Anträge zu den unten genannten
Rechten.

### Grundsätze

- Die App braucht **kein Konto beim Entwickler**, und der Entwickler betreibt für sie **keinen
  Server**. Daten, die die App verarbeitet, erreichen ihn nicht.
- Es gibt **keine Werbung**, **keine Nutzungsstatistik**, **kein Tracking** und **keine
  Absturzberichte**. Daten werden nicht verkauft.
- Die App schickt Daten nur an die oben in der Tabelle genannten Gegenstellen und nur für die dort
  genannten Zwecke.

### Rechtsgrundlagen

Soweit dabei personenbezogene Daten verarbeitet werden, geschieht das

- zur Bereitstellung der Funktion, die Sie in der App aufrufen (Art. 6 Abs. 1 lit. b DSGVO),
- für die Update-Prüfung auf Grundlage des berechtigten Interesses, Sicherheitskorrekturen schnell
  auszuliefern (Art. 6 Abs. 1 lit. f DSGVO),
- bei Diensten, die Sie selbst einschalten oder einrichten, auf Grundlage Ihrer Einwilligung
  (Art. 6 Abs. 1 lit. a DSGVO); sie lässt sich jederzeit durch Abschalten widerrufen.

Wo die App Daten über andere Personen verarbeitet – etwa Kontakte aus Ihrem Telefonbuch –,
entscheiden Sie, was Sie eintragen und welche Dienste Sie dafür nutzen.

### Datensicherheit

- Verbindungen ins Internet laufen verschlüsselt (HTTPS bzw. beim VPN IPsec).
- Zugangsdaten speichert die App, wo oben angegeben, verschlüsselt mit einem Schlüssel aus dem
  Android-Keystore, der das Gerät nicht verlässt.
- Was auf dem Gerät liegt, schützt Android vor anderen Apps. Eine Bildschirmsperre schützt es vor
  fremdem Zugriff und verschlüsselt außerdem die Android-Sicherung Ende-zu-Ende.

### Dienste anderer Anbieter

Für die oben genannten Gegenstellen gelten deren eigene Datenschutzbestimmungen. Einige Anbieter
sitzen außerhalb der EU, etwa GitHub und Google in den USA; dorthin gelangen bei ihrer Nutzung
mindestens IP-Adresse und Zeitpunkt der Anfrage.

### Speicherdauer und Löschung – allgemein

Was die App auf dem Gerät speichert, bleibt dort, bis Sie es in der App löschen, die App-Daten in
den Android-Einstellungen löschen oder die App deinstallieren. Was bei einem anderen Anbieter
liegt (etwa im Google-Konto), löschen Sie dort; die Einzelheiten je App stehen oben.

### Ihre Rechte

Sie haben das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17),
Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20) und Widerspruch
(Art. 21) sowie das Recht, eine Einwilligung jederzeit zu widerrufen (Art. 7 Abs. 3). Weil der
Entwickler keine Daten aus der App erhält, liegen sie in aller Regel nur auf Ihrem Gerät oder bei
den genannten Anbietern; dort üben Sie diese Rechte am einfachsten selbst aus.

Sie können sich außerdem bei einer Datenschutz-Aufsichtsbehörde beschweren (Art. 77 DSGVO),
etwa bei der Behörde Ihres Bundeslandes.

### Änderungen

Diese Erklärung wird mit der App gepflegt. Die jeweils gültige Fassung steht in diesem Repo; das
Datum „Stand“ oben nennt die letzte Änderung.
