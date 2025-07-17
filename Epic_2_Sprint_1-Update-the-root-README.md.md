# Tarea: Actualizar el `README.md` Raíz con Contenido Esencial del Proyecto y Guía de Testing

## Descripción
Mejorar significativamente el `README.md` en la raíz del monorepo para que sirva como un punto de entrada claro y completo para nuevos usuarios y contribuidores. La actualización incluirá una descripción general del proyecto, una lista de las tecnologías clave, los requisitos del sistema, una nueva sección sobre cómo ejecutar los tests de integración, y placeholders para futuras demostraciones.

## Alcance

### Incluido
-   **Descripción General del Proyecto:**
    -   Escribir una sección de "Overview" que explique qué es aclarai, qué problema resuelve y para quién está diseñado.
    -   Incluir una breve descripción de la estructura del monorepo, listando los servicios principales (`aclarai-core`, `vault-watcher`, `scheduler`, `aclarai-ui`) y el propósito del directorio `shared/`.
-   **Pila Tecnológica:**
    -   Añadir una sección "Technology Stack" que liste las tecnologías clave utilizadas en el proyecto.
-   **Requisitos del Sistema:**
    -   Añadir una sección "Prerequisites" o "System Requirements" que liste los requisitos de software y hardware.
-   **Insignia de Versión:**
    -   Añadir o actualizar la insignia de versión de `shields.io` en la parte superior del `README.md`.
    -   La URL de la insignia debe apuntar al fichero `version.json`.
-   **Placeholders para Contenido Futuro:**
    -   Añadir placeholders para una futura demostración en vídeo y un podcast sobre la arquitectura.
-   **Nueva Sección: Configuración y Ejecución de Tests de Integración:**
    -   Explicar que el proyecto incluye tests de integración que requieren servicios en vivo (Postgres, Neo4j).
    -   Proporcionar el comando `pytest` para ejecutar únicamente los tests de integración (`pytest -m integration`).
    -   Explicar cómo el sistema de CI/CD omite estos tests por defecto.
    -   Referenciar a los ficheros `README.md` específicos de los tests (e.g., `shared/tests/graph/README.md`) para obtener detalles sobre los requisitos de cada suite de tests.

### Excluido
-   La creación del contenido real del vídeo o del podcast.
-   La implementación de la lógica para generar el fichero `version.json`.
-   La creación de guías de usuario detalladas.
-   La modificación de la configuración de CI/CD; esta tarea solo documenta el comportamiento existente.

## Criterios de Aceptación
-   El `README.md` raíz contiene las secciones de "Overview", "Technology Stack" y "Prerequisites".
-   El `README.md` raíz incluye una insignia de versión funcional que lee desde `version.json`.
-   El `README.md` raíz contiene placeholders claramente marcados para el futuro vídeo y podcast.
-   **El `README.md` raíz contiene una nueva sección que explica claramente cómo ejecutar los tests de integración y cuáles son sus requisitos.**

## Dependencias (estas son particularmente las cosas en este EPIC que necesitan ser hechas)
-   **Tarea: Crear un hook de pre-commit para automatizar la actualización de la versión:** La insignia de versión depende de la existencia del fichero `version.json`.
-   La infraestructura de tests existente que utiliza el marcador `integration`.

## Entregables
-   Fichero modificado: `README.md`.

## Estimación de Esforzo (en días)
-   1 día

## Riesgos y Mitigaciones
-   **Riesgo:** Las instrucciones para los tests de integración podrían volverse obsoletas si la configuración de los tests cambia.
    -   **Mitigación:** La guía en el `README.md` se mantendrá de alto nivel, enfocándose en el comando `pytest -m integration` y enlazando a los `README.md` más detallados dentro de los directorios de tests, que son más fáciles de mantener actualizados junto con el código de los tests.