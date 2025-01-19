# Eureka Server

Der Eureka Server dient als Service-Registry in Microservice-Architekturen. Er ermöglicht es Microservices, sich selbst zu registrieren und ihre Verfügbarkeit zu melden. Andere Microservices können den Eureka Server abfragen, um die Adressen der verfügbaren Dienste zu erhalten. Dies erleichtert die dynamische Skalierung und Ausfallsicherheit der Microservices.

# Card Service

Der Card Service verwaltet die Karten im Spiel, einschliesslich ihrer Eigenschaften und Verfügbarkeit. Er stellt APIs bereit, um Karten abzurufen, zu mischen und zufällig auszuwählen. Dies ermöglicht eine zentrale Verwaltung und Konsistenz der Kartendaten.

# Player Service

Der Player Service verwaltet die Spielerinformationen und Authentifizierung. Er ermöglicht die Registrierung, Anmeldung und Verwaltung der Spielerprofile. Ausserdem generiert er zufällige Spielernamen für das Frontend.

# Game Service

Der Game Service verwaltet die Spielinstanzen und deren Status. Er ermöglicht das Erstellen, Starten und Beenden von Spielen sowie die Verwaltung der Spieler innerhalb eines Spiels. Zudem koordiniert er die Spielabläufe und kommuniziert mit anderen Diensten wie dem Card Service.

Viele Funktionen des Game Services kann man nur via Websocket Kommunikation aufrufen.