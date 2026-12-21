<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=111418&height=220&section=header&text=PITLANE&fontSize=85&fontColor=C5F65C&fontAlignY=43&desc=L%20I%20V%20E%20R%20Y%20%20%20S%20T%20U%20D%20I%20O&descAlignY=73&descSize=18&descColor=FFFFFF" width="100%" alt="Pitlane Livery Studio">

### YOUR CAR. YOUR COLORS. YOUR IDENTITY.

A dedicated 3D livery editor for Assetto Corsa.

![Version](https://img.shields.io/badge/VERSION-0.5.0-C5F65C?style=for-the-badge&labelColor=16191D)
![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS_64BIT-FFFFFF?style=for-the-badge&labelColor=16191D)
![Status](https://img.shields.io/badge/STATUS-BETA-FFB347?style=for-the-badge&labelColor=16191D)
![Offline](https://img.shields.io/badge/OFFLINE-READY-C5F65C?style=for-the-badge&labelColor=16191D)

<br>

[![Download](https://img.shields.io/badge/↓_DOWNLOAD_LATEST_RELEASE-C5F65C?style=for-the-badge&labelColor=C5F65C)](https://github.com/SilasCoding2011/Pitlane/releases)

[Features](#features) • [Installation](#installation) • [Controls](#controls) • [Compatibility](#compatibility) • [Roadmap](#roadmap)

</div>

> The v0.5.0 beta download is not available yet.

---

## About Pitlane

Pitlane Livery Studio is a standalone desktop application designed to make creating custom liveries for Assetto Corsa easier and more accessible.

Paint directly on your car, create racing stripes, reposition sponsor logos and build your own racing identity with an intuitive layer-based editor.

Whether you're designing a Formula car, a GT3 championship entry or your personal road car, Pitlane gives you the tools to bring your ideas to life.

> All vehicles and textures are loaded directly from your own Assetto Corsa installation. No vehicle downloads are required.

---

## Features

### 🏎️ 3D Livery Editor

- Interactive 3D vehicle preview
- Direct painting on vehicle surfaces
- Individual body part selection
- Part isolation and visibility controls
- Multiple camera angles
- 2D texture and UV wireframe views
- Adjustable studio lighting

### 🎨 Painting & Design

- Custom colors and HEX color input
- Freehand brush painting
- Surface-following grid system
- Adjustable racing stripes and curves
- Custom text and racing numbers
- Color picker and opacity controls
- Layer-based editing
- Undo and redo

### 🪞 Smart Mirroring

- Paint on both sides simultaneously
- Copy individual stickers to the opposite side
- Preserve readable sponsor lettering where the model allows
- Link and unlink mirrored layers

### 🏷️ Sticker Library

Explore a built-in collection of over 6,000 offline designs.

| Category | Available designs |
|----------|------------------:|
| Brands & Sponsors | 3,330 |
| Shapes & Symbols | 2,527 |
| National Flags | 249 |
| **Total** | **6,106** |

- Searchable sticker database
- Favorite stickers
- Custom image imports
- Extract existing sponsor logos
- Reposition and recolor extracted stickers
- Personal sticker collection

### 📂 Import & Export

| Format | Support |
|--------|---------|
| KN5 | Local vehicle loading |
| DDS | Import & export |
| PSD / PSB | Raster layer import |
| PNG / JPEG | Import |
| SVG | Rasterized import |
| WebP / BMP / TGA | Import |
| ZIP | Skin package import |
| .pitlane | Editable project saving |

### 🌍 Language Support

| Language | Availability |
|----------|:------------:|
| 🇬🇧 English | ✅ |
| 🇩🇪 German | ✅ |
| 🇹🇷 Turkish | ✅ |
| 🇫🇷 French | ✅ |
| 🇮🇹 Italian | ✅ |
| 🇪🇸 Spanish | ✅ |

Some messages are still being translated.

---

## Installation

### Get started in four steps

1. Download the latest Windows ZIP from the [Releases](https://github.com/SilasCoding2011/Pitlane/releases) page when available.
2. Extract the downloaded archive.
3. Launch `Pitlane-0.5.exe`.
4. Select your vehicle and start designing.

Pitlane automatically searches for your Assetto Corsa installation.

If automatic detection fails, manually select your game directory through the Garage menu.

### Example installation directory

```text
C:\Program Files (x86)\Steam\steamapps\common\assettocorsa
```

### System Requirements

| Component | Requirement |
|-----------|-------------|
| Operating System | Windows x64 |
| Game | Assetto Corsa |
| Graphics | WebGL-compatible GPU for 3D editing |
| Internet | Not required for editing |
| Runtime | Windows .NET Framework |

The application includes its own Electron runtime. No Node.js installation is required.

---

## Controls

| Shortcut | Action |
|:--------:|--------|
| `V` | Select vehicle part |
| `G` | Paint vehicle part |
| `B` | Brush tool |
| `P` | Surface grid and stripes |
| `D` | Sticker library |
| `K` | Extract existing sticker |
| `T` | Text tool |
| `M` | Move artwork |
| `X` | Toggle symmetrical editing |
| `Shift + X` | Copy to opposite side |
| `Alt + Click` | Select overlapping parts |
| `I` | Isolate selection |
| `H` | Hide selection |
| `F` | Focus selection |
| `Ctrl + I` | Import files |
| `Ctrl + S` | Save project |
| `Ctrl + O` | Open project |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo |
| `Esc` | Exit current tool |

---

## Compatibility

Pitlane supports original Assetto Corsa vehicles and compatible third-party mods.

- Original Kunos vehicles
- Compatible community vehicles
- Formula cars
- GT and endurance cars
- Road cars
- Custom skin folders
- Content Manager-compatible skin exports

Compatibility depends on the vehicle's model structure, materials and UV mapping.

Encrypted or unsupported models may only offer limited texture editing.

---

## Saving Your Design

Pitlane provides two ways to save your work.

### Save Project

Save your editable design as a `.pitlane` project, including your layers and imported artwork.

### Export Skin

Export your finished livery directly into a new Assetto Corsa skin folder.

```text
assettocorsa/
└── content/
    └── cars/
        └── your_car/
            └── skins/
                └── your_custom_livery/
```

Your original skin remains untouched.

---

## Roadmap

Ideas for future development include:

- [ ] Advanced material editing
- [ ] Metallic and matte paint finishes
- [ ] Carbon fiber patterns
- [ ] Advanced vector drawing tools
- [ ] Custom fonts
- [ ] Additional lighting environments
- [ ] Improved automatic background removal
- [ ] Advanced layer grouping
- [ ] Additional language support

These are potential future features. No release dates have been announced.

---

## Known Limitations

- Shared UV coordinates can affect multiple vehicle parts.
- Some encrypted vehicle models cannot be loaded in 3D.
- Complex Photoshop effects may appear differently.
- Custom Shaders Patch materials may differ from the studio preview.
- The Windows executable is currently unsigned.

---

## License

This project is licensed under the [MIT License](LICENSE).

## Disclaimer

Pitlane Livery Studio is an independent community project.

It is not affiliated with or endorsed by Kunos Simulazioni, Assetto Corsa, Content Manager or any automotive manufacturer.

All trademarks, logos and brand names belong to their respective owners.

No original vehicle models or game textures are distributed with this software.

---

<div align="center">

### PITLANE LIVERY STUDIO

**Designed for the sim racing community.**

Made with passion for motorsport.

⭐ If you enjoy Pitlane, consider starring this repository.

<img src="https://capsule-render.vercel.app/api?type=rect&color=C5F65C&height=5&section=footer" width="100%">

</div>
