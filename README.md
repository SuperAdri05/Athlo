<p align="center">
  <img src="./assets/athlo-cover.jpg" alt="Athlo — Android Fitness Tracking with GPS Maps & AI" width="100%" />
</p>

<h1 align="center">Athlo</h1>

<p align="center">
  <b>Android Fitness Tracking App with GPS Maps & AI Coaching</b><br />
  <i>Aplicación Android de seguimiento fitness con mapas GPS y asistente de IA</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-0F172A?style=flat-square&logo=kotlin&logoColor=A78BFA" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-0F172A?style=flat-square&logo=jetpackcompose&logoColor=38BDF8" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/MapLibre-0F172A?style=flat-square&logo=mapbox&logoColor=22D3EE" alt="MapLibre" />
  <img src="https://img.shields.io/badge/Firebase-0F172A?style=flat-square&logo=firebase&logoColor=FB923C" alt="Firebase" />
  <img src="https://img.shields.io/badge/Room-0F172A?style=flat-square&logo=android&logoColor=34D399" alt="Room" />
</p>

<p align="center">
  <a href="#english"><b>🇬🇧 English</b></a> &nbsp;·&nbsp; <a href="#español"><b>🇪🇸 Español</b></a>
</p>

---

## English

**Athlo** is a native Android fitness application built with **Kotlin** and **Jetpack Compose**. It combines structured workout management, real-time GPS route tracking, local and cloud persistence, and an integrated LLM fitness coach.

### Key Features

- **Workout Management:** Create custom routines, assign exercises, run active sessions via a foreground service (`EntrenoService`), and review workout summaries.
- **GPS Route Tracking:** Live location tracking with foreground service (`SeguimientoService`), interactive mapping via **MapLibre**, and route history.
- **AI Fitness Coach:** Contextual fitness assistant powered by **OpenRouter (`mistral-7b-instruct`)**, answering questions using the user's training context.
- **Auth & Persistence:** Email/Google authentication and cloud sync with **Firebase (Auth, Firestore, Crashlytics)** alongside offline local storage with **Room**.

### Tech Stack

`Kotlin` · `Jetpack Compose` · `Material 3` · `MapLibre` · `Google Play Services Location` · `Room` · `Firebase Auth & Firestore` · `OkHttp` · `OpenRouter`

### Documentation

- [Project Presentation — ATHLO.pdf](https://github.com/user-attachments/files/27449742/ATHLO.pdf)
- [Technical Deployment & Build Manual (PDF)](https://github.com/user-attachments/files/27449740/Manual.Tecnico.de.Despliegue.y.Compilacion.pdf)
- [User Manual — Athlo (PDF)](https://github.com/user-attachments/files/28649437/Manual.de.Usuario.Athlo.pdf)

---

## Español

**Athlo** es una aplicación Android nativa de seguimiento deportivo desarrollada con **Kotlin** y **Jetpack Compose**. Integra gestión de rutinas y entrenamientos, registro de rutas GPS en tiempo real, persistencia local/nube y un asistente fitness con IA.

### Funcionalidades Principales

- **Gestión de Entrenamientos:** Creación de rutinas, asignación de ejercicios, ejecución en primer plano (`EntrenoService`) e historial de resúmenes.
- **Seguimiento GPS con Mapas:** Registro de rutas en tiempo real mediante servicio en primer plano (`SeguimientoService`), visualización con **MapLibre** e historial de recorridos.
- **Asistente Fitness con IA:** Chat contextual integrado con **OpenRouter (`mistral-7b-instruct`)** que responde teniendo en cuenta el resumen del usuario.
- **Autenticación y Persistencia:** Inicio de sesión con correo/Google y sincronización en la nube con **Firebase (Auth, Firestore, Crashlytics)** junto a almacenamiento local con **Room**.

### Stack Tecnológico

`Kotlin` · `Jetpack Compose` · `Material 3` · `MapLibre` · `Google Play Services Location` · `Room` · `Firebase Auth & Firestore` · `OkHttp` · `OpenRouter`

### Documentación

- [Presentación del Proyecto — ATHLO.pdf](https://github.com/user-attachments/files/27449742/ATHLO.pdf)
- [Manual Técnico de Despliegue y Compilación (PDF)](https://github.com/user-attachments/files/27449740/Manual.Tecnico.de.Despliegue.y.Compilacion.pdf)
- [Manual de Usuario Athlo (PDF)](https://github.com/user-attachments/files/28649437/Manual.de.Usuario.Athlo.pdf)
