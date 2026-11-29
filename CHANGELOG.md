# Changelog - STW V-Planner

## [4.3.5] - 2026-11-29
### Changed
- **Validación del actualizador**: Se incrementó el `versionCode` a 13 y la versión a 4.3.5 para comprobar la detección numérica desde la versión 4.3.4 instalada.

## [4.3.4] - 2026-11-29
### Added
- **Detección numérica de actualizaciones**: Las versiones publicadas en GitHub Releases ahora se comparan por sus componentes numéricos, evitando errores como considerar `4.10.0` anterior a `4.9.9`.
- **Descarga e instalación desde la app**: El aviso de nueva versión permite descargar el APK publicado e iniciar su instalación directamente.

### Security
- **Validación del APK**: Antes de instalar una actualización se comprueban el repositorio de origen, tamaño, huella SHA-256 cuando está disponible, paquete, `versionCode` superior y firma de la aplicación.

## [4.3.3] - 2026-11-29
### Fixed
- **Respaldo al abrir la app**: Ahora utiliza directamente la misma operación de Firebase que el botón "Subir respaldo ahora" y se ejecuta en cada inicio cuando esta frecuencia está seleccionada.
- **Integridad del respaldo**: La lectura de cuentas y transacciones se realiza en una sola transacción de Room e incluye las cuentas eliminadas necesarias para conservar todas las relaciones.
- **Restauración segura**: Validación reforzada de las relaciones entre cuentas y transacciones antes de reemplazar los datos locales.
- **Reintentos automáticos**: Los respaldos periódicos limitan sus reintentos para evitar ejecuciones indefinidas ante errores permanentes.

## [4.3.2] - 2026-11-29
### Fixed
- **Inicio de sesión con Google**: El selector de cuentas vuelve a mostrarse correctamente desde el acceso principal y la vinculación del modo invitado en Android 17 / One UI 9.

### Changed
- **Credential Manager**: El inicio de sesión explícito ahora usa `GetSignInWithGoogleOption` y la dependencia estable `1.6.0`.

## [4.3.1] - 2026-09-18
### Removed
- **Depuración de Código Mapeado**: Eliminación definitiva de componentes del tutorial interactivo y onboarding fuera de uso (`GuidedTutorialOverlay`, `TutorialStep`, `TutorialViewModel`, `OnboardingScreen`).
- **Limpieza de Casos de Uso Redundantes**: Remoción de clases en desuso (`ScheduleWeeklyBackupUseCase`, `ScheduleSyncUseCase`, `SyncWorker`).

### Improved
- **Optimización General**: Limpieza de importaciones no utilizadas, variables muertas y archivos temporales del proyecto.

## [4.3.0] - 2026-09-18
### Added
- **Frecuencia de Respaldo Personalizable**: Selección de tiempo para el respaldo automático en la nube (*Al abrir la app 1 vez/día*, *1 Día*, *1 Semana*, *1 Mes*, *Personalizado X Días*).
- **Respaldo Automático Configurable**: Interruptor para activar/desactivar el respaldo automático con botón de configuración flotante.

### Improved
- **Estructura de Menú NUBE FIREBASE**: Reorganización de las opciones en secciones (*RESPALDO Manual/Automático* y *CÓDIGOS DE TRANSFERENCIA*).

### Fixed
- **Animación de Carga Rectificada**: Corrección de la relación de aspecto en el indicador de rotación de respaldo para evitar la distorsión ovalada.

## [4.2.0] - 2026-09-18
### Added
- **Guía de Campo Interactiva**: Nuevo tutorial con efecto "Spotlight" (foco de luz) que resalta botones reales al estilo de los videojuegos.
- **Onboarding de Bienvenida**: Introducción visual de 5 diapositivas para nuevos comandantes.
- **Activación Automática**: Los tutoriales se inician por sí solos la primera vez que se accede al Dashboard o al Detalle de cuenta.
- **Briefing de Agente**: Añadido un avatar de soporte y diálogos dinámicos para guiar al usuario a través del HUD.

### Improved
- **Menú de Ajustes**: Ahora permite reiniciar tanto el onboarding como las guías interactivas con un solo toque.
- **Inmersión HUD**: Efecto de líneas de escaneo y animaciones de pulso durante el aprendizaje para una experiencia más "STW".

## [4.1.0] - 2026-09-18
### Added
- **Respaldo Automático Semanal**: Ahora la app realiza una copia de seguridad y actualiza la vista compartida automáticamente cada 7 días en segundo plano.
- **HUD Mirror Pro**: El visor de solo lectura ahora es un reflejo exacto del original, permitiendo ver desgloses por categoría y a quién se le enviaron los regalos.
- **Autoverificación de Acceso**: Nuevo botón para verificar el estado de la solicitud de infraestructura al instante.

### Improved
- **Estabilidad de Vínculos**: Mejorada la lógica de actualización de snapshots para manejar múltiples cuentas y mantener el mismo código de acceso.
- **UX**: Ajustes en el diálogo de ingreso de código para soportar caracteres alfanuméricos y conversión automática a mayúsculas.

## [4.0.0] - 2026-09-18
### Added
- **Actualizador In-App**: Sistema de actualización automática desde GitHub Releases.
- **Vista Compartida**: Comparte un snapshot de tu cuenta con un código de 10 caracteres. Incluye visualización de solo lectura con balance, gráficos y transacciones.
- **Cuentas Vinculadas**: Persistencia local de cuentas compartidas. Ahora puedes tener accesos directos a las cuentas de tus amigos.
- **Solicitud de Acceso**: Flujo integrado para solicitar autorización de infraestructura (App Check) directamente al administrador.
- **Sincronización Automática**: La vista compartida se actualiza automáticamente al realizar un backup manual exitoso.

### Changed
- **Seguridad**: Los códigos de compartición ahora son de 10 caracteres alfanuméricos para mayor protección.
- **Mantenimiento**: Limpieza automática de archivos temporales y APKs antiguas al arrancar la aplicación.

### Fixed
- **Cloud**: Mejorada la lógica de actualización de vistas compartidas para evitar colisiones entre cuentas del mismo dueño
