# Tarea: Crear una utilidad compartida para leer la versión del proyecto desde `pyproject.toml`

## Descripción
Implementar una utilidad centralizada en el paquete `aclarai-shared` que lea el número de versión directamente desde el fichero `pyproject.toml` raíz. Esta utilidad proporcionará una constante global (`ACLARAI_VERSION`) que podrá ser importada por cualquier servicio, estableciendo una única fuente de verdad para el versionado del proyecto y eliminando la necesidad de mantener versiones hardcodeadas en múltiples lugares.

## Alcance

### Incluido
-   Creación de un nuevo fichero: `shared/aclarai_shared/utils/version.py`.
-   Implementación de una función robusta `find_project_root()` que navegue hacia arriba en el árbol de directorios desde la ubicación del fichero para localizar el `pyproject.toml` raíz.
-   Implementación de una función `get_version()` que utilice `tomllib` (con `tomli` como fallback para compatibilidad con Python < 3.11) para parsear el fichero `pyproject.toml` y extraer el valor de la clave `project.version`.
-   Definición de una constante global `ACLARAI_VERSION` en `version.py` que almacene el número de versión obtenido.
-   Creación del fichero `shared/aclarai_shared/utils/__init__.py` para asegurar que `utils` sea un paquete de Python importable.
-   Añadir `tomli` como una dependencia principal en `shared/pyproject.toml` para garantizar su disponibilidad en los entornos de producción de los servicios.

### Excluido
-   La refactorización de los servicios para que importen y utilicen la nueva constante `ACLARAI_VERSION`. (Se abordará en la siguiente tarea).
-   La implementación de tests unitarios para esta nueva utilidad. (Aunque es una buena práctica, se asume como parte del proceso de desarrollo y no se define explícitamente aquí).
-   La creación o modificación de cualquier hook de pre-commit.

## Criterios de Aceptación
-   El fichero `shared/aclarai_shared/utils/version.py` existe y contiene la constante `ACLARAI_VERSION`.
-   Al importar `ACLARAI_VERSION` desde cualquier servicio del monorepo (e.g., `aclarai-core`), su valor coincide exactamente con la cadena de versión definida en el `pyproject.toml` raíz.
-   La lógica para encontrar el `pyproject.toml` raíz es robusta y no depende del directorio de trabajo actual (`cwd`), funcionando correctamente sin importar desde dónde se ejecute el servicio.

## Dependencias (estas son particularmente las cosas en este EPIC que necesitan ser hechas)
-   **Tarea: Establecer la Versión del Proyecto en `pyproject.toml` Raíz:** La clave `version` debe existir en el `pyproject.toml` raíz para que esta utilidad pueda leerla.

## Entregables
-   Nuevo fichero: `shared/aclarai_shared/utils/version.py`.
-   Nuevo fichero: `shared/aclarai_shared/utils/__init__.py`.
-   Fichero modificado: `shared/pyproject.toml` (para añadir la dependencia `tomli`).

## Estimación de Esfuerzo (en días)
-   1 día

## Riesgos y Mitigaciones
-   **Riesgo:** La lógica para encontrar el directorio raíz (`find_project_root`) podría ser frágil y fallar en ciertos entornos de despliegue (p. ej., cuando el paquete se instala en lugar de ejecutarse desde el código fuente).
    -   **Mitigación:** La implementación se basará en `Path(__file__).resolve().parents` para una navegación fiable del sistema de ficheros, en lugar de depender de `os.getcwd()`. Esto asegura que la búsqueda del `pyproject.toml` sea consistente.
-   **Riesgo:** Posibles problemas de dependencia circular si otros módulos en `utils` intentan importar `version.py` mientras `version.py` importa otros módulos.
    -   **Mitigación:** El módulo `version.py` será diseñado para tener un mínimo de dependencias, importando únicamente módulos de la librería estándar de Python (`pathlib`, `tomllib`) y ninguna otra utilidad de `aclarai_shared`.
-   **Riesgo:** Impacto en el rendimiento debido a la lectura de un fichero durante la importación del módulo.
    -   **Mitigación:** Esta operación de lectura y parseo se realiza una sola vez cuando el módulo es importado por primera vez. El resultado se almacena en la constante `ACLARAI_VERSION`, por lo que el coste es asumido únicamente durante el arranque del servicio, lo cual es aceptable y no tiene impacto en el rendimiento en tiempo de ejecución.