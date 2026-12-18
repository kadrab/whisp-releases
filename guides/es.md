# Guía visual de Whisp

[English](en.md) · [Türkçe](tr.md) · **Español** · [Deutsch](de.md)

[← Volver a la página principal](../README.es.md) · **[Descargar la guía en PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-es.pdf)** · Whisp 0.3.0

Sigue en ocho pasos una reunión sobre la prueba de un portal para clientes, desde la configuración hasta la búsqueda de una decisión.

> La reunión, las respuestas de la IA y los datos del equipo son ficticios. Independientemente del idioma de la interfaz, las sugerencias se muestran en inglés con una explicación en turco y el resumen se genera en turco.

Pide permiso antes de transcribir. Deja **Audio del sistema** activado para incluir a los demás participantes. También puede captar el sonido de otras aplicaciones.

## 1. Elige el idioma al abrir Whisp

En la primera pantalla, elige **Español**. Pulsa **Siguiente** para explorar el panel en nueve pasos sin iniciar una grabación. Si prefieres empezar ya, pulsa **Omitir**.

<img src="../media/es/01-tour.png" width="624" alt="Primera tarjeta del recorrido de Whisp con el selector de idioma y los controles de navegación.">

Para repetir el recorrido, pulsa la **W** de la esquina superior izquierda. En **Ajustes → Audio → Idioma hablado** eliges el idioma de la reunión.

## 2. Descarga un modelo de Whisper

Ve a **Ajustes → Modelos → Modelos de Whisper → Explorar**. Elige **Small** en su versión **Multilingüe** y pulsa **Descargar y usar**. Whisp comprueba el archivo y activa el modelo automáticamente.

<img src="../media/es/02-whisper.png" width="616" alt="Biblioteca de Whisper con Small seleccionado, la variante multilingüe y el botón de descarga.">

Necesitas conexión para descargar el modelo. Si la transcripción se retrasa, prueba uno más pequeño, como **Base**.

## 3. Elige tu asistente

Instala Ollama por separado y descarga un modelo de chat local. En **Ajustes → Modelos**, selecciona **Ollama**, elige el modelo y pulsa **Elegir modelo**.

<img src="../media/es/03-assistant.png" width="480" alt="Ajustes de modelos con Ollama seleccionado y los modelos de chat locales disponibles.">

Por defecto se usa **Codex CLI**. También puedes elegir **Claude Code** (CLI) o una **API**. El asistente elegido prepara las sugerencias y los resúmenes.

## 4. Distingue las voces

En **Ajustes → Audio**, activa **Identificación de hablantes · pyannote**. Marca solo **Audio del sistema** para distinguir las voces de los demás participantes. Deja **Rendimiento** en **Automático**.

<img src="../media/es/04-audio.png" width="452" alt="El modo automático está activo y la identificación de hablantes se aplica solo al audio del sistema.">

Whisp numera las voces de cada canal por separado. Pulsa un número en la transcripción en directo para asignarle un nombre durante esa reunión.

## 5. Comparte el orden del día

Con el permiso de todos, deja **Audio del sistema** activado y pulsa **Iniciar**. Usa **Adjuntar notas** para añadir [pilot.md](pilot.md). Pulsa **Activar** y confirma con **Activar para esta reunión**.

<img src="../media/es/05-brief.png" width="624" alt="Panel de la reunión con el archivo pilot.md adjunto y la opción de activar las sugerencias.">

El asistente elegido recibe el archivo completo con cada solicitud de sugerencias. Usa un archivo Markdown en UTF-8 de hasta 32 KB.

## 6. Prepara tu intervención

Sigue la transcripción en directo. En **Sugerencias de IA**, Whisp te propone en inglés revisar juntos las solicitudes de soporte el lunes y explica la idea en turco. Pulsa **Nueva sugerencia** para ver otra opción.

<img src="../media/es/06-live.png" width="624" alt="Transcripción de la conversación sobre el portal con una sugerencia en inglés y su explicación en turco.">

Para recibir sugerencias automáticas, mantén activo el **Audio del sistema**. Tú decides qué decir y cuándo intervenir.

## 7. Repasa lo acordado

Pulsa **Finalizar** y, sin cerrar Whisp, elige **Resumen**. El resumen en turco recoge lo acordado. El viernes se invitará a 20 clientes a probar el portal. El lunes revisarás las solicitudes de soporte y compartirás los resultados.

<img src="../media/es/07-summary.png" width="624" alt="Chat con el resumen en turco de la prueba del portal y la revisión de las solicitudes de soporte.">

El resumen se guarda en el chat. Puedes preguntar quién revisará las solicitudes del lunes y qué tareas aún no tienen responsable.

## 8. Recupera una conversación

Pulsa el reloj para abrir **Reuniones**. Abre **Piloto del portal de clientes** y busca «Friday» en la transcripción. Usa **Añadir al chat** para citar una frase o **Exportar** para guardar todo el texto en un archivo .txt.

<img src="../media/es/08-archive.png" width="900" alt="La reunión del portal muestra dos coincidencias de Friday y botones para citar o exportar el texto.">

Puedes revisar la cita en el chat antes de enviarla. El asistente la recibe junto con tu pregunta.

## Más información sobre el uso de Whisp

### Historial en tu dispositivo

Whisp guarda las transcripciones de las últimas 50 reuniones con marcas de tiempo en una base de datos SQLite local sin cifrar. Los chats se conservan por separado. El historial no incluye grabaciones de audio.

### Notas automáticas en inglés

En **Ajustes → Modelos**, activa **Crear notas de reunión automáticamente**. Al finalizar una reunión con al menos cuatro fragmentos de transcripción, el asistente prepara en inglés un resumen con decisiones, tareas y próximos pasos. La opción está desactivada por defecto.

### Cómo resumir reuniones anteriores

El botón **Resumen** se aplica a la reunión en curso o a la que acabas de terminar en la misma sesión. Para resumir una anterior, ábrela en **Reuniones**, pulsa **Exportar** y pega el texto del archivo .txt en el chat. Si es muy largo, envíalo por partes.

### Qué recibe el asistente

El audio se transcribe en tu dispositivo. Según la función, un proveedor en línea puede recibir fragmentos de la conversación, tus notas o capturas de pantalla. Al pedir un resumen o activar las notas automáticas, puedes compartir la transcripción completa. Pide permiso antes de grabar o compartir contenido.

### Permisos en macOS

Mueve Whisp a Aplicaciones y ábrelo desde allí. Concede acceso al micrófono y a la grabación de pantalla y vuelve a Whisp. Si el permiso sigue sin confirmarse, pulsa **Mostrar en Finder** y comprueba que autorizaste esa misma copia en Ajustes del Sistema.

### Cómo cerrar Whisp

Pulsa **Finalizar** antes de salir para que Whisp procese las últimas palabras. La opción **Ocultar** deja la escucha activa. Para cerrar la aplicación, pulsa **×** o elige **Salir de Whisp** en el menú **…**.

---

[← Volver a la página principal](../README.es.md) · [Descargar la guía en PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-es.pdf)
