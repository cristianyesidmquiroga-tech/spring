# Reglas del repositorio

API REST del sistema de control de acceso de un centro de formación: carnet digital, portería, asistencia a clase, mensajería y soporte. Spring Boot 4, Java 21, PostgreSQL y Flyway. El frontend está en `react` y la versión en Flask del mismo sistema en `porteria-2`.

## Bases de datos (regla número uno, por encima de todas)

- Jamás se borra una base de datos: ni producción, ni staging, ni local, ni la de pruebas. Nada de `DROP DATABASE`, `DROP TABLE`, `TRUNCATE`, `DELETE` sin `WHERE`, `docker compose down -v`, `docker volume rm`, `supabase db reset`, `flyway clean`, borrar un archivo `.sqlite` ni migraciones que eliminen tablas o columnas con datos. Si una tarea parece necesitarlo, se para y se le pregunta al dueño del repo; nada más lo autoriza.
- Migraciones, datos nuevos y CRUD completo se prueban solo en una base de pruebas aparte: mismo esquema (aplicando las migraciones) y llena solo con datos inventados. Nada de datos reales, ni copias de ellos, ni datos parecidos. Si algo falla ahí, a la base original no le pasa nada.
- Las pruebas nunca se conectan a la base real: usan una base en memoria o su propia variable de conexión de pruebas, y fallan si esa variable falta.
- Antes de cualquier cambio de esquema en una base real, respaldo verificado.

## Comandos

- Probar todo: `./mvnw -B verify` (obligatorio antes de cada commit). Necesita JDK 21 y Docker encendido, porque Testcontainers levanta un PostgreSQL 16 desechable. La cobertura queda en `target/site/jacoco/index.html`.
- Correr en local: `./mvnw spring-boot:run` (en Windows `.\mvnw.cmd`). Lee el `.env` de la raíz y escucha en el puerto 31026; Swagger en `/swagger-ui.html`.
- Entregar: `node ~/repos/herramientas/skills/git/entregar.js "tipo: descripción" --probar "./mvnw -B verify"`.

## Reglas

- Todo en español: commits, PR, issues y mensajes de error de la API.
- Una funcionalidad por rama y por PR, con su issue; commits `tipo: descripción`.
- Nada de force, reset --hard, amend ni rebase sobre lo publicado; se corrige con `git revert`.
- Sin atribución a herramientas de IA en commits, PRs ni archivos. `CLAUDE.md` y `.claude/` nunca se suben.
- Archivos de código de máximo 700 líneas y casi sin comentarios.
- Todo lo nuevo entra con sus pruebas; una tarea solo se cierra con las pruebas en verde y su salida pegada en el PR.
- El `.env` real no se sube; cada variable nueva va documentada en `.env.example`.
- Dependencias con versión fija en `pom.xml`; actualizarlas solo con aprobación.
- Los datos personales (documento, correo, fotos, ingresos) se tratan según la Ley 1581 de 2012: lo mínimo necesario y ofuscados en los logs.

## Reglas de la API

- Flujo Controller → Service → Repository. El controller no decide negocio y nunca devuelve una entidad: siempre un DTO (`record` en `dto/`).
- Inyección por constructor con campos `final`.
- Los errores salen de `exception/` y los responde `GlobalExceptionHandler` (400, 401, 403, 404, 409 y 422); el 429 lo da `LimitePeticionesFilter`.
- Los permisos salen de combinar rol y cargo en `entity/Usuario.java` y se validan en el servidor en cada petición.
- Cada cambio de base es una migración Flyway nueva en `db/migration/` (`V8__...`); las ya aplicadas no se editan.
- Toda acción del administrador queda en la tabla `auditoria`.
- Cada campo tiene límite de caracteres y se rechazan los campos que no estén en el contrato.
- Las pruebas siguen la división de `porteria-2` (`modulos`, `roles`, `vistas`) y la equivalencia se anota en `docs/PRUEBAS.md`.
- Un cambio de comportamiento que exista también en `porteria-2` y `react` se avisa para mantener los tres iguales.

## Estructura

- `src/main/java/co/sena/adso/porteria/`
  - `controller/`: rutas HTTP bajo `/api/...`, una clase por área.
  - `service/`: reglas del negocio, `@Transactional`, JWT, correo, fotos, respaldos y cierre nocturno.
  - `repository/`: consultas JPA.
  - `entity/`: tablas, y en `Usuario.java` los permisos por rol y cargo.
  - `dto/`: lo que entra (`...RequestDTO`) y sale (`...ResponseDTO`) en JSON.
  - `exception/`: excepciones propias y el manejador global.
  - `config/`: seguridad JWT, límite de peticiones, Swagger, tareas programadas, reloj y datos iniciales.
- `src/main/resources/`: `application.properties` con perfiles `-dev` y `-prod`, migraciones en `db/migration/` y avatares SVG.
- `src/test/java/.../`: `modulos/`, `roles/` (una carpeta por perfil, base `PruebaRol`), `vistas/` y `soporte/` (`PruebaIntegracion` y ayudas).
- `docs/PRUEBAS.md`: equivalencia entre las pruebas pytest de `porteria-2` y las de JUnit.
- `nbactions.xml`: Run y Debug de NetBeans con `spring-boot:run`.
- `.github/workflows/pruebas.yml`: corre `./mvnw -B verify` y guarda los reportes de pruebas y cobertura.
