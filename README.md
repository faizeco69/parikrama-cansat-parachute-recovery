# CanSat and Parachute Recovery System

**Parikramaka club project** · CAD assembly, onboard sensor/electronics layout, and servo-driven parachute deployment design by Faiz Alam.

## Overview

This Parikrama CanSat project combines a CanSat CAD assembly with a separate parachute deployment mechanism. The assembly archive contains a modeled ESP32-based electronics stack with BNO055, BME280, PMS5003, MQ-135, LoRa, microSD, a 2S 300 mAh Turnigy battery, buzzer, and buck-converter components. A second assembly models a parachute canister/lid mechanism actuated by an MG90S servo.

The accompanying case study, *Parachute Systems for Payload Recovery: A Case Study* (Parikramaka, 2026; Faiz Alam), reviews round, cruciform, and ram-air parachutes for model-satellite payload recovery. It selects a **cruciform canopy** as a balance of stability and simplicity and recommends **ripstop nylon**. The paper gives a terminal-velocity calculation model and typical input ranges, but does not specify a final CanSat mass, canopy dimensions, deployment altitude, or measured descent result. Those project-specific values are left open rather than inferred from the CAD archive.

## System and engineering flow

```mermaid
flowchart TD
    A[Define CanSat mission and payload envelope] --> B[Select onboard sensing and telemetry components]
    B --> C[Integrate ESP32, sensors, LoRa, storage, battery and power conversion]
    C --> D[Model CanSat enclosure, plates, shell and component placement]
    D --> E[Design parachute canister, lid and MG90S servo mechanism]
    E --> F[Compare round, cruciform and ram-air recovery canopies]
    F --> G[Select cruciform canopy for passive payload recovery]
    G --> H[Choose canopy material; study recommends ripstop nylon]
    H --> I[Estimate descent rate from mass, air density, drag coefficient and area]
    I --> J[Size canopy and packing volume for actual payload mass]
    J --> K[Verify deployment, line routing, stability and recovery clearance]
    K --> L[Bench and drop testing; record descent and deployment results]
    subgraph CanSat electronics
      S1[ESP32 controller] --> S2[BNO055 orientation]
      S1 --> S3[BME280 environment]
      S1 --> S4[PMS5003 particles]
      S1 --> S5[MQ-135 gas sensor]
      S1 --> S6[LoRa telemetry and microSD logging]
      S7[2S 300 mAh battery] --> S8[Buck converter and power distribution]
      S8 --> S1
    end
    C -. architecture .-> S1
    subgraph Recovery assembly
      R1[Parachute cylinder] --> R2[Retaining lid]
      R3[MG90S servo] --> R2
      R2 --> R4[Canopy release]
      R4 --> R5[Payload descent and recovery]
    end
    E -. CAD assembly .-> R1
    I -. validation .-> K
```

## Key components and values

| Parameter | Value / description | Source |
|---|---|---|
| Project affiliation | Parikramaka club project | Case study and project context |
| Main CAD assembly | SolidWorks assembly archive with shell, plates, vertical plate, electronics and sensor models | `cansat assembly.zip` contents |
| Controller | ESP32 model | CAD archive |
| Orientation sensor | BNO055 model | CAD archive |
| Environmental sensor | BME280 PCB model | CAD archive |
| Particulate sensor | PMS5003 model | CAD archive |
| Gas sensor | MQ-135 model | CAD archive |
| Telemetry | LoRa model | CAD archive |
| Data storage | MicroSD module and card models | CAD archive |
| Battery model | Turnigy 2S, 300 mAh | CAD archive filename |
| Other electronics | Buzzer and buck converter models | CAD archive |
| Recovery actuation | MG90S servo assembly | Parachute deployment archive |
| Recovery mechanism | Parachute cylinder and lid assembly | Parachute deployment archive |
| Recommended canopy type | Cruciform; selected for stability and simple passive recovery | Case study |
| Recommended canopy material | Ripstop nylon; described as very high strength and excellent durability | Case study |
| Terminal velocity model | `V = sqrt((2 × m × g) / (ρ × Cᴅ × A))` | Case study |
| Typical terminal velocity range | 3–8 m/s (paper’s typical parameter table) | Case study |
| System mass range | 0.05–0.5 kg (general range in paper; not a measured project mass) | Case study |
| Gravity | 9.81 m/s² | Case study |
| Sea-level air density | 1.225 kg/m³ | Case study |
| Drag coefficient range | 0.75–1.5 | Case study |
| Reference canopy area range | 0.02–0.5 m² | Case study |
| Project-specific canopy size and test result | Not specified in supplied files | Source review |

The case study prints the drag coefficient as `Cₙ`; the standard drag-coefficient symbol `Cᴅ` is used in the equation above to clarify the variable's role. Values in the “typical range” rows are literature ranges from the paper, not confirmed CanSat design targets.

## Visual showcase

![CanSat CAD assembly views](images/All%20view.png)

![CanSat isometric CAD render](images/iso%20metric.png)

## Repository structure

```text
.
├── cad/
│   ├── cansat assembly.zip                # CanSat structure and electronics assembly
│   └── parachute deployment.zip            # servo-actuated recovery mechanism assembly
├── docs/
│   └── Parachute case study by faiz.docx
├── images/
│   ├── All view.png
│   └── iso metric.png
├── .gitattributes                          # Git LFS rules
├── .gitignore
└── README.md
```

Both original CAD archives and the case study are retained without editing. Archive contents were reviewed to identify modeled components; archive files are tracked with Git LFS for CAD asset handling.

