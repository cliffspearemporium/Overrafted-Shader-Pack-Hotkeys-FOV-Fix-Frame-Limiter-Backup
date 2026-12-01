# Overrafted Shader Pack – Hotkeys, FOV Fix, Frame Limiter & Backup

**Author:** cliffspearemporium
**Domain:** gaming‑utilities
**Category:** Games, Trainers & Mods

---

## Overview

This open‑source project enhances the Overrafted shader pack experience by adding convenient hotkey controls, correcting field‑of‑view issues, limiting frame rates for smoother performance, and providing an automatic backup system. It is designed for players who want a more stable and customizable visual experience without modifying the core game files.

---

## Features

| Feature | Description |
| ------- | ----------- |
| **Hotkey Integration** | Assign custom key combinations to toggle shader effects, switch presets, and enable/disable overlays on the fly. |
| **FOV Fix** | Automatically corrects field‑of‑view distortion that can occur with certain shader configurations. |
| **Frame Limiter** | Caps the frame rate to a user‑defined value, reducing GPU load and preventing overheating. |
| **Backup System** | Creates versioned backups of your shader configuration before each change, allowing easy rollback. |
| **Cross‑Platform** | Works with Windows and Linux versions of the game that support the Overrafted shader pack. |
| **Open‑source** | Licensed under MIT, contributions are welcome. |

---

## Installation

1. **Download the latest release** from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive into your game’s `shaderpacks` directory.

3. Run `install.sh` (Linux/macOS) or `install.bat` (Windows) as an administrator.

4. Follow the on‑screen prompts to configure default hotkeys and frame‑limit values.

---

### Hotkeys

- Open the `` file located in the installation folder.
- Define your preferred key bindings using the format:

  ```
 ACTION=KEY
  ```

 Example:

  ```
 TOGGLE_SHADER=F9
 SWITCH_PRESET=Ctrl+F10
  ```

- Save the file and press **F5** in‑game to reload the configuration.

### FOV Fix

- The FOV correction is enabled by default.
- To adjust the correction factor, edit `` and set the `FOV_MULTIPLIER` value (default `1.0`).

### Frame Limiter

- Open ``.
- Set `MAX_FPS` to your desired cap (e.g., `60`).
- Disable the limiter by setting `MAX_FPS=0`.

### Backup

- Backups are stored in the `backups/` subfolder with timestamps.
- To restore a previous configuration, copy the desired file over the active config and restart the game.

---

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the enhancement or bug fix.

Please ensure that all code follows the existing style guidelines and includes appropriate documentation.

---

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub.

Happy gaming!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```