** Um VE-Bus Komponenten anzusteuern, benötigt man den VE-Bus Adapter MK3, dieser hat jedoch einen USB Anschluss. Da der USB Teil nur aus einen Uart besteht, ist dieser auf VE Direct Pinout umbaubar. **

* Gehäuse mit einem kleinem Schlitzschraubendreher vorsichtig aufhebeln..
* Platine heraus nehmen.
* Heißkleber entfernen und USB Kabel ablöten
* IC U8 ADuM1201 auslöten
* JST 2mm 4 poliges Kabel wie folgt anlöten, Achtung Farben können varieren.
* Pin 1 U8 - Pin 4 JST Power + (gelb)
* Pin 2 U8 - Pin 3 JST TX data out Victron (weiß)
* Pin 3 U8 - Pin 2 JST RX data in Victron (rot)
* Pin 4 U8 - Pin 1 JST GND (schwarz)
* Zugentlastung mit Kabelbinder durch die 2 Platinen Löcher herstellen.
* Gehäuse wieder zusammen bauen
* Die galvanische Trennung erfolgt wie bei den VE Direct Geräten auf der WomoLin Platine
* Es ist natürlich das MK2/3 Protokoll zu benutzen.