🇬🇧 [English version](Settings)

# Einstellungen

Alle Einstellungen der Seite **Einstellungen** – mit Standardwert. Zahlenfelder werden beim Speichern geprüft; ein ungültiger Wert wird **nicht** gespeichert, und oben erscheint „Ungültiger Wert, nicht gespeichert: …“.

## Backups

| Feld | Standard | Bedeutung |
|---|---|---|
| **Backup-Intervall (Stunden)** | `24` | wie alt das letzte Backup eines Geräts sein darf, bevor automatisch ein neues gemacht wird (1–8760) |
| **Max. Backups / Gerät** | `0` | nur die neuesten *n* Backups behalten, `0` = alle |
| **Löschen älter als Tage** | `0` | ältere Backups löschen, `0` = nie |

## Firmware-Auto-Update

| Feld | Standard | Bedeutung |
|---|---|---|
| **Auto-Update global aktivieren** | aus | Hauptschalter. Zusätzlich muss beim Gerät **Auto-Update** an sein → [Firmware-Updates](Firmware-Updates) |

## Gerätesuche

| Feld | Standard | Bedeutung |
|---|---|---|
| **Standard-Scan-Subnetz** | *(leer)* | vorbelegter Bereich für **Subnetz scannen**, z. B. `192.168.178.1/24`; leer = `192.168.178.1/24` |

## Erreichbarkeit

| Feld | Standard | Bedeutung |
|---|---|---|
| **Prüfintervall (Minuten)** | `5` | wie oft alle Geräte abgefragt werden (Online-Status, Version, Uhrzeit). `0` schaltet die Prüfung ab – der Status wird dann nur noch bei Backups aktualisiert. Wirkt sofort, ohne Neustart. |

## Benachrichtigungen

| Feld | Standard | Bedeutung |
|---|---|---|
| **Ziel-URL** | *(leer)* | ntfy-Topic oder Webhook; leer = nur Ereignisprotokoll |
| **Format** | `ntfy / Gotify` | ntfy-Format oder `JSON-Webhook` (für Gotify **JSON** wählen) |
| **Ab Stufe melden** | Warnung | niedrigere Stufen werden nicht verschickt |
| **Ereignisse aufbewahren (Tage)** | `30` | ältere Einträge im Ereignisprotokoll löschen, `0` = nie |

Details: [Benachrichtigungen](Benachrichtigungen)

## MQTT-Erkennung

| Feld | Standard | Bedeutung |
|---|---|---|
| **Broker-Host** | *(leer)* | Adresse des MQTT-Brokers; erst dann erscheint **MQTT-Scan** |
| **Broker-Port** | `1883` | |
| **Benutzer** / **Passwort** | *(leer)* | Zugang zum Broker. Das Passwort wird verschlüsselt gespeichert und nie wieder angezeigt: Feld leer lassen = bleibt, **Passwort löschen** = entfernen |
| **Gruppen-Topic** | `tasmotas` | Gruppen-Topic deiner Geräte; bei `tasmotas` wird zusätzlich das alte `sonoffs` gefragt |
| **Auto-Scan vor geplantem Backup** | aus | vor jedem automatischen Backup-Durchlauf per MQTT nach neuen Geräten suchen |

## Darstellung & Sicherheit

| Feld | Standard | Bedeutung |
|---|---|---|
| **Sprache** | Deutsch | Sprache der Oberfläche |
| **Zeitzone** | `Europe/Berlin` | für alle angezeigten Zeiten, die Backup-Dateinamen und den [Zeitzonen-Abgleich](Zeitzonen) |
| **Design** | automatisch | hell, dunkel oder wie das Betriebssystem |
| **Neues Admin-Passwort** | – | leer lassen = altes Passwort bleibt |
