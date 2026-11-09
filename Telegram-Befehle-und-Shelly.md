## Werte per Befehl abfragen

In der Gruppe einen Befehl schreiben oder antippen – der Bot antwortet mit den
aktuellen Werten aller ProfiLux:

| Befehl | Antwort |
|---|---|
| `/aq` | Störungen und die wichtigsten Messwerte, Zeitpunkt der letzten KH-Messung |
| `/aq_werte` | alle Messwerte mit Sollwert, Niveau |
| `/aq_steckdosen` | alle Steckdosen: an/aus und Strom |
| `/aq_dosierer` | Füllstände aller Dosierbehälter |
| `/aq_hilfe` | Befehlsliste |

Die Befehle haben das Kürzel `aq_` (mit Unterstrich, denn Telegram macht nur Befehle
ohne Leerzeichen antippbar). So bleiben Befehle wie `/status` oder `/hilfe` frei für
andere Automationen in Home Assistant.

Beispiel `/aq`:

```
ℹ️ Status – Aquarium
━━ Riff ━━
✅ Alles OK (9 Punkte überwacht)
• KH: 7.9 dKH
• pH: 8.2
• Salinität: 35.0 PSU
• Temperatur: 25.4 °C
• KH gemessen: 03.05. 09:12
```

Einrichten:

1. Blueprint importieren: *Einstellungen → Automationen → Blueprints → Blueprint
   importieren* →
   `https://github.com/ghefs/aquarium-waechter/blob/main/blueprints/automation/aquarium_waechter/telegram_befehle.yaml`
2. **Automation erstellen** → bei „Antworten an“ die Notify-Entität der Gruppe wählen
   (sie entsteht, wenn die Gruppe in der Telegram-Integration als erlaubter Chat
   hinzugefügt wird, z. B. `notify.aquarium_gruppe`).
3. Optional, damit die Befehle beim Tippen von `/` als Menü erscheinen: bei
   **@BotFather** → `/setcommands` → Bot wählen → senden:

   ```
   aq - Aquarium: Störungen und wichtigste Werte
   aq_werte - Aquarium: alle Messwerte mit Soll
   aq_steckdosen - Aquarium: Steckdosen und Strom
   aq_dosierer - Aquarium: Füllstände der Dosierer
   aq_hilfe - Aquarium: Befehlsliste
   ```

Der Bot antwortet nur in Chats, die in der Telegram-Integration erlaubt sind.
Die Befehle laufen über Home Assistant – die Alarme dagegen kommen direkt vom Add-on.

## Shelly-Steckdosen

**Ab Version 4.4.0 einfacher:** Einstellungsseite → **Steckdosen aus Home Assistant** →
Steckdose einschalten. Sie steht dann im Dashboard und wird wie eine ProfiLux-Steckdose
überwacht – siehe [[Dashboard und Einstellungen|Dashboard-und-Einstellungen#steckdosen-aus-home-assistant-shelly-plug-s-]].

Der Blueprint bleibt für Sonderfälle (eigenes Benachrichtigungsziel je Gerät): Geräte an
Shelly-Steckdosen (Plug S, Plus Plug, Pro …) überwacht dann Home Assistant selbst – mit dem Blueprint
`blueprints/automation/aquarium_waechter/shelly_geraet_ueberwachen.yaml`
(Leistung zu gering/zu hoch, Shelly offline). Je Gerät eine Automation anlegen und
wählen, welcher Leistungssensor, welche Grenzen und welches Benachrichtigungsziel.
Wer keine Shellys hat, ignoriert ihn einfach.

Import: Knopf in [Schritt 6](Installation#schritt-6--optional-telegram-befehle-und-shelly) oder
*Einstellungen → Automationen → Blueprints → Blueprint importieren* →
`https://github.com/ghefs/aquarium-waechter/blob/main/blueprints/automation/aquarium_waechter/shelly_geraet_ueberwachen.yaml`
