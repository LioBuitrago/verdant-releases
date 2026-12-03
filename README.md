# Kairos — releases

Public builds of **Kairos**, a desktop habitat for thinking through long projects. Formerly Verdant.

→ [verdant.plus](https://verdant.plus) · [try the demo](https://verdant.plus/demo)

## Download

[Latest release](https://github.com/LioBuitrago/verdant-releases/releases/latest):

| System | File |
|---|---|
| Linux | `Kairos_x.y.z_amd64.AppImage` · `.deb` · `.rpm` |
| Windows | `Kairos_x.y.z_x64-setup.exe` |
| macOS (Apple Silicon) | `Kairos_x.y.z_aarch64.dmg` |

The app updates itself; updates are verified with a minisign signature.

## Install

**Linux**

    chmod +x Kairos_*.AppImage && ./Kairos_*.AppImage
    sudo dpkg -i Kairos_*.deb        # Debian, Ubuntu
    sudo rpm -i Kairos-*.rpm         # Fedora, openSUSE

**Windows** — run the installer. The installer is not code-signed yet, so SmartScreen may warn: choose *More info → Run anyway*.

**macOS** — open the `.dmg` and drag Kairos to Applications. The app is not notarized yet: the first time, right-click it and choose *Open*.

---

## En español

Descarga la [última versión](https://github.com/LioBuitrago/verdant-releases/releases/latest) para tu sistema (tabla de arriba). Los instaladores todavía no están firmados: en Windows elige *Más información → Ejecutar de todas formas*; en macOS, la primera vez, clic derecho sobre la app → *Abrir*. La app se actualiza sola.

---

The source is developed privately; this repository only distributes builds. Questions: hi@verdant.plus
