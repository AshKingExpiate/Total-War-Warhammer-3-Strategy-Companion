# Total‑War‑Warhammer‑3‑Strategy‑Companion

**Author:** AshKingExpiate

**Domain:** Gaming companion for *Total War: Warhammer 3*

---

## Overview

The **Total‑War‑Warhammer‑3‑Strategy‑Companion** is an open‑source helper designed to make planning battles, managing armies, and tracking campaign progress easier for players of *Total War: Warhammer 3*. It provides an in‑game overlay, automated calculations, and customizable scripts so you can focus on tactics instead of manual bookkeeping.

---

## Features

| Category | Description |
|----------|-------------|
| **Battle Planner** | Visualize unit composition, calculate points costs, and simulate match‑ups before you deploy. |
| **Army Manager** | Keep a persistent record of your forces, upgrade paths, and attachments across multiple play‑throughs. |
| **Campaign Tracker** | Log territories, objectives, and diplomatic status with exportable CSV/JSON reports. |
| **Overlay Integration** | Real‑time on‑screen panels that show key stats without leaving the battlefield. |
| **Automation Scripts** | Write simple scripts (Lua‑based) to automate repetitive tasks such as recruitment queues or resource allocation. |
| **Cross‑Platform** | Works on Windows 10/11 and Linux (via Wine). |
| **Open Source** | Fully transparent code under the MIT license – contributions are welcome! |

---

## Installation

1. **Download** the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. Run `setup.exe` (or the appropriate script for Linux) and follow the on‑screen prompts.

4. Launch the companion before starting *Total War: Warhammer 3*.

---

### Quick Start

```text
# Launch the companion
TotalWarCompanion.exe

# Open the overlay (default hotkey: F9)
```

- The main window lets you create a new army profile, import existing data, or open the battle planner.
- Use the **Settings** tab to adjust overlay position, refresh rate, and hotkeys.

### Custom Scripts

Scripts are stored in the `scripts/` directory. A simple example that auto‑queues recruitment:

```lua
-- auto_recruit.lua
function onTurnStart()
    if army.gold >= 100 then
        army:recruit("Spearmen", 5)
    end
end
```

Enable the script from the **Scripts** menu.

### Data Export

Export your campaign log:

```bash
# Export to CSV
TotalWarCompanion.exe --export campaign.csv
```

The generated file can be opened in spreadsheet programs for deeper analysis.

---

## Contributing

We welcome contributions!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/awesome‑feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the improvement.

Please follow the existing code style and include tests for new functionality.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub.

Happy campaigning!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```