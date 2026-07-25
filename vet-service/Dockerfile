# Microservicio vet - Ronda B
# Build multi-etapa con cache de ~/.m2 en BuildKit: la primera construccion baja las
# dependencias, las siguientes reutilizan la cache y tardan segundos.
FROM eclipse-temurin:17-jdk AS build
WORKDIR /src
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN --mount=type=cache,target=/root/.m2 chmod +x mvnw && ./mvnw -B dependency:go-offline
COPY src/ src/
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B package -DskipTests

FROM eclipse-temurin:17-jre
# curl es la forma fiable de hacer el healthcheck: la shell por defecto de la imagen
# es dash, que no soporta el /dev/tcp de bash.
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=build /src/target/vet-service-*.jar app.jar
EXPOSE 8090
HEALTHCHECK --interval=5s --timeout=3s --start-period=60s --retries=24 \
  CMD curl -fsS http://localhost:8090/actuator/health | grep -q '"status":"UP"'
ENTRYPOINT ["java", "-jar", "app.jar"]
