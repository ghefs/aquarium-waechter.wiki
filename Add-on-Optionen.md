Einstellbar unter *Einstellungen → Add-ons → Aquarium-Wächter → Konfiguration*.
Optionale Felder erscheinen nach Klick auf **„Nicht verwendete optionale
Konfigurationsoptionen anzeigen“**; alles auf einmal geht über *⋮ → Als YAML bearbeiten*.

> Das meiste stellt man **bequemer in HA** auf der Einstellungsseite des Dashboards ein
> (Grenzwerte, Bereiche, Leisten, Handys). Die Add-on-Optionen sind die Grundeinrichtung.

## Allgemein

| Option | Standard | Bedeutung |
|---|---|---|
| `geraete` | – | Liste der ProfiLux (siehe unten) |
| `telegram_chat_id` | leer | Chat-ID(s) für Telegram, mehrere mit Komma. Leer = kein Telegram. Siehe [[Benachrichtigungen]] |
| `telegram_token` | leer | Bot-Token. Leer lassen, wenn die Telegram-Integration in HA eingerichtet ist |
| `app_push` | leer | Vorgabe für Push an die HA-App (`mobile_app_…`, mehrere mit Komma). Besser: Schalter in HA |
| `intervall` | `60` | Sekunden zwischen zwei Abfragen (20–3600) |
| `erinnerung` | `3600` | Erinnerung bei anhaltender Störung, Sekunden (0 = aus) |
| `nicht_erreichbar_nach` | `600` | Alarm „ProfiLux nicht erreichbar“ nach … Sekunden |
| `rescan` | `3600` | Inventar (Namen, neue Teile) neu einlesen alle … Sekunden |
| `dashboard` | `true` | Dashboard „Aquarium“ automatisch erzeugen |
| `start_meldung` | `false` | Meldung „Add-on gestartet“ bei jedem Start |
| `sprache` | `auto` | Sprache von Dashboard, Entitäten und Meldungen: `auto` (wie Home Assistant, nicht unterstützte Sprachen → Englisch), `de`, `en`, `fr`, `es`, `it` |
| `debug` | `false` | Ausführliches Protokoll |

## Je ProfiLux (`geraete`)

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `name` | ja | Anzeigename, Vorsatz in Meldungen („Riff · STÖRUNG …“) und Basis der Entitäts-IDs |
| `host` | ja | IP-Adresse des ProfiLux |
| `port` | | GHL-API-Port, Standard `10002` |
| `id` | | Feste Kennung für die Entitäts-IDs (statt aus dem Namen), nur `a-z 0-9 _` |
| `steckdosen`, `sensoren`, `niveau`, `durchfluss`, `dosierer`, `kh_director`, `ion_director`, `licht` | | Vorgabe, ob der Bereich gelesen wird (Standard: an). In HA unter **Bereiche** umschaltbar |
| `steckdosenleisten` | | Vorgabe der Leisten als Text, z. B. `"STDL=4 (ohne Strom), PAB=6"`. Besser: [[Steckdosenleisten]] in HA wählen |
| `unbenannte_abfragen` | | `true` = auch Teile ohne Namen in GHL Connect auslesen |

Beispiel:

```yaml
geraete:
  - name: Riff
    host: 192.168.1.50
  - name: Quarantäne
    host: 192.168.1.51
    kh_director: false
    dosierer: false
    licht: false
telegram_chat_id: "-1234567890"
intervall: 60
erinnerung: 3600
dashboard: true
```

## Externer MQTT-Broker

Nur nötig, wenn **nicht** das Mosquitto-Add-on benutzt wird:

| Option | Beispiel |
|---|---|
| `mqtt_host` | `192.168.1.10` |
| `mqtt_port` | `1883` |
| `mqtt_user` | `aquarium` |
| `mqtt_password` | `geheim` |

## Wo liegen die Einstellungen aus HA?

In `/addon_configs/<…>_aquarium_waechter/einstellungen.json` – sie sind im normalen
Home-Assistant-Backup enthalten und überleben Updates und Neustarts.
