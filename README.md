 <p align="center">
  **OnceMotion**<br>
  *Text Animation Plugin for Adobe Premiere Pro*
</p>

<p align="center">
  🇬🇧 English · <a href="README.fa.md">🇮🇷 فارسی</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-555555" alt="Windows">
  <img src="https://img.shields.io/badge/Adobe-Premiere%20Pro-9999FF" alt="Premiere Pro">
  <img src="https://img.shields.io/badge/Version-1.5.1-D9B43B" alt="Version">
  <img src="https://img.shields.io/badge/Extension-CEP-333333" alt="CEP">
</p>

---

## Preview

### Main Interface & Path Editor

Create and edit motion paths using a variety of tools.

![OnceMotion Path Editor](OnceMotion-Preview-01.png)

### Effects & Filters

Includes effects such as CC Light Sweep, Deep Glow, Text Background, and Glassmorphism.

![OnceMotion Effects](OnceMotion-Preview-02.png)

### Animation

Adjust and control text animations.

![OnceMotion Animation](OnceMotion-Preview-03.png)

---

## Features

**Path Editor**

- Create paths using Pen, Curvature, Pencil, and Shapes tools.
- Edit Bezier points and handles.
- Rotate, resize, and reverse paths.

**Animation**

- Create and combine entrance and exit animations.
- Adjust speed, duration, direction, and position.
- Supports Reverse, Loop, and various Easing options.

**Effects**

- CC Light Sweep
- Deep Glow
- Text Background
- Glassmorphism

**Preset Library**

- Save and delete custom presets.
- Import and export OnceMotion presets.
- Read and analyze Premiere Pro `.prfpset` files.

**Additional Tools**

- Full-screen animation preview.
- Show or hide path guides.
- Undo and Redo.
- Export rendered output directly to the Premiere Pro timeline.

---

## Export & Timeline

Animations are rendered as transparent PNG sequences matching the active sequence settings and placed on the timeline at the current Playhead position.

**Note:** The final output consists of rendered images, so the text cannot be edited in Premiere Pro. The original video and audio remain unchanged.

---

## Installation

### Method 1: Install Using ZXP Installer

1. Download and install [ZXP Installer](https://aescripts.com/learn/zxp-installer/).

2. Open `OnceMotion.zxp` with ZXP Installer or drag and drop it into the application window.

3. Once installation is complete, launch Premiere Pro.

4. Open the plugin from:

**Window → Extensions → OnceMotion**

### Method 2: Manual Installation

1. Close Premiere Pro.

2. Copy the `OnceMotion` folder to:

`%APPDATA%\Adobe\CEP\extensions\`

3. Set the `PlayerDebugMode` value to `1` in the Windows Registry.

Example registry path:

`HKEY_CURRENT_USER\Software\Adobe\CSXS.11`

Or version `.12`.

4. Launch Premiere Pro and open the plugin using the menu path above.

---

## Preset Storage

Custom presets are stored in the `user-presets.json` file. Use Import and Export to transfer them to another system.

---

## Version

**OnceMotion 1.0.0**
