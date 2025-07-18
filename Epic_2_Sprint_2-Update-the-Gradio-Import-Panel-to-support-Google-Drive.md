# Tarea: Actualizar el Panel de Importación de Gradio para Soportar Google Drive

## Descripción
Modificar el `Import Panel` en la interfaz de usuario de Gradio para integrar el nuevo `GoogleDriveConnector`. Esta tarea se centra en la implementación del flujo de usuario necesario para la autenticación OAuth2 y la activación del proceso de importación desde Google Drive, proporcionando feedback en tiempo real al usuario a través de la cola de importación existente.

## Recursos de Referencia
-   **Documentación del Panel de Importación (`docs/components/gradio_import_panel.md`):** La nueva funcionalidad debe integrarse de manera coherente con el diseño y la arquitectura del panel existente.
-   **Documentación del Conector de Google Drive:** La UI utilizará los métodos expuestos por el `GoogleDriveConnector` (e.g., `get_authorization_url()`, `exchange_code_for_token()`, `fetch_ai_studio_conversations()`).

## Alcance

### Incluido
-   **Modificaciones de la Interfaz de Usuario (UI) en `services/aclarai-ui/`:**
    -   Añadir un nuevo botón `gr.Button` etiquetado como "Importar desde Google Drive" al `Import Panel`.
    -   Implementar la lógica de estado de la UI para gestionar el flujo de autenticación en dos pasos:
        1.  Al hacer clic en el botón inicial, la UI debe ocultar/deshabilitar los controles normales y mostrar un enlace de autorización (`gr.Markdown`) y un campo de texto para el código (`gr.Textbox`).
        2.  Añadir un botón "Verificar Código" que se activa cuando se introduce un código.
-   **Integración con el Backend:**
    -   Conectar el botón "Importar desde Google Drive" a una función de backend que llame a `google_drive_connector.get_authorization_url()` y actualice la UI con el enlace.
    -   Conectar el botón "Verificar Código" a una función de backend que:
        a.  Llame a `google_drive_connector.exchange_code_for_token(code)`.
        b.  Si tiene éxito, llame a `google_drive_connector.fetch_ai_studio_conversations()`.
        c.  Para cada conversación descargada, la pase al `ImportOrchestrator` (utilizando el `ImportStatusTracker` existente).
        d.  Actualice la cola de importación en la UI con el estado de cada fichero procesado.
-   **Gestión del Estado y Feedback al Usuario:**
    -   Asegurar que la cola de importación (`Live Import Queue`) se actualice en tiempo real a medida que se procesan los ficheros de Google Drive.
    -   Mostrar mensajes de estado claros al usuario durante todo el proceso (e.g., "Autorizando...", "Descargando ficheros...", "Importación completa").
-   **Actualización de la Documentación:**
    -   Actualizar el fichero `docs/components/gradio_import_panel.md` para reflejar la nueva funcionalidad, el flujo de autenticación y el nuevo botón.

### Excluido
-   La implementación del `GoogleDriveConnector` o del `GoogleAIStudioPlugin`. (Estos son dependencias de esta tarea).
-   Cambios en la lógica de procesamiento de ficheros locales. El nuevo flujo es aditivo.
-   Manejo de errores complejos de la API de Google en la UI más allá de mostrar un mensaje de error genérico.

## Criterios de Aceptación
-   Un nuevo botón "Importar desde Google Drive" está visible y funcional en el `Import Panel`.
-   El flujo de autenticación de dos pasos en la UI funciona como se describe en el alcance.
-   Tras una autenticación exitosa, las conversaciones de la carpeta "AI Studio" se descargan y procesan.
-   Los ficheros importados desde Google Drive aparecen en la "Live Import Queue" con su estado de procesamiento.
-   El panel de importación sigue funcionando correctamente para las subidas de ficheros locales.
-   El documento `docs/components/gradio_import_panel.md` está actualizado para incluir la nueva funcionalidad.

## Dependencias (estas son particularmente las cosas en este EPIC que necesitan ser hechas)
-   **Tarea: Implementar un conector de Google Drive para Google AI Studio:** La lógica del conector de backend (`GoogleDriveConnector`) y el `GoogleAIStudioPlugin` deben estar completados y disponibles para que esta tarea de UI pueda integrarse con ellos.

## Entregables
-   Ficheros de UI modificados en `services/aclarai-ui/aclarai_ui/`.
-   Fichero modificado: `docs/components/gradio_import_panel.md`.

## Estimación de Esfuerzo (en días)
-   2 días

## Riesgos y Mitigaciones
-   **Riesgo:** La gestión del estado en Gradio para el flujo de autenticación de varios pasos puede ser compleja y propensa a bugs.
    -   **Mitigación:** Utilizar `gr.State` para mantener el estado de la sesión de autenticación. Dividir la lógica en funciones de backend pequeñas y bien definidas, cada una responsable de una única actualización de la UI.
-   **Riesgo:** La importación de un gran número de ficheros desde Google Drive podría bloquear la UI o exceder los tiempos de espera.
    -   **Mitigación:** La función de backend que descarga y procesa los ficheros debe ser diseñada para ser asíncrona si es posible, o al menos para proporcionar feedback a la UI a medida que cada fichero es procesado, en lugar de esperar a que todos terminen. Para la versión inicial, un procesamiento secuencial con actualizaciones de la cola después de cada fichero es aceptable.