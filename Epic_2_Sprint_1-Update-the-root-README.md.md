# Tarea: Actualizar el `README.md` Raíz con Contenido Esencial del Proyecto

## Descripción
Mejorar significativamente el `README.md` en la raíz del monorepo para que sirva como un punto de entrada claro y completo para nuevos usuarios y contribuidores. La actualización incluirá una descripción general del proyecto, una lista de las tecnologías clave utilizadas, los requisitos del sistema, y placeholders para futuras demostraciones en vídeo y podcasts sobre la arquitectura.

## Alcance

### Incluido
-   **Descripción General del Proyecto:**
    -   Escribir una sección de "Overview" que explique qué es aclarai, qué problema resuelve y para quién está diseñado.
    -   Incluir una breve descripción de la estructura del monorepo, listando los servicios principales (`aclarai-core`, `vault-watcher`, `scheduler`, `aclarai-ui`) y el propósito del directorio `shared/`.
-   **Pila Tecnológica:**
    -   Añadir una sección "Technology Stack" que liste las tecnologías clave utilizadas en el proyecto (Python, uv, Ruff, MyPy, pytest, Neo4j, PostgreSQL, RabbitMQ, Docker).
-   **Requisitos del Sistema:**
    -   Añadir una sección "Prerequisites" o "System Requirements" que liste los requisitos de software y hardware para ejecutar el proyecto localmente (e.g., Docker, Docker Compose, RAM mínima).
-   **Insignia de Versión:**
    -   Añadir o actualizar la insignia de versión de `shields.io` en la parte superior del `README.md`.
    -   La URL de la insignia debe apuntar al fichero `version.json` que será creado por el hook de pre-commit. El formato será similar a: `https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/robbiemu/aclarai/main/version.json`.
-   **Placeholders para Contenido Futuro:**
    -   Añadir una sección o un párrafo que sirva como placeholder para una futura demostración en vídeo del proyecto.
    -   Añadir una sección o un párrafo que sirva como placeholder para un futuro podcast o discusión grabada sobre la arquitectura y las decisiones de IA del proyecto.

### Excluido
-   La creación del contenido real del vídeo o del podcast. Esta tarea solo crea los placeholders en la documentación.
-   La implementación de la lógica para generar el fichero `version.json`. (Se aborda en la tarea del hook de pre-commit).
-   La creación de guías de usuario detalladas. (Se aborda en una tarea separada).

## Criterios de Aceptación
-   El `README.md` raíz contiene una sección de "Overview" clara y concisa.
-   El `README.md` raíz contiene una lista de las tecnologías principales utilizadas en el proyecto.
-   El `README.md` raíz contiene una lista de los requisitos del sistema para los usuarios.
-   El `README.md` raíz incluye una insignia de versión funcional que lee desde `version.json`.
-   El `README.md` raíz contiene placeholders claramente marcados para el futuro vídeo y podcast.

## Dependencias (estas son particularmente las cosas en este EPIC que necesitan ser hechas)
-   **Tarea: Crear un hook de pre-commit para automatizar la actualización de la versión:** La insignia de versión depende de la existencia del fichero `version.json` que este hook creará. Aunque el `README.md` puede ser actualizado antes, la insignia no funcionará correctamente hasta que el hook esté implementado y se haya ejecutado al menos una vez.

## Entregables
-   Fichero modificado: `README.md`.

## Estimación de Esfuerzo (en días)
-   1 día

## Riesgos y Mitigaciones
-   **Riesgo:** La URL de la insignia de `shields.io` podría ser incorrecta o el fichero `version.json` podría no estar disponible en la rama `main` inicialmente, haciendo que la insignia falle.
    -   **Mitigación:** Documentar claramente la URL correcta en la tarea. El fichero `version.json` se creará y se añadirá al repositorio como parte de la tarea del hook de pre-commit, asegurando que esté disponible. Se puede usar un valor estático temporal en la insignia hasta que el fichero esté en `main`.
-   **Riesgo:** La descripción del proyecto podría volverse obsoleta rápidamente a medida que el proyecto evoluciona.
    -   **Mitigación:** La descripción se centrará en los principios fundamentales y la arquitectura de alto nivel, que son menos propensos a cambios frecuentes. Se establecerá como una práctica del equipo revisar y actualizar el `README.md` al final de cada epic.