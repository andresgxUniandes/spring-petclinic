# Decisiones de diseño — Ronda B (Strangler Fig)

## 1. nginx como API Gateway, no Spring Cloud Gateway

**Decisión.** El gateway es nginx 1.29, no Spring Cloud Gateway como planteaba el
enunciado original.

**Por qué.** El tren de Spring Cloud que empareja con Spring Boot 4.0.x (Oakwood) todavía
está en desarrollo; el tren GA vigente (2025.0 Northfields) apunta a Boot 3.5.x y es
explícitamente incompatible con Boot 4.0.1 en adelante. Las opciones eran usar un
milestone inestable, bajar el gateway a Boot 3.5, o usar un gateway que no dependa del
ecosistema Spring.

Se eligió la tercera porque el requisito prioritario era **mantener la versión actual
(Boot 4.0.3) en el código de la aplicación**. Con nginx, tanto el monolito como el
microservicio quedan en 4.0.3 y ninguna pieza de negocio baja de versión. Para lo que
necesita esta ronda —enrutamiento por path y balanceo entre réplicas— nginx es suficiente
y además introduce menos latencia que un gateway sobre JVM, lo que reduce el sesgo del
montaje en la medición.

**Costo.** Se pierden las capacidades específicas de Spring Cloud Gateway (filtros
programáticos, circuit breaker integrado, integración con discovery). Ninguna era
necesaria aquí. Si en una iteración futura se requieren, el cambio está aislado en
`gateway/`.

## 2. El monolito se desactiva por perfil, no borrando código

**Decisión.** `VetController` del monolito lleva `@Profile("!strangler")`. El compose de
la Ronda B arranca el monolito con `SPRING_PROFILES_ACTIVE=postgres,strangler`.

**Por qué.** El patrón Strangler Fig manda desviar el tráfico primero y limpiar el código
muerto después; borrar la clase en el mismo paso mezcla las dos fases. Además, con el
perfil como interruptor, **la misma rama reproduce la línea base de la Ronda A** sin
activar el perfil, lo que permite volver a medir el monolito completo sin cambiar de rama
ni revertir commits.

Se prefirió el perfil sobre excluir el paquete del component scan porque `@SpringBootApplication`
no expone `excludeFilters`, y añadir un `@ComponentScan` paralelo habría duplicado la
configuración de escaneo del arranque.

**Estado de los datos.** Las tablas `vets`, `specialties` y `vet_specialties` siguen en la
base del monolito, sin uso. Su eliminación es trabajo de una iteración posterior, como
corresponde al patrón.

## 3. El microservicio replica el stack de caché del monolito, sin "mejorarlo"

**Decisión.** `vet-service` declara `cache-api` + `caffeine`, **sin** proveedor JCache,
que es exactamente lo que tiene el monolito.

**Por qué.** Se verificó contra el classpath real del modernizado (el reporte de
dependencias del escaneo OWASP lista `cache-api-1.1.1.jar` y `caffeine-3.2.3.jar`, y
ningún `jcache`). Sin proveedor JCache, el `JCacheManagerCustomizer` de `CacheConfiguration`
nunca se aplica y Spring Boot autoconfigura el CacheManager nativo de Caffeine. Añadir
`caffeine:jcache` habría "arreglado" esa configuración, pero cambiando la implementación
de caché respecto al monolito e invalidando la comparación de rendimiento.

**Implicación para la medición.** `VetRepository` lleva `@Cacheable("vets")`, así que la
ruta `/vets.html` se sirve casi siempre desde memoria y apenas toca Postgres. La
consecuencia es que **darle una base de datos dedicada al microservicio no va a mejorar el
throughput por sí solo**: la base no es el cuello de botella en esta ruta. La ganancia
esperable viene de replicar el servicio (N réplicas = N cachés y N pools de hilos), no de
separar los datos. Conviene tenerlo presente al redactar el informe para no atribuir la
mejora a la causa equivocada.

## 4. `model` se duplica en el microservicio

**Decisión.** `BaseEntity`, `NamedEntity` y `Person` se copiaron a
`com.petclinic.vetservice.model` en vez de extraerse a una librería compartida.

**Por qué.** Una librería común entre servicios reintroduce acoplamiento en tiempo de
compilación, que es justo lo que la extracción busca eliminar; y para tres clases de
datos el costo de mantenerlas duplicadas es menor que el de publicar y versionar un
artefacto compartido. Es además lo que pedía explícitamente el alcance de la iteración.

## 5. El gateway resuelve el DNS en cada petición

**Decisión.** Las rutas hacia el microservicio usan una variable
(`set $vet_upstream ...; proxy_pass $vet_upstream$request_uri;`) junto a
`resolver 127.0.0.11 valid=1s`.

**Por qué.** Con un `upstream` estático, nginx resuelve el nombre `vet-service` una sola
vez al arrancar y se queda pegado a esa IP: al escalar, las réplicas nuevas no reciben
tráfico y el escalado *parece* funcionar sin funcionar. Declarar el destino en una
variable fuerza la resolución por petición y respeta el TTL del resolver, de modo que las
réplicas entran al reparto en cuanto Docker las registra.

**Verificado.** Con 3 réplicas y 60 peticiones, el reparto medido fue 18 / 24 / 21.

## 6. `max_connections` de `postgres-vet` subido a 500

**Decisión.** `postgres-vet` arranca con `-c max_connections=500`. `postgres-modernizado`
se deja con el valor por defecto.

**Por qué.** Descubierto al escalar: con 3 réplicas el stack no arrancaba y Postgres
respondía `FATAL: sorry, too many clients already`. El pool de Hikari está en 100 por
instancia (el mismo valor de la Ronda A), y al replicar el servicio **el pool deja de ser
un límite por aplicación y pasa a ser un límite por instancia**: 3 × 100 = 300 contra un
límite de 100.

Es un hallazgo relevante para el informe, no un simple ajuste de configuración: es un
costo real del escalado horizontal contra una base compartida, que no aparece en un
monolito de una sola instancia.

`postgres-modernizado` se deja intacto **a propósito**, para no alterar la línea base de
la Ronda A.

**Hipótesis derivada, sin verificar.** Si el modernizado de la Ronda A corría con pool 100
contra un Postgres con `max_connections=100` por defecto, ese límite pudo ser el "techo
arquitectónico" observado, más que la arquitectura en sí. Explicaría por qué subir el pool
de 10 a 100 no movió la aguja: el cuello estaba del lado del servidor, no del cliente.
Vale la pena comprobarlo antes de dar por cerrada la conclusión de la Ronda A.
