# Steckdosenleisten

Die GHL-API verrät nicht, welche Steckdose auf welcher Leiste sitzt – sie zählt die
Steckdosen einfach über alle Leisten durch. Deshalb wählt man die Leisten einmal aus:
Dashboard → Einstellungsseite → **Steckdosenleisten** → **Leiste 1**, **Leiste 2** …

| Auswahl | Dosen | Strommessung |
|---|---|---|
| STDL4-4 (am S-Anschluss des ProfiLux) | 4 | nein |
| Powerbar 6E-PAB | 6 | ja |
| Powerbar 6D-PAB | 6 | ja |
| Powerbar 5.1-PAB | 5 | ja |
| Powerhub 6D-PAB | 6 Kanäle | ja |
| Andere – 2/4/8 Dosen ohne bzw. 6 Dosen mit Strommessung | | |

**Leiste 1** bekommt die ersten Steckdosen, **Leiste 2** die nächsten usw. – in der
Reihenfolge der Steckdosennummern in GHL Connect (meist zuerst die STDL-Leisten am
S-Anschluss, dann die PAB-Leisten). Darunter zeigt das Dashboard das Ergebnis, z. B.

> Steckdose 1–4: STDL4-4 (ohne Strommessung) · Steckdose 5–10: Powerbar 6E-PAB

Danach heißen die Steckdosen `Steckdose 2.1 · Strömungspumpe` (Leiste 2, Dose 1), im
Dashboard hat jede Leiste einen eigenen Block, und Leisten **ohne Strommessung**
bekommen keinen (sinnlosen) Strom-Alarm – dort gibt es nur die Anzeige an/aus.

Für viele Geräte auf einmal geht es auch als Vorgabe in der Add-on-Konfiguration
(Text, Anzahl Dosen je Leiste): `steckdosenleisten: "STDL=4 (ohne Strom), PAB=6"`.
