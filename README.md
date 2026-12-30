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

## Welche Daten die App überträgt

Die App hat keinen eigenen Server. Es gibt keine Werbung, keine Nutzungsstatistik und keine
Absturzberichte – der Entwickler bekommt keine Daten.

Den QR-Code liest der Scanner der Google-Play-Dienste; er läuft in deren Prozess (die App hat keine
Kamera-Berechtigung) und lädt sich beim ersten Mal nach. Für ihn gelten die Bedingungen von Google.

**Was das Gerät verlässt:**

| Gegenstelle | Was | Wann |
|---|---|---|
| Der eingetragene VPN-Server (die eigene FRITZ!Box) | Anmeldung (IPSec-Kennung, Benutzername, Passwort) und danach der Datenverkehr, den Android durch das VPN schickt, verschlüsselt | solange das VPN verbunden ist |
| GitHub (öffentliches Repo `sKleini/ipsec`) | nur die Anfrage selbst (IP-Adresse, Zeitpunkt) | Update-Prüfung beim Start und über *Nach Update suchen* |

Wohin der Verkehr ab der FRITZ!Box geht, bestimmt deren Betreiber. Die App selbst schaut nicht
hinein und protokolliert ihn nicht.

**Auf dem Gerät** liegen die Profile; Pre-Shared Key und Passwort sind mit einem Schlüssel aus dem
Android-Keystore verschlüsselt (AES-GCM). Die Android-Sicherung ist abgeschaltet.
Eine Export-Datei liegt dort, wo Sie sie speichern, verschlüsselt mit dem gewählten Passwort.

### Speicherdauer und Löschung

- **Auf dem Gerät:** die Profile, bis Sie sie löschen (Papierkorb im Profil) oder die App
  deinstallieren. Das Protokoll des Verbindungsaufbaus liegt nur im Arbeitsspeicher; *Kopieren*
  legt es ohne Schlüssel und Passwort in die Zwischenablage.
- **Auf dem VPN-Server:** Was die FRITZ!Box über Verbindungen aufzeichnet, regelt deren
  Betreiber.

### Hinweis

Privates Hobbyprojekt für den eigenen Gebrauch. Dieses Repo dient nur dem Selbst-Update der App.
Kein Angebot an Dritte, kein Support, keine Gewährleistung; Nutzung auf eigene Gefahr. Haftung ist
ausgeschlossen, soweit gesetzlich zulässig.
