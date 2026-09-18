🇬🇧 [English version](Time-Zones)

# Zeitzonen

## Das Problem

Tasmota kennt keine Zeitzonen-Namen wie „Europe/Berlin“. Es kann nur

- einen **festen Versatz** anwenden (z. B. `Timezone +01:00`) – dann gibt es **keine** Sommerzeit-Umstellung, oder
- mit `Timezone 99` zwischen zwei Versätzen wechseln, nach Regeln aus `TimeStd` und `TimeDst`.

Viele Geräte laufen mit festem Versatz. Ihre Uhr geht dann ein halbes Jahr lang eine Stunde falsch – und zeitgesteuerte Regeln schalten eine Stunde daneben.

## Was die App anzeigt

Bei jeder **Statusabfrage** liest die App die Uhrzeit des Geräts mit und vergleicht sie mit der Zeitzone unter **Einstellungen → Zeitzone**. Statusabfragen laufen automatisch mit der **Erreichbarkeitsprüfung** (Einstellungen → Erreichbarkeit) oder auf Klick über **Status aktualisieren**. Das Backup selbst liest die Uhrzeit nicht mit – steht die Erreichbarkeitsprüfung auf `0`, klick nach einer Änderung auf **Status aktualisieren**. In der Geräteliste erscheint dann unter dem Namen ein 🕒-Hinweis:

| Hinweis | Bedeutung |
|---|---|
| **Uhrzeit +1 h** (o. ä.) | die Uhr des Geräts geht **jetzt** falsch |
| **feste Zeitzone** | die Uhr stimmt heute zufällig, das Gerät nutzt aber einen festen Versatz – bei der nächsten Zeitumstellung liegt sie eine Stunde daneben |

## Korrigieren

1. Auf den 🕒-Hinweis klicken (oder **Bearbeiten**).
2. Im Abschnitt **Zeit & Zeitzone** siehst du, was das Gerät meldet, was der Server erwartet und welche Befehle gesendet werden.
3. **Auf Europe/Berlin setzen** (bzw. deine Zeitzone) klicken.

Für Europe/Berlin sendet die App in einem Rutsch:

```
Backlog TimeDst 0,0,3,1,2,120; TimeStd 0,0,10,1,3,60; Timezone 99
```

Danach liest sie das Gerät erneut aus (bis zu dreimal, weil Tasmota Befehle mit kurzer Verzögerung übernimmt) und zeigt an, was tatsächlich angekommen ist.

> [!NOTE]
> Die Regeln werden aus der Zeitzonen-Datenbank berechnet – auch Zonen der Südhalbkugel, Zonen ohne Sommerzeit und solche mit halben Stunden Versatz werden richtig umgesetzt. Ohne deinen Klick wird nichts an ein Gerät gesendet.
