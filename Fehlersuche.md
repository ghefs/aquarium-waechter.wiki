Erste Anlaufstelle ist immer das **Protokoll**: *Einstellungen → Add-ons →
Aquarium-Wächter → Protokoll*. Nach dem Start steht dort je ProfiLux z. B.
`Inventar: 10 Steckdosen, 6 Sensoren, …`.

## „ProfiLux nicht erreichbar“ / keine Werte

- Ist der ProfiLux an und unter der eingetragenen IP erreichbar? Feste IP vergeben (DHCP-Reservierung).
- **GHL-API eingeschaltet?** In GHL Connect *System → GHL API*. **Nach jedem
  Firmware-Update ist sie wieder aus** (Protokoll zeigt dann `NACK -105`).
- Die GHL-API bedient **nur einen Client gleichzeitig**. Alte `tcp`-Sensoren,
  Node-RED-Flows oder ein zweites Add-on, die denselben ProfiLux abfragen, stören –
  sporadische Lesefehler sind die Folge.

## Steckdose zeigt immer 0 A

Die Leiste misst keinen Strom (z. B. **STDL4-4** am S-Anschluss). Unter
[[Steckdosenleisten]] die richtige Leiste wählen – dann gibt es dort nur die Anzeige
an/aus und keinen sinnlosen Strom-Alarm.

## Sensor zeigt falsche Einheit / „Unbekannt“

Die GHL-API verrät die Sensor-Art nicht, der Wächter schätzt sie aus dem Namen. Auf der
Einstellungsseite bei **Sensor-Art** die richtige wählen.

## Kein Alarm, obwohl der Wert daneben liegt

- Steht **„Alarm melden“** für dieses Teil auf an? Der Kasten **„So wird überwacht“** zeigt die aktuelle Regel; 🟢 = Alarm aktiv.
- **„Alarm erst nach (Dauer)“** abgewartet?
- Läuft gerade die **Wartung**? (Schalter oben in der Übersicht)
- Ist überhaupt ein Weg eingerichtet? (Push-Schalter oder `telegram_chat_id`) → Knopf **„Test-Alarm senden“**.

## Push an die HA-App kommt nicht an

- Auf der Einstellungsseite unter **„Alarm aufs Handy“** ist das Handy eingeschaltet?
- Neues Handy fehlt in der Liste → Knopf **„Geräte neu einlesen“**.
- In der HA-App: *Einstellungen → Companion App → Benachrichtigungen* → dortigen
  Test senden. Kommt der auch nicht an, liegt es an der App-Einrichtung.
- iPhone: *Einstellungen → Home Assistant → Mitteilungen* erlaubt, **Kritische Hinweise** an.

## Telegram kommt nicht mehr an

- Wurde die Gruppe zur **Supergruppe**? Dann hat sie eine neue ID (`-100…`) → in `telegram_chat_id` eintragen. Siehe [[Benachrichtigungen]].
- Token geändert? Der Wächter liest ihn aus der Telegram-Integration in HA.

## Dashboard ändert sich nicht mehr

Das Dashboard wurde von Hand geändert – dann überschreibt der Wächter es absichtlich
nicht mehr. Knopf **„Dashboard neu erzeugen“** stellt den Originalzustand her
(Handänderungen gehen verloren). Eigene Anpassungen besser in einem eigenen Dashboard.

## Teil fehlt in HA

- In GHL Connect einen **Namen** vergeben (unbenannte Teile werden standardmäßig nicht gelesen) → **„Geräte neu einlesen“**.
- Oder Option `unbenannte_abfragen: true`.
- Ist der **Bereich** auf der Einstellungsseite ausgeschaltet?

## Sensorfehler- oder KH-Leckalarm fehlt

Gibt es erst ab ProfiLux-Firmware **7.52**. Mit älterer Firmware funktioniert alles
andere. Siehe [[Was wird ausgelesen]].

## Immer noch ratlos?

[Issue auf GitHub öffnen](https://github.com/ghefs/aquarium-waechter/issues) – mit
Add-on-Version, ProfiLux-Firmware und dem Ausschnitt aus dem Protokoll
(IP-Adressen, Chat-IDs und Tokens vorher unkenntlich machen).
