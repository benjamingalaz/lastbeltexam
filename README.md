# Ideas Geniales

Aplicación web para publicar ideas y darles "Me Gusta". La hice en diciembre de 2023 como examen final de Java en Coding Dojo, y la dejo aquí como registro de dónde empecé.

**Java 17 · Spring Boot 3.2 · Spring Data JPA · MySQL · JSP · Bootstrap 5**

## Qué hace

- Registro e inicio de sesión, con contraseñas cifradas con BCrypt y validación de formularios.
- Crear, editar y borrar ideas.
- Dar y quitar "Me Gusta", y ver quién le dio a cada idea.
- Ordenar las ideas por cantidad de "Me Gusta".

El [enunciado con los wireframes](docs/enunciado-wireframe.png) y la [rúbrica](docs/rubrica.jpg) están en `docs/`.

## Cómo ejecutarla

Necesitas Java 17 y MySQL en `localhost:3306`. La base de datos `beltexamjava` se crea sola.

```bash
cd ideasgeniales
SPRING_DATASOURCE_USERNAME=tu_usuario SPRING_DATASOURCE_PASSWORD=tu_clave ./mvnw spring-boot:run
```

Luego abre <http://localhost:8080>. Sin esas variables usa `root` / `root`, pensado solo para desarrollo local.

## Estructura

```text
ideasgeniales/src/main/
├── java/com/beltexam/ideasgeniales/
│   ├── controllers/   rutas de sesión e ideas
│   ├── models/        User, Idea y los formularios
│   ├── repository/    consultas con Spring Data
│   └── service/       registro y autenticación
└── webapp/WEB-INF/    vistas JSP
```

## Limitaciones conocidas

Es un ejercicio, no una app para producción:

- Editar y borrar no comprueban en el servidor que la idea sea tuya. Solo se oculta el botón.
- Los enlaces "Más Me Gustas" y "Menos Me Gusta" ordenan al revés.
- Las vistas muestran el texto de las ideas sin escaparlo.
