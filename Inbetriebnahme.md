Es gibt zwei Möglichkeiten das Projekt in Betrieb zu nehmen.

# Docker Compose

1. Projekt clonen
2. Terminal Öffnen
3. `docker compose up -d`
4. Weiteres Terminal öffnen
5. `cd frontend`
6. `npm install`
7. `npm run dev`
8. `http://localhost:5173/` im Browser öffnen

Die Frontend Instanz im Docker Compose ruft die API auf via api-aces.geeler.dev, daher failed CORS. So muss man noch manuell eine Development Instanz starten.

# Hosted

Ich habe das Spiel auf meinem Server zu Hause gehostet.

[https://api-aces.geeler.dev](https://api-aces.geeler.dev/)