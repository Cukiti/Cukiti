<h1 align="center">Hola, soy Anderson Carrasco 👋</h1>
<p align="center"><b>Ingeniero de Software</b> · Android (Kotlin) · .NET (C#) · Web Full-Stack · Godot · Ingeniería con Agentes de IA</p>

<p align="center">
  <a href="mailto:andersonkayle02@gmail.com"><img src="https://img.shields.io/badge/Email-andersonkayle02%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/anderson-carrasco-galva-a59235269/"><img src="https://img.shields.io/badge/LinkedIn-Anderson%20Carrasco-0A66C2?style=flat&logo=linkedin&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/📍-República%20Dominicana-002D62?style=flat"/>
  <img src="https://img.shields.io/badge/Abierto%20a-oportunidades-2ea44f?style=flat"/>
</p>

---

Construyo productos de software completos, de la arquitectura al despliegue: aplicaciones nativas de escritorio en **Windows (.NET / C#)**, apps móviles en **Android (Kotlin / Jetpack Compose)**, plataformas web con **bases de datos relacionales (PostgreSQL)** y videojuegos multiplataforma en **Godot 4**. Opero un flujo de ingeniería asistido por agentes de IA gobernado por especificaciones, aislamiento en ramas y pruebas deterministas.

## 🤖 Ingeniería de Software Asistida por Agentes (AI-Native Workflow)

Utilizo **Claude Code**, **OpenAI Codex** y **Antigravity** como un sistema de ingeniería gobernado por estándares verificables — no como autocompletado ad-hoc:

1. **Spec-Driven Development y Memoria Versionada en Git:** Cada proyecto mantiene contratos explícitos (`CLAUDE.md`, `AGENTS.md`, ADRs y estado persistente en `.cru/`) para preservar arquitectura, invariantes y continuidad entre sesiones sin deriva de contexto.
2. **Orquestación Multiagente en `git worktree`:** Separo planificación/arquitectura, implementación paralela en ramas aisladas y **revisión adversarial en contexto limpio** antes de cada merge.
3. **Integración vía MCP y Mínimo Privilegio:** Conecto agentes mediante **Model Context Protocol** y CLIs (`sandbox: read-only` para diagnóstico/auditoría; escritura acotada para implementación) con GitHub Projects v2, Firebase, Chrome DevTools y suites de compilación.
4. **Puertas de Calidad Deterministas:** Ningún cambio generado por agentes se integra sin evidencia reproducible: pruebas unitarias (`xUnit`, `JUnit`), ejecución headless, bots de QA de invariantes y perfilado de rendimiento.
5. **Evaluaciones Empíricas y Context Engineering:** Autor de [`claude-real-use`](https://github.com/Cukiti/claude-real-use), framework open-source que audita consumo de contexto/tokens y mide el impacto real de las skills mediante evaluaciones reproducibles.

---

## 📂 Proyectos Públicos Destacados

### 🧠 [claude-real-use](https://github.com/Cukiti/claude-real-use) · `Open Source · MIT`
Framework y plugin de orquestación para **Claude Code** con memoria de proyecto en `.cru/`, **19 skills**, 4 subagentes especializados (exploración, verificación, revisión adversarial), hooks de sesión, ejecución paralela con `git worktree` y **evaluaciones empíricas medidas** (`+0.50` en continuidad de cierre, `+1.00` en especificación verificable).
`Node.js` `Claude Code` `OpenAI Codex` `Antigravity` `MCP` `Git Worktrees` `Evals`

### 🖥️ [StarvingDisk](https://github.com/Cukiti/StarvingDisk) · `Windows · .NET 10`
Aplicación nativa de escritorio para Windows (WPF) orientada a organizar, auditar y proteger archivos con vista previa segura. Incluye decodificación aislada en **Windows AppContainer** con cuotas de CPU/memoria (Job Objects), verificación **SHA-256**, diario transaccional con recuperación ante fallos, empaquetado MSIX y **475 pruebas automatizadas en xUnit**.
`C#` `.NET 10` `WPF` `xUnit` `PowerShell` `MSIX` `AppContainer`

### 🌱 [AgroConecta](https://github.com/Cukiti/AgroConecta) · [Demo en vivo](https://agroconecta-r69f.onrender.com/)
Marketplace agrícola web que conecta productores dominicanos con compradores. Monorepo TypeScript (**Next.js + NestJS**) respaldado por **PostgreSQL (Supabase)** con migraciones versionadas, Docker, suites automatizadas de base de datos/API/autenticación y trabajo en equipo bajo **Scrum** (Product Owner y desarrollo).
`TypeScript` `Next.js` `NestJS` `PostgreSQL` `Supabase` `Docker` `Scrum`

### 🛵 [Domifiao](https://github.com/Cukiti/Domifiao) · `Android · Kotlin`
App Android con dos roles (cliente y colmado) para pedidos a domicilio, crédito digital (*«fiao»*), fidelización y chat en tiempo real. Implementa **arquitectura MVVM + Hilt**, notificaciones push (FCM), verificación OTP con Cloud Functions, **reCAPTCHA Enterprise**, biometría, detección de root, reglas/índices de Firestore y geolocalización con Google Maps.
`Kotlin` `Jetpack Compose` `Hilt` `MVVM` `Firebase` `Cloud Functions` `Google Maps` `ML Kit`

---

## 🎮 Productos Comerciales y Proyectos Propietarios *(Código privado)*

> Estos productos forman parte de mi catálogo comercial en desarrollo/publicación (código fuente reservado por propiedad intelectual).

- **🧩 Teika Fusion** *(Android · Google Play prueba cerrada)* — Juego de puzzle con motor en **Kotlin puro (+130 clases)** desacoplado de la UI y cubierto con pruebas unitarias (`JUnit`), VFX a medida en Compose Canvas, Firebase, Play Billing y anuncios con recompensa sin *pay-to-win*.
- **🁫 Colmadón** *(PC y Android · Godot 4 · Nakama · TypeScript)* — Dominó dominicano 3D pixel art en línea para 4 jugadores con **servidor autoritativo**, salas privadas, reconexión, bots con reglas reales, juego cruzado y bot de QA respaldado por **+100 pruebas automatizadas**.
- **🚂 Rail Carnage** *(PC y Android · Godot 4.7)* — Action-roguelite 3D pixel art con **100 pruebas automatizadas en verde**, 88 casos jugables de verificación por categoría, bots de simulación de balance y perfilado de rendimiento cuadro a cuadro.

---

## 🛠️ Stack Técnico

**Agentes de IA y Automatización:**
![Claude](https://img.shields.io/badge/Claude_Code-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_Codex-412991?style=for-the-badge&logo=openai&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-0F766E?style=for-the-badge)
![Git](https://img.shields.io/badge/Git_Worktrees-F05033?style=for-the-badge&logo=git&logoColor=white)

**Móvil y Escritorio:**
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

**Web, Backend y Bases de Datos:**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Videojuegos y Calidad:**
![Godot](https://img.shields.io/badge/Godot%204-478CBF?style=for-the-badge&logo=godotengine&logoColor=white)
![xUnit](https://img.shields.io/badge/xUnit%20%2F%20JUnit-2EA44F?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)

---

## 📫 Contacto

¿Tienes un proyecto o una vacante? Escríbeme a **andersonkayle02@gmail.com** o conéctate en [LinkedIn](https://www.linkedin.com/in/anderson-carrasco-galva-a59235269/).
