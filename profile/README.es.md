<div align="center">

[![pt](https://img.shields.io/badge/-🇧🇷_Português-0b1220?style=for-the-badge)](https://github.com/C4-Labs/.github/blob/main/profile/README.md) [![en](https://img.shields.io/badge/-🇺🇸_English-0b1220?style=for-the-badge)](https://github.com/C4-Labs/.github/blob/main/profile/README.en.md) [![es](https://img.shields.io/badge/-🇪🇸_Español-3dff9a?style=for-the-badge)](https://github.com/C4-Labs/.github/blob/main/profile/README.es.md)

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/banner.es.svg" alt="C4 Labs: herramientas abiertas para convertir un Android viejo en servidor" width="100%">

<br>

[![headless-lab](https://img.shields.io/github/v/release/C4-Labs/headless-lab?style=for-the-badge&label=headless-lab&color=3dff9a&labelColor=0b1220&logo=android&logoColor=3dff9a)](https://github.com/C4-Labs/headless-lab/releases/latest)
[![Documentación](https://img.shields.io/badge/docs-c4labs.fefeh.fun-f472b6?style=for-the-badge&logo=materialformkdocs&logoColor=white&labelColor=0b1220)](https://c4labs.fefeh.fun)
[![Licencia MIT](https://img.shields.io/github/license/C4-Labs/headless-lab?style=for-the-badge&color=8b98a5&labelColor=0b1220)](https://github.com/C4-Labs/headless-lab/blob/master/LICENSE)

</div>

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/divider.svg" alt="" width="100%" height="6">

Herramientas abiertas para convertir **un Android antiguo en un servidor headless**: Termux, root (Magisk o KernelSU), poca RAM y mucho cuidado con lo que puede salir mal.

El teléfono guardado en el cajón todavía tiene CPU, RAM, Wi-Fi y una batería que funciona como SAI. Solo falta quitar la interfaz del camino, **sin miedo a romper el equipo**.

## 🧪 Proyectos

### [headless-lab](https://github.com/C4-Labs/headless-lab)

Apps, ZRAM/swap, batería, táctil y pantalla para el día a día de un servidor dentro de un teléfono. **11 herramientas**, documentación en portugués, inglés y español, licencia MIT.

<div align="center">

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/terminal.en.svg" alt="Termux · Galaxy A03 Core" width="640">

<sub>Salidas reales del Galaxy A03 Core, resumidas para que quepan.</sub>

</div>

- `appctl`: central de apps, con nivel de riesgo, paquetes críticos bloqueados, copia de seguridad y `--restore`
- `createswap`: swap y ZRAM con plan en pantalla, protección de RAM, rollback y restauración en el arranque
- `battery`: informe completo de batería, con temperatura de varias fuentes
- `touch-ctl`, `screen-state` y `screen-toggle`: táctil y pantalla bajo control, también desde scripts
- `labpulse`: telemetría en Discord, alertas y panel web local
- `hl-diag` y `hl-env`: informe filtrado y detección del equipo
- `user-list` y `fk-ctl`: usuarios de Android e identidad de Termux

```bash
git clone https://github.com/C4-Labs/headless-lab.git
cd headless-lab && ./install.sh
```

### 📱 Equipos probados

| Equipo | Android | Root |
|---|---|---|
| Galaxy A03 Core | 13 Go | Magisk |
| Redmi Note 12 4G | 13 · MIUI 14 | KernelSU |
| Galaxy J7 Prime | 8.1 · Havoc OS | Magisk |

La próxima versión está en **beta** en `master`: mira el [changelog](https://github.com/C4-Labs/headless-lab/blob/master/CHANGELOG.md) (en portugués).

### C4 Panel Center

<div align="center">

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/c4-panel-center.es.svg" alt="C4 Panel Center 4.0.0 beta" width="560">

</div>

Primeras versiones beta 4.0.0 muy pronto.

## 🛡️ Principios

1. **Mostrar antes de tocar.** El plan aparece en pantalla, con `--dry-run` y confirmación.
2. **Siempre poder volver atrás.** Copia de seguridad, deshacer y rollback automático.
3. **Nunca bloquear el arranque.** El hook espera al sistema y siempre termina con `exit 0`.

## 🤝 Participa

¿Tienes un Android antiguo con root? Ejecuta `hl-diag` y abre un **[reporte de equipo](https://github.com/C4-Labs/headless-lab/issues/new/choose)**. También ayuda [abrir una issue](https://github.com/C4-Labs/headless-lab/issues), mejorar la [documentación](https://c4labs.fefeh.fun) o dejar una ⭐.

## 👥 Quiénes somos

- **[Renato](https://github.com/Renato-dev1)**: creador y mantenedor de headless-lab.
- **Fefeh**: documentación y sitio web.

<img src="https://raw.githubusercontent.com/C4-Labs/.github/main/profile/assets/divider.svg" alt="" width="100%" height="6">
