# Automated Warehouse PLC Control Simulation (GX Works3 & Factory I/O)

PLC Ladder Logic control simulation for the **Factory I/O Automated Warehouse** scene using **Mitsubishi PLC (GX Works3)** and **MX OPC Server** (`1000 ms` read/write cycle).

**Video Demo:** [YouTube Demo](https://youtu.be/8thByQM86zI)

## System Architecture

```text
Factory I/O (Warehouse Scene) ◄──► MX OPC Server (1000 ms) ◄──► Mitsubishi PLC (GX Works3 Ladder Logic)
```

## Implemented Scope

- **Conveyor & Stacker Crane Control:** Automated load/unload sequencing, X/Z axis positioning sensors, and rack-bin handling.
- **Safety Interlocks & Alarms:** Emergency Stop (`X0`), Stop/Start (`X1`/`X2`), Home/Reset (`X3`), and status indicator lamps.
- **OPC Tag Integration:** Full signal mapping between Factory I/O I/O tags and GX Works3 devices (`X0–XA`, `Y0+`) documented in [`docs/io_mapping.md`](docs/io_mapping.md).

## Screenshots

| Factory I/O Warehouse Scene | GX Works3 Ladder Logic |
| :---: | :---: |
| ![Factory IO Warehouse](images/Factory%20IO%20Warehouse.png) | ![GX Works3 Ladder](images/gxworks3_ladder.png) |

| MX OPC Server | Device Mapping |
| :---: | :---: |
| ![MX OPC](images/MXOPC.png) | ![Device Mapping](images/Device%20Mapping.png) |

## Repository Structure

```text
├── docs/io_mapping.md                        # Complete PLC <-> Factory I/O tag table
├── factoryio_scene/Automated Warehouse.factoryio
├── gxworks3_project/warehouse.gx3            # Mitsubishi GX Works3 Ladder project
└── images/                                   # Simulation & configuration screenshots
```

## How to Run

1. Open `gxworks3_project/warehouse.gx3` in **GX Works3** and start the PLC Simulator.
2. Configure **MX OPC Server** with the device tags listed in [`docs/io_mapping.md`](docs/io_mapping.md).
3. Open `factoryio_scene/Automated Warehouse.factoryio` in **Factory I/O**, connect the OPC driver, and switch to **Run** mode.
