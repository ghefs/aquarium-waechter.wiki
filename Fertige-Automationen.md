Welche Automationen gibt es, was tun sie – und welche sollte man anlegen?

## Im Add-on eingebaut (keine Automation nötig)

Diese Meldungen schickt der Wächter **selbst** – dafür muss man in HA nichts anlegen:

| Meldung | Wann |
|---|---|
| 🚨 **STÖRUNG** | Ein überwachtes Teil verletzt seine Regel länger als „Alarm erst nach (Dauer)“ |
| 🚨 **Noch immer** | Erinnerung, solange die Störung anhält (Standard stündlich, Option `erinnerung`) |
| ✅ **Wieder OK** | Störung vorbei |
| ℹ️ **Nachfüllen** | Dosierbehälter unter der Warngrenze (1× täglich) |
| 🚨 **ProfiLux nicht erreichbar** | 10 min keine Antwort (Option `nicht_erreichbar_nach`) |
| ℹ️ **Belegung geändert** | Steckdose/Dosierer in GHL Connect umbenannt – Grenzwerte prüfen |
| ℹ️ **Wartung** / ✅ **Wartung beendet** | Wartungsmodus ein- bzw. ausgeschaltet (Alarme pausiert) |

Wohin: Push an die HA-App und/oder Telegram, siehe [[Benachrichtigungen]].

## Blueprints aus diesem Projekt (optional)

| Blueprint | Wozu | Import |
|---|---|---|
| **Aquarium-Wächter: Telegram-Befehle** | Antwortet in Telegram auf `/aq`, `/aq_werte`, `/aq_steckdosen`, `/aq_dosierer`, `/aq_hilfe` mit den aktuellen Werten. Nur Abfrage, schaltet nichts. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fghefs%2Faquarium-waechter%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Faquarium_waechter%2Ftelegram_befehle.yaml) |
| **Aquarium: Gerät an Shelly-Steckdose überwachen** | Für Geräte, die *nicht* am ProfiLux hängen: Shelly an, aber zu wenig Leistung (Pumpe steht, Heizer defekt) oder Shelly offline → Alarm, mit Erinnerung und „Wieder OK“. Je Gerät eine Automation. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fghefs%2Faquarium-waechter%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Faquarium_waechter%2Fshelly_geraet_ueberwachen.yaml) |

Details und Einrichtung: [[Telegram-Befehle und Shelly]].

> **Tipp:** Beim Anlegen einer Automation aus einem Blueprint unten bei **Beschreibung**
> notieren, was sie tut („Rückförderpumpe am Shelly Technik, Alarm unter 20 W“) – in
> der Automationsliste sieht man das später auf einen Blick.

## Empfohlen: Sicherheitsnetz „Überwachung blind“

Der Wächter meldet selbst, wenn der ProfiLux nicht antwortet. Was er **nicht** melden
kann: dass er selbst gestoppt oder abgestürzt ist. Dafür diese Automation in HA – sie
greift, wenn 10 Minuten keine Daten kommen, egal warum:

```yaml
automation:
  - id: aquarium_ueberwachung_blind
    alias: "Aquarium: Überwachung blind"
    description: >-
      Sicherheitsnetz für den Wächter: Kommen 10 Minuten keine ProfiLux-Daten
      (ProfiLux weg ODER Add-on gestoppt/abgestürzt), dringende Meldung.
    mode: single
    triggers:
      - trigger: state
        entity_id: binary_sensor.riff_verbindung     # anpassen
        to: ["off", "unavailable"]
        for: "00:10:00"
    actions:
      - action: notify.mobile_app_mein_handy          # anpassen
        data:
          title: "🚨 Aquarium-Überwachung blind"
          message: >-
            {% if is_state('binary_sensor.riff_verbindung', 'unavailable') %}
            Das Add-on liefert seit 10 Minuten nichts mehr (gestoppt/abgestürzt?).
            {% else %}
            Der ProfiLux antwortet seit 10 Minuten nicht (Netzwerk? GHL-API nach Firmware-Update aus?).
            {% endif %}
          data:
            push: { sound: { name: default, critical: 1, volume: 1.0 } }
            priority: high
            ttl: 0
            channel: alarm_stream
```

Zusätzlich sinnvoll: beim Add-on **„Watchdog“** einschalten – dann startet HA es nach
einem Absturz selbst neu.

## Weitere Ideen

Lampe rot, Sprachansage, Nachtgrenzen, Wartungsmodus, Einkaufsliste:
[[Entitäten und Automationen]] → Beispiele.
