# Allgemeines

# Einbaudisplay Gui Entwurf
Vorgabe, geeignet für 5" Displaygröße und Auflösung 640x480

![Gui Entwurf MyGui](https://github.com/muccc/Womo_LIN/blob/master/Doc/pics/womolin_display_mygui.jpg)

Erster Entwurf der PC Gui als Vorlage für die Womo Gui. 
Es gibt eine Kopf und Fusszeile, eine Steuerunzg für die Displays. (Anz. 1 usw.)

***

Status ist immer farblich weiss/schwarz, schwarz/weiss, rot/weiss, gelb/blau usw.
Alles graue ist durch den Benutzer anklickbar. 

***

Status kann sein An, Aus, Aktiv, Inaktiv, Warning, Alarm, Normal

***

Das ganze (sowohl Layout als auch die Widgets) wird später per XML konfiguriert und ist damit individuell einstellbar.

***

Wie zu sehen ist, gibt es bei dem Layout vier Displays. Diese werden über Anz. 1 bis 4 ausgewählt. Jedes Display ist individuel konfiguriert. So kann z.B. Licht auf ein Display gelegt werden, Alle Steuerungen auf ein Display oder alle Anzeigen auf ein Display usw.


***

Ach, ich sehe gerade, dass ich das aktive Display nicht eingefärbt habe. Anz. 1 müsste weiss mit schwarzer Schrift sein, weil es aktiv ist.