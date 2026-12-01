<div align="center">
  <img src="./public/doro.svg" alt="Doro" width="72" />
  <h1>Doro</h1>
  <p>Pomodoro colaborativo en tiempo real — estudia con amigos, mantén el ritmo, mide tu progreso.</p>

<a href="https://doro.page"><img src="https://img.shields.io/badge/Demo-doro.page-black?style=flat-square" /></a>
<img src="https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react" />
<img src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript" />
<img src="https://img.shields.io/badge/Supabase-realtime-3ecf8e?style=flat-square&logo=supabase" />

</div>

---

## Capturas

| Home                       | Sala                           |
| -------------------------- | ------------------------------ |
| ![Home](./public/Home.png) | ![Room](./public/RoomPage.png) |

| Dashboard                            | Login                        |
| ------------------------------------ | ---------------------------- |
| ![Dashboard](./public/dashboard.png) | ![Login](./public/login.png) |

---

## Funcionalidades

|                              |                                                                             |
| ---------------------------- | --------------------------------------------------------------------------- |
| ⏱ **Pomodoro y Cronómetro**  | Tiempos personalizables para foco, descanso corto y largo                   |
| 🤝 **Salas en tiempo real**  | Crea o únete a salas compartidas — el temporizador se sincroniza para todos |
| 🎵 **Música compartida**     | YouTube sincronizado en sala · Spotify individual                           |
| ✅ **Tareas drag & drop**    | Lista compartida con drag & drop, visible para todos en tiempo real         |
| 🔥 **Rachas y estadísticas** | Mantené tu racha diaria y revisá tu historial de productividad              |
| 🔐 **OAuth**                 | Google · GitHub · Discord — o acceso rápido anónimo                         |
| 🌙 **Modo oscuro / claro**   | Tema adaptable sin configuración extra                                      |

---

## Extensión de Chrome

Desde el navegador podés abrir una **ventana emergente (popup)** con acceso rápido al temporizador sin salir de tu pestaña activa. Dentro del popup podés:

- Ver el tiempo restante de tu sesión actual
- Iniciar, pausar o reiniciar el temporizador

---

## Stack

| Área        | Tecnología                              |
| ----------- | --------------------------------------- |
| Frontend    | React 19 + TypeScript + Vite            |
| Estilos     | Tailwind CSS v4 · Shadcn UI · Radix UI  |
| Animaciones | Framer Motion · dnd-kit                 |
| Backend     | Supabase (PostgreSQL + Auth + Realtime) |
| Estado      | Zustand                                 |
| Deploy      | Vercel                                  |


---

## Créditos

Los sonidos ambientales de `public/sounds/` vienen de [Pixabay](https://pixabay.com/sound-effects/) (bajo la [Pixabay Content License](https://pixabay.com/service/license-summary/)) y de [Freesound](https://freesound.org/) (bajo la licencia Creative Commons de cada sonido).

## Licencia

Copyright © 2026 Leonel Jeremias Canario.

El código se distribuye bajo la [GNU Affero General Public License v3.0](LICENSE) o posterior. Si modificás Doro y lo ofrecés como servicio en la web, tenés que publicar el código fuente de tu versión bajo la misma licencia. Los sonidos mantienen sus propias licencias (ver [Créditos](#créditos)).
