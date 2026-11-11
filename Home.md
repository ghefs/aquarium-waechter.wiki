### 🐠 Bring dein Aquarium auf das nächste Level.

Der Aquarium-Wächter **verbindet GHL ProfiLux 4 in wenigen Minuten mit Home Assistant** –
ohne YAML und ohne eigene Sensoren: alle Werte automatisch in HA, Überwachung von Pumpen, Sonden, KH-Director und Dosierern – und ein
**Alarm aufs Handy, der auch nachts im Stumm-Modus klingelt**.

**Aktiv gepflegt:** Ich betreue selbst Aquarien mit ProfiLux und nutze das Add-on dort
jeden Tag. Solange das so ist, wird es weiterentwickelt und gepflegt – mit Updates,
Fehlerkorrekturen und Anpassungen an neue Firmware.

> 🌍 **English · Français · Español · Italiano:** Das Add-on spricht fünf Sprachen – Dashboard,
> Entitäten und Alarme folgen automatisch der Sprache von Home Assistant
> ([Option `sprache`](Add-on-Optionen)). English guide: [README](https://github.com/ghefs/aquarium-waechter/blob/main/README.en.md).

![Übersicht](https://raw.githubusercontent.com/ghefs/aquarium-waechter/main/images/dashboard.png)

## Los geht's

| Ich will … | Seite |
|---|---|
| das Add-on installieren | [[Installation]] |
| Alarme aufs Handy bekommen | [[Benachrichtigungen]] |
| festlegen, was überwacht wird | [[Dashboard und Einstellungen]] |
| Alarme pausieren, während ich am Becken arbeite | [Wartung](Dashboard-und-Einstellungen#wartung--alarme-pausieren) |
| meine Steckdosenleisten richtig zuordnen | [[Steckdosenleisten]] |
| wissen, was das Add-on kann und was nicht | [[Was wird ausgelesen]] |
| wissen, welche Automationen es gibt und welche sinnvoll sind | [[Fertige Automationen]] |
| **eigene Automationen, Karten und Skripte bauen** | [[Entitäten und Automationen]] |
| alle Optionen des Add-ons nachschlagen | [[Add-on-Optionen]] |
| Werte per Telegram-Befehl abfragen, Shellys überwachen | [[Telegram-Befehle und Shelly]] |
| ein Problem lösen | [[Fehlersuche]] |

## In 5 Minuten zum ersten Alarm

1. In GHL Connect die **GHL-API** einschalten (*System → GHL API*, „Nur lesen“).
2. In Home Assistant **Mosquitto broker** installieren und MQTT einrichten.
3. Repository hinzufügen, **Aquarium-Wächter** installieren, ProfiLux (Name + IP) eintragen, starten.
4. Dashboard **Aquarium** → Einstellungsseite → **Alarm aufs Handy** → eigenes Handy einschalten.
5. **„Test-Alarm senden“** drücken. 📱

Ausführlich: [[Installation]].

> **Kein offizielles Produkt von GHL.** Unabhängiges Open-Source-Projekt. Ausgänge
> werden nur gelesen, niemals geschaltet. Nutzung auf eigene Gefahr – das Add-on ist
> eine zusätzliche Überwachung und **kein Ersatz** für Schutzeinrichtungen am Becken.
