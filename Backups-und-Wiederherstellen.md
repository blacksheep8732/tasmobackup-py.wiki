🇬🇧 [English version](Backups-and-Restore)

# Backups und Wiederherstellen

## Was gesichert wird

| Gerät | Inhalt | Datei |
|---|---|---|
| **Tasmota** | die komplette Konfiguration (wie **Einstellungen → Sichern** in der Tasmota-Oberfläche) | `.dmp` |
| **WLED** | `cfg.json` (Einstellungen) und `presets.json` (Presets), zusammen gepackt | `.zip` |

Die Dateien landen im Datenordner unter `backups/<Gerätename>/`, z. B.:

```
backups/Dachboden/Dachboden-2026-09-19_03-12-45-v15.6.0(release-tasmota).dmp
```

Datum und Uhrzeit im Namen richten sich nach **Einstellungen → Zeitzone**, dahinter steht die Firmware-Version zum Zeitpunkt des Backups.

## Wann gesichert wird

- **Automatisch:** Alle 15 Minuten prüft die App, bei welchen Geräten das letzte Backup älter ist als das **Backup-Intervall** (Standard 24 Stunden), und sichert genau diese.
- **Per Klick:** **Sichern** in der Zeile eines Geräts oder **Alle sichern** über der Liste.
- **Vor jedem Firmware-Update** – immer, ohne Ausnahme (→ [Firmware-Updates](Firmware-Updates)).

Schlägt ein Backup fehl, steht das im **Ereignisprotokoll** und – falls eingerichtet – kommt eine [Benachrichtigung](Benachrichtigungen).

## Aufbewahrung

Unter **Einstellungen → Backups**:

- **Max. Backups / Gerät** – nur die neuesten *n* behalten (`0` = unbegrenzt).
- **Löschen älter als Tage** – ältere automatisch entfernen (`0` = nie).

Aufgeräumt wird direkt nach jedem neuen Backup des jeweiligen Geräts. Beide Grenzen lassen sich kombinieren.

## Backups ansehen und herunterladen

In der Geräteliste unter **Letztes Backup** auf den Link „… Backups“ klicken. Die Liste zeigt Datum, Firmware-Version und Größe; **Herunterladen** speichert die Datei auf deinem Rechner.

## Wiederherstellen

### Tasmota – per Klick

In der Backup-Liste bei der gewünschten Sicherung **Wiederherstellen** klicken und bestätigen. Die App lädt die Datei auf das Gerät, das Gerät übernimmt die Konfiguration und **startet neu**.

Hat das Gerät die Datei nicht angenommen (z. B. falsche Datei oder kein Platz), meldet die App das als Fehler. Tasmota selbst antwortet in beiden Fällen gleich; die App wertet deshalb die Antwortseite aus.

> [!CAUTION]
> Spiele ein Backup nur auf **dasselbe Gerät** zurück. Die Konfiguration enthält auch die GPIO-Belegung, WLAN-Daten und den Gerätenamen – auf einem anderen Gerät kann das zu falsch geschalteten Ausgängen oder doppelten Namen führen.

### Tasmota – von Hand

Du kannst eine heruntergeladene `.dmp` auch direkt in der Tasmota-Oberfläche einspielen: **Einstellungen → Wiederherstellen** (englische Firmware: *Configuration → Restore Configuration*).

### WLED

Für WLED gibt es kein Wiederherstellen per Klick. Entpacke die `.zip` und spiele `cfg.json` bzw. `presets.json` in der WLED-Oberfläche unter **Config → Security & Updates → Backup & Restore** wieder ein (*Restore configuration* bzw. *Restore presets*).
