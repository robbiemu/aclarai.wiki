# Tarea: Implementar un plugin para los ficheros de conversación exportados de Claude

## Descripción
Desarrollar un plugin dedicado para el sistema de importación de aclarai que pueda parsear el fichero `conversations.json` exportado desde Claude.ai. El plugin debe entender la estructura de la exportación, que consiste en una lista de objetos de conversación, y convertir cada conversación individual en un `MarkdownOutput` separado, preservando el `uuid` único de cada conversación en los metados del fichero Tier 1 resultante.

## Recursos de Referencia
-   **Guía del Sistema de Plugins (`docs/guides/plugin_system_guide.md`):** Esta tarea debe seguir los patrones de desarrollo y registro descritos en esta guía.
-   **Esquema de Exportación de Claude:** El plugin debe manejar la estructura JSON descrita a continuación.

## Alcance

### Incluido
-   **Creación del Fichero del Plugin:**
    -   Crear un nuevo fichero de plugin en `shared/aclarai_shared/plugins/claude_plugin.py`.
-   **Implementación de la Interfaz `Plugin`:**
    -   **Estructura del Fichero de Origen:** El plugin debe estar diseñado para manejar un array JSON como estructura raíz. Cada objeto en el array representa una conversación con la siguiente estructura clave:
        ```json
        [
          {
            "uuid": "string", // ID único de la conversación
            "name": "string", // Título de la conversación
            "created_at": "datetime",
            "chat_messages": [
              {
                "uuid": "string", // ID único del mensaje
                "text": "string", // Contenido principal del mensaje
                "sender": "human" | "assistant",
                "created_at": "datetime",
                "content": [ ... ], // Contenido estructurado (ignorar por ahora)
                "attachments": [ ... ] // Adjuntos (ignorar por ahora)
              }
            ]
          }
        ]
        ```
    -   **`can_accept(raw_input: str) -> bool`:** Implementar la lógica para identificar de manera fiable este formato. Debe verificar que el `raw_input` es un array JSON y que los objetos dentro del array contienen las claves esperadas (`uuid`, `name`, `chat_messages`).
    -   **`convert(raw_input: str, path: Path) -> List[MarkdownOutput]`:** Implementar la lógica de conversión que:
        -   Parsea el array JSON.
        -   Itera sobre cada objeto de conversación en el array.
        -   Para cada conversación, genera un `MarkdownOutput` separado.
        -   **Extrae el `uuid` de la conversación y lo almacena en el `plugin_metadata` del `MarkdownOutput` bajo la clave `conversation_uuid`.**
        -   Itera sobre la lista `chat_messages` para reconstruir el flujo de la conversación.
        -   Mapea el campo `sender` (`human`, `assistant`) a los nombres de los hablantes.
        -   Extrae el contenido del mensaje, priorizando el campo `text` de cada `ChatMessageObject`.
        -   Extrae los metadatos relevantes (`name` como título, `created_at`).
-   **Registro del Plugin para Descubrimiento Automático:**
    -   Modificar el fichero `shared/pyproject.toml` para registrar el nuevo plugin bajo el grupo de `entry_points` `aclarai.plugins`.
-   **Tests Unitarios:**
    -   Crear tests para el nuevo plugin.
    -   Validar que `can_accept()` y `convert()` funcionen como se espera, y que el `conversation_uuid` se extraiga y almacene correctamente.

### Excluido
-   Archivos adjuntos.
-   El parseo del contenido estructurado complejo dentro del campo `content` de los mensajes (e.g., `tool_use`, `tool_result`, `citations`). El plugin se centrará en el campo `text`.
-   El manejo de `attachments` o `files` dentro de los mensajes.
-   La creación de una interfaz de usuario específica; se utilizará el panel de importación existente.

## Criterios de Aceptación
-   El nuevo plugin de Claude está implementado y registrado correctamente a través de `entry_points`.
-   Al importar un fichero `conversations.json` de Claude, el plugin de Claude es seleccionado automáticamente por el `ImportOrchestrator`.
-   El plugin extrae correctamente cada objeto de conversación del array JSON como un `MarkdownOutput` separado.
-   Cada `MarkdownOutput` generado contiene el `conversation_uuid` original dentro de su `plugin_metadata`.
-   El fichero Tier 1 final escrito en el vault contiene el comentario `<!-- aclarai:plugin_metadata={"conversation_uuid": "...", ...} -->`.
-   Todos los tests unitarios para el nuevo plugin pasan.

## Dependencias (estas son particularmente las cosas en este EPIC que necesitan ser hechas)
-   Ninguna. Esta tarea es autocontenida y se basa en la arquitectura del sistema de plugins existente.

## Entregables
-   Nuevo fichero de plugin: `shared/aclarai_shared/plugins/claude_plugin.py`.
-   Nuevos tests unitarios para el plugin de Claude.
-   Fichero modificado: `shared/pyproject.toml` con la nueva entrada de registro del plugin.

## Estimación de Esfuerzo (en días)
-   1.5 días

## Riesgos y Mitigaciones
-   **Riesgo:** El formato de exportación de Claude podría cambiar en el futuro.
    -   **Mitigación:** La lógica de `can_accept()` se basará en varias claves estructurales (`uuid`, `name`, `chat_messages`) para ser más resiliente a cambios menores. La documentación del plugin incluirá una nota sobre la versión del formato de exportación con la que fue probado.
-   **Riesgo:** Ficheros de exportación muy grandes (24MB+) podrían causar problemas de memoria durante el parseo.
    -   **Mitigación:** La lectura del fichero completo en memoria es el comportamiento estándar del `ImportOrchestrator`. Si esto se convierte en un problema, se podría considerar una refactorización futura para usar un parser de JSON en streaming, pero para el alcance inicial, el enfoque actual es aceptable. Se añadirá logging para advertir sobre ficheros de gran tamaño.