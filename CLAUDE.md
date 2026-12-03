# Instrucciones del proyecto

App Flutter para consultar y administrar los ETS de la ESCOM-IPN.

- **Antes de trabajar, lee `docs/PLAN.md`.** Tiene la especificación, el
  avance de las tareas, las decisiones tomadas y las preguntas pendientes.
- **Al terminar una tarea, actualiza `docs/PLAN.md`:** estado, commit y
  cualquier decisión nueva.

## Reglas de trabajo (del usuario)
1. No romper lo que ya funciona: adaptar en vez de reescribir.
2. Respetar la arquitectura (Clean Architecture, Riverpod sin generación de
   código, Firebase + SQLite offline-first). No cambiar de stack ni agregar
   dependencias grandes sin preguntar.
3. No integrar el SAES ni pedir o guardar contraseñas del SAES.
4. Nivel 1 → Nivel 2 → Nivel 3. Terminar y probar una funcionalidad antes de
   empezar la siguiente.
5. Toda funcionalidad lleva pruebas; `flutter analyze` sin errores ni
   advertencias.
6. Ante una ambigüedad, preguntar antes de decidir.

## Verificación
- App (`gestion_ets/`): `flutter analyze` y `flutter test`.
- Scraper (`scraper_ets/`): `dart analyze` y `dart test`.
- Reglas de Firestore (`gestion_ets/firestore_tests/`): `npm test` (necesita
  Java en el PATH: `D:\androidStudio\jbr\bin`).

## Convenciones
- Responder y documentar en español, con explicaciones sencillas: el usuario
  está aprendiendo Flutter (en clase no lo ven).
- Mensajes de commit en español con el formato `Changes: <resumen>`.
- Hacer commit y push solo cuando el usuario lo pida.
