<div align="center">

<img src="Nightly_Android/app/src/main/res/drawable/ic_moon_logo.png" alt="Nightly Logo" width="100"/>

# Nightly

### *Conecta, recuerda y comparte tu noche*

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Java](https://img.shields.io/badge/Language-Java-ED8B00?style=flat-square&logo=java&logoColor=white)](https://www.java.com)
[![Firebase](https://img.shields.io/badge/Backend-Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com)
[![React](https://img.shields.io/badge/Web-React%2019-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-24-7B3FF2?style=flat-square)](https://developer.android.com/studio/releases/platforms)
[![Version](https://img.shields.io/badge/Version-1.0-C01566?style=flat-square)](https://github.com)

</div>

---

## Descripción

**Nightly** es una aplicación móvil nativa para Android diseñada para conectar personas, gestionar eventos y controlar finanzas compartidas en el contexto de la vida nocturna y social. Combina una red social con herramientas de productividad personal: calendario inteligente, seguimiento de gastos y exploración geográfica de usuarios cercanos, todo bajo una estética oscura y moderna.

Accede a la web oficial y landing page del proyecto en: [nightly-best.vercel.app](https://nightly-best.vercel.app/)

> *Proyecto final de desarrollo — MEDAC*

---

## Tabla de Contenidos

- [Características principales](#características-principales)
- [Arquitectura](#arquitectura)
- [Stack tecnológico](#stack-tecnológico)
- [Módulos de la aplicación](#módulos-de-la-aplicación)
  - [Autenticación](#-autenticación)
  - [Feed Social](#-feed-social)
  - [Calendario](#-calendario)
  - [Movimientos Financieros](#-movimientos-financieros)
  - [Explorador de Mapa](#-explorador-de-mapa)
  - [Perfil de Usuario](#-perfil-de-usuario)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Configuración y puesta en marcha](#configuración-y-puesta-en-marcha)
- [Convenciones del proyecto](#convenciones-del-proyecto)
- [Equipo](#equipo)

---

## Características principales

| Módulo | Descripción |
|--------|-------------|
| **Red Social** | Feed de publicaciones con soporte de doble toque para dar like, galería de fotos y sistema de seguidores |
| **Calendario Inteligente** | Gestión de tareas y eventos con recordatorios configurables (1 min → 1 día), eventos públicos con ubicación y eventos recurrentes |
| **Finanzas Compartidas** | Registro de ingresos, gastos y deudas; análisis semanal/mensual con gráficos y reparto de gastos entre usuarios |
| **Explorador de Mapa** | Descubrimiento de personas y lugares cercanos en tiempo real mediante Google Maps y GPS |
| **Perfil Completo** | Galería de fotos, estadísticas de actividad, edición de perfil y búsqueda de usuarios |
| **Tema Oscuro** | Diseño dark-first con paleta violeta/rosa neón, soporte total para modo noche de Android |
| **Autenticación** | Login con email/contraseña y Google Sign-In mediante Firebase Auth |

---

## Arquitectura

Nightly sigue una **arquitectura Feature-Driven** en la capa Android, separando cada funcionalidad en su propio paquete y haciendo uso del patrón Manager para el acceso a datos.

```
┌─────────────────────────────────────────────────────────────┐
│                        NIGHTLY APP                          │
├───────────────┬──────────────┬──────────────┬───────────────┤
│  Calendario   │  Movimientos │ Publicaciones│     Mocks/UI  │
│               │              │              │               │
│  Manager      │  Manager     │  Manager     │  Fragments    │
│  Decorator    │  Adapter     │  Adapter     │  Dialogs      │
│  Receiver     │  Movement    │  Publicacion │  Activities   │
└───────┬───────┴──────┬───────┴──────┬───────┴───────────────┘
        │              │              │
        └──────────────▼──────────────┘
                       │
         ┌─────────────▼─────────────┐
         │   FirebaseFirestoreManager │
         │   (Capa de datos única)    │
         └─────────────┬─────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
  Firestore      Auth/Storage    Realtime DB
  (datos)        (multimedia)    (presencia)
```

---

## Stack tecnológico

### Android (aplicación principal)

| Categoría | Tecnología | Versión |
|-----------|-----------|---------|
| Lenguaje | Java | 1.8 |
| Min SDK / Target SDK | Android | 24 / 34 |
| UI | Material Design 3 + ConstraintLayout | 1.9.0 |
| Backend | Firebase BoM | 32.3.0 |
| Auth | Firebase Authentication | — |
| Base de datos | Cloud Firestore + Realtime Database | — |
| Almacenamiento | Firebase Storage + Cloudinary | 3.0.2 |
| Monitorización | Firebase Analytics + Crashlytics | — |
| Mapas | Google Maps SDK + Location | 18.1.0 / 21.0.1 |
| Navegación | Jetpack Navigation Component | 2.6.0 |
| Persistencia local | Room Database | 2.5.2 |
| Imágenes | Glide | 4.15.1 |
| Animaciones | Lottie | 6.4.0 |
| Gráficos | MPAndroidChart | 3.1.0 |
| Calendario | Material CalendarView | 2.0.1 |
| Efecto carga | Facebook Shimmer | 0.5.0 |

### Web (landing / panel)

| Categoría | Tecnología | Versión |
|-----------|-----------|---------|
| Framework | React | 19.2.5 |
| Lenguaje | TypeScript | — |
| Build tool | Vite | 8.0.9 |
| Estilos | Tailwind CSS | 3.4.19 |
| Linting | ESLint | — |

---

## Módulos de la aplicación

### 🔐 Autenticación

El flujo de autenticación está gestionado completamente por **Firebase Authentication**.

**Pantallas:**
- `WelcomeMockActivity` — Pantalla de bienvenida con el tagline de la app
- `LoginMockActivity` — Login con email/contraseña u OAuth con Google
- `RegisterMockActivity` / `RegisterMockFragment` — Registro de nueva cuenta

**Características:**
- Inicio de sesión con email y contraseña
- OAuth 2.0 con Google Sign-In
- Recuperación de contraseña
- Splash screen nativo con `core-splashscreen`

<div align="center">
  <img src="docs/screenshots/login.png" width="180" alt="Login"/>
  <img src="docs/screenshots/register.png" width="180" alt="Registro"/>
</div>

---

### 📰 Feed Social

El corazón social de Nightly. Los usuarios pueden compartir momentos, interactuar con publicaciones y descubrir perfiles.

**Clases principales:**
- `FeedMockFragment` — Fragmento principal del feed con `RecyclerView`
- `Adaptador_feed_mock` — Adaptador del feed con soporte de `ViewPager2`
- `NuevaPublicacionDialog` — Diálogo para crear una nueva publicación con imagen
- `PublicacionDetalleDialog` — Vista detalle de una publicación
- `Publicacion.java` — Modelo de datos de publicación
- `PublicacionesManager` — Gestión CRUD contra Firestore
- `DoubleTapLikeHelper` — Helper para el efecto de doble toque para dar like

**Características:**
- Feed con scroll infinito y **Shimmer effect** durante la carga
- **Doble toque** en imagen para dar/quitar like con animación
- Creación de publicaciones con imagen desde cámara o galería (Cloudinary)
- Vista detalle de publicación expandida
- Swipe-to-refresh para actualizar el feed

<div align="center">
  <img src="docs/screenshots/feed.jpg" width="180" alt="Feed Social"/>
  <img src="docs/screenshots/add_photo.png" width="180" alt="Añadir Foto"/>
</div>

---

### 📅 Calendario

Gestión completa de tareas y eventos personales y públicos.

**Clases principales:**
- `Calendario.java` — Fragmento principal con `MaterialCalendarView`
- `CalendarioManager` — Gestión de tareas contra Firestore
- `Editor_calendario` — Activity para crear/editar tareas
- `DiasConTareasDecorator` — Decorador visual que marca días con tareas
- `TareasAdapter` — Adaptador para la lista de tareas del día
- `RecordatorioReceiver` — `BroadcastReceiver` para lanzar recordatorios
- `Tarea.java` — Modelo de datos

**Características del calendario:**
- Vista mensual con **marcadores visuales** en días que tienen tareas
- Creación de tareas con título, comentario y duración (inicio/fin)
- Eventos de **todo el día**
- **Recordatorios configurables:** 1 min · 15 min · 30 min · 1 hora · 4 horas · 1 día
- Soporte de **eventos recurrentes**
- **Eventos públicos** con compartición de ubicación
- Filtrado de tareas por fecha seleccionada
- Notificaciones locales vía `AlarmManager`

<div align="center">
  <img src="docs/screenshots/add_event.png" width="180" alt="Añadir Evento"/>
  <img src="docs/screenshots/cal_follow_event.png" width="180" alt="Seguimiento de Evento"/>
  <img src="docs/screenshots/cal_public.png" width="180" alt="Evento Público"/>
</div>

---

### 💰 Movimientos Financieros

Módulo de control financiero personal y compartido.

**Clases principales:**
- `ExpensesMockFragment` — Dashboard financiero principal
- `MovimientosManager` — Gestión CRUD de movimientos en Firestore
- `Movement.java` — Modelo de datos
- `MovementAdapter` — Adaptador de lista con acciones swipe
- `MovementDetailDialog` — Vista detalle / edición de movimiento
- `AllMovementsDialogFragment` — Historial completo de movimientos
- `AddExpenseMockDialog` — Diálogo de alta de nuevo movimiento

**Tipos de movimiento:**

| Tipo | Color | Descripción |
|------|-------|-------------|
| **Ingreso** | `#52FF6C` Verde | Entrada de dinero |
| **Gasto** | `#FF5252` Rojo | Salida de dinero |
| **Deuda** | `#A652FF` Morado | Deuda pendiente con otro usuario |
| **Pendiente** | `#52B1FF` Azul | Cobro pendiente de recibir |

**Características:**
- Dashboard con **balance total**, ingresos, gastos y deudas de un vistazo
- Análisis semanal con **gráfico de barras** (MPAndroidChart)
- Filtrado por período: Hoy · Semana · Mes · Todos
- Creación rápida con importe, nombre y nota opcional
- Edición y eliminación con diálogo de confirmación
- **Reparto de gastos** entre usuarios de la app

<div align="center">
  <img src="docs/screenshots/wallet.png" width="180" alt="Movimientos Financieros"/>
</div>

---

### 🗺️ Explorador de Mapa

Descubrimiento de personas y lugares en tiempo real.

**Clases principales:**
- `MapMockFragment` — Fragmento principal con Google Maps
- `NearbyPersonAdapter` — Adaptador de personas cercanas
- `NearbyPlaceAdapter` — Adaptador de lugares cercanos
- `NearbyPerson.java` / `Place.java` — Modelos de datos

**Características:**
- Mapa interactivo con **Google Maps SDK**
- Detección de **personas cercanas** (radio < 5 km) con fotos de perfil
- Descubrimiento de **lugares de interés** próximos
- Solicitud de permisos de ubicación en tiempo de ejecución
- Estado vacío animado cuando no hay usuarios cercanos
- Actualización de posición en tiempo real

<div align="center">
  <img src="docs/screenshots/map_connection.png" width="180" alt="Explorador de Mapa"/>
</div>

---

### 👤 Perfil de Usuario

Gestión completa del perfil propio y exploración de perfiles ajenos.

**Clases principales:**
- `ProfileMockFragment` — Perfil propio
- `UserProfileMockFragment` — Perfil de otros usuarios
- `ProfileAllPhotosDialog` — Galería completa de fotos
- `ProfilePhotoAdapterMock` — Adaptador de galería con `ViewPager2`
- `FollowersListDialog` — Lista de seguidores/seguidos
- `UserSearchAdapter` — Adaptador para búsqueda de usuarios

**Características:**
- Foto de perfil con opción de cambio desde cámara o galería
- Galería de fotos publicadas en formato grid
- Contador de **publicaciones**, **seguidores** y **seguidos**
- Sistema de **seguir/dejar de seguir** usuarios
- **Búsqueda de usuarios** por nombre
- Edición de información pública del perfil
- Sugerencias de perfiles cercanos geográficamente

<div align="center">
  <img src="docs/screenshots/profile.png" width="180" alt="Perfil de Usuario"/>
  <img src="docs/screenshots/search_people.png" width="180" alt="Búsqueda de Usuarios"/>
  <img src="docs/screenshots/settings.png" width="180" alt="Ajustes"/>
</div>

---

## Estructura del proyecto

```
Nightly/
├── Nightly_Android/                    # Aplicación Android nativa
│   ├── app/
│   │   └── src/main/
│   │       ├── java/com/medac/nightly_android/
│   │       │   ├── Calendario/         # Módulo calendario
│   │       │   │   ├── CalendarioManager.java
│   │       │   │   ├── Calendario.java
│   │       │   │   ├── Editor_calendario.java
│   │       │   │   ├── DiasConTareasDecorator.java
│   │       │   │   ├── RecordatorioReceiver.java
│   │       │   │   ├── TareasAdapter.java
│   │       │   │   └── Tarea.java
│   │       │   ├── Movimientos/        # Módulo finanzas
│   │       │   │   └── MovimientosManager.java
│   │       │   ├── Publicaciones/      # Módulo social
│   │       │   │   ├── PublicacionesManager.java
│   │       │   │   ├── Publicacion.java
│   │       │   │   ├── NuevaPublicacionDialog.java
│   │       │   │   └── DoubleTapLikeHelper.java
│   │       │   ├── mocks/              # UI — Fragments, Activities, Dialogs
│   │       │   │   ├── MockMainActivity.java
│   │       │   │   ├── HomeMockFragment.java
│   │       │   │   ├── FeedMockFragment.java
│   │       │   │   ├── CalendarMockFragment.java
│   │       │   │   ├── ExpensesMockFragment.java
│   │       │   │   ├── MapMockFragment.java
│   │       │   │   ├── ProfileMockFragment.java
│   │       │   │   └── ...
│   │       │   ├── models/             # Modelos de datos compartidos
│   │       │   ├── Utils/              # Helpers (Cloudinary, TimeUtils)
│   │       │   ├── FirebaseFirestoreManager.java
│   │       │   └── MainActivity.java
│   │       └── res/
│   │           ├── layout/             # 43 layouts XML
│   │           ├── drawable/           # Iconos vectoriales y assets
│   │           ├── values/             # Colores, strings, estilos
│   │           ├── values-night/       # Tema oscuro
│   │           ├── navigation/         # Grafos de navegación
│   │           └── anim/               # Animaciones XML
│   └── build.gradle.kts
│
├── nightly-web/                        # Aplicación web React
│   └── nightly-web/
│       ├── src/
│       │   ├── App.tsx
│       │   ├── main.tsx
│       │   └── assets/
│       ├── package.json
│       ├── vite.config.ts
│       └── tailwind.config.js
│
└── README.md
```

---

## Configuración y puesta en marcha

### Requisitos previos

- Android Studio **Hedgehog (2023.1.1)** o superior
- JDK 8+
- Android SDK 34
- Cuenta de Firebase con proyecto configurado
- Google Maps API Key

### Android

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/pabloperez14/nightly.git
   cd Nightly/Nightly_Android
   ```

2. **Configurar Firebase**
   - Accede a [Firebase Console](https://console.firebase.google.com)
   - Descarga el archivo `google-services.json` de tu proyecto
   - Colócalo en `app/google-services.json`

3. **Configurar Google Maps**
   - Obtén una API Key en [Google Cloud Console](https://console.cloud.google.com)
   - Añádela en `AndroidManifest.xml`:
     ```xml
     <meta-data
         android:name="com.google.android.geo.API_KEY"
         android:value="TU_API_KEY" />
     ```

4. **Compilar y ejecutar**
   ```bash
   ./gradlew assembleDebug
   ```
   O directamente desde Android Studio con `Run > Run 'app'`.

### Web

```bash
cd Nightly/nightly-web/nightly-web
npm install
npm run dev
```

La aplicación web estará disponible en local en `http://localhost:5173` y desplegada en producción en [nightly-best.vercel.app](https://nightly-best.vercel.app/).

---

## Convenciones del proyecto

El proyecto sigue convenciones estrictas documentadas en [`REGLAS_DOCUMENTACION_CREACION.md`](Nightly_Android/REGLAS_DOCUMENTACION_CREACION.md):

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| Clases Java | PascalCase con `_` entre palabras | `Gestor_firebase` |
| Paquetes | Feature-driven | `com.medac.nightly_android.calendario` |
| Layouts XML | `[modulo]_[tipo]_[nombre].xml` | `calendario_fragment_principal.xml` |
| Drawables | Prefijo de módulo o `general_` | `gastos_ic_moneda`, `general_ic_flecha` |
| Iconos | Solo formato SVG (Vector Asset) | `ic_calendario.xml` |

---

## Paleta de colores

| Nombre | Hex | Uso |
|--------|-----|-----|
| Background | `#0F0E13` | Fondo principal de la app |
| Nightly Violet | `#7B3FF2` | Color primario / acentos |
| Nightly Pink | `#C01566` | Botón de login / CTA principal |
| Texto principal | `#EFEFEF` | Texto sobre fondo oscuro |
| Verde ingresos | `#52FF6C` | Indicador de ingresos |
| Rojo gastos | `#FF5252` | Indicador de gastos |
| Azul pendiente | `#52B1FF` | Movimientos pendientes |
| Morado deudas | `#A652FF` | Deudas entre usuarios |

---

## Permisos requeridos

```xml
INTERNET               <!-- Comunicación con Firebase / APIs -->
CAMERA                 <!-- Captura de fotos para perfil y publicaciones -->
READ/WRITE_EXTERNAL    <!-- Acceso a galería del dispositivo -->
ACCESS_FINE_LOCATION   <!-- Mapa y detección de usuarios cercanos -->
POST_NOTIFICATIONS     <!-- Recordatorios del calendario -->
SCHEDULE_EXACT_ALARM   <!-- Alarmas precisas para recordatorios -->
```

---

## Equipo

| Miembro | Rol |
|---------|-----|
| **Pablo Pérez** | Desarrollo Android — Módulo Publicaciones / Firebase |
| **Raúl** | Desarrollo Android — Calendario & Correcciones de integración |
| **Luciana Molina** | Desarrollo Android — Módulo Map / Diseño APP y WEB |

---

<div align="center">

Desarrollado como Proyecto Final en **MEDAC** · 2025

[![Firebase](https://img.shields.io/badge/Powered%20by-Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Android](https://img.shields.io/badge/Built%20for-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)

<br/>

<sub>*Nota: El código fuente de la aplicación no se muestra en este repositorio por encontrarse actualmente en proceso de producción.*</sub>

</div>
