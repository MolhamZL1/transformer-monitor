<div align="center">

# ⚡ Smart Transformer Monitoring & Protection System

**A wireless early-warning system that watches distribution transformers and cuts the load automatically before they fail.**

![ESP8266](https://img.shields.io/badge/MCU-ESP8266-0b5d4b)
![ESP-NOW](https://img.shields.io/badge/Radio-ESP--NOW-b9a779)
![Laravel](https://img.shields.io/badge/Dashboard-Laravel-ff2d20)
![Chart.js](https://img.shields.io/badge/Charts-Chart.js-ff6384)
![Syria Tech Harvest](https://img.shields.io/badge/Built%20at-Syria%20Tech%20Harvest%20S3-042623)

<img src="docs/images/final-project.jpg" width="760" alt="The final prototype: a miniature neighbourhood with a transformer, a house and a municipality building">

</div>

---

## Table of contents

- [The problem](#the-problem)
- [Our solution](#our-solution)
- [How it works](#how-it-works)
- [Hardware](#hardware)
- [The demo prototype](#the-demo-prototype)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [The journey](#the-journey)
- [Gallery](#gallery)
- [Roadmap](#roadmap)
- [Team](#team)
- [Acknowledgements](#acknowledgements)

---

## The problem

Imagine a winter night. Everyone is awake with their heaters on, and the neighbourhood transformer is slowly overheating. Nobody notices. Minutes later: an explosion, a blackout, and a municipality that has no idea what just happened.

Transformers are the heart of the power grid. When one fails we lose more than electricity: equipment is destroyed and homes and businesses lose power. Worse, we usually learn about the fault **after** it happens, because monitoring today is manual: a technician has to physically walk by and check.

## Our solution

A small circuit installed on every transformer that **measures continuously and protects it on its own**:

- 🌡️ **Continuous temperature monitoring** with a DHT11 sensor attached to the transformer.
- 🔌 **Automatic protection**: when the temperature gets dangerous, a relay cuts the load immediately.
- 🔔 **Instant local alert** with a buzzer and an LCD screen.
- 📡 **Wireless communication with ESP-NOW**: no router and no Internet are needed between nodes.
- ➕ **Zero-touch provisioning**: a new node is added automatically, with no manual configuration.
- 🗺️ **Central dashboard**: a map showing every transformer and its state, the active faults, and live charts. A maintenance engineer sees the whole network from one place and goes straight to the transformer that needs attention.

> The transformer is protected **before** it fails, not after.

## How it works

```mermaid
flowchart LR
    subgraph NODE["Transformer node (ESP8266)"]
        T["DHT11 temperature sensor"] --> E["ESP8266"]
        E --> R["5V relay: cuts the load"]
        E --> B["Buzzer"]
        E --> L["LCD 16x2 (I2C)"]
    end
    E -- "ESP-NOW" --> G["Gateway (ESP8266)"]
    G -- "HTTP POST (JSON + API key)" --> D["Laravel dashboard"]
    D --> M["Leaflet map"]
    D --> F["Active faults"]
    D --> C["Chart.js charts"]
```

1. Each **node** reads the transformer temperature and shows its state locally.
2. If the temperature becomes dangerous, the node sounds the buzzer, shows a warning on the LCD, and the **relay cuts the load**.
3. The node sends its data over **ESP-NOW** to the **gateway**, which forwards it to the dashboard as JSON over HTTP, authenticated with an API key.
4. The **Laravel dashboard** shows each transformer on a Leaflet map, lists active faults, and plots the readings with Chart.js.

<p align="center">
  <img src="docs/images/dashboard.png" width="760" alt="The monitoring dashboard">
</p>

## Hardware

| Component                            | Role                                                     | Pin / interface | Status       |
| ------------------------------------ | -------------------------------------------------------- | --------------- | ------------ |
| ESP8266 (node)                       | Reads the sensor, drives the outputs, talks over ESP-NOW | -               | ✅ in use    |
| ESP8266 (gateway)                    | Receives ESP-NOW data and posts it to the dashboard      | -               | ✅ in use    |
| DHT11                                | Transformer temperature                                  | D7              | ✅ in use    |
| 5V relay (COM / NC)                  | Cuts the whole load                                      | D6              | ✅ in use    |
| Buzzer                               | Audible alarm                                            | D5              | ✅ in use    |
| LCD 16x2                             | Local status display                                     | I2C             | ✅ in use    |
| 10 Ω / 5 W ceramic resistor + switch | Simulates overload heating in the demo                   | -               | ✅ demo only |
| INA219                               | Current and voltage sensing                              | I2C (D1 / D2)   | 🔜 planned   |

<p align="center">
  <img src="docs/images/circuit-diagram.jpeg" width="760" alt="Circuit schematic">
</p>

## The demo prototype

To make the system easy to understand, we built a miniature neighbourhood:

- A **laser-cut MDF base** with the scene drawn on it: a road, a house, poles, a transformer, and a power-supply housing.
- **3D-printed enclosures** for the circuit, the house and the transformer.
- The node's circuit box sits next to the transformer, with the DHT11 touching it.
- The **gateway** has its own small box and represents the **municipality building**.
- All real wiring is hidden under the board.

**Running the demo:** switching on the resistor heats the transformer model, the dashboard shows the temperature rising, and once it gets dangerous the relay cuts the whole load: the house light goes out and the alarm sounds.

## Repository structure

```text
.
├── app/, routes/, resources/, ...   # Laravel dashboard (Leaflet map, active faults, Chart.js)
├── firmware/
│   ├── node/                        # ESP8266 transformer node: DHT11, relay, buzzer, LCD, ESP-NOW
│   └── gateway/                     # ESP8266 gateway: receives ESP-NOW, posts JSON to the dashboard
└── docs/
    ├── images/                      # photos, schematic, dashboard screenshot
    └── presentation.html            # animated pitch presentation
```

## Getting started

**1. Wire the hardware** following the schematic and the pin table above.

**2. Flash the firmware**

- Flash [`firmware/node`](firmware/node) onto each transformer node.
- Flash [`firmware/gateway`](firmware/gateway) onto the gateway board, and set your Wi-Fi credentials, the dashboard URL and the API key.

> Keep real Wi-Fi passwords and API keys out of Git: commit placeholders only.

**3. Run the dashboard** (from the repository root)

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Set the same API key in the dashboard `.env` that you configured on the gateway.

**4. Pitch presentation (optional).** Open [`docs/presentation.html`](docs/presentation.html) in a browser. It is a single offline file: click, <kbd>Space</kbd> or <kbd>←</kbd> to move forward, <kbd>→</kbd> to go back, <kbd>F</kbd> for full screen.

## The journey

This project started as an open question: **what if the transformer could warn us before it fails?**

- **20 October 2026:** **Syria Tech Harvest** (Season 3) begins at the Digit center in Damascus: six weeks of evening sessions, lectures and mentoring.
- **Defining the problem:** we started from a worksheet, _"Who is the user, and what is the real problem?"_, and kept asking until the answer was clear.
- **Incubation at the FabLab:** we got hands-on access to a laser cutter, a 3D printer and a soldering iron, and learned tools we had never used.
- **Mentor feedback:** one of our professors told us the circuit needed to be improved. We agreed to simulate first, then print the enclosures, the house and the transformer, then simulate the temperature rise.
- **Building:** we dropped the breadboard, designed a compact circuit box, laser-cut the MDF scene and assembled everything.
- **Pitch day:** a 3-minute pitch in front of guests, with an animated presentation we built for the occasion.

<!-- TODO: add the final result / award here if there is one -->

## Gallery

<table>
  <tr>
    <td align="center"><img src="docs/images/fablab-3d-printer.jpg" width="300" alt="3D printer at the FabLab"><br><sub>Printing the enclosures</sub></td>
    <td align="center"><img src="docs/images/fablab-laptops.jpg" width="300" alt="Working at the FabLab"><br><sub>Working at the FabLab</sub></td>
    <td align="center"><img src="docs/images/poster-with-project.jpg" width="300" alt="The project next to its poster"><br><sub>The project next to our poster</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/mentors.jpg" width="300" alt="The team with the mentors"><br><sub>With our mentors</sub></td>
    <td align="center"><img src="docs/images/lecturer-group.jpg" width="300" alt="Group photo with a lecturer after a session"><br><sub>After a lecture</sub></td>
    <td align="center"><img src="docs/images/team-with-frame.jpg" width="300" alt="The team holding the frame"><br><sub>The frame we received</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/molham-with-frame.jpg" width="300" alt="Molham holding the frame"><br><sub>Molham with the frame</sub></td>
    <td align="center"><img src="docs/images/certificate.jpg" width="300" alt="Attendance certificate"><br><sub>Attendance certificate</sub></td>
    <td></td>
  </tr>
</table>

## Roadmap

- [x] Wireless temperature monitoring with ESP-NOW nodes
- [x] Automatic load cut-off with local alarm
- [x] Dashboard with map, active faults and charts
- [x] Physical demo prototype
- [ ] Add **current and voltage sensing** (INA219) to detect overload _before_ the temperature rises
- [ ] Improve the circuit design based on mentor feedback

## Team

|                          |                                                          |
| ------------------------ | -------------------------------------------------------- |
| **Molham Al-Sheikh Ali** | Software engineer · [molham.dev](https://www.molham.dev) |
| **Omar Al-Sayyad**       | Engineer                                                 |

## Acknowledgements

Our thanks to everyone who made this possible:

- The organizers of **Syria Tech Harvest**, and the event director **Dr. Abdul Latif**
- **Digit**, for hosting the program in Damascus
- **Damascus Governorate** and **Sanad Youth for Development**
- The **FabLab**, for incubating the project and teaching us the tools
- Our lecturers: **Dr. Ahmad Firas Hamada**, **Eman Shreiki**, **Tariq Al-Malek** and **Roa Zaghra**

<p align="center">
  <img src="docs/images/logos.png" height="90" alt="Damascus Governorate, Digit and Sanad">
</p>
