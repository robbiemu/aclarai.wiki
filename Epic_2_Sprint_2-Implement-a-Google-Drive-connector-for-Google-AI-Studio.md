# Tarea: Implementar un conector de Google Drive para Google AI Studio

## Descripción
Desarrollar una nueva funcionalidad de importación que permita a los usuarios conectar su cuenta de Google Drive y importar directamente conversaciones desde la carpeta "AI Studio". Esta tarea implica la creación de un flujo de autenticación OAuth2, la interacción con la API de Google Drive para encontrar y descargar ficheros, y la implementación de un nuevo plugin específico para parsear el formato de conversación de Google AI Studio.

## Recursos de Referencia
-   **Guía del Sistema de Plugins (`docs/guides/plugin_system_guide.md`):** El nuevo plugin debe seguir los patrones de desarrollo y registro descritos en esta guía.
-   **Documentación de la API de Google Drive para Python:** [Google Drive API Python Quickstart](https://developers.google.com/drive/api/quickstart/python)
-   **Documentación de Autenticación de Google:** [Google Auth Library for Python](https://google-auth.readthedocs.io/en/master/)

## Alcance

### Incluido
-   **Componente de Interfaz de Usuario (UI):**
    -   Añadir un nuevo botón "Importar desde Google Drive" en el `Import Panel` de la UI de Gradio.
    -   Al hacer clic en el botón, se debe iniciar el flujo de autenticación en el backend.
-   **Lógica del Conector de Backend:**
    -   Implementar un flujo de autenticación OAuth2 para que los usuarios autoricen de forma segura el acceso a su Google Drive. Esto implicará el uso de un fichero `credentials.json` y el almacenamiento de un `token.json` para sesiones futuras.
    -   Utilizar la API de Google Drive para:
        1.  Buscar el ID de la carpeta llamada "AI Studio".
        2.  Listar todos los ficheros `.json` dentro de esa carpeta.
        3.  Descargar el contenido de cada fichero de conversación.
    -   Pasar el contenido de cada fichero descargado al `ImportOrchestrator` para que sea procesado.
-   **Nuevo Plugin para Google AI Studio:**
    -   Crear un nuevo fichero de plugin: `shared/aclarai_shared/plugins/google_ai_studio_plugin.py`.
    -   **`can_accept(raw_input: str) -> bool`:** Implementar una lógica para identificar de manera fiable la estructura JSON de una exportación de Google AI Studio.
    -   **`convert(raw_input: str, path: Path) -> List[MarkdownOutput]`:** Implementar la lógica de conversión que:
        -   Parsea la estructura JSON de la conversación.
        -   Extrae el `id` o un identificador único de la conversación y lo almacena en el `plugin_metadata`.
        -   Mapea los roles de los mensajes (probablemente `user` y `model`) y extrae el contenido del texto.
-   **Registro del Plugin:**
    -   Registrar el nuevo `GoogleAIStudioPlugin` en `shared/pyproject.toml` bajo el grupo de `entry_points` `aclarai.plugins`.
-   **Gestión de Dependencias:**
    -   Añadir las librerías cliente de la API de Google (`google-api-python-client`, `google-auth-httplib2`, `google-auth-oauthlib`) a las dependencias del proyecto en `pyproject.toml`.

### Excluido
-   La importación desde otros servicios de Google (e.g., Google Docs, Sheets). El alcance se limita a la carpeta "AI Studio".
-   Una interfaz de usuario compleja para navegar por Google Drive dentro de la aplicación. La lógica buscará automáticamente en la carpeta designada.
-   La sincronización en tiempo real o el uso de webhooks. La importación será un proceso manual iniciado por el usuario.
-   Modificaciones al sistema de subida de ficheros existente; el nuevo botón iniciará un flujo separado.
-   El manejo de `attachments` o ficheros adjuntos.

## Criterios de Aceptación
-   Un nuevo botón "Importar desde Google Drive" está visible en el `Import Panel`.
-   Al hacer clic en el botón, se inicia correctamente el flujo de autenticación OAuth2 (puede requerir que el usuario copie un código de autorización desde el navegador a la consola donde se ejecuta el servicio).
-   Tras una autorización exitosa, el sistema encuentra y procesa los ficheros de conversación de la carpeta "AI Studio".
-   El `GoogleAIStudioPlugin` es seleccionado automáticamente por el `ImportOrchestrator` para el contenido descargado.
-   Las conversaciones importadas se guardan correctamente como ficheros Tier 1 en el vault.
-   El usuario ve el estado de los ficheros importados (e.g., "✅ Importado") en la cola de importación de la UI.

## Dependencias (estas son particularmente las cosas en este EPIC que necesitan ser hechas)
-   Ninguna. Esta tarea es autocontenida y se basa en la arquitectura del sistema de plugins existente.

## Entregables
-   Ficheros de UI modificados en `services/aclarai-ui/` para añadir el nuevo botón y su lógica.
-   Nuevo fichero de conector: `shared/aclarai_shared/connectors/google_drive.py` (o similar).
-   Nuevo fichero de plugin: `shared/aclarai_shared/plugins/google_ai_studio_plugin.py`.
-   Fichero modificado: `pyproject.toml` (raíz) para añadir las nuevas dependencias de la API de Google.
-   Fichero modificado: `shared/pyproject.toml` con la nueva entrada de registro del plugin.

## Estimación de Esfuerzo (en días)
-   3 días

## Riesgos y Mitigaciones
-   **Riesgo:** La gestión del flujo OAuth2 y el almacenamiento seguro de tokens (`token.json`) pueden ser complejos.
    -   **Mitigación:** Utilizar la librería cliente oficial de Google para Python, que abstrae gran parte de la complejidad. Seguir las mejores prácticas recomendadas por Google para el almacenamiento de tokens. El fichero `token.json` debe ser añadido al `.gitignore` global.
-   **Riesgo:** El nombre de la carpeta "AI Studio" podría cambiar o estar localizado en diferentes idiomas.
    -   **Mitigación:** Hacer que el nombre de la carpeta sea un parámetro configurable en `settings/aclarai.config.yaml` en lugar de estar hardcodeado en el código.
-   **Riesgo:** La experiencia de usuario para la autenticación en un entorno Gradio podría ser poco fluida (requiriendo copiar y pegar desde la consola).
    -   **Mitigación:** Documentar claramente el proceso para el usuario. Para la versión inicial, un flujo basado en la consola es aceptable. Se pueden explorar soluciones más integradas en el futuro.
-   **Riesgo:** La API de Google Drive tiene límites de velocidad (rate limits).
    -   **Mitigación:** Implementar un backoff exponencial en las llamadas a la API y procesar los ficheros de forma secuencial para evitar exceder los límites de peticiones concurrentes.