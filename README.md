## unterstützen
*Ich entwickle die Dashcam in meiner Freizeit. Zusätzlich zur Arbeitszeit am Projekt trage ich alle Kosten selbst, um z.B. verschiedene Sensoren und Komponenten zu testen, viele Gehäusevarianten zu drucken, Schäden zu ersetzen,.... Wenn ihr mich und das Projekt unterstützen wollt, freue ich mich über eine kleine "Spende" über den folgenden Link.*

[paypal.me/OpenBikeDashcam](paypal.me/OpenBikeDashcam)

<sub>*Hinweis: Es handelt sich bei Zahlungen über den angegebenen Link um eine freiwillige finanzielle Zuwendung ohne Gegenleistung. Der Code und jegliche Bauanleitungen können unter Berücksichtigung der u.s. Lizenz kostenfrei heruntergeladen und verwendet werden. "Spende" steht daher in Anführungszeichen, weil ich kein Verein bin und es sich daher nicht um eine Spende im rechtlichen Sinne handelt.*</sub>

# update 05.12.2026: neue Funktionen und aktuelle Änderungen der kommenden Version:
- privacy zones: Definitionen von Zonen, in denen die GPS Koordinaten nicht gesichert werden. Definition über Koordinaten und Radius.
- Wechsel vom Radarsensor auf einen TF-Luna Lidar. Dadurch entfällt auch die aufwändige Einrichtung des Radarmoduls (Herstellerkonto erstellen, per Software am PC die Firmware flashen)
  
# update 16.10.2026: volle Kompatibilität zum Open Bike Sensor (Dashcamversion 2)
- im OBS-Modus wird per Taste 3 der Überholvorgang bestätigt. Die Sicherung eines Videosegmentes wird nicht über den Abstandswert ausgelöst, sondern nur über einen Tastendruck getriggert.
  (Normaler Modus: speichern wenn Abstand zu gering ODER Taster1/2/3 gedrückt wurden)
- export einer CSV Datei im Open Bike Sensor Format

# update 09.08.2026: Version 2 kommt bald!
 <img src="/images/Beispielvideo.gif" alt="open Bike Dashcam Beispielvideo" width="600">
eine neue Version steht kurz vor der Veröffentlichung. Hier die haupt-features: 

- Wechsel vom Pi 5 auf den Raspberry Pi Zero2!
- eingebautes GPS (unabhängig von Smartphone)
- live Abstand wird per universellem bluetooth heart rate value gestreamt (kein Einwählen in einen hotspot mehr notwendig)
- weitere live Infos über eigenen bluetooth Service
  (gewähltes Fahrrad, überholabstand, Geschwindigkeit, status der 3 user Taster,
  GPS fix, GPS Satellitenanzahl, freier Speicher auf microSD Karte)
- 3 User Taster zur eigenen Verwendung (jeder Taster speichert aktuelles Videosegment. Der Status wird mit getrackt)
- Gehäuse mit quick-release Mechanismus
- Sicherheit: auch seitlich deutlich sichtbares Rücklicht
- Power-Button zum sauberen Herunterfahren inkl. Power LED
- leichter Zugang zur sd Karte
- usb-c Anschluss, um während der Fahrt die Reichweite zu erhöhen
- LED Anzeige zum Akkustand

 <img src="images/Features - 1 - seite.png" alt="Dashcam - Features - Seite" width="600">
 <img src="/images/Features - 2 - oben vorne.png" alt="Dashcam - Features - oben" width="600">
 <img src="/images/Features - 3 - hinten.png" alt="Dashcam - Features - usb-c Anschluss, range extender" width="600">
 <img src="/images/Features - 3 - quick release.gif" alt="Dashcam - Features - quick release" width="600">
 


# 
----- Das ist die erste, veröffentlichte Version der Dashcam. Sie enthält noch Bugs und Verbesserungsmöglichkeiten, die demnächst bearbeitet werden ---------  
# Kurzbeschreibung
<img src="/images/OpenBikeDashcam.jpg" alt="Dashcam" width="800">
 
Die hier hoch geladene Dashcam ist als klassische Dashcam und speziell für Fahrräder konzipiert. Als Hardware wird ein Raspberry Pi 5 (CM5) verwendet. Darüber hinaus ist es aber auch eine Entwicklungsbasis für eure eigenen Projekte/Forschungsprojekte. Die Hardware kann selbst aufgebaut und angepasst werden. Die Daten können exportiert und analysiert werden. Alles, auch der Code ist offen zugänglich und kann für die eigenen Projekte verändert werden. Erweiterung durch Taster, Sensoren, etc. ist alles möglich. 

Das Projekt besteht aus einer Dashcam fürs Fahrrad, die Videos des rückwärtigen und seitlichen Verkehrs aufnimmt. Zusätzlich wird mit einem Abstandssensor der Überholabstand der vorbeifahrenden Autos ermittelt und im Video angezeigt. Über das Smartphone Display kann der letzte Überholabstand live überprüft werden. Folgende Funktionen sind bereits integriert: 

- Videoaufnahme in Sequenzen von einstellbarer Länge (z.B. 30Sekunden)
- Speicherung auf USB Stick nur, wenn während der Aufnahmezeit eines Segmentes der Sicherheitsabstand von 1,5m unterschritten wurde. sonst wird das Segment auch aus dem Zwischenspeicher gelöscht.  
- Einstellungen von zulässigem Abstand, Lenkerbreite, Länge der Videosequenzen, Versatz des Sensors von der Fahrradmitte ist über txt Dateien auf dem USB stick oder über die WebApp mögich
- Sollten auf dem USB Stick weniger als 100mb Speicherplatz verbleiben, wird das letzte Video gelöscht (Status LED zeigt das durch blau farbe an)
- Zu jedem Video wird eine CSV Datei mit GPS Daten, Zeit und Abstand gespeichert.

Dafür, was mit den Videos passiert, ist der Nutzer selbst verantwortlich und hat selbst für die Einhaltung rechtlicher Vorgaben während der Nutzung der Dashcam Sorge zu tragen.

# Ausblick: Plan für Funktionen, die in Zukunft bearbeitet werden  
- ich arbeite aktuell an einem Gehäuse mit Schnellwechseladapter für die Sattelstange.
- Upgrade auf richtiges UPS (Energieversorgung) statt einer Power bank. 
- weitere Fahrradcomputer-Funktionen in der WebApp (Max-Geschwindigkeit, Durchschnittsgeschwindigkeit, Fahrzeit, Fahrstecke in km. Alles seit dem letzten Programmstart und seit Inbetriebnahme der Dashcam)

# Lizenz
Software: GNU GENERAL PUBLIC LICENSE Version 3, 29 June 2007  
Hardware: CERN Open Hardware Licence Version 2 - Strongly Reciprocal

