<div align="center">

# 🤖 Toots
### The Autonomous Maze-Solving Micromouse 🐭🧩

**Drop it in a maze. Walk away. Toots maps every wall, finds the shortest path to the center, and races back on a speed run, with zero human input.**

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![Fusion 360](https://img.shields.io/badge/Fusion_360-F58220?style=for-the-badge&logo=autodesk&logoColor=white)

![Algorithm](https://img.shields.io/badge/algorithm-floodfill_(BFS)-8e44ad?style=flat-square)
![Control](https://img.shields.io/badge/control-PID-2ecc71?style=flat-square)
![Sensors](https://img.shields.io/badge/sensors-3×_VL53L0X_ToF-3498db?style=flat-square)
![Maze](https://img.shields.io/badge/maze-8×8-e67e22?style=flat-square)
![Birzeit University](https://img.shields.io/badge/Birzeit_University-🎓-555?style=flat-square)

<br>

<img src="media/speedrun.gif" width="320" alt="Toots doing a speed run through the maze">

*⚡ Toots completing a speed-run pass after the exploration phase*

</div>

---

## 🧠 What can Toots do?

| | Capability | How |
|:-:|---|---|
| 👀 | **Sees the walls** | Three VL53L0X time-of-flight sensors (front, left, right) detect walls in real time |
| 📏 | **Knows where it is** | Interrupt-driven magnetic wheel encoders track every cell it moves |
| 🗺️ | **Plans the shortest path** | A floodfill (BFS) solver maps the maze and recomputes as new walls appear |
| 🎯 | **Drives perfectly straight** | PID-corrected differential drive keeps it centered between walls |
| 📡 | **Talks to you live** | A web dashboard served straight from the ESP32 for monitoring and live tuning |

---

## 🏁 How a run works

```
   🟢 START                    🔍 EXPLORE                    🏠 RETURN                    ⚡ SPEED RUN
 placed at the     ──▶   maps walls cell by cell,   ──▶   floods back to the    ──▶   races the shortest
  start cell              floodfill updates live           start cell                 known path at full speed
```

| Mode | Trigger | What it does |
|---|---|---|
| 💤 `MODE_IDLE` | Default, or after any run finishes | Motors stopped, waiting for a command |
| 🔍 `MODE_SOLVE` | `solve` | Explores the maze, mapping walls with floodfill as it goes |
| 🏠 `MODE_RETURN` | `return` | Floods back to the start cell |
| ⚡ `MODE_SPEEDRUN` | `speedrun` (needs a completed map and the robot at start) | Runs the shortest known path at full speed |

---

## ⚙️ How it works

**👀 Wall sensing.** Three ToF sensors feed a correction function that keeps the robot centered between walls, or at a fixed offset from a single wall, while driving forward.

**📏 Motion tracking.** Interrupt-driven encoder ticks on both wheels are compared through a PID loop to keep the two motors synchronized.

**🗺️ Path planning.** A floodfill (BFS) solver computes the shortest path to the maze center as the robot explores, and recomputes as new walls are discovered.

**📶 Connectivity.** WiFi credentials are never hardcoded. On first boot, the ESP32 opens a setup access point (`TOOTs-Setup`); the operator picks a network and enters credentials once, and they are stored to flash.

**📊 Monitoring.** A dashboard at `http://toots.local` shows live sensor data, current position and run mode, with controls to tune PID, turn timing and wall-following parameters without re-flashing.

📖 Full technical detail: [`software/README.md`](software/README.md)

---

## 🔩 Hardware

<div align="center">

| <img src="hardware/components/esp32/esp32-devkit.jpeg" width="80"> | <img src="hardware/components/motor-driver/drv8833.jpeg" width="80"> | <img src="hardware/components/encoder/n20-encoder.jpg" width="80"> | <img src="hardware/components/tof-sensor/vl53l0x.jpg" width="80"> |
|:-:|:-:|:-:|:-:|
| **ESP32 Dev Kit** | **DRV8833** | **N20 + encoder** | **VL53L0X ×3** |
| the brain 🧠 | motor driver | 6V, 530 RPM | wall eyes 👀 |

</div>

| Component | Part | Role |
|---|---|---|
| MCU | ESP32 Dev Kit | Runs firmware and web dashboard |
| Motor driver | DRV8833 | Drives both motors |
| Motors | N20 DC with magnetic encoder, 6V, 530 RPM | Differential drive with speed feedback |
| Distance sensors | VL53L0X ×3 | Front, left and right wall detection |
| Chassis | Custom 3D-printed | Sized to the maze cell constraints |

🔌 Full parts list, pin map and wiring notes: [`hardware/README.md`](hardware/README.md)
🖨️ Chassis STL and Fusion 360 source: [`hardware/3d-models/`](hardware/3d-models/README.md)

---

## 🚀 Getting started

**You need:**
- Arduino IDE with the ESP32 board package
- Libraries: `WiFiManager` (tzapu), `VL53L0X`, `ESPmDNS` (bundled with the ESP32 core)

**Steps:**
1. 📂 Open `software/toots.ino` in the Arduino IDE
2. 🔌 Select the correct ESP32 board and port
3. ⬆️ Upload
4. 📶 On first boot, connect to the `TOOTs-Setup` network and enter your WiFi credentials
5. 📊 Open `http://toots.local` (or the IP shown in Serial output) to reach the dashboard

---

## 📚 Documentation

| Resource | What's inside |
|---|---|
| 🔩 [`hardware/README.md`](hardware/README.md) | Full parts list, pin map and per-component wiring notes |
| 🖨️ [`hardware/3d-models/`](hardware/3d-models/README.md) | Chassis STL file and Fusion 360 source |
| 💻 [`software/README.md`](software/README.md) | Firmware architecture, run modes, dashboard API, tunable parameters |
| 📋 [Trello board](https://trello.com/invite/b/69e2683745c4a1b255d148a3/ATTI001aa2c3a295a99a65e10da04925d9e88B10C430/interface-project) | Full project build log |

---

## 📁 Repository structure

```
maze-solver-micromouse/
├── README.md
├── media/
│   └── speedrun.gif
├── software/
│   ├── README.md
│   └── toots.ino
└── hardware/
    ├── README.md
    ├── components/
    └── 3d-models/
```

---

## 🛠️ The journey

The project began with component selection and procurement, followed by chassis design in Fusion 360, built to fit within maze cell constraints while keeping the weight low enough not to strain the motors. The chassis was 3D-printed and assembled alongside firmware development.

The floodfill solving logic was validated in simulation before going onto the hardware, to confirm the algorithm was correct independent of sensor noise or mechanical variance.

The full build log, including design decisions and iteration history, is on the [Trello board](https://trello.com/invite/b/69e2683745c4a1b255d148a3/ATTI001aa2c3a295a99a65e10da04925d9e88B10C430/interface-project).

---

## 👥 Team

| Member | GitHub |
|---|---|
| Razan Shalabi | [@Razan-Shalabi](https://github.com/Razan-Shalabi) |
| Shatha Abualrub | [@Holmes-99](https://github.com/Holmes-99) |
| Lara Daifallah | [@LaraDaifallah](https://github.com/LaraDaifallah) |
| Ghada Swalha | |

**Instructor:** Wasel Ghanem · **Birzeit University**

---

## 📜 License

Submitted as academic coursework. The code is available to study and reference.

<div align="center">

<br>

**🐭 If Toots made it to the center of your heart, leave a ⭐**

</div>
