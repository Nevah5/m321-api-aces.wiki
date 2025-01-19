# Beschreibung

Meine Idee war es nicht ein Shop umzusetzen, und lieber etwas mit einem Mehrwert zu entwickeln. Meine Überlegung war es mehr Zeit in das Projekt zu investieren und die Motivation, inklusive den Spassfaktor nicht daran zu verlieren.

Ich habe zu Beginn meiner Ausbildung bereits ein Sammelkartenspiel mit PHP umgesetzt und mir kam dann die Idee eine zweite Version davon zu machen. Dann habe ich es mir aber noch ein wenig anders überlegt und machte ein Kartenspiel daraus, habe die Regeln mir selbst überlegt und fing dann an, die Springboot Services zu erstellen.

# Architekturskizze

![Diagram](https://github.com/Nevah5/m321-api-aces/blob/develop/resources/StructureDiagram.png)

Ich habe das API Gateway nur in der Production-Environment umgesetzt, da es mir dort am vertrautesten war. Ich habe auf meinem Server zu Hause [traefik](https://doc.traefik.io/traefik/) installiert und damit kann man ganz einfach Load-Balancing betreiben und weitere Konfigurationen vornehmen.

Falls ich noch mehr Zeit hätte, würde ich mich noch informieren, wie ich ein request limit implementieren würde.

## Traefik Konfiguration

```yaml
http:
  routers:
    api-aces-frontend-route:
      rule: "HostRegexp(`api-aces.geeler.dev`)"
      service: api-aces-frontend-service
      entryPoints:
        - websecure
      tls: {}
    api-aces-player-svc-route:
      rule: "HostRegexp(`api-aces.geeler.dev`) && PathPrefix(`/api/player`)"
      service: api-aces-player-svc-service
      entryPoints:
        - websecure
      tls: {}
    api-aces-game-svc-route:
      rule: "HostRegexp(`api-aces.geeler.dev`) && PathPrefix(`/api/game`)"
      service: api-aces-game-svc-service
      entryPoints:
        - websecure
      tls: {}
    api-aces-card-svc-route:
      rule: "HostRegexp(`api-aces.geeler.dev`) && PathPrefix(`/api/card`)"
      service: api-aces-card-svc-service
      entryPoints:
        - websecure
      tls: {}
  services:
    api-aces-frontend-service:
      loadBalancer:
        servers:
          - url: "http://10.17.0.8:8081"
    api-aces-player-svc-service:
      loadBalancer:
        servers:
          - url: "http://10.17.0.8:8084"
    api-aces-game-svc-service:
      loadBalancer:
        servers:
          - url: "http://10.17.0.8:8082"
    api-aces-card-svc-service:
      loadBalancer:
        servers:
          - url: "http://10.17.0.8:8083"
```

## Hosting

Die Services laufen alle über Docker, auch auf dem Server.