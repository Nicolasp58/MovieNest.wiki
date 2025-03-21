# Reglas de Programación para MovieNest

## Controladores (Controllers)
- Nunca realizar operaciones de lógica de negocio en los controladores; deben delegar a un servicio.
- Toda ruta debe estar asociada a su respectivo controlador.
- Usar `@Autowired` o inyección por constructor para la inyección de dependencias.
- Manejar errores adecuadamente utilizando `@ExceptionHandler` cuando sea necesario.
- No exponer directamente las entidades en las respuestas; utilizar DTOs si es necesario.

## Servicios (Services)
- Toda la lógica de negocio debe implementarse en los servicios.
- Los servicios deben ser clases anotadas con `@Service`.
- Evitar el uso de `@Autowired` en atributos, preferir la inyección por constructor.
- Implementar métodos reutilizables para la gestión de datos y reglas de negocio.

## Repositorios (Repositories)
- Utilizar interfaces que extiendan `JpaRepository` para las operaciones con la base de datos.
- Mantener las consultas personalizadas dentro del repositorio o en clases separadas cuando sean complejas.
- Evitar la manipulación directa de la base de datos fuera de los repositorios.

## Modelos (Entities)
- Cada entidad debe estar anotada con `@Entity` y corresponder a una tabla en la base de datos.
- Usar `@GeneratedValue(strategy = GenerationType.IDENTITY)` para la generación automática de claves primarias.
- Relacionar entidades con `@OneToMany`, `@ManyToOne`, `@OneToOne`, `@ManyToMany` según sea necesario.
- Evitar exponer directamente las entidades en las vistas; usar DTOs o métodos de servicio.

## Vistas y Plantillas Thymeleaf
- Todas las vistas deben ser plantillas Thymeleaf y deben estar ubicadas en `src/main/resources/templates`.
- No incluir lógica de negocio en las vistas; solo presentación de datos.
- Reutilizar fragmentos Thymeleaf (`<div th:replace>` o `<div th:insert>`) para evitar código duplicado.
- Usar archivos CSS creados y no estilos en línea para mejorar la mantenibilidad.

## Seguridad y Autenticación
- Implementar Spring Security para el manejo de autenticación y autorización.
- No almacenar contraseñas en texto plano; usar `BCryptPasswordEncoder`.
- Manejar sesiones correctamente para evitar fugas de seguridad.

## Subida y Gestión de Archivos
- Utilizar `MultipartFile` para la subida de archivos.
- Almacenar las imágenes en un directorio específico del servidor.

## Buenas Prácticas Generales
- Aplicar principios SOLID para el diseño del código.
- Seguir convenciones de nombres coherentes en clases, métodos y variables.
- Mantener los controladores y servicios organizados según la funcionalidad.

