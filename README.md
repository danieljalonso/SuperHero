# 🦸 SuperHero

App Android en Kotlin que muestra un listado de superhéroes con su imagen, nombre y slug.

## ✨ Qué hace
- Lista de superhéroes con imagen cargada desde URL con **Coil**.
- Casos de uso para **añadir, obtener y eliminar** superhéroes.
- Empezó como ejercicio de gestión de alumnos (crear, mostrar y eliminar) y evolucionó a superhéroes.

## 🏗️ Arquitectura
Organizada por *features* y en tres capas:
- **data**: repositorio y fuente de datos en memoria (`MemLocalDataSource`).
- **domain**: modelos, interfaz del repositorio y casos de uso.
- **presentation**: `Activity` y `ViewModel`.

## 🔀 Flujo de trabajo
Cada funcionalidad nace en una **issue**, se desarrolla en su rama `feature/<nº-issue>/<descripción>` y se integra con una **pull request**.

## 🛠️ Tecnologías
Kotlin · Android · ViewModel · Coil

---
Proyecto de clase · 2.º DAM · IES Alonso de Madrigal (Ávila)
