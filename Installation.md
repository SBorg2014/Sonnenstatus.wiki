Es muss zuerst ein JavaScript mit dem Inhalt von _Sonnenstatus.js_ angelegt werden. Name und/oder Ordner sind frei wählbar. Im Skript kann man noch den Speicherort der Datenpunkte ändern (_Achtung: dann stimmen alle Datenpunkte im Widget nicht mehr und **müssen** geändert werden!_) und wann die tägliche Berechnung stattfinden soll. Danach das Skript starten (im Log erscheinen beim allerersten Start nun eine bis mehrere Warnings).

Nun kann man das Widget (_Widget.txt_) in der gewünschten View anlegen bzw. importieren.

In den **Eigenschaften** muss nun nur noch unter **CSS** folgendes eingetragen werden:

`.img-hor {
  transform: rotateY(180deg);
  /* Rotate 180 degrees along the y-axis */
}
`

Da für die Tageslängendifferenz Werte vom Vortag benötigt werden, wird die Anzeige erst nach 24h - 48h, je nach Zeitpunkt des ersten Starts und gesetztem Berechnungszeitpunktes, korrekt angezeigt.

Die beiden von mir benutzten Icons findet man unter https://icon-icons.com/de/symbol/Tag-Nacht-Mond-Sonne/88836
 
Einfach als PNG herunterladen und mit dem Dateimanager bspw. unter **/vis.0/Wettericons/** (dann stimmt auch der Pfad und am Widget ist keinerlei Änderung nötig) wieder hochladen (es sind keine Änderungen an den Icons nötig).