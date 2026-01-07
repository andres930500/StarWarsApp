# Star Wars Universe Explorer

Aplicación Android nativa desarrollada como proyecto final para la asignatura **Programación para Dispositivos Móviles** en la Universidad de Caldas.

La aplicación permite explorar el universo de **Star Wars** consumiendo la API pública **SWAPI**, aplicando buenas prácticas de arquitectura, navegación y manejo de estados.

---

## 🚀 Descripción del proyecto

**Star Wars Universe Explorer** es una aplicación Android desarrollada en **Kotlin** que permite a los usuarios explorar información del universo de Star Wars, incluyendo personajes, películas, planetas, naves espaciales y vehículos.

La aplicación consume múltiples endpoints de la API pública **SWAPI (https://swapi.dev)** y está construida utilizando **Jetpack Compose** para la interfaz de usuario y la arquitectura **MVVM**, garantizando una separación clara entre la lógica de negocio y la UI.

---

## 🎯 Objetivo

Desarrollar una aplicación móvil Android que integre múltiples endpoints de la API SWAPI, incorporando:
- Navegación entre varias pantallas
- Manejo de estados (carga, éxito y error)
- Buenas prácticas de arquitectura con MVVM y Jetpack Compose

---

## ✨ Funcionalidades principales

- Pantalla de inicio con navegación a las diferentes secciones
- Listado y detalle de personajes de Star Wars
- Listado y detalle de películas
- Listado de planetas
- Listado de naves espaciales
- Listado de vehículos
- Búsqueda y filtrado de personajes
- Manejo de estados de carga y error
- Navegación entre pantallas con paso de parámetros

---

## 🔗 Endpoints consumidos (SWAPI)

La aplicación consume al menos los siguientes endpoints:

- `/people/` – Lista de personajes
- `/people/{id}/` – Detalle de personaje
- `/films/` – Lista de películas
- `/films/{id}/` – Detalle de película
- `/planets/` – Lista de planetas
- `/starships/` – Lista de naves espaciales
- `/vehicles/` – Lista de vehículos

---

## 🛠 Tecnologías utilizadas

- **Lenguaje:** Kotlin
- **UI:** Jetpack Compose
- **Arquitectura:** MVVM
- **Consumo de API:** Retrofit
- **Navegación:** Navigation Compose
- **Gestión de estado:** ViewModel
- **API externa:** SWAPI (Star Wars API)
- **IDE:** Android Studio

---

## 📂 Estructura del proyecto

com.andres.starwarsapp/
├── data/
│ ├── model/
│ ├── remote/
│ └── repository/
├── viewmodel/
├── ui/
│ ├── screens/
│ ├── components/
│ ├── navigation/
│ └── theme/
├── utils/
└── MainActivity.kt
