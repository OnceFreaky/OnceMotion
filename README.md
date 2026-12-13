
<p align="center">
  <strong>OnceMotion</strong><br>
  <em>A Professional Text Animation Toolkit for Adobe Premiere Pro</em>
</p>

<p align="center">
  <a href="README.fa.md">🇮🇷 فارسی</a> · <strong>🇬🇧 English</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-555555" alt="Windows">
  <img src="https://img.shields.io/badge/Adobe-Premiere%20Pro-9999FF" alt="Premiere Pro">
  <img src="https://img.shields.io/badge/Version-1.5.1-D9B43B" alt="Version">
  <img src="https://img.shields.io/badge/Extension-CEP-333333" alt="CEP">
</p>

# Bring Motion to Your Typography.

OnceMotion is a professional text animation panel for Adobe Premiere Pro. Design custom motion paths, create dynamic text animations, combine entrance and exit effects, apply creative filters, and save reusable presets—all from one workspace.

**Designed by Once Freaky**

---

## Interface Preview

### Path Editor & Main Workspace

Create and customize motion paths using Pen, Curvature, Pencil, and built-in Shapes tools.

![OnceMotion Path Editor](OnceMotion-Preview-01.png)

### Creative Filters

Enhance your typography with CC Light Sweep, Deep Glow, Text Background, and Glassmorphism.

![OnceMotion Creative Filters](OnceMotion-Preview-02.png)

### Keyframe Animation

Animate supported properties with individual keyframes and customizable easing options.

![OnceMotion Keyframe Controls](OnceMotion-Preview-03.png)

---

## Features

### Text & Typography
- Select fonts installed on your Windows system.
- Adjust font size, color, tracking, and alignment.
- Apply different colors to individual words.
- Support for Persian and English text, including right-to-left text handling and Persian/Arabic character shaping.

### Path Editor
- Create custom paths using Pen, Curvature, and Pencil tools.
- Generate paths using built-in shapes.
- Edit anchor points and Bezier handles.
- Smooth, convert, delete, reverse, clear, rotate, and resize paths.
- Animate text along custom paths or display it as regular centered text.

### Animation Controls
- Combine independent entrance and exit animations.
- 8 built-in entrance presets.
- 8 built-in exit presets.
- Adjust animation speed, duration, direction, start and end positions.
- Reverse and loop animation behavior.
- Apply different easing options.

### Creative Filters

Available visual effects:

- **CC Light Sweep**
- **Deep Glow**
- **Text Background**
- **Glassmorphism**

Filter settings are rendered into the exported frames and can be saved with presets.

*Note: Glassmorphism creates a translucent overlay. It does not blur the footage behind it.*

### Keyframe Animation

Create keyframes for supported properties:

- Opacity
- Scale
- Rotation
- Position X / Y
- Blur
- Path Position
- Supported effect properties

Available easing options:

- Linear
- Smooth
- Ease In
- Ease Out
- Hold

### Preset Library
- Browse built-in presets.
- Save and delete custom presets.
- Import and export OnceMotion preset files.
- Inspect supported Premiere `.prfpset` files.

*Premiere preset import limitation: The importer maps recognized effect names to approximate OnceMotion presets. Original keyframe values and curves are not converted.*

### Preview & Workflow
- Preview animations inside the panel.
- Customize preview size and background.
- Show or hide motion path guides.
- Use full-screen preview with playback and scrubbing.
- Undo and redo recent changes.
- Apply rendered animations directly to the Premiere Pro timeline.

---

## How Rendering Works

OnceMotion renders animations as a sequence of transparent PNG frames using the active sequence's dimensions and frame rate.

Premiere Pro then imports the image sequence and places it on the first available video track above the footage at the current playhead position.

**Important:** The final output is a rendered image sequence, not a native editable text layer.

The panel preview is an in-panel guide and does not create a live text layer in Premiere Pro's Program Monitor.

To modify an animation after applying it, update the settings and apply it again. Remove the previous rendered clip if it is no longer needed.

Your original footage and audio are not modified by this workflow.

---

## Requirements

- Adobe Premiere Pro 2019 (13.0) or newer
- CEP 9.0 or newer
- Windows 10 or Windows 11

---

## Installation

The ZXP package may be unsigned. If your ZXP installer rejects it, use a trusted signing workflow or install the extension manually.

### Manual Installation (Windows)

1. Close Adobe Premiere Pro.
2. Copy the extracted `OnceMotion` extension folder to:

   `%APPDATA%\Adobe\CEP\extensions\`

3. Enable unsigned CEP extensions by setting the `PlayerDebugMode` string value to `1` under the appropriate Adobe CSXS registry version, such as:

   `HKEY_CURRENT_USER\Software\Adobe\CSXS.11`

   or `.12`.

4. Restart Adobe Premiere Pro.
5. Open:

   **Window → Extensions → OnceMotion**

Only enable unsigned extensions when you trust the package and understand the security implications.

---

## Preset Storage

Personal presets are stored in the user's OnceMotion data directory in:

`user-presets.json`

Use the panel's Import and Export controls to transfer presets between systems.

---

## Version

**Current documented version: 1.5.1**

---

## Known Limitations

- Timeline output is a transparent PNG image sequence, not editable text.
- Glassmorphism cannot blur the footage behind the transparent overlay.
- `.prfpset` import is an approximate mapping by effect name; original keyframe values and curves are not converted.
- Premiere Pro integration and installer behavior may vary between systems.

Test the extension in your own Premiere Pro environment before using it in production projects.

---

## Credits

Created and designed by **Once Freaky**.

<p align="center">
  <a href="README.fa.md">Read this documentation in Persian 🇮🇷</a>
</p>
