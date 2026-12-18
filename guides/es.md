# Guía visual de Whisp

[English](en.md) · [Türkçe](tr.md) · **Español** · [Deutsch](de.md) · [Français](fr.md)

[← Volver a la página principal](../README.es.md) · **[Descargar la guía en PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-es.pdf)** · Whisp 0.3.0

Sigue en diez pasos una reunión sobre la prueba de un portal para clientes, desde la configuración hasta la búsqueda de una decisión.

> La reunión, las respuestas de la IA y los datos del equipo son ejemplos. La conversación es en inglés y las traducciones aparecen en español. El asistente usa el idioma predeterminado de cada función.

Pide permiso antes de transcribir. Deja **Audio del sistema** activado para incluir a los demás participantes. También puede captar el sonido de otras aplicaciones.

## 1. Elige el idioma de la interfaz

Al abrir Whisp por primera vez, verás la interfaz en turco. Elige **Español** en la primera tarjeta y pulsa **Siguiente**. El recorrido de nueve pasos te muestra el panel sin iniciar una grabación.

<img src="../media/es/01-tour.png" width="624" alt="La primera tarjeta del recorrido destaca los ajustes y muestra el selector de idioma de la interfaz.">

Pulsa **Omitir** o **Esc** para salir del recorrido. Puedes repetirlo con la **W** de la esquina superior izquierda.

## 2. Descarga un modelo de Whisper

Ve a **Ajustes → Modelos → Modelos de Whisper → Explorar**. Elige **Small** en su versión **Multilingüe** y pulsa **Descargar y usar**. Whisp comprueba el archivo y activa el modelo.

<img src="../media/es/02-whisper.png" width="616" alt="Biblioteca de Whisper con la variante multilingüe de Small seleccionada y el botón de descarga.">

Whisper detecta el idioma del micrófono y del audio del sistema de forma automática. Los modelos con .en en el nombre solo reconocen inglés.

## 3. Elige tu asistente

Whisp usa **Codex CLI** por defecto. Para trabajar con **Ollama**, instálalo por separado y descarga un modelo de chat local. En **Ajustes → Modelos**, elige **Ollama**, selecciona el modelo y pulsa **Elegir modelo**.

<img src="../media/es/03-assistant.png" width="480" alt="Pestaña de modelos con Ollama seleccionado y dos modelos de chat locales disponibles.">

También puedes usar la CLI de **Claude Code** o una **API**. El asistente elegido se encarga de las traducciones, las sugerencias y los resúmenes.

## 4. Configura los dos idiomas

En **Ajustes → Audio → Idiomas**, elige **Español** en **Idioma de traducción**. Deja **Idioma de la IA** en **Automático** y pulsa **Listo**. Activarás la traducción durante la reunión.

<img src="../media/es/04-languages.png" width="480" alt="La pestaña Idiomas muestra Español para la traducción y Automático para las respuestas de la IA.">

Cada lista ofrece 100 idiomas. Puedes elegirlos por separado o dejar la IA en **Automático** para usar el idioma predeterminado de cada función.

## 5. Distingue las voces de la llamada

En **Ajustes → Audio → Transcripción**, activa **Identificación de hablantes · pyannote**. Marca solo **Audio del sistema** y deja **Micrófono** sin marcar.

<img src="../media/es/04-audio.png" width="480" alt="Pestaña Transcripción con la identificación de hablantes activada solo para el audio del sistema.">

Whisp numera las voces de los demás participantes. Pulsa un número para asignarle un nombre. Tu micrófono sigue apareciendo como **Tú**.

## 6. Comparte el orden del día

Pulsa **Iniciar** y usa **Adjuntar notas** para añadir [pilot.md](pilot.md). Pulsa **Activar** y confirma con **Activar para esta reunión**. El asistente recibe el archivo completo y el texto reciente con cada solicitud de sugerencias.

<img src="../media/es/05-brief.png" width="624" alt="Whisp pide permiso para que Ollama use pilot.md y el texto reciente al generar sugerencias.">

Usa un archivo Markdown en UTF-8 de hasta 32 KB. Adjuntarlo no activa las sugerencias. Whisp retira el adjunto al finalizar la reunión.

## 7. Activa la traducción en directo

En el panel de la reunión, pulsa **Traducir**. Comprueba el idioma y el asistente, y pulsa **Activar en esta reunión**. El asistente solo traduce las líneas nuevas una vez que el texto es definitivo.

<img src="../media/es/05-consent.png" width="624" alt="Solicitud de permiso para traducir al español en el dispositivo con Ollama.">

La traducción y las sugerencias requieren permisos distintos. Las traducciones se borran al desactivarlas o al finalizar la reunión y no se archivan.

## 8. Prepara tu intervención

En **Transcripción en vivo** verás la traducción al español bajo cada frase en inglés. En modo **Automático**, la IA explica la idea en turco y propone una frase en inglés para revisar las solicitudes de soporte el lunes.

<img src="../media/es/06-live.png" width="624" alt="Conversación en inglés traducida al español, con una explicación en turco y una pregunta en inglés sobre la revisión del lunes.">

Pulsa **Nueva sugerencia** para pedir otra idea. Tú decides cómo intervenir. Whisp no habla ni envía mensajes en tu nombre.

## 9. Repasa lo acordado

Pulsa **Finalizar** y luego **Resumen** en la misma sesión. Con **Idioma de la IA** en **Automático**, el resumen aparece en turco. El viernes se invitará a 20 clientes y el lunes revisarás las solicitudes de soporte.

<img src="../media/es/07-summary.png" width="624" alt="Resumen en turco de las invitaciones del viernes al portal y la revisión de solicitudes del lunes.">

El resumen se guarda en el chat. Puedes preguntar quién se encargará de cada tarea o qué queda por decidir.

## 10. Busca la frase original

Abre **Reuniones** con el reloj. En **Piloto del portal de clientes**, busca «Friday» en la transcripción para ver las dos coincidencias. Pulsa **Añadir al chat** para citar o **Exportar** para guardar el texto en .txt.

<img src="../media/es/08-archive.png" width="900" alt="Dos coincidencias de Friday en la transcripción del piloto y opciones para citar o exportar.">

El asistente recibe la cita cuando envías tu pregunta. Prueba con «¿Se confirmó el viernes o solo se propuso como fecha?»

## Otros ajustes de audio

### Ajusta el rendimiento

En **Ajustes → Audio → Rendimiento**, deja **Automático**. Si hay retrasos, Whisp reduce primero las vistas previas y luego el análisis de voces. La comparación de voces se realiza en tu dispositivo.

<img src="../media/es/performance.png" width="480" alt="Pestaña Rendimiento con el perfil automático y los ajustes de vista previa y procesador.">

### Configura las diapositivas

En **Ajustes → Audio → Diapositivas**, activa **Seguir diapositivas** solo con permiso. Cuando cambia la pantalla, el asistente puede recibir una captura y el texto reciente. Ajusta la frecuencia en **Intervalo (ms)**.

<img src="../media/es/slides.png" width="480" alt="Pestaña Diapositivas con el control de seguimiento y el intervalo entre comprobaciones.">

## Más información sobre el uso de Whisp

### Qué se guarda en tu dispositivo

Whisp guarda las transcripciones de las últimas 50 reuniones con marcas de tiempo en whisp-local.sqlite3, una base de datos local sin cifrar. Los chats se guardan por separado. El historial y los archivos exportados contienen la transcripción original. Las traducciones son temporales y el historial no incluye grabaciones de audio.

### Notas automáticas de la reunión

En **Ajustes → Modelos**, activa **Crear notas de reunión automáticamente**. Al terminar una reunión con al menos cuatro fragmentos de transcripción, el asistente prepara notas con decisiones, tareas y próximos pasos. Con **Idioma de la IA** en **Automático**, las notas se redactan en inglés. Si eliges otro idioma, se usará tanto para las notas como para los resúmenes.

### Cómo resumir reuniones anteriores

El botón **Resumen** se aplica a la reunión en curso o a la que acabas de terminar en la misma sesión. Para resumir una anterior, ábrela en **Reuniones**, pulsa **Exportar** y pega el texto del archivo .txt en el chat. Si es muy largo, envíalo por partes.

### Qué recibe el asistente

Whisper transcribe el audio en tu dispositivo. Con un modelo local de Ollama también puedes traducir, recibir sugerencias y resumir sin conexión. Un asistente en línea recibe las nuevas líneas definitivas para traducirlas y el archivo adjunto completo para las sugerencias. Los resúmenes y las notas automáticas pueden requerir la transcripción completa. Pide permiso antes de transcribir o compartir contenido.

### Permisos en macOS

Mueve Whisp a Aplicaciones y ábrelo desde allí. Concede acceso al micrófono y a la grabación de pantalla y vuelve a Whisp. Si el permiso sigue sin confirmarse, pulsa **Mostrar en Finder** y comprueba que autorizaste esa misma copia en Ajustes del Sistema.

### Cómo cerrar Whisp

Pulsa **Finalizar** antes de salir para que Whisp procese las últimas palabras. La opción **Ocultar** deja la escucha activa. Para cerrar la aplicación, pulsa **×** o elige **Salir de Whisp** en el menú **…**.

---

[← Volver a la página principal](../README.es.md) · [Descargar la guía en PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-es.pdf)
