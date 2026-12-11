# ⚽ Liga_Spain_Domain_Over

**Radar anti-bloqueos para Android.** Vigila tus dominios desde tu propia conexión y te avisa cuando dejan de ser accesibles, por ejemplo por los bloqueos de IPs que piden LaLiga y otros titulares de derechos a las operadoras españolas durante los partidos.

Los bloqueos de LaLiga suelen afectar a IPs compartidas de Cloudflare y otros proveedores. Por eso pueden dejar inaccesibles webs que no tienen nada que ver con el fútbol. Esta app comprueba tus dominios de forma periódica, calcula su porcentaje de disponibilidad y guarda un registro con la fecha y la hora de cada caída.

![Versión](https://img.shields.io/badge/versión-2.0-blue)
![Android](https://img.shields.io/badge/Android-7.0%2B-green)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0-purple)

---

## 📱 Capturas

<!-- Sustituye estas rutas por tus capturas reales -->
| Panel principal | Comprobaciones | Dominios |
|:---:|:---:|:---:|
| ![Panel](docs/panel.png) | ![Comprobaciones](docs/comprobaciones.png) | ![Dominios](docs/dominios.png) |

---

## ✨ Funciones

- **Panel de disponibilidad.** Cada dominio tiene un círculo con su porcentaje de éxito. Si siempre ha estado online, el círculo es verde entero (100%). La parte roja crece con el porcentaje de comprobaciones fallidas.
- **Comprobaciones automáticas en segundo plano.** El intervalo se puede configurar, con un mínimo de 15 minutos, que es el límite que impone Android.
- **Días de vigilancia.** Puedes elegir los días: solo fines de semana (los días de partido), todos los días o los que quieras.
- **Comprobación manual** cuando quieras, cualquier día.
- **Registro de caídas con fecha y hora:**
  - `CAÍDA`: el dominio deja de responder.
  - `SIGUE CAÍDO`: cuánto tiempo lleva sin responder.
  - `RECUPERADO`: vuelve a responder y queda anotada la duración total.
  - `SIN INTERNET`: el móvil no tenía conexión, así que no cuenta como caída.
- **Motivo de cada fallo**, para distinguir un bloqueo DNS, un *timeout* (posible bloqueo de IP), un error SSL o un error del servidor.
- **Descarga del registro en CSV**, que se abre directamente en Excel o LibreOffice.
- **Notificación** cuando un dominio deja de ser accesible, con un acceso directo a [hayahora.futbol](https://hayahora.futbol) para ver si hay bloqueos activos.
- **Gestión de dominios**: añadir ➕, editar ✏️ y borrar 🗑️.

---

## 📥 Instalación

No hay un APK listo para descargar: la app se compila e instala desde **Android Studio**. Así puedes revisar todo el código antes de instalarla.

### Requisitos
- **Android Studio** (Ladybug o posterior). Descárgalo en [developer.android.com/studio](https://developer.android.com/studio).
- Un móvil con **Android 7.0 (Nougat)** o superior, o un emulador.
- Cable USB, o depuración inalámbrica.

### 1. Descargar el código
Clónalo con Git:
```bash
git clone https://github.com/TU_USUARIO/Liga_Spain_Domain_Over.git
```
O pulsa **Code → Download ZIP** en esta página y descomprímelo.

### 2. Abrir el proyecto
1. En Android Studio, ve a **File → Open** y elige la carpeta del proyecto (la que contiene `settings.gradle.kts`).
2. Espera a que termine la sincronización de Gradle (la barra inferior). La primera vez puede tardar unos minutos, porque descarga las dependencias.

### 3. Preparar el móvil
1. Ve a **Ajustes → Información del teléfono** y pulsa 7 veces sobre **Número de compilación** para activar las *Opciones de desarrollador*.
2. En **Ajustes → Sistema → Opciones de desarrollador**, activa **Depuración USB**.
3. Conecta el móvil al ordenador y acepta el aviso **¿Permitir depuración USB?**.

### 4. Compilar e instalar
1. Elige tu móvil en el desplegable de dispositivos de la barra superior.
2. Pulsa **Run ▶** (o `Mayús + F10`).
3. La app se compila, se instala y se abre sola en el móvil. Ya puedes desconectar el cable: la app sigue instalada.
4. **Acepta el permiso de notificaciones** para recibir las alertas.

> Si prefieres tener el archivo `.apk` para instalarlo a mano: **Build → Build App Bundle(s) / APK(s) → Build APK(s)**. El archivo aparece en `app/build/outputs/apk/debug/app-debug.apk`.

> 💡 **Recomendado:** para que las comprobaciones en segundo plano no se retrasen, excluye la app de la optimización de batería en **Ajustes del sistema → Apps → Liga_Spain_Domain_Over → Batería → Sin restricciones**. Esto es especialmente importante en Xiaomi, Huawei, Samsung y OnePlus.

### Actualizar
Descarga el código nuevo (`git pull`) y vuelve a pulsar **Run ▶** desde el mismo ordenador. Los dominios, los ajustes y el registro se conservan.

### Problemas al compilar
- **Error `25.0.2` (o otro número de versión de Java) en `lintVitalAnalyzeRelease`:** Android Studio está usando un Java demasiado nuevo. Ve a **File → Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JDK** y elige **jbr-21** (el que viene con Android Studio) o un JDK 17/21.
- **Al instalar dice que la app ya existe con otra firma:** desinstala la versión anterior del móvil y vuelve a pulsar **Run ▶**. Pasa cuando la versión anterior se compiló en otro ordenador.

---

## 🚀 Uso rápido

1. Pulsa **🌐 Dominios** y añade las webs que quieras vigilar, por ejemplo `midominio.com`.
2. En **⚙️ Ajustes**, elige cada cuánto comprobar y qué días.
3. Vuelve al panel. Verás el estado y el porcentaje de cada dominio.
4. En **✅ Comprobaciones** puedes lanzar una comprobación al momento, consultar el registro de caídas y descargarlo en CSV.

> La app **no vigila ningún dominio por defecto**: la lista empieza vacía.

---

## 🔒 Privacidad

- **Sin cuentas, sin registros en servidores y sin analíticas.** Todo se guarda en el móvil.
- La app solo se conecta a:
  - Los **dominios que añadas tú**, con una petición `HEAD` ligera.
  - `google.es`, para comprobar si el móvil tiene Internet antes de dar un dominio por caído.
- El registro de caídas solo sale del móvil si tú lo descargas.

### Permisos
| Permiso | Para qué |
|---|---|
| `INTERNET` | Comprobar los dominios |
| `ACCESS_NETWORK_STATE` | Saber si hay conexión |
| `POST_NOTIFICATIONS` | Avisarte cuando un dominio cae |

---

## 🗂️ Código

### Estructura
```
app/src/main/java/com/deckcard23/ligaspaindomainover/
├── MainActivity.kt        Panel principal y carrusel
├── SettingsActivity.kt    Intervalo, días y reinicio de estadísticas
├── ChecksActivity.kt      Comprobar ahora y registro de caídas
├── DomainsActivity.kt     Añadir, editar y borrar dominios
├── DomainCheckWorker.kt   Comprobación en segundo plano (WorkManager)
├── DomainStore.kt         Dominios y estadísticas
├── LogStore.kt            Registro CSV local
├── UptimeRingView.kt      Círculo de disponibilidad
└── Sponsors.kt            Contenido patrocinado
```

---

## ❓ Preguntas frecuentes

**¿Por qué no comprueba cada minuto?**
Android no permite tareas periódicas en segundo plano con menos de 15 minutos de intervalo. Además, el sistema puede retrasarlas unos minutos para ahorrar batería.

**Un dominio sale como caído, pero en el ordenador funciona.**
Puede que el bloqueo solo afecte a la red del móvil: otra operadora, o datos móviles frente a Wi-Fi. Mira el motivo en el registro y compáralo con [hayahora.futbol](https://hayahora.futbol).

**¿Cuenta como caída si me quedo sin cobertura?**
No. Si el móvil no tiene Internet, la app lo anota como `SIN INTERNET` y no altera los porcentajes.

---

## 📢 Contenido patrocinado

La pantalla principal incluye un carrusel de productos recomendados marcado como **PATROCINADO**. Algunos enlaces son de afiliado: si compras a través de ellos, el autor puede recibir una comisión sin coste extra para ti. Así se ayuda a mantener la app gratuita.

---

## ⚠️ Aviso legal

Este proyecto es independiente y **no tiene relación con LaLiga**, con ninguna operadora ni con hayahora.futbol. Es una herramienta de diagnóstico para comprobar la accesibilidad de tus propios dominios. No sirve para saltarse bloqueos.

---

## 👤 Autor

Creado por **[deckcard23.com](https://deckcard23.com)**: ciberseguridad y pentesting.

<!-- Añade aquí tu licencia, por ejemplo: -->
<!-- ## 📄 Licencia
Distribuido bajo licencia MIT. Consulta el archivo `LICENSE`. -->
