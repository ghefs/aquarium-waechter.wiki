# Installation

# Voraussetzungen

1. **GHL-API am ProfiLux einschalten** – in GHL Connect unter *System → GHL API*
   („Nur lesen“ genügt). Achtung: Nach jedem Firmware-Update ist sie wieder aus.
2. Feste IP-Adresse für jeden ProfiLux (DHCP-Reservierung im Router).
3. **MQTT** in Home Assistant (siehe unten).
4. Für die Alarme: die **Home-Assistant-App** auf dem Handy und/oder ein Telegram-Bot.

> Die GHL-API (TCP-Port 10002) bedient **nur einen Client gleichzeitig**. Alte
> `tcp`-Sensoren, Node-RED-Flows o. ä., die denselben ProfiLux abfragen, müssen weg –
> sonst gibt es sporadische Lesefehler.

# MQTT einrichten – wozu und wie

Das Add-on schickt seine Werte über **MQTT** an Home Assistant. MQTT ist ein
kleiner „Briefkasten“ innerhalb von Home Assistant: Das Add-on legt dort Werte ab,
Home Assistant holt sie heraus und legt daraus automatisch Geräte und Entitäten an
(„MQTT Discovery“). Umgekehrt landen Einstellungen, die man in HA ändert (z. B.
„Temperatur Minimum“), über denselben Weg beim Add-on.

**Einrichtung – einmalig, ca. 2 Minuten:**

1. *Einstellungen → Add-ons → Add-on-Store* → **Mosquitto broker** installieren
   und starten (Haken bei „Beim Booten starten“).
2. *Einstellungen → Geräte & Dienste*: Home Assistant meldet „MQTT gefunden“ →
   **Konfigurieren** → **Absenden**. Fertig.

Benutzername und Passwort muss man **nicht** eintragen: Das Add-on bekommt den
Zugang automatisch vom Supervisor. Ein bereits vorhandener Mosquitto (z. B. für
Zigbee2MQTT) wird einfach mitbenutzt.

Nur wer einen **externen** Broker verwenden will (kein Mosquitto-Add-on), trägt ihn
in HA unter *Einstellungen → Add-ons → Aquarium-Wächter → Konfiguration* ein.
Die Felder erscheinen nach Klick auf **„Nicht verwendete optionale
Konfigurationsoptionen anzeigen“**:

| Feld | Beispiel |
|---|---|
| Externer MQTT-Broker (Host) | `192.168.1.10` |
| Externer MQTT-Broker (Port) | `1883` |
| Externer MQTT-Broker (Benutzer) | `aquarium` |
| Externer MQTT-Broker (Passwort) | `geheim` |

Alternativ im selben Reiter über *⋮ → Als YAML bearbeiten*:

```yaml
mqtt_host: 192.168.1.10
mqtt_port: 1883
mqtt_user: aquarium
mqtt_password: geheim
```

# Installation

> **Voraussetzung:** Home Assistant **OS** (oder „Supervised“) – nur dort gibt es
> Add-ons. Bei Home Assistant „Container“ oder „Core“ fehlt der Add-on-Store.
> Prüfen: *Einstellungen → System → Info* → „Installationsart“.

## Schritt 0 – Backup erstellen

Vor der Installation (und vor größeren Updates) eine Sicherung von Home Assistant
anlegen: *Einstellungen → System → Backups → **Backup erstellen*** (vollständiges
Backup). Damit lässt sich der vorherige Zustand jederzeit wiederherstellen.

Das Add-on legt eigene Geräte, Entitäten und ein Dashboard an, ändert aber keine
bestehende Konfiguration. Trotzdem gilt: erst sichern, dann installieren.

## Schritt 1 – Repository hinzufügen

Knopf drücken (öffnet das eigene Home Assistant) und bestätigen:

[![Repository zu Home Assistant hinzufügen](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fghefs%2Faquarium-waechter)

<details><summary>Ohne Knopf (von Hand)</summary>

*Einstellungen → Add-ons → Add-on-Store* → oben rechts **⋮ → Repositories** →
`https://github.com/ghefs/aquarium-waechter` eintragen → **Hinzufügen** → Schließen.
Danach die Seite neu laden (⋮ → Nach Updates suchen).
</details>

## Schritt 2 – Add-on installieren

Im Add-on-Store erscheint der Abschnitt **Aquarium-Wächter** → Add-on anklicken →
**Installieren**. Das fertige Add-on wird von GitHub geladen, das dauert meist
weniger als eine Minute.

## Schritt 3 – MQTT

Falls noch nicht vorhanden: **Mosquitto broker** installieren und MQTT einrichten –
siehe [MQTT einrichten](#mqtt-einrichten--wozu-und-wie). Ohne MQTT startet das Add-on nicht.

## Schritt 4 – ProfiLux eintragen

Im Add-on den Reiter **Konfiguration** öffnen → oben rechts **⋮ → Als YAML
bearbeiten** → Inhalt ersetzen, Namen und IP-Adressen anpassen → **Speichern**:

```yaml
geraete:
  - name: Riff
    host: 192.168.1.50
  - name: Quarantäne
    host: 192.168.1.51
    kh_director: false
    dosierer: false
telegram_chat_id: ""
intervall: 60
dashboard: true
```

Ein ProfiLux genügt natürlich auch. Wohin die Alarme gehen, kommt später (Abschnitte
[Push an die HA-App](Benachrichtigungen) und [Telegram](Benachrichtigungen#telegram)) –
ohne Angabe werden Meldungen nur ins Log geschrieben.

## Schritt 5 – Starten

Reiter **Info** → **Starten** (am besten auch „Beim Booten starten“ und „Watchdog“
anhaken). Im Reiter **Protokoll** steht nach ca. 1 Minute je Gerät z. B.
`Inventar: 10 Steckdosen, 6 Sensoren, …`.

Danach gibt es:
- je ProfiLux ein Gerät unter *Einstellungen → Geräte & Dienste → MQTT*
- in der Seitenleiste das Dashboard **Aquarium** mit Übersicht und Einstellungsseite

Jetzt auf der Einstellungsseite festlegen, was überwacht wird
(siehe [Überwachung einstellen](Dashboard-und-Einstellungen#überwachung-einstellen)).

## Schritt 6 – optional: Telegram-Befehle und Shelly

[![Blueprint Telegram-Befehle importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fghefs%2Faquarium-waechter%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Faquarium_waechter%2Ftelegram_befehle.yaml)
&nbsp;Telegram-Befehle (`/aq`, `/aq_werte` …) – siehe [Werte per Befehl abfragen](Telegram-Befehle-und-Shelly)

[![Blueprint Shelly importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fghefs%2Faquarium-waechter%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Faquarium_waechter%2Fshelly_geraet_ueberwachen.yaml)
&nbsp;Geräte an Shelly-Steckdosen überwachen – siehe [Shelly](Telegram-Befehle-und-Shelly#shelly-steckdosen)

## Updates

Neue Versionen erscheinen in Home Assistant wie bei jedem Add-on unter
*Einstellungen* (Update-Hinweis) → **Aktualisieren**. Einstellungen bleiben erhalten.
Beim Aktualisieren den Haken „Backup erstellen“ gesetzt lassen.
Was sich geändert hat, steht im [Änderungsprotokoll](https://github.com/ghefs/aquarium-waechter/blob/main/aquarium_waechter/CHANGELOG.md)
(in HA beim Add-on im Reiter „Änderungsprotokoll“).

## Deinstallieren

Add-on deinstallieren. Die Entitäten verschwinden nicht automatisch: unter
*Einstellungen → Geräte & Dienste → MQTT* die ProfiLux-Geräte löschen und das
Dashboard **Aquarium** entfernen.

Weiter: [[Benachrichtigungen]] einrichten, dann [[Steckdosenleisten]] wählen und die [[Überwachung einstellen|Dashboard und Einstellungen]].
