🇬🇧 [English version](Getting-Started)

# Erste Schritte

## Anmelden

Öffne `http://<Server-IP>:8259` und melde dich mit dem Benutzer und Passwort an, die du bei der [Installation](Installation) festgelegt hast. Die Sprache der Oberfläche stellst du unter **Einstellungen → Sprache** um (Deutsch/Englisch).

## Geräte hinzufügen

Es gibt drei Wege. Bei allen wird das Gerät über HTTP angesprochen – TasmoBackup-py muss es also im Netzwerk erreichen können.

### 1. Einzeln per IP

Oben auf der Startseite **Geräte-IP** eintragen und **Gerät hinzufügen** klicken. Die App erkennt selbst, ob es ein Tasmota- oder WLED-Gerät ist.

Hat das Gerät ein Web-Passwort, trägst du **Benutzer (opt.)** und **Passwort (opt.)** mit ein. Sie werden verschlüsselt gespeichert. Ohne Angabe gelten die Standard-Zugangsdaten aus der Installation (`TB_TASMOTA_USER` / `TB_TASMOTA_PASSWORD`).

### 2. Subnetz scannen

Rechts daneben stehen zwei Felder, z. B. `192.168.178.1` und `24`. **Subnetz scannen** fragt jede Adresse in diesem Bereich ab und nimmt alle gefundenen Geräte auf.

- Erlaubt sind Bereiche bis **/22** (1022 Adressen). Größere werden abgelehnt, weil jede stille Adresse die volle Wartezeit kostet.
- Ein /24 kann einige Minuten dauern – die Seite lädt, bis der Scan fertig ist.
- Den vorbelegten Bereich stellst du unter **Einstellungen → Standard-Scan-Subnetz** ein.

### 3. MQTT-Scan

Nutzen deine Tasmota-Geräte einen MQTT-Broker, trägst du ihn unter **Einstellungen → MQTT-Erkennung** ein. Dann erscheint auf der Startseite der Knopf **MQTT-Scan**: Er schickt `STATUS 0` an das Gruppen-Topic (Standard `tasmotas`) und nimmt alle Geräte auf, die antworten. Das Backup selbst läuft danach trotzdem über HTTP.

> [!TIP]
> Ein Gerät, das schon bekannt ist, wird nicht doppelt angelegt: Die App erkennt es an der MAC-Adresse und trägt nur die neue IP ein. Ein Scan ist also auch der einfachste Weg, geänderte IP-Adressen nachzuziehen.

## Die Geräteliste

| Spalte | Bedeutung |
|---|---|
| **Gerät** | Name, darunter **Online**/**Offline** und wann das Gerät zuletzt geantwortet hat. Ein 🕒-Hinweis bedeutet, dass die Uhr des Geräts falsch geht → [Zeitzonen](Zeitzonen) |
| **IP** | Klick öffnet die Weboberfläche des Geräts |
| **Version** | Firmware; dahinter **aktuell**, **veraltet** oder **eigene Firmware** (→ [Firmware-Updates](Firmware-Updates)) |
| **Letztes Backup** | Zeitpunkt; der Link darunter führt zur Backup-Liste |
| **Auto-Update** | Schalter **AN**/**aus** pro Gerät (nur Tasmota) |
| **Aktionen** | **Sichern**, **Aktualisieren** (Firmware), **Bearbeiten**, **Löschen** |

Die Liste aktualisiert sich alle 30 Sekunden von selbst. Oben siehst du die **neueste Tasmota-Version** – sie wird höchstens alle 6 Stunden bei GitHub nachgefragt.

Über der Liste:

- **Alle sichern** – sichert alle Geräte sofort (mehrere gleichzeitig).
- **Status aktualisieren** – fragt alle Geräte nach Name, Version und Erreichbarkeit, ohne ein Backup zu machen.

## Gerät bearbeiten

Unter **Bearbeiten** änderst du den Namen und die **Zugangsdaten** (Benutzer/Passwort der Weboberfläche des Geräts – das gespeicherte Passwort wird nie angezeigt; leer lassen = bleibt, Haken = löschen und Standard verwenden). Nach einer Änderung der Zugangsdaten fragt die App das Gerät sofort ab und meldet, ob es antwortet.

Ist **Name automatisch vom Gerät übernehmen** aktiv, wird er bei jedem Backup mit dem Namen aus dem Gerät überschrieben – nimm den Haken heraus, wenn du einen eigenen Namen behalten willst. Außerdem findest du dort den Zeitzonen-Abgleich (→ [Zeitzonen](Zeitzonen)).

## Gerät löschen

**Löschen** entfernt das Gerät **samt allen seinen Backups**. Das Ereignisprotokoll bleibt erhalten. Brauchst du ein Backup noch, lade es vorher herunter.

## Wie geht es weiter?

Kurz nach dem Start (ca. 20 Sekunden) und danach alle 15 Minuten prüft die App, welche Geräte ein Backup brauchen. Neue Geräte werden also gleich gesichert, danach im eingestellten **Backup-Intervall** (Standard 24 Stunden) – mehr dazu unter [Backups und Wiederherstellen](Backups-und-Wiederherstellen).
