# Tarea: Crear un hook de pre-commit para automatizar la actualización de la versión

## Descripción
Implementar un script de automatización y un hook de `pre-commit` correspondiente que se active cada vez que se modifique el fichero `pyproject.toml`. El script leerá la versión actualizada del proyecto y propagará este cambio a ficheros clave como `version.json` y la insignia de versión en el `README.md`. Esto asegura que la versión del proyecto se mantenga sincronizada en todo el repositorio de forma automática, eliminando el riesgo de errores manuales.

## Alcance

### Incluido
-   **Creación del Script de Actualización:**
    -   Crear un nuevo script en Python: `tools/update_version_data.py`.
    -   El script reutilizará la lógica de `shared/aclarai_shared/utils/version.py` para leer la versión desde el `pyproject.toml` raíz.
    -   Creará o actualizará un fichero `version.json` en el directorio raíz con el número de versión actual.
    -   Leerá el `README.md`, buscará la insignia de versión de `shields.io` y actualizará el número de versión en la URL de la insignia usando una expresión regular.
    -   El script debe ser idempotente y manejar los casos en que los ficheros no existan.
-   **Configuración del Hook de Pre-commit:**
    -   Modificar el fichero `.pre-commit-config.yaml` para añadir un nuevo hook `local`.
    -   Configurar el hook para que ejecute el script `tools/update_version_data.py`.
    -   Configurar el hook para que se active **únicamente** cuando se detecten cambios en el fichero `pyproject.toml` raíz.

### Excluido
-   La modificación del número de versión en `pyproject.toml` para probar el hook. La tarea se centra en crear el mecanismo, no en ejecutarlo para un lanzamiento.
-   La creación inicial del `README.md` o de la insignia de versión. Se asume que estos ya existen o serán creados en otra tarea.
-   La refactorización de los servicios para que consuman la nueva constante de versión.

## Criterios de Aceptación
-   El script `tools/update_version_data.py` existe y es ejecutable.
-   El fichero `.pre-commit-config.yaml` contiene la nueva definición del hook local.
-   Cuando se modifica el fichero `pyproject.toml` y se ejecuta `git commit`, el hook se activa y actualiza `version.json` y `README.md` con la nueva versión.
-   Los ficheros `version.json` y `README.md` modificados por el hook se añaden automáticamente al "staging area" de Git y se incluyen en el mismo commit.
-   Cuando se modifica cualquier otro fichero que no sea `pyproject.toml`, el hook de actualización de versión **no** se ejecuta.

## Dependencias (estas son particularmente las cosas en este EPIC que necesitan ser hechas)
-   **Tarea: Establecer la Versión del Proyecto en `pyproject.toml` Raíz:** La clave `version` debe existir para que el script pueda leerla.
-   **Tarea: Crear una utilidad compartida para leer la versión:** El nuevo script puede reutilizar la lógica de esta utilidad para evitar duplicar el código de lectura de la versión.
-   **Tarea: Actualizar el `README.md`:** El `README.md` debe contener una insignia de versión con un formato predecible para que la expresión regular del script pueda encontrarla y reemplazarla de manera fiable.

## Entregables
-   Nuevo fichero: `tools/update_version_data.py`.
-   Fichero modificado: `.pre-commit-config.yaml`.

## Estimación de Esfuerzo (en días)
-   menos de 1 día

## Riesgos y Mitigaciones
-   **Riesgo:** La expresión regular para actualizar la insignia en el `README.md` podría ser frágil y romperse si el formato de la insignia cambia.
    -   **Mitigación:** El script utilizará una expresión regular específica y bien documentada. Para mayor robustez, se pueden añadir comentarios marcadores en el `README.md` (e.g., `<!-- VERSION_BADGE_START -->...<!-- VERSION_BADGE_END -->`) para delimitar claramente el área que el script debe modificar.
-   **Riesgo:** El entorno de ejecución del hook de pre-commit podría no tener las dependencias necesarias (como `tomli`).
    -   **Mitigación:** En la definición del hook en `.pre-commit-config.yaml`, se puede usar la clave `additional_dependencies` para asegurar que todas las librerías necesarias estén instaladas en el entorno aislado del hook, garantizando que se ejecute de forma autónoma.
-   **Riesgo:** El script podría fallar silenciosamente, dejando los ficheros de versión desincronizados.
    -   **Mitigación:** El script se diseñará para que termine con un código de salida no nulo (`exit(1)`) en caso de cualquier error (fichero no encontrado, regex sin coincidencias, etc.). `pre-commit` detendrá automáticamente el proceso de commit si el hook falla, alertando al desarrollador del problema.