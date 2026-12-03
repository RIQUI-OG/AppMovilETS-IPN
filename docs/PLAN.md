# Plan de nuevas funcionalidades — Gestión de ETS (ESCOM-IPN)

Documento vivo: guarda la especificación, la auditoría inicial, el plan de
tareas con su avance y las decisiones tomadas. **Actualízalo al terminar cada
tarea** (estado, commit y cualquier decisión nueva).

Última actualización: 2026-12-03 · Tareas del Nivel 1 terminadas: 0, 1 y 2.

---

## 1. Estado actual (resumen rápido)

- **Siguiente tarea:** 3 — scraper programado en GitHub Actions que guarde el
  calendario en Firestore, con bitácora.
- **Pendiente del usuario:** instalar la app, iniciar sesión con internet y
  marcar su cuenta como `administrador` en la consola de Firebase (pasos en
  `gestion_ets/README.md`).
- **Para la tarea 3 hará falta:** que el dueño del repositorio (RIQUI-OG)
  guarde una llave de cuenta de servicio de Firebase como secreto de GitHub
  Actions.

## 2. Avance del plan

Las tareas van en **orden de dependencias**, no en el orden F1.1, F1.2…

| # | Tarea | Funcionalidad | Tamaño | Estado | Commit |
|---|---|---|---|---|---|
| 0 | Firebase: proyecto, inicio de sesión (Auth), roles en Firestore, reglas de seguridad; quitar el arranque de demo | Base de F1.7 | L | ✅ Hecha | `83769ec`, `c929b64` |
| 1 | Parser de la página oficial (`scraper_ets/`), con pruebas sobre una copia anonimizada de la página | Parte de F1.6 | M | ✅ Hecha | `327ac47` |
| 2 | Modelo de datos v7 (plan, periodo, correo del coordinador, salón anterior, requiere proyecto/correo) y conversión de entradas oficiales a exámenes con semestre deducido | Base de F1.1 | M | ✅ Hecha | `327ac47` |
| 3 | Scraper programado (GitHub Actions) → Firestore; no borra datos si el parseo falla; bitácora de ejecuciones; más frecuencia en periodos de ETS | F1.6 | M | ⏭️ Siguiente | — |
| 4 | Calendario: agrupar por fecha, filtro por fecha, correo al coordinador (asunto prellenado), etiquetas de proyecto/correo, salón con cambio, datos desde Firestore | F1.1 | M | Pendiente | — |
| 5 | Panel de administración: CRUD de avisos y periodos, correcciones manuales que sobreviven al siguiente scrapeo, bitácora del scraper; que los cambios se guarden en Firestore | F1.7 | L | Pendiente | — |
| 6 | Feed de avisos: título, texto, fecha, enlace a la fuente, avisos fijados, fechas clave | F1.4 | M | Pendiente | — |
| 7 | Guía: pasos del trámite presencial de ESCOM, checklist de documentos, calculadora, contenido desde Firestore | F1.3 | M | Pendiente | — |
| 8 | Mis ETS: ajustar los 5 estados al trámite de ESCOM + Resultado, traslape por mismo día y turno, cuenta regresiva, respaldo en la nube | F1.2 | M | Pendiente | — |
| 9 | Notificaciones: push (FCM) por temas, recordatorios locales 1 día y 2 horas antes, preferencias | F1.5 | L | Pendiente | — |
| 10 | Nivel 2, en este orden: F2.4 (S), F2.2 (M), F2.6 (.ics individual S; widget M), F2.5 (M), F2.1 (L), F2.3 (L) | Nivel 2 | — | Después del Nivel 1 | — |

Nivel 3 (F3.1–F3.4): solo cuando los Niveles 1 y 2 estén completos y probados.

## 3. Decisiones tomadas

| Fecha | Decisión |
|---|---|
| 2026-12-02 | **Backend: Firebase** (Auth, Firestore, FCM). SQLite sigue como caché offline-first; solo se reemplazan los `RemoteDataSource`. |
| 2026-12-02 | **Scraper en GitHub Actions** (gratis), escrito en Dart y probado con `dart test`. No Cloud Functions (requiere el plan Blaze). |
| 2026-12-02 | **Mis ETS conserva los 5 estados** actuales (`PasoTramiteEts`), ajustando sus nombres al trámite presencial de ESCOM y agregando Resultado. |
| 2026-12-02 | **Semestre deducido** de los planes 2020 del sembrador. Si una materia no aparece (p. ej. optativas), queda con semestre 0 y el filtro por semestre no la oculta. Con la página de 2026-2 coinciden 126 de 173 materias. |
| 2026-12-03 | Proyecto de Firebase **`gestion-ets`**, plan **Spark** (gratuito). No activar facturación ni Blaze. Firestore en `nam5`, modo producción. Sin Google Analytics. |
| 2026-12-03 | **Cuentas locales se migran** a Firebase la primera vez que inician sesión con internet, conservando su `id` local (Mis ETS y seguimiento dependen de él). |
| 2026-12-03 | **El administrador se asigna desde la consola** (campo `rol` en `usuarios/{uid}`). Se quitó `main_demo.dart` y el botón "Preparar administrador de demo". |
| 2026-12-03 | La clave API de `firebase_options.dart` es pública por diseño; la alerta de GitHub Secret Scanning se puede cerrar como falso positivo. La seguridad la dan `firestore.rules`. |

## 4. Preguntas pendientes (hacerlas antes de su tarea)

- **F2.6 Widget de pantalla de inicio:** requiere código nativo Android (Kotlin y XML). ¿Se acepta?
- **F2.3 Plan de estudio:** las guías son .zip o PDF; ¿los temas los captura el alumno o el administrador?
- **F3.3 Ubicación del salón:** confirmar la convención de numeración. El sembrador supone `EdificioPisoSalón` (3212 = edificio 3, piso 2, salón 12; PB = piso 0).

## 5. Notas técnicas para retomar

- **Estructura del repositorio**
  - `gestion_ets/`: app Flutter (Clean Architecture por funcionalidad en `lib/features/`, Riverpod sin generación de código, `get_it` solo como raíz de composición; la interfaz obtiene dependencias con los providers de `lib/core/di/dependencias_providers.dart`).
  - `scraper_ets/`: paquete Dart puro con el parser del calendario oficial.
  - `gestion_ets/firestore.rules` y `gestion_ets/firestore_tests/`: reglas de seguridad y sus pruebas.
- **Verificación**
  - App: `flutter analyze` y `flutter test` (en `gestion_ets/`).
  - Scraper: `dart analyze` y `dart test` (en `scraper_ets/`); `dart run bin/parsear.dart` lee la página real.
  - Reglas: `npm install` y `npm test` en `gestion_ets/firestore_tests/` (necesita Java; en esta PC está en `D:\androidStudio\jbr\bin`, que no está en el PATH). Publicar con `firebase deploy --only firestore:rules`.
- **Página oficial:** https://uteycv.escom.ipn.mx/sacad/ets/ — HTML generado en el servidor (Materialize). Cada materia es un `ul.collapsible > li`. El parámetro `?be=` de los enlaces cambia en cada carga y se quita. Algunas notas traen HTML pegado desde Word.
- **Firestore (colecciones previstas):** `usuarios/{uid}` (perfil y rol), `periodos`, `examenes`, `avisos`, `contenido` (lectura pública, escritura de administradores) y `bitacora_scraper` (solo lectura de administradores; la escribe el scraper con Admin SDK).
- **Limitaciones conocidas**
  - El panel administrativo todavía guarda los cambios solo en el teléfono (se resuelve en la tarea 5).
  - Si se cambia el rol en la consola, la persona debe cerrar sesión y volver a entrar.
  - El filtro SQL por semestre (`semestre = ? OR semestre = 0`) no tiene prueba automática: la app no tiene cómo probar SQLite en la computadora.

---

## 6. Auditoría inicial (Fase 0, 2026-12-02)

Estado de cada funcionalidad **antes** de empezar el plan.

Hallazgos principales:
- La app no tenía backend real: la URL `api.gestionets.escom.ipn.mx` no correspondía a ningún servidor y todo vivía en SQLite. Lo que editaba un administrador solo quedaba en su teléfono, y el rol de administrador se asignaba localmente.
- Los exámenes del sembrador eran sintéticos (fechas desde el 11 de enero de 2027 y salones asignados por área), no los de la página oficial.

| ID | Funcionalidad | Estado | Qué existía y dónde | Qué faltaba o difería |
|---|---|---|---|---|
| F1.1 | Calendario de ETS | Parcial | Búsqueda con filtros de carrera, semestre, turno y tipo (`busqueda_screen.dart`, `filtros_busqueda_bar.dart`); búsqueda sin acentos (`examen_local_datasource.dart`); detalle con proyecto/guía/nota (`material_profesor.dart`); agregar a Mis ETS. | Agrupaba por materia, no por fecha; sin filtro por fecha; sin plan, correo del coordinador ni salón con cambio; el correo iba a Gestión Escolar; sin etiquetas de proyecto/correo; sin datos reales. |
| F1.2 | Mis ETS | Parcial (avanzada) | Selección por cuenta (`favoritos_provider.dart`); agenda cronológica, próximo examen y días restantes (`resumen_mis_ets.dart`, `inicio_screen.dart`); traslapes con opción de cambiar; seguimiento con calificación. | Traslape por choque de horas (2 h) en vez de mismo día y turno; 5 estados en vez de 4; días restantes en vez de cuenta regresiva; sin respaldo en la nube. |
| F1.3 | Guía y checklist | Parcial | `guia_ets_screen.dart`: checklist de 5 pasos, calculadora (costo × Mis ETS), convocatoria editable por el administrador (local). | Pasos con registro en el SAES en vez de inscripción presencial; sin checklist de documentos; contenido no venía de un backend. |
| F1.4 | Avisos oficiales | Falta | Solo la tarjeta de convocatoria. | Todo. |
| F1.5 | Notificaciones | Parcial | Un recordatorio local por examen, anticipación 2/12/24/48 h (`notificacion_service.dart`); preferencias en `configuracion_screen.dart`. | Push (FCM); recordatorios de 1 día y 2 horas; preferencias por tipo de aviso. |
| F1.6 | Scraper / ETL | Falta | Solo `sincronizar()` contra la API ficticia. | Todo. |
| F1.7 | Panel de administración | Parcial | `admin_panel_screen.dart` (Panel, Exámenes con CRUD, Catálogos); roles en `usuario.dart`. | Roles en el servidor; CRUD de avisos y periodos; correcciones manuales persistentes; bitácora del scraper. |
| F2.1 | Detector de cambios | Falta | — | Requiere scraper, push y Mis ETS en la nube. |
| F2.2 | Modo "día del examen" | Parcial | Foto del comprobante en el seguimiento (`tarjeta_seguimiento_tramite.dart`); funciona sin internet. | Pantalla automática ese día; "Mis documentos" con comprobante del SAES y ficha de pago por separado. |
| F2.3 | Plan de estudio | Falta | — | Las guías son .zip/PDF: los temas no se extraen de forma confiable. |
| F2.4 | Verificador de elegibilidad | Parcial | `TarjetaVerificadorReglamento`, `CalculadoraEts.evaluarElegibilidad` (cursada, inscrito o dictamen, sin traslapes). | Pregunta "¿reprobó?", documentos necesarios, reglas en el backend. |
| F2.5 | Historial y estadísticas | Parcial | `dashboard_screen.dart`, `estadisticas_dashboard.dart` (periodo actual, solo administrador). | Periodos históricos, coordinadores frecuentes, materias que piden proyecto. |
| F2.6 | Exportar y widget | Parcial | .ics y PDF de Mis ETS; calendario del teléfono (`calendario_telefono_service.dart`). | .ics por examen; widget de pantalla de inicio (requiere código nativo). |
| F3.1–F3.4 | Tips, grupos, mapa, tutor IA | Falta | — | Todo. |

Riesgos identificados: no hay identificador estable por materia (se usa materia normalizada + carrera + plan); la página no trae semestre; las correcciones manuales podrían perderse al re-scrapear; la página se sobrescribe cada periodo; correos personales de coordinadores en la página; el flujo de demo cambiaba con roles en el servidor.

---

## 7. Especificación original (entregada por el usuario el 2026-12-02)

### Datos del dominio
- Fuente oficial del calendario: https://uteycv.escom.ipn.mx/sacad/ets/
  Cada entrada trae: materia, carrera (ISC, IIA, LCD), plan (2020), fecha, horario, coordinador, correo, salón/laboratorio, enlace a proyecto, enlace a guía y una nota libre.
  - El horario viene en dos formatos: "8:00 a 10:00 y 14:00 a 16:00" y "11:00-13:00hrs a 17:00-19:00hrs".
  - El salón puede traer cambios, por ejemplo: "4113-->CAMBIA A 2105/LS2".
  - La página se sobrescribe cada periodo y no tiene filtros ni buscador.
- Tipos de periodo: ordinario (enero y julio) y fuera de calendario o especial.
- En ESCOM la inscripción es PRESENCIAL en ventanillas de Gestión Escolar. Después el alumno verifica en el SAES e imprime su comprobante. Documentos: ficha de pago (original y copias), dictamen vigente si aplica, comprobante del SAES y credencial.
- Los avisos oficiales salen en Facebook (facebook.com/escomipnmx) y en X (@escomunidad). No hay API para leerlos, por eso los avisos se cargan desde un panel de administración.

### Reglas de trabajo
1. No romper lo que ya funciona. Si una funcionalidad existe pero difiere de la especificación, adaptarla; no reescribirla desde cero salvo que tenga un problema de diseño serio (explicar cuál).
2. Respetar la arquitectura, el gestor de estado, el backend y las convenciones actuales del proyecto. No cambiar de stack ni agregar dependencias grandes sin preguntar.
3. NO integrar el SAES ni pedir o guardar contraseñas del SAES.
4. Trabajar por prioridad: Nivel 1 → Nivel 2 → Nivel 3. Terminar y probar una funcionalidad antes de empezar la siguiente.
5. Cada funcionalidad nueva o modificada lleva pruebas (unitarias para la lógica, de widget para las pantallas). El proyecto debe compilar sin errores ni advertencias de `flutter analyze`.
6. Si algo es ambiguo o choca con lo existente, preguntar antes de decidir.

### Fase 0 — Auditoría ✅ (hecha; ver sección 6)

### Nivel 1 – Núcleo (obligatorio)

**F1.1 Calendario de ETS** (consulta con filtrado y búsqueda)
- Lista de los ETS del periodo vigente, agrupada por fecha, mostrando materia, carrera, horario y salón.
- Filtros por carrera, fecha, turno (matutino/vespertino) y tipo de periodo.
- Buscador por nombre de materia que ignore acentos y mayúsculas.
- Pantalla de detalle con todos los campos, más botones para escribir al coordinador (correo con asunto prellenado), abrir guía/proyecto y agregar a "Mis ETS".
- Resaltar con etiqueta las notas que digan que se requiere proyecto o que hay que enviar un correo.

**F1.2 Mis ETS** (agenda personal con detección de traslapes)
- El alumno marca las materias que presentará y las ve en orden cronológico, con cuenta regresiva al siguiente examen.
- Avisar si dos ETS elegidos caen el mismo día y turno.
- Estado por materia: por preparar / inscrito / presentado / resultado.
- Guardado local, con respaldo en la nube si el alumno inicia sesión.

**F1.3 Guía del trámite y checklist**
- Pasos del proceso de ESCOM: elegir materias → pagar → ventanilla de Gestión Escolar → verificar en el SAES e imprimir comprobante → presentarse con credencial.
- Checklist personal palomeable de los documentos.
- Calculadora de costo: costo por examen × número de ETS en Mis ETS.
- Pasos, costos y requisitos se cargan desde el backend, para editarlos sin publicar otra versión de la app.

**F1.4 Avisos oficiales** (tablón de anuncios)
- Feed de avisos con título, texto, fecha y enlace a la fuente original.
- Avisos fijados arriba.
- Cada aviso puede traer fechas clave (inscripción, aplicación) que alimentan los recordatorios.

**F1.5 Notificaciones**
- Push (Firebase Cloud Messaging) para nuevos avisos y apertura de inscripciones.
- Locales: un día antes y dos horas antes de cada examen de Mis ETS.
- Pantalla de preferencias: qué avisos recibir y con cuánta anticipación.

**F1.6 Extracción automática de datos** (web scraping / ETL)
- Proceso en el servidor (cron job o Cloud Function programada) que descarga la página oficial, separa cada materia en campos, normaliza los formatos de horario y salón, y guarda el resultado en la base de datos.
- Más frecuencia durante los periodos de ETS.
- Si el formato de la página cambia y el parseo falla, no se borran los datos anteriores y se registra el error.

**F1.7 Panel de administración** (backoffice con roles, RBAC)
- Roles alumno y administrador; solo el administrador accede al panel.
- CRUD de avisos y de periodos (con sus fechas).
- Corrección manual de entradas del calendario.
- Bitácora de ejecuciones del scraper: fecha, materias leídas y errores.

### Nivel 2 – Valor agregado

**F2.1 Detector de cambios** (diffing + versionado de datos)
- En cada ejecución del scraper, comparar la versión nueva con la anterior campo por campo.
- Si cambian salón, horario, fecha o nota de una materia que un alumno tiene en Mis ETS, enviarle un push. Ejemplo: "Sistemas Operativos cambió del 4113 al 2105".
- Guardar el historial de cambios de cada materia y mostrarlo en su detalle.

**F2.2 Modo "día del examen"** (dashboard contextual, offline-first)
- El día de un ETS, la app abre una pantalla con materia, hora, salón, cuenta regresiva, nota del profesor y checklist.
- Sección "Mis documentos" para guardar fotos del comprobante del SAES y de la ficha de pago (solo en almacenamiento local).
- Debe funcionar sin internet.

**F2.3 Plan de estudio automático** (planificador)
- Con la fecha del examen y los temas de la guía, repartir los temas entre los días restantes.
- El alumno marca temas estudiados y ve su avance en porcentaje.
- Si se atrasa, reacomodar los temas pendientes y enviar recordatorios diarios.

**F2.4 Verificador de elegibilidad** (wizard con árbol de decisión)
- Asistente de 3 o 4 preguntas: ¿reprobó la materia?, ¿estuvo inscrito en el periodo?, ¿tiene dictamen?
- Responde si puede presentar y qué documentos necesita.
- Las reglas viven en el backend.

**F2.5 Historial de periodos y estadísticas**
- Conservar los calendarios de todos los periodos.
- Mostrar estadísticas: materias por periodo, coordinadores frecuentes y cuáles piden proyecto.

**F2.6 Exportar a calendario y widget**
- Exportar cada examen como .ics o agregarlo al calendario del dispositivo.
- Widget de pantalla de inicio con el próximo ETS y su cuenta regresiva.

### Nivel 3 – Avanzado (solo cuando Niveles 1 y 2 estén completos y probados)

**F3.1 Tips por materia** (contenido generado por usuarios)
- Tips y reseñas por materia, con votos de "útil", botón de reportar y moderación desde el panel.

**F3.2 Grupos de estudio**
- Grupos por materia y periodo, con chat simple o enlace externo (WhatsApp/Discord).

**F3.3 Ubicación del salón**
- Traducir el código de salón a edificio y piso y mostrarlo en un mapa simple del campus.
- Antes de implementarlo, preguntar la convención de numeración.

**F3.4 Tutor con IA** (RAG)
- Chat que responde dudas y genera ejercicios usando solo las guías oficiales como fuente.
