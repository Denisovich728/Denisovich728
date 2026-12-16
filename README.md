<p align="center">
  <img src="assets/banner.svg" alt="Felipe Denis — @Denisovich728" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/Denisovich728"><img src="https://img.shields.io/badge/GitHub-@Denisovich728-181717?style=for-the-badge&logo=github" alt="GitHub" /></a>
  <img src="https://img.shields.io/badge/Ubicación-Mérida,_Yucatán,_MX-0ea5e9?style=for-the-badge" alt="Ubicación" />
  <img src="https://img.shields.io/badge/Estado-Disponible_para_Freelance_&_TI-10b981?style=for-the-badge" alt="Disponible" />
  <a href="mailto:alejandrocanto728@gmail.com"><img src="https://img.shields.io/badge/Email-Contacto_Directo-f59e0b?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <em>Si la herramienta no existe, la construyo. Nada es imposible con suficiente esfuerzo.</em><br/>
  <em>If the tool doesn't exist, I build it. Nothing is impossible with enough effort.</em><br/>
  <sub><a href="#english-summary">Read the English summary below ↓</a></sub>
</p>

---

## Sobre mí

Soy programador freelance especializado en **integración de APIs de IA y automatización en Python**, estudiante de **Desarrollo de Software en la UTM** y constructor de herramientas propias: compiladores, decompiladores, ports nativos y utilidades de producción.

Mi terreno es el **bajo nivel**: entender cómo funciona el software por dentro y reconstruirlo para hacerlo más rápido, más pequeño y más eficiente.

- **Compiladores y lenguajes propios**, compilando directo a ensamblador (`x86-64`)
- **Ingeniería inversa** con **Ghidra** y emuladores en paralelo (`mGBA` headless + GDB)
- **Romhacking y tooling** para **Game Boy Advance (GBA / ARMv4T / Thumb)**
- **Integración de APIs de IA y automatización en Python**
- **Software industrial y CNC**: controladores láser multiplataforma y vectorización
- **Reparación de teléfonos y soporte de sistemas / TI**

> **Abierto a trabajo freelance, colaboraciones técnicas y oportunidades en soporte TI / sistemas.**

---

## Proyecto Insignia

<p align="center">
  <img src="assets/logos/huitzilopochtli.svg" alt="Logo Proyecto Huitzilopochtli" width="160" />
</p>

<h3 align="center"><a href="https://github.com/Denisovich728/Huitzilopochtli">Proyecto Huitzilopochtli</a></h3>

<p align="center">
  <strong>Lenguaje de programación compilado en español para arquitectura x86-64 (Linux y Windows)</strong><br/>
  <em>Rápido y eficiente como colibrí, poderoso como un dios.</em>
</p>

Compilador autoalojado (**Xochiquetzal**, escrito en el mismo lenguaje), optimizador con representación intermedia (IR) y eliminación de código muerto entre módulos (**La Purga**), doble objetivo nativo (`linux-x64` ELF64 y `windows-x64` PE64/Win64), gestor de paquetes propio (**Paynal**), servidor LSP (**Tzitzimime**), gráficos nativos en **Wayland** (`wl_shm`), **X11** y **Win32/GDI32**, red TCP/UDP/TLS, hilos y estructuras de datos dinámicas.

### Demos reales compiladas con `./xochi` (sin runtime externo)

<table>
  <tr>
    <td align="center" width="33%">
      <strong>Raycaster 3D DDA</strong><br/>
      <sub>Binario nativo de <strong>22,192 bytes (~21.7 KB)</strong></sub><br/><br/>
      <img src="assets/huitzilopochtli_raycaster.gif" alt="Demo Raycaster 3D en Huitzilopochtli" width="100%" />
    </td>
    <td align="center" width="33%">
      <strong>Estrés de Partículas Wayland</strong><br/>
      <sub><strong>20,000 partículas</strong> en <strong>30,360 bytes (~29.6 KB)</strong>, solo <code>libc</code></sub><br/><br/>
      <img src="assets/huitzilopochtli_particulas.gif" alt="Demo Partículas Wayland en Huitzilopochtli" width="100%" />
    </td>
    <td align="center" width="33%">
      <strong>Space Invaders GUI</strong><br/>
      <sub>Juego arcade nativo en <code>uxmal</code></sub><br/><br/>
      <img src="assets/huitzilopochtli_space_invaders.gif" alt="Demo Space Invaders en Huitzilopochtli" width="100%" />
    </td>
  </tr>
</table>

### Auditoría real de binarios y sintaxis

<p align="center">
  <img src="assets/huitzilopochtli_terminal.svg" alt="Auditoría real de Xochiquetzal con ./xochi auditemos" width="88%" />
</p>

```hu
códice<tenoch.consola>;
códice<uxmal.wayland>;

función principal() -> ent64:
    consola.escribir("Hola desde Huitzilopochtli — directo a x86-64\n");
    retornar 0;
```

- **Códices incluidos:** `tenoch` (`consola`, `sistema`, `archivo`, `mate`, `memoria`, `texto`), `uxmal` (`wayland`, `ventana`, `ventana_win`), `chichen` (`red`, `red_win`, `tls`), `chacmultun` (`hilos`, `hilos_win`), `texcoco` (`lista`, `mapa` FNV-1a, `json`) y `tezcatlipoca` (pruebas unitarias).
- **Tooling completo:** `./xochi` (compilación, IR, ASM, auditoría y binarios gemelos Linux/Windows), `./paynal` (gestor de paquetes estilo `pip`), `./tzitzimime` (LSP) y extensión para VS Code / VSCodium.

---

## Logro Destacado · Ingeniería Inversa GBA

Decompilé por completo **Harvest Moon: Friends of Mineral Town** (Game Boy Advance):

> **100% del código llevado a C — 3,454 funciones**, reconstruidas función por función hasta coincidir con la lógica original del juego.

<p align="center">
  <img src="assets/fio_decomp_terminal.svg" alt="FIO Decomp — 3,454 funciones de Harvest Moon FoMT" width="88%" />
</p>

Para lograrlo construí [**FIO Decomp (`GBA-Decompiler-FINIS-OMNIVM-IMPOSSIBILIVM`)**](https://github.com/Denisovich728/GBA-Decompiler-FINIS-OMNIVM-IMPOSSIBILIVM): un pipeline autónomo en Java (Ghidra Headless 7 fases), PowerShell y Python que combina **mGBA headless** con un filtro inteligente de activos multimedia (LZ77, Huffman, RLE, audio M4A/Sappy, paletas BGR555), propagación estricta ARM/Thumb y resolución universal de *jump tables*.

---

## Proyectos Destacados

### 1. [FOMT Studio](https://github.com/Denisovich728/FOMT_Studio)
*Suite integral de ingeniería inversa y ROM Hacking para Harvest Moon: FoMT / MFoMT (GBA)*

Desarrollada en **Python 3 + PyQt6** con arquitectura modular desacoplada y soporte en **8 idiomas**:
- **Titan Engine (Mapas & Tilesets):** compresión/descompresión nativa en Python de BIOS LZ77 (`0x10`), Marvelous LZ (`0x70`) y RLE, edición en RAM a 60 FPS, exportación/importación de 4 capas BMP (`BG3`, `BG2`, `BG1`, `Colisión`) y redimensionado dinámico sin corrupción de coordenadas.
- **NPC AI Engine:** mapeo de los 42 NPCs y 41 nodos espaciales de Mineral Town con macromapa interactivo y edición de waypoints horarios.
- **SlipSpace Script Engine v4:** lenguaje de alto nivel tipo C para los 1,328 eventos de la ROM con puente a `agbcc 2.9.x` (ARM THUMB).
- **Melody & Symphony Engine:** editor pixel art de retratos y metasprites con inyección bit-perfect.

<p align="center">
  <img src="assets/fomt_studio.png" alt="Captura real de FOMT Studio" width="90%" />
</p>

---

### 2. [Theseus-GRBL](https://github.com/Denisovich728/Theseus-GRBL)
<img src="assets/logos/theseus_grbl.svg" alt="Logo Theseus GRBL" width="42" align="left" />

*Controlador Láser CNC multiplataforma (.NET 10 + Avalonia UI + SkiaSharp) para Linux y Windows*

Derivado bajo **GNU GPLv3** de [LaserGRBL](https://github.com/arkypita/LaserGRBL), preservando el núcleo original (`LaserGRBL.Core`) con interfaz nativa para **Linux (`linux-x64`)** y **Windows (`win-x64`)** sin Wine ni Mono:
- Visor 2D acelerado con SkiaSharp, límites suaves estrictos `0..Max X/Y` y calibración de 4 esquinas.
- Origen **G54 persistente** (`G10 L20 P1 X0 Y0`) restaurado automáticamente tras Pause/Reset y jog anti-runaway.
- Importador vectorial **SVG / DXF** y raster, **Modo en Serie (Step & Repeat)** con pausas de enfriamiento (`M5 S0` + `G4 P5`) y bloqueo de suspensión (`systemd-inhibit`).
- Aprovisionamiento **Wi-Fi / Servidor SD** por USB para MKS DLC32 / ESP3D, FluidNC y Ortur / GrblHAL.

<p align="center">
  <img src="assets/theseus_grbl.png" alt="Captura real de Theseus GRBL en Linux" width="90%" />
</p>

---

### 3. [PhotoVector](https://github.com/Denisovich728/Photo-Vector)
<img src="assets/logos/photovector.png" alt="Logo PhotoVector" width="42" align="left" />

*Preparador visual de imágenes, trazos y vectores SVG para grabado y corte láser CNC (Linux y Windows)*

Aplicación de escritorio en **Python + PyQt6** licenciada bajo **GNU GPLv3**, con compilación portátil para Linux x64 y Windows x64 (incluyendo soporte legacy para Windows 7/8):
- Procesamiento de imágenes PNG, JPG, BMP, WEBP y SVG en blanco y negro y escala de grises.
- Múltiples modos de preparación para grabado láser, ajuste de texto, expansión de lienzo, inserción de logo y doble exportación raster/vectorial.
- Control automático de consumo de CPU (`<=50%` de hilos lógicos) y pipelines de CI/CD en GitHub Actions.

<p align="center">
  <img src="assets/photovector.png" alt="Captura real de PhotoVector en Linux" width="90%" />
</p>

---

### 4. Más herramientas y proyectos de bajo nivel

| Proyecto | Enfoque técnico | Descripción |
| --- | --- | --- |
| [**GBA-Decompiler (FIO Decomp)**](https://github.com/Denisovich728/GBA-Decompiler-FINIS-OMNIVM-IMPOSSIBILIVM) | `Ghidra` · `Java` · `PowerShell` · `Python` | Pipeline universal de decompilación masiva para ROMs GBA (perfiles Marvelous, Game Freak, Capcom, Camelot). |
| [**Psychic-Hand-OS**](https://github.com/Denisovich728/Psychic-Hand-OS) | `OSDev` · `C` · `ASM` | Sistema operativo y herramientas propias de bajo nivel. |
| [**Gaf-E-xpress**](https://github.com/Denisovich728/Gaf-E-xpress) | `Python` · `SVG` | Generador de gafetes vectoriales listos para imprenta (`4.5 × 1.5 cm`) individual y por lotes CSV. |
| [**RPS-ADVANCE**](https://github.com/Denisovich728/RPS-ADVANCE) | `C++17` | Juego de consola con manos dibujadas en perspectiva 3D e IA adaptativa que aprende de tus hábitos. |
| [**Tickets-s-Lambda**](https://github.com/Denisovich728/Tickets-s-Lambda) | `JS` · `Fabric.js` · `QR` | Gestión de eventos, editor interactivo de mapas de mesas/asientos y escáner/generador de tickets QR. |
| [**MeriMed_DPR**](https://github.com/Denisovich728/MeriMed_DPR) | `Full Stack` | Herramienta aplicada para gestión y flujo operativo médico. |

---

## Stack Tecnológico

**Lenguajes**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![ASM x86-64](https://img.shields.io/badge/ASM_x86--64-111827?style=flat-square&logo=assemblyscript&logoColor=white)
![Huitzilopochtli](https://img.shields.io/badge/Huitzilopochtli-.hu-f59e0b?style=flat-square)

**Sistemas, GUI e Ingeniería Inversa**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Wayland](https://img.shields.io/badge/Wayland-FFBC00?style=flat-square&logo=wayland&logoColor=black)
![Ghidra](https://img.shields.io/badge/Ghidra-E53935?style=flat-square)
![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Avalonia UI](https://img.shields.io/badge/Avalonia_UI-8B44AC?style=flat-square)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=flat-square&logo=qt&logoColor=white)
![ARM / GBA](https://img.shields.io/badge/ARMv4T_/_GBA-0091BD?style=flat-square&logo=arm&logoColor=white)

---

## Estadísticas de GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Denisovich728&show_icons=true&theme=tokyonight&hide_border=true" alt="Estadísticas de GitHub de Denisovich728" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Denisovich728&layout=compact&theme=tokyonight&hide_border=true" alt="Lenguajes más usados de Denisovich728" />
</p>

---

## Contacto

- **Correo (contacto principal):** [alejandrocanto728@gmail.com](mailto:alejandrocanto728@gmail.com)
- **Discord:** `Denisovich728`
- **Reddit:** `Denisovich728`
- **Teléfono (solo mensajes):** `+52 9993851097`
- **Ubicación:** Mérida, Yucatán, México

---

<a id="english-summary"></a>

## About me (English)

I am a freelance programmer specialized in **AI API integration and Python automation**, a **Software Development student at UTM**, and a builder of my own tools: compilers, decompilers, native ports, and production utilities.

My ground is **low-level software**: understanding how software works under the hood, and rebuilding it faster, smaller, and more efficient.

**Open to freelance work, collaborations, and IT support / systems opportunities.**

### Flagship & Featured Work

- **[Huitzilopochtli](https://github.com/Denisovich728/Huitzilopochtli):** A Spanish programming language that compiles directly to **x86-64 assembly** (Linux ELF64 & Windows PE64). Self-hosted compiler (**Xochiquetzal**), IR optimizer & cross-module dead-code elimination (**La Purga**), native **Wayland (`wl_shm`) / X11 / Win32** graphics, TCP/UDP/TLS networking, threads, data structures, LSP server (**Tzitzimime**), and its own package manager (**Paynal**). Includes a full 3D raycaster in **22,192 bytes** and **20,000 particles** on native Wayland in **30,360 bytes** (linking only `libc`).
- **100% GBA Decompilation Highlight:** Fully decompiled **Harvest Moon: Friends of Mineral Town (GBA)** — **3,454 / 3,454 functions brought to C**, powered by **[FIO Decomp](https://github.com/Denisovich728/GBA-Decompiler-FINIS-OMNIVM-IMPOSSIBILIVM)**.
- **[FOMT Studio](https://github.com/Denisovich728/FOMT_Studio):** Full PyQt6 reverse-engineering & ROM hacking suite for Harvest Moon FoMT/MFoMT (native LZ77/0x70 compression, 60 FPS map editor, NPC AI schedule editor, C-like event script compiler via `agbcc`, 8 languages).
- **[Theseus-GRBL](https://github.com/Denisovich728/Theseus-GRBL):** Cross-platform Laser CNC controller (**.NET 10 + Avalonia UI + SkiaSharp**) natively ported from LaserGRBL for Linux and Windows (GPLv3).
- **[PhotoVector](https://github.com/Denisovich728/Photo-Vector):** Visual image & SVG vector preparation tool for Laser CNC engraving/cutting (Python + PyQt6, GPLv3).

### Contact (English)

- **Email (main contact):** [alejandrocanto728@gmail.com](mailto:alejandrocanto728@gmail.com)
- **Discord / Reddit:** `Denisovich728`
- **Phone (messages only):** `+52 9993851097`
- **Location:** Mérida, Yucatán, Mexico
