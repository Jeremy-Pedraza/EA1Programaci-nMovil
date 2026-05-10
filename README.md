# EA1 Taller UI

Evidencia de Aprendizaje 1 — Proyecto Integrado II
Institución Universitaria Digital de Antioquia · 2026

**Autor:** Jeremy Iván Pedraza Hernández
**Docente:** Federico Henao

## Descripción

Aplicación Android nativa que implementa tres pantallas con navegación entre Activities:
Splash, Login y Registro. Construida con Kotlin, XML layouts (ConstraintLayout y LinearLayout)
y Material Components.

## Stack

- Android 7.0+ (minSdk 24, targetSdk 34)
- Kotlin 1.9.24
- Gradle Kotlin DSL 8.7
- Material Components 1.12

## Cómo correr

```bash
./gradlew assembleDebug
./gradlew installDebug
adb shell am start -n com.jeremypedraza.tallerui/.SplashActivity
```

## Estructura

- `app/src/main/java/com/jeremypedraza/tallerui/` — Activities Kotlin
- `app/src/main/res/layout/` — Layouts XML
- `app/src/main/res/drawable/` — Shapes y vectores
- `app/src/main/res/values/` — Colores, textos, temas

## Rúbrica cumplida

| Criterio | Pts | Implementación |
|---|---|---|
| Layout (Linear/Constraint) | 30 | Splash con ConstraintLayout, Login/Register con LinearLayout |
| EditText | 40 | inputType específicos: textEmailAddress, textPassword, textPersonName |
| Navegabilidad | 20 | Intents entre 3 Activities |
| Entrega a tiempo | 10 | Antes del 10 de mayo 23:59 |

## Licencia

Académica.
