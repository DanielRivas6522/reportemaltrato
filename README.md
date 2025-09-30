# ReporteMaltrato — Instrucciones de configuración y prueba

Este repositorio contiene una aplicación Android (Kotlin) para reportar casos de maltrato. Implementa:
- Pantalla de registro (nickname y modo anónimo) con persistencia (DataStore Preferences + Flow).
- Pantalla principal en Jetpack Compose con botones para "Reportar maltrato" y "Ver reportes".
- Formulario de reportes implementado con DataBinding (`report_form.xml`) y mostrado dentro de Compose usando `AndroidView`.
- Envío y lectura de reportes a Firebase Realtime Database mediante la REST API (HttpURLConnection).
- Listado de reportes en Compose con polling (cada 5 segundos) para simular actualización en tiempo real.

IMPORTANTE: antes de compilar debes configurar la URL de tu Firebase Realtime Database en:

`app/src/main/java/com/example/reportemaltrato/repo/ReportRepository.kt`

Busca la constante `FIREBASE_DB_URL` y reemplaza el placeholder por la URL de tu base (terminada en `/`). Ejemplo:

```kotlin
private const val FIREBASE_DB_URL = "https://mi-proyecto-ejemplo-default-rtdb.firebaseio.com/"
```

## Arquitectura y diseño

La aplicación sigue una arquitectura simple basada en capas limpias y principios MVVM.

Capas principales:
1. UI (Compose + un layout XML puntual)
   - Ubicada en `ui/`
   - Pantallas: `RegisterScreen`, `MainScreen`, `ReportFormScreen`, `ReportListScreen`.
   - Un único XML (`report_form.xml`) se integra mediante `AndroidView` como puente temporal.
2. ViewModel
   - `RegisterViewModel`: gestiona preferencias de usuario (nickname / anónimo).
   - `ReportViewModel`: gestiona ciclo de vida de reportes (listar / enviar / estados de carga / error).
3. Repositorio de datos
   - `ReportRepository`: comunicación HTTP cruda con Firebase Realtime Database (REST). Serializa/parsea JSON manualmente.
4. Persistencia local
   - `UserPreferencesRepository` (DataStore Preferences) expone un `Flow<UserPreferences>` reactivo.
5. Modelo de dominio
   - `Report`: data class que representa un reporte completo.

### Flujos de datos

Reporte (envío):
UI (formulario) -> ReportViewModel.sendReport() -> ReportRepository (POST) -> éxito -> fetchReports() -> UI actualiza.

Listado (polling):
ReportListScreen inicia efecto -> fetchReports() cada 5 s -> Repository (GET) -> ReportViewModel.reports (StateFlow) -> UI collectAsState.

Preferencias:
DataStore (Flow) -> RegisterViewModel.collect -> StateFlow<UserPreferences> -> UI (collectAsState).
Actualización: UI -> RegisterViewModel.updateNickname/updateAnonymous -> Repository (DataStore.edit) -> Flow emite nuevo valor.

### Decisiones de diseño
- Single-Activity + Navigation Compose para simplicidad.
- DataStore en lugar de SharedPreferences por API moderna y segura en concurrencia.
- No se usa Firebase SDK para mantener la lógica transparente (HttpURLConnection) y evidenciar REST puro.
- Polling simple en lugar de WebSockets/Listeners (puede migrarse al SDK nativo o a un Worker si se desea background sync).
- Tema personalizado (`ui/theme`) con soporte para modo claro/oscuro.

### Posibles mejoras futuras
- Migrar formulario a Compose 100% (eliminar XML).
- Usar Firebase SDK con listeners en tiempo real.
- Añadir autenticación (anónima o email/password) y reglas de seguridad estrictas.
- Implementar paginación de reportes.
- Adjuntar imágenes reales (Firebase Storage) y mostrar thumbnails.
- Migrar a Material3 y agregar dynamic color (Android 12+).

## Estructura de carpetas (extracto)
```
app/
  src/main/java/com/example/reportemaltrato/
    datastore/        # DataStore Preferences
    model/            # Data classes de dominio
    repo/             # Acceso remoto (Firebase REST)
    ui/               # Pantallas Compose + ViewModels
      theme/          # Colores, tipografía, shapes, componentes
```

## Dependencias clave
- Jetpack Compose (UI declarativa)
- Navigation Compose (navegación)
- DataStore Preferences (persistencia local)
- Coroutines & StateFlow (reactividad)
- Firebase Realtime Database (REST API)

## Documentación interna
El código fuente está documentado con:
- KDoc en modelos, repositorios, ViewModels, tema y composables principales.
- Comentarios contextuales explicando flujos y decisiones.

Para generar documentación HTML (opcional) se puede integrar Dokka en el futuro.

## Ejecución

Requisitos previos
- Android Studio (recomendado) o JDK + Gradle
- Emulador Android o dispositivo conectado

Pasos para compilar y ejecutar (Windows, cmd.exe)
1) Abrir una terminal (cmd.exe) y navegar al proyecto:
```bat
cd /d C:\Users\Danie\AndroidStudioProjects\reportemaltrato
```
2) Sincronizar/compilar el proyecto:
```bat
.\gradlew.bat clean assembleDebug
```
3) Instalar en un dispositivo/emulador:
```bat
.\gradlew.bat installDebug
```
O abre el proyecto en Android Studio y pulsa Run → app.

## Notas sobre DataBinding
- El layout `app/src/main/res/layout/report_form.xml` está marcado con `<layout>` y se infla en `ReportFormScreen.kt` mediante `DataBindingUtil.inflate`.

## Notas sobre Firebase
- Este proyecto usa la API REST de Realtime Database (no requiere `google-services.json`).
- Los reportes se almacenan bajo el nodo `reportes`.

Ejemplo JSON (`GET /reportes.json`):
```json
{
  "-MAbC123": {
    "type": "Físico",
    "description": "...",
    "location": "...",
    "nickname": "juan",
    "timestamp": 1690000000000
  }
}
```

## Validación / pruebas rápidas
- Registro: abrir app → ingresar nickname o anónimo → guardar.
- Enviar reporte: Main → Reportar maltrato → completar → enviar.
- Ver reportes: Main → Ver reportes → observar actualización con polling.


