---
title: "Mi configuración de Arch Linux"
description: "Guía para reconstruir mi entorno Arch Linux con Btrfs, Snapper, GNOME y herramientas de desarrollo."
pubDate: 2026-12-26
tags:
  - Arch Linux
  - Linux
  - Desarrollo
draft: true
---

Esta entrada documenta las principales decisiones y herramientas de mi instalación de Arch Linux para poder reconstruir el entorno si necesito reinstalarlo.

## Sistema base

- Arch Linux con GNOME y Wayland.
- GDM y GRUB en UEFI.
- Btrfs como sistema de archivos.
- Zram con 4 GB y compresión Zstandard.
- Sin hibernación.

### Btrfs y Snapper

El disco utiliza una partición EFI de 1 GB y una partición Btrfs. Los subvolúmenes principales son:

| Subvolumen | Montaje |
|---|---|
| `@` | `/` |
| `@home` | `/home` |
| `@log` | `/var/log` |
| `@pkg` | `/var/cache/pacman/pkg` |
| `@snapshots` | `/.snapshots` |

También se separan `/var/lib/portables` y `/var/lib/machines`.

Opciones de montaje:

```text
rw,noatime,compress=zstd:3,ssd,discard=async,space_cache=v2
```

Snapper mantiene dos configuraciones, `root` y `home`, con instantáneas de línea temporal y limpieza automática.

Retención configurada:

```bash
sudo snapper -c root set-config \
  TIMELINE_LIMIT_HOURLY=5 \
  TIMELINE_LIMIT_DAILY=7 \
  TIMELINE_LIMIT_WEEKLY=4 \
  TIMELINE_LIMIT_MONTHLY=3 \
  TIMELINE_LIMIT_QUARTERLY=0 \
  TIMELINE_LIMIT_YEARLY=0 \
  NUMBER_LIMIT=30 \
  NUMBER_LIMIT_IMPORTANT=10
```

Aplico la misma política a `home`, cambiando el perfil. Los temporizadores están habilitados:

```bash
sudo systemctl enable --now snapper-timeline.timer
sudo systemctl enable --now snapper-cleanup.timer
```

Para integrar las instantáneas en GRUB:

```bash
sudo pacman -S grub-btrfs inotify-tools
```

## Seguridad y mantenimiento

Paquetes principales:

```bash
sudo pacman -S ufw reflector fwupd pacman-contrib
```

Firewall con política restrictiva para conexiones entrantes:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo systemctl enable ufw.service
```

Las comprobaciones de firmware se realizan con fwupd:

```bash
sudo systemctl enable --now fwupd-refresh.timer
```

Las actualizaciones del sistema son manuales:

```bash
sudo pacman -Syu
```

Para consultar actualizaciones disponibles sin instalarlas:

```bash
checkupdates
```

## GNOME

Utilizo GNOME con tema oscuro y el dock predeterminado. Las extensiones instaladas son:

- **AppIndicator:** iconos de aplicaciones.
- **Clipboard Indicator:** historial del portapapeles.
- **Caffeine:** evitar temporalmente la suspensión.
- **GSConnect:** integración con Android.

Para gestionar extensiones desde Firefox:

```bash
sudo pacman -S gnome-browser-connector gnome-extensions-app
```

## Terminal y shell

La shell habitual es Zsh, con Oh My Zsh y el tema `robbyrussell`.

Paquetes y complementos:

```bash
sudo pacman -S zsh zsh-completions zsh-autosuggestions zsh-syntax-highlighting
```

En la configuración de Oh My Zsh:

```zsh
ZSH_THEME="robbyrussell"
plugins=(git)
```

Cargo las sugerencias y el resaltado de sintaxis:

```zsh
source /usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh
source /usr/share/zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```

Mantengo el resaltado de sintaxis al final de la configuración de plugins.

### Node.js y pnpm

Utilizo fnm para gestionar las versiones de Node.js:

```bash
fnm install --lts
fnm default lts-latest
```

Inicialización de fnm en `.zshrc`:

```zsh
eval "$(fnm env --use-on-cd --shell zsh)"
```

pnpm se instala desde los repositorios de Arch:

```bash
sudo pacman -S pnpm
```

### Terminal gráfico

Mi terminal principal es **Ptyxis**, integrado con GNOME:

```bash
sudo pacman -S ptyxis
```

Utilizo JetBrainsMono Nerd Font Mono.

## Herramientas de desarrollo

### Git y GitHub

Instalación:

```bash
sudo pacman -S git github-cli
```

Configuración global:

```bash
git config --global user.name "TU_NOMBRE"
git config --global user.email "TU_CORREO"
git config --global init.defaultBranch main
git config --global fetch.prune true
git config --global pull.rebase true
git config --global rebase.autoStash true
```

Autenticación con GitHub CLI:

```bash
gh auth login
gh auth setup-git
```

La autenticación SSH permite trabajar con repositorios privados.

### GitCraft

Utilizo [GitCraft](https://github.com/Vancete/gitcraft) como cliente gráfico de Git. Me interesa especialmente para las operaciones habituales: cambiar de rama, gestionar stash, fusionar ramas locales y resolver conflictos.

### Visual Studio Code

Instalo la versión de VS Code distribuida en AUR:

```bash
yay -S visual-studio-code-bin
```

Extensiones principales:

```bash
code --install-extension astro-build.astro-vscode
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension github.vscode-pull-request-github
code --install-extension github.vscode-github-actions
code --install-extension editorconfig.editorconfig
```

Conservo los ajustes personales de VS Code, incluyendo el formateo al guardar, ESLint, Prettier y Zsh como terminal integrado.

## Otras herramientas

### Solaar

Para consultar la batería y gestionar las opciones compatibles de mis periféricos Logitech:

```bash
sudo pacman -S solaar
```

Solaar reconoce el teclado Wave Keys mediante Logi Bolt y el ratón MX Vertical mediante Unifying.

### Gráficos y audio

Utilizo los controladores abiertos de AMD incluidos en Mesa. La aceleración gráfica y de vídeo está comprobada en Firefox mediante WebRender y VA-API.

El audio utiliza PipeWire y WirePlumber, integrados con GNOME.
