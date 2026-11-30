# App en Kotlion sobre el Informativo UTEQ

<p align="center">
  <strong>Informativo UTEQ</strong><br>
  Aplicación móvil Android desarrollada en <strong>Kotlin y XML</strong> para consultar noticias, revistas institucionales y resúmenes semanales de la Universidad Técnica Estatal de Quevedo.
</p>

<p align="center">
  <img src="docs/imagenes/01-portada-proyecto.png" alt="Portada: proyecto Informativo UTEQ en Android Studio y vista de bienvenida" width="100%">
</p>
<p align="center"><sub><strong>Figura 1.</strong> Portada del proyecto y vista general de la aplicación.</sub></p>

<p align="center">
  <img alt="Android" src="https://img.shields.io/badge/Plataforma-Android-3DDC84?logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Lenguaje-Kotlin-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Backend-Supabase-3FCF8E?logo=supabase&logoColor=white">
  <img alt="IDE" src="https://img.shields.io/badge/IDE-Android%20Studio-3DDC84?logo=androidstudio&logoColor=white">
</p>

## Descripción del proyecto

**Informativo UTEQ** es una aplicación móvil Android creada para centralizar el acceso a publicaciones y novedades de la **Universidad Técnica Estatal de Quevedo (UTEQ)**. Presenta la información mediante tarjetas visuales con títulos, imágenes y botones de acceso a los contenidos originales.

El proyecto fue elaborado para la asignatura **Sistemas Móviles y Ubicuos**, como una actividad de desarrollo de aplicaciones móviles con **ListView y SDK de Supabase**. La interfaz fue implementada con **Kotlin** y diseños **XML** en Android Studio; los registros se consultan desde Supabase y los enlaces llevan a las publicaciones institucionales y a videos en YouTube.

> **Alcance:** proyecto académico de consulta y visualización de información institucional. No representa una aplicación oficial publicada por la UTEQ.

## Funcionalidades principales

| Módulo | Funcionalidad |
|---|---|
| **Inicio** | Menú de bienvenida con accesos a Noticias, Revistas y Resumen semanal. |
| **Noticias UTEQ** | Presenta titulares, categorías, fechas, imágenes y botones para abrir la noticia original. |
| **Revistas UTEQ** | Muestra revistas institucionales en tarjetas, con portadas y enlaces para consultar las publicaciones. |
| **Resumen semanal** | Lista videos relacionados con las actividades de la UTEQ y permite abrir sus enlaces en YouTube. |
| **Navegación** | Permite entrar a cada módulo y regresar al menú principal. |
| **Contenido remoto** | Recupera datos desde Supabase, evitando incorporar manualmente todos los registros dentro de la interfaz. |

## Tecnologías utilizadas

| Tecnología | Uso en el proyecto |
|---|---|
| **Android Studio** | Entorno de desarrollo, ejecución y depuración. |
| **Kotlin** | Lógica de la aplicación, actividades, modelos y repositorios. |
| **XML** | Diseño de pantallas, estilos visuales y componentes de interfaz. |
| **Supabase** | Base de datos y consulta de contenido remoto. |
| **Supabase Storage** | Alojamiento de imágenes de portada y obtención de sus URL públicas. |
| **YouTube** | Plataforma de destino para visualizar los resúmenes semanales. |
| **Gradle (Kotlin DSL)** | Configuración y compilación del proyecto Android. |

## Proceso de desarrollo y evidencias

Las siguientes capturas se presentan **en orden cronológico de documentación, del 1 al 12**, desde la configuración de Supabase hasta las pruebas de las interfaces terminadas.

### 1. Configuración de Supabase

Se creó el proyecto de Supabase y, mediante su **SQL Editor**, se definieron las tablas requeridas para almacenar la información de noticias, revistas y videos.

<p align="center"><img src="docs/imagenes/02-creacion-tablas-supabase.png" alt="Creación de las tablas en Supabase SQL Editor" width="100%"></p>
<p align="center"><sub><strong>Figura 2.</strong> Creación de tablas mediante sentencias SQL en Supabase.</sub></p>

Después de crear las tablas, se registraron los contenidos y sus enlaces. La captura siguiente muestra los registros de `public.noticias` en **Table Editor**.

<p align="center"><img src="docs/imagenes/03-registros-tabla-noticias.png" alt="Registros de noticias almacenados en Supabase" width="100%"></p>
<p align="center"><sub><strong>Figura 3.</strong> Información cargada en una de las tablas de Supabase.</sub></p>

Las tablas utilizadas en el proyecto son:

| Tabla | Contenido gestionado |
|---|---|
| `public.noticias` | Noticias, categorías, titulares, imágenes, fechas y enlaces. |
| `public.revistas` | Revistas institucionales, portadas, periodos de publicación y enlaces. |
| `public.videos_youtube` | Registros y enlaces de videos de resumen semanal. |

#### Almacenamiento de portadas

Dado que algunas revistas no disponían de una URL de portada utilizable, sus imágenes se cargaron en el bucket `portadas-uteq` de **Supabase Storage** y se obtuvieron las URL necesarias para mostrar las portadas dentro de la aplicación.

<p align="center"><img src="docs/imagenes/04-storage-portadas-revistas.png" alt="Almacenamiento de portadas de revistas en Supabase Storage" width="100%"></p>
<p align="center"><sub><strong>Figura 4.</strong> Carga de imágenes de revistas para obtener sus URL desde Supabase Storage.</sub></p>

### 2. Creación del proyecto en Android Studio

Se creó el proyecto **`Noticias_Vd.Rs.Semanal_Revista`**, organizado con actividades, modelos y repositorios. La configuración de Gradle contempla la lectura de propiedades locales para la conexión con Supabase.

<p align="center"><img src="docs/imagenes/05-proyecto-android-studio.png" alt="Proyecto Noticias_Vd.Rs.Semanal_Revista en Android Studio" width="100%"></p>
<p align="center"><sub><strong>Figura 5.</strong> Proyecto Android y configuración inicial en Android Studio.</sub></p>

### 3. Diseño de la pantalla de bienvenida

La pantalla principal se desarrolló en `activity_main.xml` con una estructura desplazable, encabezado institucional y botones de acceso a las tres secciones. El diseño utiliza colores verdes institucionales, tarjetas blancas, bordes redondeados y espaciados uniformes.

<p align="center"><img src="docs/imagenes/06-desarrollo-pantalla-bienvenida.png" alt="Desarrollo de la pantalla de bienvenida de Informativo UTEQ" width="100%"></p>
<p align="center"><sub><strong>Figura 6.</strong> Diseño de la pantalla principal antes de ingresar a Noticias, Revistas y Resumen semanal.</sub></p>

### 4. Módulo de Revistas

Se desarrolló la interfaz de revistas con su actividad, modelo, repositorio y diseño XML. La aplicación muestra portadas y periodos de publicación, junto a un botón **«Leer revista»** que dirige a la publicación seleccionada.

<p align="center"><img src="docs/imagenes/07-desarrollo-interfaz-revistas.png" alt="Construcción de la interfaz de revistas en Android Studio" width="100%"></p>
<p align="center"><sub><strong>Figura 7.</strong> Creación de la interfaz de revistas.</sub></p>

En la vista terminada se muestran, lado a lado, la página original de una revista y la interfaz del módulo. Se comprobó que los enlaces utilizados permitieran consultar las publicaciones correspondientes.

<p align="center"><img src="docs/imagenes/08-revistas-terminadas-validacion.png" alt="Interfaz final de Revistas UTEQ y apertura de revista desde el enlace" width="100%"></p>
<p align="center"><sub><strong>Figura 8.</strong> Módulo de revistas terminado y evidencia de validación de enlaces.</sub></p>

### 5. Módulo de Noticias

Se implementó la pantalla de noticias para presentar, mediante tarjetas, imágenes, categorías, titulares y fechas. Cada tarjeta incluye el botón **«Leer noticia»**, con acceso al contenido correspondiente.

<p align="center"><img src="docs/imagenes/09-desarrollo-interfaz-noticias.png" alt="Construcción de la interfaz de Noticias UTEQ" width="100%"></p>
<p align="center"><sub><strong>Figura 9.</strong> Creación de la interfaz de noticias.</sub></p>

La versión terminada se contrastó con una publicación abierta en el sitio web de la UTEQ, como evidencia de la navegación y comprobación del enlace.

<p align="center"><img src="docs/imagenes/10-noticias-terminadas-validacion.png" alt="Interfaz de Noticias UTEQ y visualización de la noticia original" width="100%"></p>
<p align="center"><sub><strong>Figura 10.</strong> Interfaz de noticias terminada y verificación de enlaces.</sub></p>

### 6. Módulo de Resumen semanal

La sección de resumen semanal se desarrolló para presentar los videos de actividades de la universidad, con miniaturas y botones **«Ver resumen»** que abren el enlace de YouTube asociado.

<p align="center"><img src="docs/imagenes/11-desarrollo-resumen-semanal.png" alt="Desarrollo de la interfaz del Resumen semanal" width="100%"></p>
<p align="center"><sub><strong>Figura 11.</strong> Creación de la interfaz de Resumen semanal.</sub></p>

Como prueba funcional se revisó la visualización de las tarjetas y se abrió uno de los videos desde la aplicación. La captura muestra la pantalla terminada y la navegación hacia YouTube.

<p align="center"><img src="docs/imagenes/12-resumen-terminado-validacion.png" alt="Interfaz final del Resumen semanal y apertura de video en YouTube" width="100%"></p>
<p align="center"><sub><strong>Figura 12.</strong> Interfaz del resumen semanal terminada y evidencia de validación del enlace.</sub></p>

## Estructura del proyecto Android

La organización general de los archivos es la siguiente. La clase `SupabaseClient.kt` corresponde al cliente de conexión mostrado en las capturas del desarrollo.

```text
Noticias_Vd.Rs.Semanal_Revista/
├── .gitignore
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── local.properties                 # Archivo local: NO subir a GitHub
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
└── app/
    ├── build.gradle.kts
    ├── proguard-rules.pro
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml
        │   ├── java/com/example/noticias_vdrssemanal_revista/
        │   │   ├── MainActivity.kt
        │   │   ├── data/
        │   │   │   └── SupabaseClient.kt
        │   │   ├── ui/
        │   │   │   ├── NoticiasActivity.kt
        │   │   │   ├── RevistasActivity.kt
        │   │   │   └── ResumenActivity.kt
        │   │   ├── model/
        │   │   │   ├── Noticia.kt
        │   │   │   ├── Revista.kt
        │   │   │   └── VideoYoutube.kt
        │   │   └── repository/
        │   │       ├── NoticiaRepository.kt
        │   │       ├── RevistaRepository.kt
        │   │       └── VideoYoutubeRepository.kt
        │   └── res/
        │       ├── drawable/
        │       │   ├── bg_menu_card.xml
        │       │   └── bg_menu_header.xml
        │       ├── layout/
        │       │   ├── activity_main.xml
        │       │   ├── activity_noticias.xml
        │       │   ├── activity_revistas.xml
        │       │   └── activity_resumen.xml
        │       ├── mipmap-hdpi/
        │       ├── mipmap-mdpi/
        │       ├── mipmap-xhdpi/
        │       ├── mipmap-xxhdpi/
        │       ├── mipmap-xxxhdpi/
        │       ├── values/
        │       │   ├── colors.xml
        │       │   ├── strings.xml
        │       │   ├── themes.xml
        │       │   └── dimens.xml
        │       └── xml/
        └── test/
```

### Organización de Supabase Storage

Como referencia de organización, el bucket de portadas se divide por tipo de contenido:

```text
Supabase Storage/
└── portadas-uteq/
    ├── noticias/
    │   ├── noticia_1.jpg
    │   ├── noticia_2.jpg
    │   └── ...
    ├── revistas/
    │   ├── revista_enero_2026.png
    │   ├── revista_febrero_2026.png
    │   ├── revista_marzo_2026.png
    │   └── ...
    └── resumen-semanal/
        ├── resumen_semana_1.jpg
        ├── resumen_semana_2.jpg
        └── ...
```

> Los nombres anteriores son **ejemplos de organización** basados en la estructura proporcionada. La captura del Storage muestra las portadas de revistas almacenadas con nombres numerados como `1.png` y `10.png`.

## Arquitectura de funcionamiento

```mermaid
flowchart TD
    U[Usuario Android] --> APP[Informativo UTEQ - Kotlin + XML]
    APP --> R[Repositorios Kotlin]
    R --> DB[(Supabase: noticias, revistas y videos_youtube)]
    DB --> APP
    APP --> ST[Supabase Storage: imágenes de portadas]
    APP --> WEB[Noticias y revistas institucionales]
    APP --> YT[Videos en YouTube]
```

Los **modelos** representan los registros de contenido; los **repositorios** consultan la información remota; y las **actividades** gestionan la visualización y navegación entre las pantallas.

## Ejecución del proyecto

**Requisitos generales:** Android Studio, acceso a Internet, entorno Android configurado (emulador o dispositivo físico) y acceso a un proyecto Supabase con las tablas y contenidos necesarios. Las versiones mínimas de Android y de las dependencias deben consultarse en los archivos Gradle del código fuente.

1. Clona o descarga el repositorio y ábrelo en **Android Studio**.
2. Verifica la configuración en `app/build.gradle.kts` y sincroniza **Gradle**.
3. Configura en `local.properties` las propiedades que el proyecto espera para conectarse a Supabase. **Los nombres exactos de las propiedades deben coincidir con los definidos en el Gradle real**; este documento no presupone nombres ni valores de claves.
4. Comprueba que las tablas `noticias`, `revistas` y `videos_youtube` existan y contengan registros y enlaces válidos.
5. Ejecuta la aplicación en un emulador Android o en un teléfono físico con depuración USB habilitada.
6. Desde el menú principal, ingresa a los tres módulos y verifica la carga de tarjetas e imágenes y la apertura de sus enlaces.

### Seguridad antes de publicar en GitHub

- **No subas `local.properties` ni claves privadas** al repositorio. Comprueba que esté excluido mediante `.gitignore`.
- **Nunca incorpores una clave `service_role` de Supabase en la app Android**. Si se utiliza una clave pública de cliente, limita sus permisos mediante **Row Level Security (RLS)** y políticas apropiadas.
- El bucket público debe contener únicamente material previsto para acceso público. Revisa las políticas de lectura y evita publicar datos internos.
- Revisa los archivos y capturas antes de subirlos por si contienen credenciales, tokens, datos privados o URL sensibles.

## Ejemplo de interfaz XML

La pantalla de bienvenida utiliza `ScrollView`, un `LinearLayout` vertical, tarjetas diseñadas mediante `@drawable/bg_menu_card` y tres botones identificados por `btnNoticias`, `btnRevistas` y `btnResumen`.

<details>
<summary><strong>Ver fragmento del diseño XML de bienvenida</strong></summary>

```xml
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#F1F5FA"
    android:fitsSystemWindows="true"
    android:fillViewport="true">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:paddingStart="20dp"
        android:paddingEnd="20dp"
        android:paddingTop="24dp"
        android:paddingBottom="20dp">

        <!-- Las tarjetas incluyen los textos y botones de cada sección -->
        <Button
            android:id="@+id/btnNoticias"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Ver noticias"
            android:backgroundTint="#2E6B45" />

        <Button
            android:id="@+id/btnRevistas"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Ver revistas"
            android:backgroundTint="#2E6B45" />

        <Button
            android:id="@+id/btnResumen"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Ver resumen semanal"
            android:backgroundTint="#2E6B45" />
    </LinearLayout>
</ScrollView>
```

*Fragmento ilustrativo del XML compartido. El archivo `app/src/main/res/layout/activity_main.xml` contiene el diseño completo, incluido el encabezado y las tarjetas.*

</details>

## Pruebas realizadas

La documentación del proyecto registra pruebas manuales de:

- **Navegación:** acceso desde Inicio a Noticias, Revistas y Resumen semanal y retorno al menú.
- **Visualización:** carga y disposición de tarjetas, imágenes y textos en el dispositivo Android.
- **Integración:** consulta de los registros almacenados en Supabase.
- **Enlaces:** apertura de publicaciones originales de noticias y revistas y videos de YouTube desde sus botones.
- **Dispositivo físico:** ejecución de la aplicación mediante conexión USB y depuración desde Android Studio.

> Las capturas documentan comprobaciones funcionales de los enlaces seleccionados; no sustituyen una batería automatizada de pruebas ni garantizan la disponibilidad futura de sitios externos.

## Resultados

Se obtuvo una aplicación Android que reúne información institucional en tres apartados claramente diferenciados. El uso de Supabase permite almacenar y consultar información remota, mientras que la organización mediante modelos, repositorios y actividades facilita el mantenimiento del proyecto. Las pruebas documentadas muestran la interfaz funcional y la navegación hacia las publicaciones y los videos consultados.

## Créditos

- **Proyecto:** Informativo UTEQ.
- **Autor:** Rodríguez Sarmiento Jehiel Jeremías.
- **Institución:** Universidad Técnica Estatal de Quevedo (UTEQ).
- **Carrera:** Ingeniería en Telemática.
- **Asignatura:** Sistemas Móviles y Ubicuos.
- **Fecha de documentación:** 29 de noviembre de 2026.

**Nota:** los nombres, imágenes, noticias, revistas y videos institucionales pertenecen a sus respectivos titulares. Este repositorio documenta un ejercicio académico y no declara afiliación oficial con la universidad.
