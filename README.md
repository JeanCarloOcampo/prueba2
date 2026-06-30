# prueba2
1 Diferencia entre @RestController y @Controller @Controller: Se usa para aplicaciones web tradicionales. Devuelve una vista (una página HTML). @RestController: Se usa para APIs. Devuelve datos directamente (normalmente en formato JSON) porque ya incluye la anotación @ResponseBody.

2 ¿Por qué usar DTOs y no la entidad JPA? Seguridad: Evitas que el cliente modifique campos ocultos o sensibles (como contraseñas o roles). Desacoplamiento: Si cambias la base de datos, no rompes el contrato con el frontend. Eficiencia: Envías solo los datos que el cliente realmente necesita, sin arrastrar relaciones innecesarias.

3 Ventaja de @PrePersist sobre el constructor El constructor se ejecuta siempre que creas el objeto en memoria. @PrePersist se ejecuta únicamente un instante antes de guardar el registro en la base de datos (INSERT). Esto garantiza que la fecha sea exacta y real.

4 ddl-auto=update vs create y uso en producción create: Borra todo y vuelve a crear las tablas al iniciar (pierdes los datos). update: Añade lo que falte (columnas nuevas) sin borrar lo anterior. En producción: Se usa none o validate. Dejar que Hibernate altere la base de datos automáticamente en producción es un peligro crítico. Se deben usar scripts controlados con herramientas como Flyway o Liquibase.

5 3 Cambios para llevar la API a producción Seguridad: Añadir Spring Security con JWT para proteger los endpoints y autenticar usuarios. Migraciones: Cambiar ddl-auto a validate y gestionar la base de datos con Liquibase o Flyway. Control de errores: Crear un @RestControllerAdvice para centralizar las excepciones y no llenar los controladores de bloques try-catch.
