Alles, was der Wächter liest und einstellt, sind **ganz normale Entitäten in Home
Assistant**. Damit kann man eigene Automationen, Dashboard-Karten, Skripte und
Sprachansagen bauen. Diese Seite listet alle Bausteine.

## So sind die Entitäts-IDs aufgebaut

```
<typ>.<gerät>_<teil>[_<zusatz>]
```

- **`<gerät>`** – aus dem Namen in der Add-on-Konfiguration: `Riff` → `riff`,
  `Quarantäne` → `quarantaene` (oder fest per Option `id`).
- **`<teil>`** – der Steckplatz, **gezählt ab 0** (wie in der GHL-API):

| Teil | ID | im Namen / in GHL Connect |
|---|---|---|
| Steckdose | `switch_0` … `switch_63` | Steckdose 1 … 64 (bzw. `2.3` mit Leisten) |
| Sensor | `sensor_0` … `sensor_31` | Sensor 1 … 32 |
| Zusatzwert eines Sensors | `sensor_3_1`, `sensor_3_2` | z. B. Salinität und Dichte eines Leitwert-Sensors |
| Niveau | `level_0` … | Niveau 1 … |
| Durchfluss | `flow_0` … | Durchfluss 1 … |
| Dosierer | `doser_0` … | Dosierer 1 … |
| Licht | `light_0` … | Licht 1 … |
| KH-Director | `kh` (Wert), `kh_age` (Alter der Messung) | |
| ION-Director | `ion_0` … `ion_4` | |

> **Achtung, eins verschoben:** `switch_4` ist *Steckdose 5*. Der Name in HA zeigt immer
> die Nummer wie in GHL Connect, die ID den Index ab 0.

Die IDs hängen am **Steckplatz**, nicht am Namen: Wer in GHL Connect umbenennt, behält
Entität, Verlauf und Einstellungen.

## Messwerte und Zustände

| Entität | Inhalt |
|---|---|
| `binary_sensor.riff_switch_N_state` | Steckdose an/aus |
| `sensor.riff_switch_N_current` | Strom in A (nur Leisten mit Strommessung) |
| `sensor.riff_sensor_N` | Messwert (Einheit je nach Sensor-Art) |
| `sensor.riff_sensor_N_soll` | Sollwert laut ProfiLux |
| `sensor.riff_sensor_N_1`, `_2` | Zusatzwerte, z. B. Salinität (PSU), Dichte |
| `sensor.riff_level_N` | Niveau 0/1 |
| `sensor.riff_flow_N` | Durchfluss |
| `sensor.riff_doser_N` | Füllstand in mL |
| `sensor.riff_doser_N_pct` | Füllstand in % (Behältergröße aus dem ProfiLux) |
| `sensor.riff_light_N` | Helligkeit in % |
| `sensor.riff_kh`, `sensor.riff_kh_soll` | KH-Wert und Sollwert |
| `sensor.riff_kh_last` | Zeitpunkt der letzten KH-Messung (Zeitstempel) |
| `sensor.riff_ion_N` | ION-Director-Werte |
| `binary_sensor.riff_verbindung` | ProfiLux erreichbar |

## Störungen

| Entität | an, wenn … | Attribute |
|---|---|---|
| `binary_sensor.riff_<teil>_stoerung` | dieses Teil gerade außerhalb seiner Regel ist (sofort, **ohne** Verzögerung) | `detail` (Text), `ueberwacht` (true/false), `regel` (Satz „So wird überwacht“), `bezeichnung` |
| `binary_sensor.riff_sammelstoerung` | bei diesem ProfiLux eine Störung **gemeldet** ist (nach Verzögerung, wie die Telegram-/Push-Meldung) | `anzahl`, `stoerungen` (Liste), `text` |
| `binary_sensor.aquarium_waechter_sammelstoerung` | dasselbe über **alle** ProfiLux | `anzahl`, `stoerungen`, `text` |

Faustregel: Für Alarme die **Sammelstörung** nehmen – sie berücksichtigt Verzögerung
und „Alarm aus“. Die Einzel-Störungen eignen sich für Anzeigen (z. B. rote Kachel).

## Einstellungen – auch per Automation änderbar

Jede Einstellung der Einstellungsseite ist eine Entität. Man kann sie also auch per
Automation oder Skript setzen (z. B. nachts andere Grenzen).

| Entität | Einstellung |
|---|---|
| `switch.riff_<teil>_abfragen` | Auslesen an/aus |
| `switch.riff_<teil>_ueberwachen` | Alarm an/aus |
| `number.riff_<teil>_min` | Alarm, wenn unter … (Steckdose: Strom in A, Dosierer: mL) |
| `number.riff_<teil>_max` | Alarm, wenn über … (KH-Alter: Stunden) |
| `number.riff_<teil>_verzoegerung` | Alarm erst nach … (Sekunden) |
| `select.riff_level_N_alarm` | Niveau: Alarm bei 0 oder 1 |
| `select.riff_sensor_N_art` | Sensor-Art (Temperatur, pH, Leitwert …) |
| `switch.riff_bereich_<bereich>` | ganzer Bereich: `steckdosen`, `sensoren`, `niveau`, `durchfluss`, `dosierer`, `kh_director`, `ion_director`, `licht` |
| `select.riff_leiste_N` | Steckdosenleiste N (Produkt) |
| `switch.aquarium_waechter_push_<handy>` | Push an dieses Handy |

## Knöpfe

| Entität | Wirkung |
|---|---|
| `switch.aquarium_waechter_wartung` | Wartung an/aus (Attribute `bis` = „14:30“, `bis_iso`) |
| `number.aquarium_waechter_wartung_dauer` | Dauer der Wartung in Minuten |
| `button.aquarium_waechter_telegram_test` | Test-Alarm über alle Wege (Telegram + HA-App) |
| `button.aquarium_waechter_neu_einlesen` | Inventar und Handys sofort neu einlesen |
| `button.aquarium_waechter_dashboard_neu` | Dashboard neu erzeugen |

---

## Beispiele

### Lampe rot und Sprachansage bei jeder Störung

```yaml
automation:
  - alias: Aquarium-Störung → Lampe rot + Ansage
    triggers:
      - trigger: state
        entity_id: binary_sensor.aquarium_waechter_sammelstoerung
        to: "on"
    actions:
      - action: light.turn_on
        target: { entity_id: light.wohnzimmer }
        data: { color_name: red }
      - action: tts.speak
        target: { entity_id: tts.home_assistant_cloud }
        data:
          media_player_entity_id: media_player.kueche
          message: >-
            Achtung Aquarium:
            {{ state_attr('binary_sensor.aquarium_waechter_sammelstoerung', 'text') }}
```

### Nachts andere Temperaturgrenzen

```yaml
automation:
  - alias: Aquarium – Nachtgrenzen
    triggers:
      - trigger: time
        at: "22:00:00"
    actions:
      - action: number.set_value
        target: { entity_id: number.riff_sensor_0_min }
        data: { value: 23.5 }
  - alias: Aquarium – Taggrenzen
    triggers:
      - trigger: time
        at: "08:00:00"
    actions:
      - action: number.set_value
        target: { entity_id: number.riff_sensor_0_min }
        data: { value: 24.5 }
```

### Wartung automatisch beim Wasserwechsel

Die eingebaute [Wartung](Dashboard-und-Einstellungen#wartung--alarme-pausieren) lässt sich
auch per Automation starten – z. B. über einen Zigbee-Taster am Becken:

```yaml
automation:
  - alias: Aquarium – Taster startet Wartung
    triggers:
      - trigger: state
        entity_id: event.taster_aquarium        # anpassen
    actions:
      - action: number.set_value
        target: { entity_id: number.aquarium_waechter_wartung_dauer }
        data: { value: 45 }
      - action: switch.turn_on
        target: { entity_id: switch.aquarium_waechter_wartung }
```

Nur **eine** Pumpe stumm schalten, alles andere weiter überwachen:

```yaml
script:
  aquarium_rueckfoerderpumpe_stumm:
    alias: Aquarium – Rückförderpumpe 30 min nicht überwachen
    sequence:
      - action: switch.turn_off
        target: { entity_id: switch.riff_switch_4_ueberwachen }
      - delay: "00:30:00"
      - action: switch.turn_on
        target: { entity_id: switch.riff_switch_4_ueberwachen }
```

### Dosierer bald leer – auf die Einkaufsliste

```yaml
automation:
  - alias: Aquarium – Calcium auf die Einkaufsliste
    triggers:
      - trigger: numeric_state
        entity_id: sensor.riff_doser_1_pct
        below: 15
    actions:
      - action: todo.add_item
        target: { entity_id: todo.einkaufsliste }
        data: { item: "Calcium-Lösung fürs Aquarium" }
```

### Strom der Rückförderpumpe als Grafik

```yaml
type: history-graph
title: Rückförderpumpe – Strom
hours_to_show: 48
entities:
  - entity: sensor.riff_switch_4_current
```

### Kachel, die bei Störung rot wird

```yaml
type: tile
entity: binary_sensor.riff_sammelstoerung
name: Aquarium
color: red
```

### Eigene Template-Sensoren

Zeit seit der letzten KH-Messung in Stunden:

```yaml
template:
  - sensor:
      - name: KH-Messung vor
        unit_of_measurement: h
        state: >-
          {{ ((now() - states('sensor.riff_kh_last') | as_datetime).total_seconds() / 3600) | round(1) }}
```

> Tipp: Die genauen IDs der eigenen Anlage findet man unter *Einstellungen → Geräte &
> Dienste → MQTT → Gerät „Riff“* oder in den Entwicklerwerkzeugen → Zustände, Filter `riff_`.
