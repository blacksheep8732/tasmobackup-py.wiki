🇬🇧 [English version](Notifications)

# Benachrichtigungen

## Das Ereignisprotokoll

Alles Wichtige landet unter **Ereignisse** (oben im Menü). Gibt es ungelesene Warnungen oder Fehler, zeigt das Menü eine rote Zahl und die Startseite einen Hinweisbalken. Öffnest du die Seite, gelten alle Einträge als gelesen. **Protokoll leeren** löscht alle Einträge; alte Einträge verschwinden außerdem automatisch nach **Ereignisse aufbewahren (Tage)** (Standard 30).

Die Einträge selbst sind auf Englisch – so erscheinen sie auch in Benachrichtigungen.

| Ereignis | Stufe |
|---|---|
| Backup fehlgeschlagen (Gerät nicht erreichbar oder gibt keine Konfiguration heraus) | Fehler |
| Update abgebrochen, weil das Backup vorher fehlschlug | Fehler |
| Gerät hat den Update-Befehl abgelehnt | Fehler |
| Update hängt auf der Minimal-Firmware / Gerät meldet nach dem Update die alte Version | Fehler |
| Minimal-Firmware – zweite Stufe erneut angestoßen | Warnung |
| Gerät nicht mehr erreichbar (erst nach **zwei** fehlgeschlagenen Prüfungen) | Warnung |
| Gerät wieder erreichbar, Update fertig, Wiederherstellen erfolgreich | Info |

Ein Problem wird **einmal** gemeldet, nicht bei jedem Durchlauf: Ist ein Gerät offline, kommt eine Meldung – und die nächste erst, wenn es zwischendurch wieder in Ordnung war.

## Benachrichtigungen einrichten

Unter **Einstellungen → Benachrichtigungen**:

| Feld | Bedeutung |
|---|---|
| **Ziel-URL** | wohin gemeldet wird. Leer = nur Ereignisprotokoll |
| **Format** | `ntfy / Gotify` (ntfy-Format) oder `JSON-Webhook` |
| **Ab Stufe melden** | `Info`, `Warnung` oder `Fehler` (Standard: Warnung) |

**Speichern & Testnachricht senden** speichert und schickt sofort eine Probenachricht; das Ergebnis erscheint oben auf der Seite.

### ntfy

- **Ziel-URL:** dein Topic, z. B. `https://ntfy.sh/mein-geheimes-topic` oder die Adresse deines eigenen ntfy-Servers
- **Format:** `ntfy / Gotify`

Die Nachricht kommt mit dem Titel „TasmoBackup: <Gerät>“, passender Priorität (Info 3, Warnung 4, Fehler 5) und einem Symbol an. Umlaute im Gerätenamen funktionieren.

> [!TIP]
> Auf ntfy.sh ist jedes Topic öffentlich lesbar, das seinen Namen kennt – wähle einen schwer zu erratenden Namen.

### Gotify

Gotify versteht das ntfy-Format **nicht** (es verlangt ein Feld `message`) – trotz der Beschriftung im Auswahlfeld. So geht es:

- **Ziel-URL:** `https://<dein-gotify>/message?token=<App-Token>`
- **Format:** `JSON-Webhook`

Die Meldung erscheint dann mit dem Namen deiner Gotify-App als Titel; der Gerätename steht in diesem Format allerdings nicht in der Nachricht.

### JSON-Webhook

Für eigene Auswertungen (z. B. Node-RED, Home Assistant) wird per `POST` gesendet:

```json
{"level": "error", "device": "Dachboden", "message": "backup failed — device unreachable", "time": "2026-09-19T03:12:45Z"}
```
