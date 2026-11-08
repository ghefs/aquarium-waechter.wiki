Zwei Wege, beliebig kombinierbar:

| | Push an die HA-App | Telegram |
|---|---|---|
| Einrichtung | 1 Schalter | Bot, Token, Chat-ID |
| Klingelt bei Stummschaltung / „Nicht stören“ | **ja** (kritische Benachrichtigung) | nein |
| Kommt, wenn HA hängt | nein | **ja** (direkt vom Add-on) |
| Mehrere Leute | je Handy ein Schalter | Gruppe |

Wer ganz sicher gehen will, nutzt beides.

## Push an die Home-Assistant-App

Am einfachsten: Alarme direkt aufs Handy über die **Home-Assistant-App**
(iPhone/Android) – ohne Bot, ohne Token.

1. HA-App auf dem Handy installieren und anmelden (dabei Benachrichtigungen erlauben).
2. Im Dashboard auf der **Einstellungsseite** unter **„Alarm aufs Handy“** das eigene
   Handy einschalten („Push an iphone von max“). Das Add-on findet alle Handys mit
   HA-App selbst; ein neu eingerichtetes Handy erscheint nach „Geräte neu einlesen“.
3. Mit dem Knopf **„Test-Alarm senden“** prüfen.

Optional lässt sich die Vorgabe auch in der Add-on-Konfiguration setzen
(`app_push: mobile_app_iphone_von_max`, mehrere mit Komma) – die Schalter in HA
haben aber Vorrang.

| Meldung | So kommt sie |
|---|---|
| Störung, Erinnerung, ProfiLux nicht erreichbar | **kritisch** – klingelt auch bei Stumm-Schalter / „Nicht stören“ |
| Wieder OK | normal |
| Nachfüllen, Belegung geändert, Wartung | leise |

**iPhone:** Kritische Hinweise einmal erlauben – *Einstellungen → Home Assistant →
Mitteilungen → Kritische Hinweise*.
**Android:** Der Alarm kommt über den Kanal „alarm_stream“ (klingt wie ein Wecker); in den
App-Benachrichtigungen ggf. „Nicht stören ignorieren“ erlauben.

Hinweis: Die Push-Meldung geht über Home Assistant (und die Cloud-Dienste von Apple bzw.
Google). Hängt HA selbst, kommt sie nicht – Telegram schickt das Add-on dagegen direkt.

## Telegram

Meldungen gehen an eine **Gruppe** (praktisch, wenn mehrere Leute Bescheid wissen
sollen) oder an **einzelne Personen** – oder an beides, mehrere IDs mit Komma:
`-1234567890, 987654321`.

1. In Telegram **@BotFather** öffnen, `/newbot` senden, Namen vergeben → **Token**
   notieren (sieht aus wie `123456:ABC-…`, geheim halten).
2. Den Bot anschreiben:
   - **Gruppe:** Bot in die Gruppe einladen und dort eine beliebige Nachricht schreiben.
   - **Einzelchat:** den Bot suchen, **Start** drücken und eine Nachricht schreiben
     (ein Bot darf niemanden von sich aus anschreiben).
3. **Chat-ID herausfinden:** im Browser
   `https://api.telegram.org/bot<TOKEN>/getUpdates` öffnen (`<TOKEN>` ersetzen) und
   nach `"chat":{"id":` suchen – die Zahl dahinter ist die Chat-ID.
   Erscheint nur `"result":[]`, noch einmal eine Nachricht schreiben und neu laden.
   *(Das klappt nur, solange die Telegram-Integration in HA noch nicht läuft – sie
   holt die Nachrichten sonst vorher ab. Dann vorübergehend deaktivieren.)*

   | Chat-ID | bedeutet |
   |---|---|
   | `987654321` (positiv) | Einzelchat mit einer Person |
   | `-1234567890` | Gruppe |
   | `-100…` | Supergruppe / Kanal |

   Wird eine Gruppe später zur Supergruppe (passiert automatisch, z. B. beim Vergeben
   von Admin-Rechten), ändert sich die ID – dann kommt der Test-Alarm in Telegram nicht mehr an
   und die neue ID muss eingetragen werden.
4. In HA die Integration **Telegram bot** einrichten (Token, „Polling“) und die
   Chat-ID als erlaubten Chat hinzufügen.
5. Chat-ID in der Add-on-Konfiguration bei `telegram_chat_id` eintragen.

Den Token liest das Add-on aus der Telegram-Integration – er muss nur dort gepflegt
werden. Ohne Integration: Token unter `telegram_token` eintragen.
Testen mit dem Knopf **„Test-Alarm senden“**.

Meldungen beginnen mit dem Gerätenamen, z. B. `🚨 Riff · STÖRUNG: Steckdose 2.1 · Rückförderpumpe`.

### Welche Meldungen kommen?

| Meldung | Wann | Ton |
|---|---|---|
| `🚨 Riff · STÖRUNG: Steckdose 2.1 · Rückförderpumpe` | Störung steht länger als die eingestellte Verzögerung an | ja |
| `🚨 Riff · Noch immer: …` | Erinnerung, solange die Störung anhält (Standard stündlich) | ja |
| `✅ Riff · Wieder OK: …` | Störung ist vorbei | ja |
| `ℹ️ Riff · Nachfüllen: Calcium` | Dosierbehälter unter der Warngrenze (Erinnerung täglich) | leise |
| `🚨 Riff · ProfiLux nicht erreichbar` | 10 min keine Antwort (einstellbar) | ja |
| `ℹ️ Riff · Belegung geändert` | Steckdose/Dosierer in GHL Connect umbenannt | leise |
| `ℹ️ Wartung` / `✅ Wartung beendet` | Wartungsmodus ein- bzw. ausgeschaltet | leise / ja |

Eigene Reaktionen auf Störungen (Lampe, Sirene, Ansage): [[Entitäten und Automationen]] → Sammelstörung.
