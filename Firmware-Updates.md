🇬🇧 [English version](Firmware-Updates-EN)

# Firmware-Updates

TasmoBackup-py kann Tasmota-Geräte auf die neueste Version bringen – auf Knopfdruck oder automatisch. WLED-Geräte werden nur gesichert, nicht aktualisiert.

## Welche Version ist aktuell?

Die neueste Tasmota-Version fragt die App bei GitHub ab (höchstens alle 6 Stunden; ist GitHub nicht erreichbar, wird die zuletzt bekannte Version verwendet). In der Geräteliste steht hinter jeder Version:

| Anzeige | Bedeutung |
|---|---|
| **aktuell** | offizielle Firmware, neueste Version |
| **veraltet** | offizielle Firmware, es gibt eine neuere |
| **eigene Firmware** | kein offizielles Release – wird **nie** automatisch aktualisiert (siehe unten) |

## Update per Klick

**Aktualisieren** in der Zeile des Geräts, dann bestätigen. Der Knopf funktioniert auch, wenn das Gerät schon aktuell ist – dann wird dieselbe Version neu eingespielt.

## Automatische Updates

Zwei Schalter müssen **beide** an sein:

1. **Einstellungen → Firmware-Auto-Update → Auto-Update global aktivieren**: **AN** (Hauptschalter, Standard: aus)
2. in der Geräteliste in der Spalte **Auto-Update** bei jedem gewünschten Gerät: **AN**

Aktualisiert wird im Rahmen des geplanten Backups: Ist ein Gerät mit dem Backup dran **und** veraltet, folgt direkt danach das Update. Ein Gerät wird also höchstens einmal pro Backup-Intervall aktualisiert.

## Was bei einem Update passiert

1. **Backup zuerst.** Schlägt es fehl, wird das Update abgebrochen – ohne Sicherung wird nie geflasht.
2. Die App schickt dem Gerät nur den Befehl **`Upgrade 1`**. Welche Datei es holt, bestimmt die **OtaUrl des Geräts** selbst. Die App setzt keine OtaUrl – so bleibt z. B. die deutsche Variante (`tasmota-DE.bin.gz`) erhalten, die man an der Versionsnummer nicht erkennen kann.
3. Passt die neue Firmware nicht in den freien Speicher, macht Tasmota ein **zweistufiges Update**: erst `tasmota-minimal`, Neustart, dann die richtige Firmware, noch ein Neustart. Das dauert einige Minuten.
4. Die App **beobachtet** das Gerät bis zu gut 30 Minuten:
   - Meldet es eine neue Version → Ereignis „update finished“.
   - Hängt es auf der Minimal-Firmware fest → die App stößt die zweite Stufe **einmal** erneut an.
   - Klappt es gar nicht → Fehler im Ereignisprotokoll (und ggf. [Benachrichtigung](Benachrichtigungen)).

Die Neustarts während des Updates lösen **keinen** „Gerät offline“-Alarm aus.

> [!TIP]
> Prüfe vor dem ersten Update in der Tasmota-Oberfläche unter **Firmwareupdate** (englisch: *Firmware Upgrade*) die OTA-URL. Für die deutsche Standard-Firmware ist das z. B. `http://ota.tasmota.com/tasmota/release/tasmota-DE.bin.gz`.

## Eigene Firmware

Als **offiziell** gilt nur Firmware, die ihren Build-Namen als `(release-…)` meldet, z. B. `15.6.0(release-tasmota)`. Alles andere – z. B. eine Scripting-Firmware `15.6.0(gas)` oder ein selbst kompiliertes `(tasmota)` – ist **eigene Firmware**:

- Sie wird **nie automatisch** aktualisiert, auch wenn beide Schalter an sind (in der Spalte Auto-Update steht dann „– (Eigenbau)“).
- Sie wird nicht als „veraltet“ markiert.
- **Aktualisieren** geht weiterhin, fragt aber mit einer deutlichen **ACHTUNG**-Meldung nach: Das Gerät holt sich die Datei aus seiner OtaUrl, und das kann deine Eigenbau-Firmware durch die offizielle ersetzen.
