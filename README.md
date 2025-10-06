# 🎬 Editor de Video FFmpeg - Aplicación de Escritorio

Aplicación gráfica moderna para edición y conversión de vídeos usando **FFmpeg** como motor principal.  
Diseñada y desarrollada por **Francisco Bracamonte Bravo** con interfaz basada en `customtkinter`.

---

## 🚀 Características principales

- **Selección de archivos**  
  - Entrada: cualquier vídeo en formatos comunes (MP4, AVI, MKV, MOV, FLV, WMV, WebM, M4V).  
  - Salida: el usuario define nombre, ubicación y formato de exportación.

- **Modos de operación**  
  - **Recodificación**: permite aplicar cambios de codec, calidad, resolución, etc.  
  - **Copia rápida**: copia directa sin recodificar (ideal para cortes rápidos o cambio de contenedor sin pérdida de calidad).

- **Codecs de vídeo soportados**  
  - H.264 (`libx264`) – máxima compatibilidad.  
  - H.265/HEVC (`libx265`) – mayor compresión.  
  - VP9 (`libvpx-vp9`) – orientado a WebM.  
  - AV1 (`libaom-av1`) – última generación, mejor compresión pero más lento.  
  - Copy – copia sin recodificar.

- **Opciones de calidad y velocidad**  
  - Control de **CRF** (0–51).  
  - Selección de **preset** de velocidad de codificación (de ultrafast a veryslow).  
  - Información contextual para ayudarte a elegir el equilibrio entre calidad y tiempo.

- **Audio**  
  - Codecs disponibles: AAC, MP3, Opus, Vorbis o copia directa.  
  - Control de bitrate.  
  - Opción para eliminar el audio completamente.  

- **Corte de vídeo (trim)**  
  - Activar/desactivar recorte.  
  - Detección automática de duración del vídeo.  
  - Selección de inicio y fin con sliders interactivos.  
  - Visualización gráfica del segmento seleccionado.
  - Entrada manual en formato `HH:MM:SS`.  

- **Escalado y resolución**  
  - Activar/desactivar redimensionado.  
  - Presets comunes (360p, 480p, 720p, 1080p, 2K, 4K).  
  - Definición manual de ancho y alto personalizados.

- **Opciones avanzadas**  
  - Cambiar FPS (24, 25, 30, 50, 60).  
  - Ajustar número de hilos de CPU usados por FFmpeg.  
  - Definir bitrate de vídeo manualmente.

- **Vista previa del comando FFmpeg**  
  - Se muestra el comando completo que se ejecutará.  
  - Opción para copiar al portapapeles.

- **Proceso y feedback en tiempo real**  
  - Barra de progreso animada.  
  - Información de tiempo procesado.  
  - Mensajes de estado (procesando, error, completado).  
  - Ventanas emergentes con avisos y resultados.

---

## 📚 Guía rápida de uso

1. **Selecciona el archivo de entrada**.  
2. Define la **ruta y nombre de salida**.  
3. Elige entre:
   - **Recodificación** si quieres cambiar calidad, codec, resolución o aplicar filtros.  
   - **Copia rápida** si solo necesitas cortar o cambiar contenedor.  
4. Configura las secciones opcionales:
   - Codec de vídeo, CRF y preset.  
   - Codec de audio y bitrate.  
   - Activar recorte con sliders o tiempos manuales.  
   - Cambiar resolución con presets o manual.  
   - Ajustes avanzados de FPS, hilos de CPU y bitrate de vídeo.  
5. Revisa la **vista previa del comando** que se ejecutará.  
6. Pulsa **Procesar Video** y espera a que finalice.  
7. El resultado se guardará en la ubicación seleccionada.  

---

## 🧑‍💻 Autor

Aplicación creada por **Francisco Bracamonte Bravo**.  
🔗 GitHub: [Franbbbm](https://github.com/Franbbbm)
