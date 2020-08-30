# Übersicht Steckverbinder
![Übersicht Steckverbinder](https://github.com/muccc/WomoLIN/blob/master/Doc/pics/controlboard_2.0_steckverbinder.jpg)

# Inbetriebnahme
Hier beschreiben wir die Inbetriebnahme des Controlboards (auch MainUnit genannt).

## Spannungsanschluss
Als erstes müsst Ihr das Board mit Spannung versorgen. Dies erfolgt über den Steckverbinder J300 auf dem Board. Auf dem Videokanal von WomoLIN könnte Ihr auch ein Video dazu sehen. Ein Unterschied zum Video besteht in der Stromaufnahme. Das Controlboard 2.0 verbraucht deutlich weniger Ruhestrom, als das erste Controlboard in dem Video.

**Betriebsspannungs LED (rot)**
Auf dem Board gibt es die LED D2, die direkt an die Spannung 3,3 Volt angeschlossen ist. Aus Stromersparungsgründen, ist die LED über eine Lötbrücke deaktiviert. Über die Lötbrücke JP1 kann die LED in Betrieb genommen werden. Wenn die Lötbrücke geschlossen wird, dann zeigt die LED eine gültige Betriebsspannung über die rote (die Farbe Rot ist an dieser Stelle NICHT als Fehler zu bewerten) LED an. 
![Power LED](https://github.com/muccc/WomoLIN/blob/master/Doc/pics/controlboad_v2.0_powerled.jpg)

## Control LED
Für die Software steht eine Control LED auf dem Board zur Verfügung. Die Funktion der Control LED ist Firmware und wird auch in der Firmware Beschreibung beschrieben.
![Control LED](https://github.com/muccc/WomoLIN/blob/master/Doc/pics/controlboad_v2.0_controlled.jpg)

# On Board Bi Relays
Auf dem Board befinden sich bereits 4 Bi Relays. D.h. die Ausgänge der Relais können direkt über die Verbindungsstecker J315 bis J318 verwendet werden.

**Was ist der Unterschied zwischen einem Bi Relay und einem normalen Relay?**
Ein Bi Relay hält seinen Zustand auch bei einem Spannungsausfall. Damit "überlebt" das Bi Relay auch eine Spannungsunterbrechung und einen Neustart des Controlboards ohne Probleme.
Ein "normales" Relay benötigt für das Schalten IMMER eine Spannung und ein Strom. Sobald die Stromversorgung abbricht, fällt das Relay in seinen Ursprung zurück. 

**Zustandsabfrage der Bi Relays**
Auf dem Controlboard befinden sich Bi Relays mit zwei Wechselkontakten. Für den Anwender steht ein Wechelkontakt zur Verfügung. Der zweite Wechselkontakt wird für das Rücklesen des Relay Zustandes verwendet. Damit ist immer sicher gestellt, dass das Auslesen des jeweiligen Relay Zustandes, dem **tatsächlichen Zustand** des Relays entpricht.
