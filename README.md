# ExploradorIntegrado_GPS_v16
# ExploradorDeArchivos

Aplicación de escritorio desarrollada en C# y .NET 8 con Windows Forms que integra herramientas avanzadas para la gestión, visualización, edición y procesamiento de archivos en un único entorno.

## Características principales

* Explorador de archivos avanzado.
* Visor y editor de archivos integrado.
* Reproductor MP3 con metadatos y letras.
* Reproductor MP4 basado en VLC.
* Captura de cámara en tiempo real.
* Grabación de audio.
* Editor de imágenes con soporte GPS.
* Limpieza de datos mediante Inteligencia Artificial.
* Migración de datos a bases de datos.
* Envío de archivos por correo electrónico.
* Exportación entre múltiples formatos.

## Tecnologías utilizadas

* C#
* .NET 8
* Windows Forms
* NAudio
* TagLib#
* LibVLCSharp
* OpenCvSharp4
* WebView2
* APIs REST
* Spotify API

## Arquitectura del proyecto

El proyecto utiliza el patrón de clases parciales para separar responsabilidades dentro de cada formulario.

### Componentes principales

* Form1 – Explorador de archivos principal.
* FormVisorArchivo – Visor y editor integrado.
* FormPlayerMP3 – Reproductor de audio.
* FormPlayerMP4 – Reproductor de video.
* FormCamara – Captura de cámara.
* FormGrabadorAudio – Grabadora de audio.
* FormEditorImagen – Editor de imágenes.
* FormLimpiezaDatos – Limpieza de datos con IA.
* FormMigrarDatos – Migración de datos.
* FormEnviarCorreo – Compartir archivos por correo.

## Funcionalidades

### Explorador de archivos

* Navegación con historial.
* Accesos rápidos.
* Drag & Drop.
* Operaciones copiar, cortar y pegar.
* Menús contextuales.
* Caché de directorios.

### Multimedia

* Reproducción MP3.
* Reproducción MP4.
* Captura de fotografías.
* Grabación de video.
* Grabación de audio.

### Edición y procesamiento

* Edición de imágenes.
* Filtros gráficos.
* Limpieza inteligente de datos.
* Migración a bases de datos.

## Formatos soportados

| Formato | Conversión          |
| ------- | ------------------- |
| DOCX    | PDF, TXT, RTF, HTML |
| XLSX    | CSV, PDF, XML       |
| CSV     | XLSX, JSON, SQL     |
| JSON    | CSV, XLSX, PDF      |
| PPTX    | PDF, PNG, JPG       |
| PDF     | DOCX, TXT, PNG      |

## Dependencias

Instalar mediante NuGet:

* NAudio
* TagLibSharp
* LibVLCSharp
* OpenCvSharp4
* Microsoft.Web.WebView2

## Requisitos del sistema

* Windows 10 u 11
* .NET 8 Runtime
* Microsoft Edge WebView2 Runtime
* Cámara compatible (opcional)
* Micrófono compatible (opcional)

## Instalación

1. Clonar el repositorio:

```bash
git clone https://github.com/cristofer338/ExploradorDeArchivos.git
```

2. Abrir la solución en Visual Studio.

3. Restaurar paquetes NuGet.

4. Compilar y ejecutar.

## Estructura del proyecto

```text
ExploradorDeArchivos/
│
├── Program.cs
├── Form1.cs
├── FormVisorArchivo.cs
├── FormPlayerMP3.cs
├── FormPlayerMP4.cs
├── FormCamara.cs
├── FormGrabadorAudio.cs
├── FormEditorImagen.cs
├── FormLimpiezaDatos.cs
├── FormMigrarDatos.cs
├── FormEnviarCorreo.cs
├── AppColors.cs
├── AyudanteFormatoArchivo.cs
├── ProveedorIconosArchivo.cs
├── ServicioIndiceDirectorios.cs
└── UIStyler.cs
```

## Autor

Cristofer Alejandro Barboza Chavez

## Licencia

Este proyecto es de uso académico y educativo.
