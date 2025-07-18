# Tarea: Implementar un conector de Google Drive para Google AI Studio

## Descripción
Desarrollar una nueva funcionalidad de importación que permita a los usuarios conectar su cuenta de Google Drive y importar directamente conversaciones desde la carpeta "AI Studio". Esta tarea implica la creación de un flujo de autenticación OAuth2 adaptado a Gradio, la interacción con la API de Google Drive y la implementación de un nuevo plugin específico para parsear el formato de conversación de Google AI Studio.

## Recursos de Referencia
-   **Guía del Sistema de Plugins (`docs/guides/plugin_system_guide.md`):** El nuevo plugin debe seguir los patrones de desarrollo y registro descritos en esta guía.
-   **Documentación del Panel de Importación (`docs/components/gradio_import_panel.md`):** La nueva funcionalidad de UI debe integrarse de manera coherente con el diseño y la arquitectura del panel existente.
-   **Documentación de la API de Google Drive para Python:** [Google Drive API Python Quickstart](https://developers.google.com/drive/api/quickstart/python)

## Alcance

### Incluido
-   **Componente de Interfaz de Usuario (UI):**
    -   Añadir un nuevo botón "Importar desde Google Drive" en el `Import Panel`, junto al botón existente de "Process File".
    -   Implementar un flujo de autenticación en dos pasos dentro de la UI de Gradio:
        1.  Al hacer clic en el botón, la UI se actualizará para mostrar un enlace de autorización y un campo de texto para un código.
        2.  Un segundo botón "Verificar Código" procesará el código pegado por el usuario.
-   **Lógica del Conector de Backend:**
    -   Implementar el flujo de autenticación OAuth2 para obtener y almacenar de forma segura un `token.json`.
    -   Utilizar la API de Google Drive para buscar y descargar ficheros `.json` de la carpeta "AI Studio".
    -   Pasar el contenido de cada fichero descargado al `ImportOrchestrator` para que sea procesado.
-   **Nuevo Plugin para Google AI Studio:**
    -   Crear un nuevo plugin `GoogleAIStudioPlugin` en `shared/aclarai_shared/plugins/`.
    -   **`can_accept()`:** Debe identificar de manera fiable la estructura JSON de una exportación de Google AI Studio.
    -   **`convert()`:** Debe parsear la conversación y extraer el `id` de la conversación para el `plugin_metadata`.
-   **Registro del Plugin y Dependencias:**
    -   Registrar el nuevo plugin en `shared/pyproject.toml` a través de `entry_points`.
    -   Añadir las librerías cliente de la API de Google al `pyproject.toml` raíz.
-   **Actualización de la Documentación:**
    -   **Actualizar el fichero `docs/components/gradio_import_panel.md`** para documentar la nueva funcionalidad de importación desde Google Drive, incluyendo el nuevo botón y el flujo de autenticación.

### Excluido
-   La importación desde otros servicios de Google (e.g., Google Docs, Sheets).
-   Una interfaz de usuario para navegar por Google Drive dentro de la aplicación.
-   La sincronización en tiempo real o el uso de webhooks.
-   Modificaciones al sistema de subida de ficheros existente; el nuevo botón iniciará un flujo separado.
-   El manejo de `attachments` o ficheros adjuntos.

## Criterios de Aceptación
-   Un nuevo botón "Importar desde Google Drive" está visible en el `Import Panel`.
-   Al hacer clic, la UI muestra correctamente el enlace de autorización y el campo para el código.
-   Tras pegar un código válido y hacer clic en "Verificar Código", el sistema obtiene un token y procede a la importación.
-   El sistema encuentra y procesa los ficheros de conversación de la carpeta "AI Studio".
-   El `GoogleAIStudioPlugin` es seleccionado automáticamente para el contenido descargado.
-   Las conversaciones importadas se guardan correctamente como ficheros Tier 1 en el vault y aparecen en la cola de importación de la UI.
-   **El documento `docs/components/gradio_import_panel.md` ha sido actualizado para reflejar los nuevos cambios en la UI.**

## Dependencias (estas son particularmente las cosas en este EPIC que necesitan ser hechas)
-   Ninguna. Esta tarea es autocontenida y se basa en la arquitectura del sistema de plugins existente.

## Entregables
-   Ficheros de UI modificados en `services/aclarai-ui/` para el nuevo flujo de autenticación.
-   Nuevo fichero de conector: `shared/aclarai_shared/connectors/google_drive.py` (o similar).
-   Nuevo fichero de plugin: `shared/aclarai_shared/plugins/google_ai_studio_plugin.py`.
-   Fichero modificado: `pyproject.toml` (raíz) con las nuevas dependencias.
-   Fichero modificado: `shared/pyproject.toml` con el registro del nuevo plugin.
-   **Fichero modificado: `docs/components/gradio_import_panel.md`.**

## Estimación de Esfuerzo (en días)
-   3 días

## Riesgos y Mitigaciones
-   **Riesgo:** La gestión del flujo OAuth2 y el almacenamiento seguro de tokens (`token.json`) son complejos.
    -   **Mitigación:** Utilizar la librería cliente oficial de Google para Python. El fichero `token.json` debe ser añadido al `.gitignore` global.
-   **Riesgo:** El nombre de la carpeta "AI Studio" podría cambiar o estar localizado.
    -   **Mitigación:** Hacer que el nombre de la carpeta sea un parámetro configurable en `settings/aclarai.config.yaml`.
-   **Riesgo:** La API de Google Drive tiene límites de velocidad (rate limits).
    -   **Mitigación:** Implementar un backoff exponencial en las llamadas a la API y procesar los ficheros de forma secuencial.