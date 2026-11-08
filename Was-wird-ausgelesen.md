Der Wächter fragt beim Start ab, was der ProfiLux hat, und legt nur das an.
Alles mit **Lesezugriff** – der Wächter schaltet nie etwas.

| Bereich | Was in HA erscheint | Alarm möglich | Lücken / Hinweise |
|---|---|---|---|
| Steckdosen (bis 64) | an/aus, Strom in A | Strom zu niedrig (Gerät läuft nicht) / zu hoch | Schalten geht nicht (API nur lesend). Leisten ohne Strommessung (STDL4-4) melden immer 0 A → Leiste auswählen, dann kein Strom-Alarm |
| Sensoren (bis 32) | Messwert, Sollwert; Leitwert zusätzlich Salinität und Dichte | unter Minimum / über Maximum; Sensorfehler laut ProfiLux¹ | Die Sensor-**Art** liefert die API nicht – sie wird geschätzt und ist in HA wählbar |
| Niveausensoren (bis 16) | Zustand 0/1 | bei 0 oder bei 1 | Welcher Wert „Alarm“ bedeutet, mit dem Schwimmer ausprobieren |
| Durchfluss (bis 4) | Durchfluss | unter/über Grenze | Einheit liefert die API nicht |
| Dosierer (bis 32) | Füllstand in ml und % | „Nachfüllen“ unter X ml (1× täglich) | Dosiermengen/-zeiten nicht |
| KH-Director | KH-Wert, Sollwert, Zeit der letzten Messung | keine Messung seit X h; Leck- und Messbereichsalarm¹ | |
| ION-Director | 5 Messwerte mit Sollwert | unter/über Grenze | Ohne Testgerät entwickelt – Namen der Werte (Ca, Mg …) liefert die API nicht |
| Licht (bis 32 Kanäle) | aktuelle Helligkeit in % | – (ändert sich über den Tag) | Tageskurven, Lichtszenen nicht. Kanäle ohne Lichtkurve werden nicht angelegt¹ |
| **Nicht verfügbar** | Steckdosenleisten-Zuordnung (PAB-Geräte), Timer-Schaltzeiten, Pumpen-/Strömungsmodi, Futterpause/Wartung des ProfiLux (Zustand), die Alarmliste des ProfiLux, Firmware/Uhrzeit bei älterer Firmware | | Gibt die GHL-API nicht her |

¹ Erst ab ProfiLux-Firmware **7.52** (dann liefert die API Statusbits und Lichtkurven).
Mit älterer Firmware fehlen nur diese Zusätze, alles andere geht.

Feinsteuerung auf drei Ebenen:

| Ebene | Wo | Beispiel |
|---|---|---|
| Ganzer Bereich | Dashboard → Einstellungsseite → **Bereiche** (Standard: alle an; Vorgabe auch per Add-on-Konfiguration `steckdosen`, `sensoren`, `niveau`, `durchfluss`, `dosierer`, `kh_director`, `ion_director`, `licht`) | Licht interessiert nicht → „Licht (Helligkeit)“ aus |
| Unbenannte mitnehmen | Add-on-Konfiguration `unbenannte_abfragen: true` | Steckdosen sind in GHL Connect nicht benannt |
| Einzelnes Teil | Einstellungsseite: Schalter **„Auslesen“** | Ungenutzten Dosierer ausblenden |

Standardmäßig wird ausgelesen, was in GHL Connect **einen Namen hat**; leere Plätze
am Ende (z. B. Steckdose 11–64) werden gar nicht erst angelegt. Weniger auslesen =
schnellere Runden (jeder Wert kostet ca. 0,4 s). Mit dem Knopf **„Geräte neu
einlesen“** wird das Inventar sofort neu gelesen (sonst stündlich) – z. B. nach
Umbenennen in GHL Connect.

Wie man einzelne Teile ein- und ausschaltet: [[Dashboard und Einstellungen]].
