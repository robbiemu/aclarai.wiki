# Tarea: Implementar un plugin para los formatos de exportación de OpenWebUI

## Descripción
Desarrollar un **único y versátil plugin** para el sistema de importación de aclarai que pueda manejar tanto el formato de exportación `.json` como el `.txt` de OpenWebUI. El plugin contendrá una lógica de enrutamiento interna para identificar el formato específico y delegar el parseo al método de manejo apropiado, convirtiendo cada conversación en un `MarkdownOutput` separado.

## Recursos de Referencia
-   **Guía del Sistema de Plugins (`docs/guides/plugin_system_guide.md`):** El plugin debe seguir los patrones de desarrollo y registro descritos en esta guía.

## Alcance

### Incluido
-   **Creación del Fichero del Plugin:**
    -   Crear un único fichero de plugin en `shared/aclarai_shared/plugins/openwebui_plugin.py`.
-   **Implementación de la Interfaz `Plugin`:**
    -   **`can_accept(raw_input: str) -> bool`:** Implementar una lógica que devuelva `True` si el `raw_input` coincide con **cualquiera** de los formatos de exportación de OpenWebUI (JSON o TXT). Se deben utilizar métodos de ayuda privados (e.g., `_is_json_format`, `_is_txt_format`) para mantener el código limpio.
    -   **`convert(raw_input: str, path: Path) -> List[MarkdownOutput]`:** Implementar un "router" interno que:
        1.  Vuelve a verificar el formato del `raw_input` usando los mismos métodos de ayuda que `can_accept`.
        2.  Llama a un método de manejo privado (`_convert_json` o `_convert_txt`) basado en el formato detectado.
-   **Implementación de los Métodos de Manejo Privados:**
    -   **`_convert_json(...)`:**
        -   Debe manejar la estructura de array JSON que contiene un objeto con una clave `chats`.
        -   Extrae el `id` de cada conversación y lo almacena en `plugin_metadata` como `chat_id`.
    -   **`_convert_txt(...)`:**
        -   Debe manejar el formato de texto plano con cabeceras `### SPEAKER`.
        -   Debe ignorar y eliminar los bloques `<details>` que contienen los "thoughts" del asistente.
        -   Debe generar un `source_id` único para la conversación basado en un hash del contenido del fichero.
-   **Registro del Plugin para Descubrimiento Automático:**
    -   Modificar el fichero `shared/pyproject.toml` para registrar el **único** `OpenWebUIPlugin` bajo el grupo de `entry_points` `aclarai.plugins`.
-   **Tests Unitarios:**
    -   Crear tests que validen que el plugin único `can_accept()` y `convert()` funcionan correctamente para ambos formatos de fichero.

### Excluido
-   El manejo de `attachments` o `files` dentro de los mensajes para ambos formatos.
-   El parseo del contenido de los "thoughts" del asistente dentro de los bloques `<details>` en el formato TXT.
-   La creación de una interfaz de usuario específica; se utilizará el panel de importación existente.

## Criterios de Aceptación
-   El nuevo plugin `OpenWebUIPlugin` está implementado y registrado correctamente a través de `entry_points`.
-   Al importar un fichero `.json` O `.txt` de OpenWebUI, el `OpenWebUIPlugin` es seleccionado.
-   El método `convert()` del plugin enruta correctamente a la lógica de parseo interna apropiada para cada formato.
-   El plugin extrae correctamente las conversaciones de ambos formatos, generando `MarkdownOutput` con los `source_id` apropiados.
-   Todos los tests unitarios para el plugin único pasan, cubriendo ambos escenarios de formato.

## Dependencias (estas son particularmente las cosas en este EPIC que necesitan ser hechas)
-   Ninguna. Esta tarea es autocontenida y se basa en la arquitectura del sistema de plugins existente.

## Entregables
-   Nuevo fichero de plugin: `shared/aclarai_shared/plugins/openwebui_plugin.py`.
-   Nuevos tests unitarios para el plugin, cubriendo ambos formatos.
-   Fichero modificado: `shared/pyproject.toml` con la nueva y única entrada de registro del plugin.

## Estimación de Esfuerzo (en días)
-   2 días

## Riesgos y Mitigaciones
-   **Riesgo:** La lógica de detección de formato en `can_accept` y en el router de `convert` podría divergir, causando bugs.
    -   **Mitigación:** La lógica de detección para cada formato se encapsulará en métodos de ayuda privados (e.g., `_is_json_format()`, `_is_txt_format()`) que serán llamados tanto por `can_accept` como por el router en `convert`, asegurando que la lógica no se duplique y se mantenga consistente.
-   **Riesgo:** El formato de exportación de OpenWebUI podría cambiar en el futuro.
    -   **Mitigación:** La lógica de `can_accept()` se basará en patrones estructurales clave para ser resiliente a cambios menores. La documentación del plugin especificará las versiones del formato con las que fue probado.