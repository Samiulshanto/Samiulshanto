<div align="center">

# 👋 Hi, I'm Samiul Shanto

**Desktop App Developer · Embedded & EEE Builder · Linux Tinkerer**

[![PLC_OS_FOR_ESP32](https://img.shields.io/badge/Project-PLC__OS__FOR__ESP32-1f6feb?style=flat-square)](https://github.com/Samiulshanto/PLC_OS_FOR_ESP32)
[![SirialX](https://img.shields.io/badge/Project-SirialX-2ea043?style=flat-square)](https://github.com/Samiulshanto/SirialX)
[![TxEditor](https://img.shields.io/badge/Project-TxEditor-8957e5?style=flat-square)](https://github.com/Samiulshanto/TxEditor)

</div>

> [!IMPORTANT]
> **B.Sc. in EEE (Ongoing) · Diploma in Electronics (Kushtia PI, Bangladesh)** — bridging electrical engineering, raw silicon, industrial PLCs, and all kinds of Linux distros to build fast desktop apps, TUIs, and smart hardware.

$$
\text{Samiul}_{\text{system}} = \int_{\text{PCB}}^{\text{Desktop}} \left(\text{Rust} + \text{Python} + \text{Linux}\right)\, d\text{Silicon}
$$

---

### ⚡ Full-Stack Hardware-to-Desktop Architecture

```mermaid
flowchart LR
  subgraph HW ["Electrical & Hardware"]
    PCB["KiCad PCB & FreeCAD"] --> MCU["STM32 / ESP32 / RPi"]
    PLC["Siemens LOGO! & OpenPLC"] --> MCU
  end

  subgraph SYS ["Systems & OS"]
    MCU --> CORE["Rust / C / C++ / FreeRTOS"]
    CORE --> LINUX["Linux - All Distros"]
  end

  subgraph UI ["Desktop & Userland"]
    LINUX --> APP["Python / PySide / PyQt / Flutter / TUI"]
    APP --> P1(["PLC_OS_FOR_ESP32"])
    APP --> P2(["SirialX"])
    APP --> P3(["TxEditor"])
  end
```

---

### ⌨️ Tech Switchboard

| Layer | Stack |
| :--- | :--- |
| **Core Languages** | <kbd>Python</kbd> <kbd>Rust</kbd> <kbd>C</kbd> <kbd>C++</kbd> <kbd>JavaScript</kbd> <kbd>QML</kbd> |
| **Desktop & UI** | <kbd>PySide</kbd> <kbd>PyQt</kbd> <kbd>Tkinter</kbd> <kbd>Electron.js</kbd> <kbd>Flutter</kbd> <kbd>TUI</kbd> |
| **OS & Tooling** | <kbd>Linux (All Distros)</kbd> <kbd>Git</kbd> <kbd>GitHub</kbd> <kbd>React.js</kbd> <kbd>Node.js</kbd> <kbd>Deno</kbd> |
| **Embedded & IoT** | <kbd>STM32</kbd> <kbd>ESP32</kbd> <kbd>Raspberry Pi</kbd> <kbd>Arduino</kbd> <kbd>FreeRTOS</kbd> <kbd>MQTT</kbd> <kbd>LoRaWAN</kbd> |
| **PLC & Hardware** | <kbd>Siemens LOGO!</kbd> <kbd>OpenPLC</kbd> <kbd>Ladder Logic</kbd> <kbd>Structured Text</kbd> <kbd>KiCad</kbd> <kbd>FreeCAD</kbd> |
| **Data & Design** | <kbd>SQLite</kbd> <kbd>PostgreSQL</kbd> <kbd>Figma</kbd> <kbd>Illustrator</kbd> |

---

### 📊 Live Telemetry

<p align="center">
  <img height="155" src="https://github-stats-extended.vercel.app/api?username=Samiulshanto&show_icons=true&theme=transparent&hide_border=true" alt="Samiul's GitHub Stats" />
  <img height="155" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Samiulshanto&layout=compact&theme=transparent&hide_border=true" alt="Top Languages" />
</p>

---

### 🔌 Hardware Probes (Click to Expand)

<details>
<summary>⚡ IC Pinout & Firmware Status</summary>

```diff
+ SYSTEM  : SAMIUL-SHANTO // B.SC. EEE · DIPLOMA IN ELECTRONICS
+ KERNEL  : Linux (multi-distro)
+ STATUS  : boring 🪴 — building desktop apps & embedded systems
! UART    : md.samiul.hasan.shanto@gmail.com
```

| Pin | Signal | Assignment |
| :--- | :--- | :--- |
| `EDU` | Academic | B.Sc. in EEE (Ongoing) · Diploma in Electronics (Kushtia PI) |
| `VCC` | Focus | Desktop Apps, Rust, Python, Embedded, IoT & PLC |
| `GND` | Origin | Bangladesh |
| `TXD` | Contact | `md.samiul.hasan.shanto@gmail.com` |

</details>

<details>
<summary>📍 Ping Origin Coordinates (Interactive GeoJSON Map)</summary>

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Samiul Shanto",
        "education": "B.Sc. in EEE | Diploma in Electronics (Kushtia PI)",
        "focus": "Desktop Apps, Linux, Embedded & PLC"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [89.1194, 23.9028]
      }
    }
  ]
}
```

</details>
