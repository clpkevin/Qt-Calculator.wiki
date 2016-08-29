Welcome to the Qt-Calculator wiki!

Aufgabenstellung
Die Aufgabe bestand darin einen Taschenrechner zu programmieren mit grafischer Benutzer Oberfläche ähnlich dem vorgefertigten Taschenrechner auf diversen Betriebssystemen. 
Die Mindestanforderungen waren die 4 Grundrechenarten, sowie Modulo (%, Teilen mit Rest) und die Möglichkeit mit Potenzen zu arbeiten. 

Umsetzung/Realisierung 
Zu Beginn haben wir Recherchiert, haben uns Taschenrechner und ihre Funktionen angeschaut und anhand dessen eigene Ideen entwickelt.  
Alle Mindestanforderungen konnten ausgearbeitet werden. Die Rechenoperationen „ +,- und * “ konnten problemlos Implementiert werden, bei „ / “ hatten wir die Division durch „0“ zu beachten. Für den Fall das bei Modulo keine ganzen Zahlen verwendet werden haben wir das Kaufmännische runden eingearbeitet.  Zum Potenzieren haben wir uns die Funktion pow() Aus „math.h“ geholt.
Über die Mindestanforderungen hinaus haben wir noch das „Wurzel ziehen“ Implementiert (ähnlich dem Potenzieren).  Des Weiteren haben wir das Programm so bedienerfreundlich wie möglich gemacht.
Damit der Taschenrechner leicht verstanden werden kann haben wir „tooltips“ über die erklärungsbedürftigen  Button eingefügt; so erhält man beispielsweise über dem Modulo-Button den Hinweis „Teilen mit Rest“. Um die Arbeit mit unserem Taschenrechner noch weiter zu erleichtern haben wir „Mnemonics “ Implementiert; dadurch kann der Anwender schnellstmöglich mit der Tastatur den Taschenrechner bedienen. 

Fazit
Schon bei unseren Recherchen stellten wir fest wie sehr auf die Anwender Freundlichkeit zu achten ist. Im weiteren Verlauf des Projektes bemerkten wir das eine rein funktionale Software zu erstellen „relativ“ simpel ist, diese allerdings leicht bedienbar zu machen, Fehler abzufangen und die Software ergonomisch zu gestalten ist sehr aufwendig und Zeitintensiv.
Das Projekt hat uns ebenso aufgezeigt welche Vorteile das objektorientiere Arbeiten bietet.
Es war leichter den Überblick zu behalten, die Fehlersuche ging ebenfalls schneller da aufgrund Datenkapslung und in sich abgeschlossener Methoden die Position des Fehlers schnell auszumachen war.
