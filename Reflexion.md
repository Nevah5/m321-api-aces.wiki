# Arbeitsjournal

Ich habe ungefähr 100 Stunden an diesem Projekt über einen Monat verteilt daran gearbeitet. Leider habe ich vergessen, ein Journal zu führen, jedoch kenne ich noch meine grössten Probleme und Hürden.

## Probleme

### Websocket

Websockets mit Springboot zu implementieren ist nicht gerade einfach gewesen, vor allem, weil ich sehr wenig aktuelle Informationen im Internet gefunden habe. Ich musste viel mit GitHub Copilot tüfteln, bis ich erstmals eine funktionierende Version hatte.

Ausserdem war mir zu Beginn nicht bewusst, wie genau Websockets im Hintergrund funktionieren. Dies hat sich nun geklärt.

### Kafka

Die Konfiguration und das Einsetzen von Kafka hat mir ebenfalls Mühe bereitet. Vor allem, bis ich verstanden habe, dass bei gleicher Consumer Gruppen die Messages load-balanced werden.

### Circuit Breaker

Die Implementation des Circuit Breakers war nicht allzu schwierig, jedoch dies für jeden Endpoint machen zu müssen war für mich keine Option. Es würde zu viel Zeit kosten und ausserdem müsste ich dann die Logik des abgefragten Services, nochmals schreiben und in dem Circuit breaker ersetzen.

# Abschluss

Da ich leider eine ganze Woche krank im Bett lag, konnte ich das Projekt nicht vollständig abschliessen. Es fehlt aktuell noch die ganze Spiel Logik und viele kleine Optimierungen die ich noch tätigen könnte. Ich habe ausserdem noch einige Punkte offen, die ich in den [Issues](/Nevah5/m321-api-aces/issues) dokumentiert habe.

Ausserdem hätte ich die Möglichkeit mit den Actuator Endpoints noch ein Monitoring zu implementieren, mit Grafana und Prometheus, aber ich denke, dies wäre ein wenig zu übertrieben gewesen, jedoch möglich.