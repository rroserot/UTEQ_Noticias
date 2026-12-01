
# UTEQ Noticias

![Kotlin](https://img.shields.io/badge/Kotlin-2.3.20-7F52FF?logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-API%2026+-3DDC84?logo=android&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3.5.0-3ECF8E?logo=supabase&logoColor=white)
![Glide](https://img.shields.io/badge/Glide-4.16.0-12613E)
![Estado](https://img.shields.io/badge/Estado-Funcional-success)

## Descripción

UTEQ Noticias es una aplicación móvil nativa Android
que permite consultar información institucional de la
Universidad Técnica Estatal de Quevedo.

La aplicación integra noticias, videos de resúmenes
semanales y revistas mensuales mediante el SDK de
Supabase para Kotlin, utilizando ListView con
adaptadores personalizados y la librería Glide para
la visualización de imágenes desde Internet.

Proyecto desarrollado con fines académicos.

## Capturas de la aplicación

<p align="center">
  <img src="screenshots/noticias.png" width="30%" alt="Noticias UTEQ"/>
  <img src="screenshots/videos.png" width="30%" alt="Videos UTEQ"/>
  <img src="screenshots/revistas.png" width="30%" alt="Revistas UTEQ"/>
</p>

<p align="center">
  Noticias institucionales · Resúmenes semanales · Revistas mensuales
</p>

## Funcionalidades

### Noticias institucionales

- Visualización de las últimas 10 noticias.
- Ordenamiento descendente por fecha de publicación.
- Categoría, titular, portada y fecha.
- Apertura de noticias en el navegador.

### Videos de resúmenes semanales

- Visualización de los últimos 10 videos.
- Título, miniatura y fecha de publicación.
- Botón de reproducción sobre la portada.
- Apertura mediante YouTube o navegador.

### Revistas mensuales

- Visualización de las últimas 10 ediciones.
- Ordenamiento descendente por año y mes.
- Portada ubicada en el lado izquierdo.
- Información y enlace PDF en el lado derecho.

### Características adicionales

- Navegación inferior entre las tres secciones.
- Diseño con colores institucionales.
- Tarjetas con esquinas redondeadas.
- Icono personalizado de la aplicación.
- Indicadores de carga.
- Manejo de errores de conexión.
- Opción para reintentar las consultas.

## Tecnologías utilizadas

| Tecnología | Versión |
|---|---|
| Kotlin | 2.3.20 |
| Android SDK | 36 |
| Android mínimo | API 26 |
| Gradle Wrapper | 8.13 |
| Android Gradle Plugin | 8.13.2 |
| JDK | 21 |
| Supabase Kotlin SDK | 3.5.0 |
| Glide | 4.16.0 |
| PostgreSQL | Supabase |
| XML | Interfaces gráficas |

## Arquitectura de la aplicación

La aplicación mantiene una separación entre la
recuperación de datos, los modelos, los adaptadores
personalizados y las interfaces gráficas.

    Supabase
        |
        v
    SupabaseConnection
        |
        v
    PublicacionesRepository
        |
        v
    MainActivity
        |
        +-- NoticiasAdapter
        +-- VideosAdapter
        +-- RevistasAdapter
        |
        v
    ListView + Glide + Intent

## Estructura del proyecto

    UTEQ_Noticias/
    ├── app/
    │   └── src/main/
    │       ├── java/ec/edu/uteq/noticias/
    │       │   ├── data/
    │       │   │   ├── model/
    │       │   │   ├── PublicacionesRepository.kt
    │       │   │   └── SupabaseClient.kt
    │       │   ├── MainActivity.kt
    │       │   ├── NoticiasAdapter.kt
    │       │   ├── VideosAdapter.kt
    │       │   ├── RevistasAdapter.kt
    │       │   └── PublicationViews.kt
    │       ├── res/
    │       │   ├── drawable/
    │       │   ├── layout/
    │       │   └── values/
    │       └── AndroidManifest.xml
    ├── gradle/
    ├── supabase/
    │   ├── 01_schema.sql
    │   └── 02_security.sql
    ├── local.properties.example
    └── README.md

## Base de datos

La aplicación utiliza PostgreSQL mediante Supabase.

| Tabla | Registros de prueba | Registros visibles |
|---|---:|---:|
| noticias | 11 | 10 |
| videos_youtube | 13 | 10 |
| revistas | 12 | 10 |
| Total | 36 | 30 |

Las consultas aplican el ordenamiento y el límite
directamente desde Supabase.

Las portadas de las revistas se almacenan en
Supabase Storage, dentro del bucket público
portadas-revistas.

## Instalación y configuración

### Requisitos

- Android Studio.
- JDK 21.
- Android SDK Platform 36.
- Android Build-Tools 36.0.0.
- Dispositivo Android 8.0 o superior.
- Conexión a Internet.
- Proyecto configurado en Supabase.

### Clonar el repositorio

```bash
git clone https://github.com/rroserot/UTEQ_Noticias.git
```

Abrir la carpeta del proyecto en Android Studio.

### Configurar Supabase

Crear un proyecto en Supabase y ejecutar los
siguientes scripts en el editor SQL:

1. [01_schema.sql](supabase/01_schema.sql)
2. [02_security.sql](supabase/02_security.sql)

Mantener habilitada la Data API para el esquema
public y cargar los registros correspondientes.

Crear el bucket público portadas-revistas para
almacenar las imágenes de las revistas.

### Configurar la conexión

Agregar las siguientes propiedades al archivo
local.properties:

```properties
SUPABASE_URL=https://TU_PROYECTO.supabase.co
SUPABASE_KEY=TU_CLAVE_PUBLICA
```

Utilizar únicamente una clave Publishable o anon.

El archivo local.properties está excluido del
control de versiones mediante .gitignore.

No utilizar claves secretas ni service_role dentro
de la aplicación Android.

### Ejecutar la aplicación

1. Sincronizar las dependencias de Gradle.
2. Seleccionar un dispositivo físico o emulador.
3. Ejecutar la configuración app.

### Generar APK

En Windows:

```powershell
.\gradlew.bat :app:assembleDebug
```

En Linux o macOS:

```bash
./gradlew :app:assembleDebug
```

Ruta del APK:

    app/build/outputs/apk/debug/app-debug.apk

## Validación funcional

Las pruebas se realizaron en un emulador Android.

| Prueba | Resultado |
|---|---|
| Conexión con Supabase | Correcto |
| Recuperación de 10 noticias | Correcto |
| Recuperación de 10 videos | Correcto |
| Recuperación de 10 revistas | Correcto |
| Visualización de imágenes | Correcto |
| Ordenamiento descendente | Correcto |
| Apertura de noticias | Correcto |
| Reproducción de videos | Correcto |
| Visualización de revistas PDF | Correcto |
| Manejo de errores de conexión | Correcto |
| Recuperación mediante Reintentar | Correcto |

### Validación mediante Logcat

Filtro utilizado:

    tag:UTEQSupabase

Resultados obtenidos:

    NEWS: 10 registros
    VIDEOS: 10 registros
    MAGAZINES: 10 registros

### Evidencia de recuperación de datos

<p align="center">
  <img src="screenshots/logcat.png" width="100%" alt="Validación mediante Logcat"/>
</p>


Fecha de validación: 1 de diciembre de 2026.

## Fuentes de información

- [Portal institucional UTEQ](https://www.uteq.edu.ec/)
- [Canal oficial de YouTube](https://www.youtube.com/@UTEQCHANNEL)
- [Informativos institucionales](https://www.uteq.edu.ec/es/comunicacion/informativos)

Las noticias, videos, portadas, logotipos y revistas
pertenecen a sus respectivos titulares.

## Créditos


Adaptación realizada con fines académicos en el
contexto de la Universidad Técnica Estatal de Quevedo.

Este proyecto no representa una aplicación oficial
publicada por la universidad.

---

Universidad Técnica Estatal de Quevedo — Ecuador, 2026.
