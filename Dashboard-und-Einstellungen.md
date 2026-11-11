Das Add-on erzeugt das Dashboard **Aquarium** mit zwei Seiten je ProfiLux:

| Seite | Inhalt |
|---|---|
| **Übersicht** | Verbindung, Sammelstörung, Wartung, aktuelle Störungen, Messwerte als Kacheln, Verlaufsdiagramme, Steckdosen je Leiste, Dosierbehälter, „So wird überwacht“ |
| **Einstellungen** (Regler-Symbol) | Kurz erklärt, Steckdosenleisten, Bereiche, je Teil Auslesen/Alarm/Grenzwerte, Wartung, Alarm aufs Handy, Knöpfe |

![Übersicht](https://raw.githubusercontent.com/ghefs/aquarium-waechter/main/images/dashboard.png)

![Dosierbehälter und „So wird überwacht“](https://raw.githubusercontent.com/ghefs/aquarium-waechter/main/images/dosierer.png)

![Einstellungsseite](https://raw.githubusercontent.com/ghefs/aquarium-waechter/main/images/einstellungen.png)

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

Auf der Einstellungsseite hat jeder Block (Leiste, Messwerte, Dosierer …) eine Karte mit den
Einstellungen und darunter den Kasten **„So wird überwacht“** – je Teil ein Satz, der die
aktuelle Regel zusammenfasst, z. B.:

> Alarm, wenn die Steckdose AN ist, aber weniger als 0,25 A fließen (Gerät läuft
> nicht), wenn das länger als 2 min anhält.

Die Einstellungen (im Dashboard kurz beschriftet, in HA mit ausführlichem Namen):

| Im Dashboard | Bedeutung |
|---|---|
| **Name des Teils** (👁-Schalter) | Auslesen: Wert wird gelesen und in HA angezeigt (aus = Teil verschwindet aus HA) |
| **Alarm melden** | Nur wenn an, wird gemeldet (Push an die HA-App und/oder Telegram) |
| **Min. Strom (wenn an)** | Steckdosen: Pumpe steht → Strom fällt. Wert etwas unter dem normalen Strom wählen |
| **Max. Strom (0 = aus)** | Steckdosen: z. B. blockierte Pumpe |
| **Minimum / Maximum** | Messwerte: zulässiger Bereich |
| **Nachfüllen unter** | Dosierer, in ml |
| **… oder Vorrat unter** | Dosierer, in Tagen (siehe unten) |
| **Keine Messung seit** | KH-Director (Standard: an, 7 h – er misst typischerweise alle 4–5 h) |
| **Alarm bei** | Niveau: 0 oder 1 |
| **Erst nach (Dauer)** | So lange muss die Störung anstehen – kurze Ausreißer lösen nichts aus |
| **Sensor-Art** | Temperatur, pH, Leitwert … – bestimmt Einheit und Zusatzwerte (Salinität, Dichte) |

Leisten **ohne Strommessung** und Licht sind nur Anzeige – dort steht je Teil nur der Schalter zum Auslesen.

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

## Dosierbehälter: „reicht noch … Tage“

Das Add-on rechnet je Behälter den **Verbrauch pro Tag** aus und daraus, **wie lange der
Vorrat noch reicht**. „Nachfüllen“ kommt, wenn weniger als *Nachfüllen unter* (ml) im
Behälter ist **oder** der Vorrat nur noch für weniger als *… oder Vorrat unter* (Tage,
Standard 3, 0 = aus) reicht.

- Ohne Dosierprotokoll (Firmware unter 7.52) wird der Verbrauch aus dem Füllstandsverlauf
  berechnet – die ersten Werte kommen nach etwa **einem Tag**. Nachfüllen wird erkannt.
- Ab Firmware 7.52 liest das Add-on das **Dosierprotokoll** des ProfiLux: letzte Dosierung
  (Zeit und ml) und Verbrauch der letzten 7 Tage – genauer und auch für Behälter ohne
  eingetragene Größe.
- Dafür muss im ProfiLux die **Behältergröße** eingetragen sein (sonst gibt es keinen Füllstand).

Neue Entitäten je Dosierer: `…_verbrauch` (ml/Tag), `…_tage` (reicht noch), ab 7.52
`…_letzte` (Zeitpunkt) und `…_dosiert` (ml).

## Gesamtleistung und Energie

Je ProfiLux gibt es `sensor.<gerät>_gesamt_leistung` (W) und `sensor.<gerät>_gesamt_energie`
(kWh). Die Energie lässt sich unter *Einstellungen → Dashboards → Energie → Einzelne Geräte*
ins **Energie-Dashboard** von Home Assistant aufnehmen.

Es ist eine **Näherung**: Die Leisten liefern nur den Strom (A), nicht Spannung und
Leistungsfaktor. Gerechnet wird Summe der Ströme × **Netzspannung** (Einstellungsseite →
Steckdosenleisten, Standard 230 V, in Nordamerika 120 V) plus die Watt der übernommenen
Steckdosen aus Home Assistant. Steckdosen **ohne Strommessung** (z. B. STDL4-4) zählen nicht mit.

## Wochenbericht

Einmal pro Woche gegen 18 Uhr kommt eine Zusammenfassung über die gleichen Wege wie die
Alarme (leise): **Mittel, Minimum und Maximum** jedes Messwerts (aus der Statistik von Home
Assistant), Verbrauch und Vorrat der Dosierbehälter und die **Störungen der Woche**.
Wochentag oder „Aus“: Einstellungsseite → **Wochenbericht**. Ausprobieren: Knopf
**„Wochenbericht jetzt senden“**.

## Steckdosen aus Home Assistant (Shelly Plug S …)

Eine weitere Pumpe, externes Licht oder ein Kühler hängt nicht am ProfiLux, sondern an einer
**Shelly Plug S** oder einer anderen Steckdose mit **Leistungsmessung** in Home Assistant?

1. Einstellungsseite → **Steckdosen aus Home Assistant** → Steckdose einschalten
   (mehrere ProfiLux: auswählen, zu welchem Aquarium sie gehört).
2. Sie erscheint in der Übersicht (Zustand und Leistung) und auf der Einstellungsseite unter
   **Steckdosen aus HA – Alarm**: *Alarm melden*, *Min. Leistung (wenn an)* in W,
   *Max. Leistung*, *Erst nach (Dauer)*.

Alarm kommt, wenn die Steckdose AN ist, aber zu wenig (oder zu viel) Leistung zieht – und
wenn sie in Home Assistant **nicht erreichbar** ist. Wartung und Sammelstörung gelten auch
hier. Das Add-on **schaltet die Steckdose nicht**.

Gefunden werden Geräte mit Schalter und passendem Leistungssensor (z. B. `switch.pumpe` +
`sensor.pumpe_leistung`). Neue Steckdose eingerichtet? → **„Geräte neu einlesen“**.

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
