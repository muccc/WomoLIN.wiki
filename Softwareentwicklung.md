# Einleitung
Auf dieser Seite beschreiben wir Euch die Software und die Entwicklungsumgebung.

Die Software wird unter Linux kompiliert. Dafür haben wir eine entsprechende Entwicklungsumgebung vorgesehen, die mit Hilfe von Docker leicht verwendet werden kann.
 
Selbstverständlich kann jeder Entwickler seine bevorzugte Entwicklungsumgebung (Windows, Mac, Linux, Eclipse, QT etc.) verwenden. 

Nur für die Intergration der Sourcen, muss die Software den Buildprozess im Docker erfolgreich bestehen.

# Docker Kompiler Umgebung / Versionen (Stand Dezember 2019)
Die Versionen des Kompilers, cmake etc. sind im Dockerfile_gcc festgelegt und werden immer auf den neusten Stand hochgezogen.
* cmake 3.16.1
* g++-9
* C++20

Die Kompilierung erfolgt mit Hilfe von CMake. Dort sind auch die entsprechenden Kompilereinstellungen zu finden.

# Erster Schritt: Vorstellung Git Repository und Softwarestruktur (Stand Dezember 2019)
Hier zeigen wir Euch den ersten Schritt, das Clonen des Repositories und was Ihr beachten müsst. 
Für das Clonen benötigt Ihr folgenden Download Link:

https://github.com/muccc/WomoLIN.git

Hier der Link auf die Videodokumentation:


# 