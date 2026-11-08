Das Add-on erzeugt das Dashboard **Aquarium** mit zwei Seiten je ProfiLux:

| Seite | Inhalt |
|---|---|
| **Übersicht** | Verbindung, Sammelstörung, Wartung, aktuelle Störungen, Messwerte als Kacheln, Verlaufsdiagramme, Steckdosen je Leiste, Dosierbehälter, „So wird überwacht“ |
| **Einstellungen** (Regler-Symbol) | Kurz erklärt, Steckdosenleisten, Bereiche, je Teil Auslesen/Alarm/Grenzwerte, Wartung, Alarm aufs Handy, Knöpfe |

## Namen und Kürzel

Jeder Name beginnt mit einem Kürzel, damit man immer weiß, was gemeint ist:

| Kürzel | Bedeutung |
|---|---|
| `Steckdose 5 · Heizer` | Steckdose 5 (ohne Leisten-Angabe einfach durchgezählt) |
| `Steckdose 2.3 · Heizer` | Leiste 2, Dose 3 (wenn [Steckdosenleisten](Steckdosenleisten) gewählt sind) |
| `Temperatur · Becken`, `pH · Sonde 2`, `Salinität · Leitwert` | Sensor nach Art |
| `Niveau 1 · …`, `Durchfluss 1 · …`, `Dosierer 4 · Kalium`, `Licht 1 · Weiß` | Art und Nummer wie in GHL Connect |
| `KH-Director · …`, `ION-Director · …` | Messgeräte |

Die Zahlen entsprechen der Zählung in GHL Connect (ab 1).

## Überwachung einstellen

Auf der Einstellungsseite des Dashboards steht über jedem Block der Kasten **„So wird
überwacht“** – je Teil ein Satz, der die aktuelle Regel zusammenfasst, z. B.:

> Alarm, wenn die Steckdose AN ist, aber weniger als 0,25 A fließen (Gerät läuft
> nicht), wenn das länger als 2 min anhält.

Darunter die Einstellungen:

| Einstellung | Bedeutung |
|---|---|
| **Auslesen** | Wert wird gelesen und in HA angezeigt (aus = Teil verschwindet aus HA) |
| **Alarm melden** | Nur wenn an, wird gemeldet (Push an die HA-App und/oder Telegram) |
| **Alarm, wenn AN und Strom unter** | Steckdosen: Pumpe steht → Strom fällt. Wert etwas unter dem normalen Strom wählen |
| **Alarm, wenn Strom über (0 = aus)** | Steckdosen: z. B. blockierte Pumpe |
| **Alarm, wenn Wert unter / über** | Messwerte: zulässiger Bereich |
| **Nachfüllen melden unter** | Dosierer, in ml |
| **Alarm, wenn keine Messung seit** | KH-Director (Standard: an, 7 h – er misst typischerweise alle 4–5 h) |
| **Alarm, wenn Sensor meldet** | Niveau: 0 oder 1 |
| **Alarm erst nach (Dauer)** | So lange muss die Störung anstehen – kurze Ausreißer lösen nichts aus |
| **Sensor-Art (für Einheit)** | Temperatur, pH, Leitwert … – bestimmt Einheit und Zusatzwerte (Salinität, Dichte) |

Auf der Übersichtsseite listet **„So wird überwacht“** alle überwachten Punkte mit
Regel und aktuellem Zustand. Die Einstellungen speichert das Add-on selbst; sie
überleben Neustarts und Updates.

## Dosierbehälter neu belegt / Steckdose umgesteckt

Entitäten hängen am **Steckplatz** (Dosierer 4, Steckdose 7 …), nicht am Namen. Wird
in GHL Connect ein Name geändert, z. B. Dosierer 4 „Kalium“ → „Magnesium“:

- Name in HA ändert sich mit, Entitäts-ID, Verlauf und Dashboard bleiben
- Die Einstellungen (z. B. „Nachfüllen melden unter 500 ml“) bleiben – das Add-on **meldet die
  Änderung** („Belegung geändert: Dosierer 4: Kalium → Magnesium – Überwachung
  bleibt an, bitte prüfen“)
- Eine laufende Störung zu diesem Steckplatz wird zurückgesetzt

Nachfüllen eines Behälters braucht nichts weiter: Steigt der Füllstand über die
Grenze, kommt „Wieder OK“.

## Dashboard

Das Add-on legt ein **eigenes** Dashboard „Aquarium“ an und pflegt es (neue
Steckdosen, umbenannte Teile …). Andere Dashboards fasst es nie an.

Wird das Dashboard **von Hand geändert**, erkennt das Add-on das und überschreibt es
nicht mehr. Wer es anpassen möchte, kopiert es am besten (*⋮ → Bearbeiten → ⋮ →
Raw-Konfiguration*) in ein eigenes Dashboard. Der Knopf **„Dashboard neu erzeugen“**
stellt den Originalzustand wieder her (Handänderungen gehen dann verloren).
Mit `dashboard: false` ist die Automatik ganz aus.

## Bereiche ein- und ausschalten

Ganze Gruppen, die einen nicht interessieren (z. B. Licht), auf der Einstellungsseite unter **Bereiche** ausschalten – sie verschwinden aus HA, und die Abfragerunden werden schneller.

> ⏳ Nach dem Umschalten liest das Add-on den ProfiLux neu ein. Das kann **1–3 Minuten** dauern
> (je nach Ausstattung) – erst danach ist das Dashboard aktuell. Seite dann einmal neu laden.

Details zu den drei Ebenen (Bereich, unbenannte Teile, einzelnes Teil): [[Was wird ausgelesen]].

## Wartung – Alarme pausieren

Wer am Becken arbeitet (Pumpe reinigen, Sonde kalibrieren, Wasserwechsel), will keine
Alarme bekommen. Dafür gibt es den Schalter **„Wartung“** – oben in der Übersicht und
auf der Einstellungsseite:

1. Bei Bedarf **„Wartung – Dauer“** einstellen (Standard 30 min, 5–480 min).
2. **Wartung** einschalten → Meldung „Wartung: Alarme pausiert bis 14:30“.
3. Fertig – nach Ablauf schaltet sie sich **von selbst** ab („Wartung beendet“). Wer
   früher fertig ist, schaltet sie einfach aus.

Während der Wartung kommen keine Störungs-, Erinnerungs- und „nicht erreichbar“-Meldungen.
**Steht eine Störung nach der Wartung noch an, wird sie sofort gemeldet** – z. B. wenn
man vergessen hat, die Pumpe wieder einzustecken. Das Add-on schaltet dabei am ProfiLux
nichts; die Futterpause/Wartung des ProfiLux selbst ist davon unabhängig.

In Telegram zeigt `/aq` eine laufende Wartung an.
