# Preparación de producción

Estado: configuración preparada; no constituye evidencia de despliegue público.

## Variables del servidor

- `SPRING_PROFILES_ACTIVE=prod` (incluida en el contenedor).
- `DB_URL`: URL JDBC de PostgreSQL, con TLS según el proveedor.
- `DB_USERNAME` y `DB_PASSWORD`: credenciales configuradas como secretos del proveedor.
- `JWT_SECRET`: clave aleatoria Base64 de al menos 32 bytes; nunca guardarla en Git.
- `PORT`: puerto asignado por el proveedor (8080 por defecto en producción).

## Migraciones y protección de datos

El perfil `prod` desactiva `schema.sql`, habilita Flyway y valida las entidades JPA.
V1 crea el esquema de la aplicación en una base vacía. Flyway conserva el historial
y verifica los checksums en los arranques posteriores. `clean` y el baseline automático
están deshabilitados. No conectar este primer despliegue a una base existente con datos:
primero realizar respaldo, comprobar el esquema y planificar una adopción explícita.
El perfil local anterior permanece sin Flyway para no cambiar el entorno del estudiante.
Las pruebas H2 y PostgreSQL se ejecutan con Flyway y sin inicialización SQL paralela.

## Verificación antes de declarar la entrega lista

1. Ejecutar `sh ./mvnw clean verify` con JDK 17 y revisar JaCoCo y Checkstyle.
2. Ejecutar las pruebas con una base PostgreSQL aislada (workflow CI).
3. Construir y ejecutar el Dockerfile con las variables privadas del servidor.
4. Comprobar `GET /api/v1/estado` y probar registro, login y flujo comercial.
5. Reiniciar el servicio y confirmar que los datos persisten.
6. Configurar CD para el proveedor elegido y registrar URL, ejecución y commit.

La respuesta del endpoint de estado comprueba el servidor HTTP; la demostración
comercial debe comprobar adicionalmente lectura y escritura en la base de datos.

Referencia: https://docs.spring.io/spring-boot/3.5/how-to/data-initialization.html
