# Ronda B — Microservicio `vet` (Strangler Fig)

Extracción del contexto acotado `vet` del monolito PetClinic como microservicio
independiente, con API Gateway al frente y base de datos propia.

Todo corre sobre **Spring Boot 4.0.3** (monolito y microservicio en la misma versión,
para que la comparación de rendimiento sea justa).

## Arquitectura

```
                     cliente / JMeter
                   http://localhost:8080
                            │
                   ┌────────▼─────────┐
                   │  gateway (nginx) │  :8080  ← único puerto publicado
                   └───┬──────────┬───┘
             /vets*    │          │   /**
                       │          │
        ┌──────────────▼──┐   ┌───▼──────────────┐
        │   vet-service   │   │   modernizado    │
        │  Boot 4.0.3     │   │  Boot 4.0.3      │
        │  N réplicas     │   │  1 instancia     │
        │  :8090 interno  │   │  :8080 interno   │
        └────────┬────────┘   └────────┬─────────┘
                 │                     │
        ┌────────▼────────┐   ┌────────▼──────────────┐
        │  postgres-vet   │   │ postgres-modernizado  │
        │  vetdb          │   │ petclinic             │
        └─────────────────┘   └───────────────────────┘
```

## Arranque

```bash
cd spring-petclinic
git checkout ronda-b-strangler
docker compose -f docker-compose.ronda-b.yml up -d --build
```

La primera construcción descarga las dependencias Maven dentro de la imagen (unos
minutos). Las siguientes reutilizan la caché de BuildKit y tardan segundos.

Estado de los servicios:

```bash
docker compose -f docker-compose.ronda-b.yml ps
```

Los cinco servicios deben quedar `healthy`. El gateway espera a que el monolito y el
vet-service estén sanos antes de arrancar (`depends_on.condition: service_healthy`).

## Escalado horizontal

```bash
docker compose -f docker-compose.ronda-b.yml up -d --scale vet-service=3
```

Para comprobar que el gateway reparte entre las réplicas, cada una lleva la cuenta de
las peticiones que atendió:

```bash
for i in $(seq 1 60); do curl -s -o /dev/null http://localhost:8080/vets.html; done

for c in 1 2 3; do
  echo -n "réplica $c: "
  docker exec spring-petclinic-vet-service-$c curl -s \
    "http://127.0.0.1:8090/actuator/metrics/http.server.requests?tag=uri:/vets.html" \
    | python3 -c "import json,sys;d=json.load(sys.stdin);print(int([m for m in d['measurements'] if m['statistic']=='COUNT'][0]['value']))"
done
```

Resultado medido en la verificación: **18 / 24 / 21** de 63 peticiones — el tráfico se
reparte entre las tres.

> El máximo probado es 4 réplicas. Por encima hay que subir `max_connections` de
> `postgres-vet` en el compose: cada réplica abre su propio pool de 100 conexiones.

## Verificación

```bash
curl -is http://localhost:8080/vets.html      # 200, lista de veterinarios (página 1: 5)
curl -is "http://localhost:8080/vets.html?page=2"  # 200, Sharon Jenkins
curl -is http://localhost:8080/vets           # 200, JSON con los 6 veterinarios
curl -is http://localhost:8080/owners/find    # 200, sigue en el monolito
curl -is http://localhost:8080/gateway/health # 200, {"status":"UP"}
```

Que el desvío realmente ocurrió se comprueba preguntándole al monolito directamente
desde dentro de la red Docker — debe responder 404:

```bash
docker exec spring-petclinic-gateway-1 wget -qS -O /dev/null http://modernizado:8080/vets.html
# HTTP/1.1 404
```

Tests del microservicio:

```bash
cd vet-service && ./mvnw test    # 3 tests, 0 fallos
```

## Prueba de carga

El host y el puerto no cambian respecto a la Ronda A (`localhost:8080`), así que el
`.jmx` existente sirve tal cual contra `/vets.html`.

Para una comparación honesta conviene medir tres configuraciones:

1. `vet-service` con 1 réplica — aísla el costo del salto extra por el gateway.
2. `vet-service` con 3 réplicas — mide la ganancia real del escalado horizontal.
3. El monolito modernizado de la Ronda A — línea base.

La línea base de la Ronda A se reproduce desde esta misma rama levantando el
`docker-compose.yml` original: el controlador de vets sólo se desactiva cuando está
activo el perfil `strangler`, que sólo se activa en el compose de la Ronda B.

## Parar

```bash
docker compose -f docker-compose.ronda-b.yml down -v
```

## Estructura añadida en esta rama

| Ruta | Qué es |
|---|---|
| `vet-service/` | Microservicio extraído (proyecto Maven independiente) |
| `gateway/nginx.conf` | Configuración del API Gateway |
| `docker-compose.ronda-b.yml` | Stack completo de 5 servicios |
| `Dockerfile.modernizado` | Imagen del monolito |
| `DECISIONS.md` | Decisiones de diseño y su justificación |
| `src/.../vet/VetController.java` | Única modificación al monolito: `@Profile("!strangler")` |
