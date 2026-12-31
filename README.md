# SPECTER Protocol

**Spectrum Passive Electromagnetic Collection, Triangulation, and Environmental Reconnaissance**

A distributed passive signals intelligence protocol for mesh-networked nodes. SPECTER enables a network of low-cost SDR-equipped devices to collaboratively detect, classify, triangulate, and track RF emitters across an operational area without any node revealing its own position, using zero-knowledge cryptographic proofs for collaborative geolocation.

SPECTER is a companion protocol to [VEIL](https://github.com/Celaris-Industries/Verified-Encrypted-Intelligence-Layer) and a core subsystem of [BLACKLINK OS](https://github.com/Celaris-Industries/BLACKLINK-OS), developed by Kuester-Kamara Investment LLC.

---

## The Problem

Every electronic device transmits. Police radios, automated license plate readers (ALPRs/Flock cameras), cell towers, IMSI catchers (Stingrays), surveillance drones, IoT sensors, vehicle telematics. The electromagnetic spectrum is a continuous, involuntary broadcast of what is happening in an area.

Today, the ability to listen to and make sense of this broadcast is limited to two extremes:

- **Nation-state SIGINT** (NSA, GCHQ, military intelligence): Dedicated hardware costing millions, centralized ground stations, classified infrastructure, top-down command authority. Effective but inaccessible.
- **Single-device detection** (radar detectors, RF scanners, SDR hobbyist tools): One device, one snapshot, no correlation, no tracking, no network effect. Cheap but limited.

Nothing exists in between. There is no protocol for a distributed network of commodity SDR devices to collaboratively build a persistent, real-time electromagnetic map of their environment while preserving the position privacy of each sensing node.

SPECTER fills this gap.

---

## Core Concepts

### 1. Local Observation Engine

Each SPECTER node runs a continuous passive RF sweep using a software-defined radio (RTL-SDR, HackRF, or equivalent). The SDR covers approximately 24 MHz to 1.7 GHz, capturing:

- Public safety radio (P25 digital trunking, analog FM)
- ALPR/surveillance camera data uplinks (cellular, proprietary)
- Cellular infrastructure (tower broadcasts, handshake patterns)
- Drone control links (2.4 GHz / 5.8 GHz)
- Short-range devices (Bluetooth, WiFi, ISM band)
- Unknown or anomalous transmissions

When the SDR detects an active emitter, the node records an **Observation Record** locally:

```
ObservationRecord {
  observation_id:    UUID v7
  timestamp:         GPS-synchronized UTC (nanosecond precision)
  frequency:         Center frequency in Hz
  bandwidth:         Occupied bandwidth in Hz
  modulation:        Detected modulation type
  signal_strength:   RSSI in dBm
  burst_pattern:     Temporal pattern descriptor
  rf_fingerprint:    SHA-256 hash of Specific Emitter Identification features
  bearing:           Estimated angle of arrival (if dual-antenna equipped)
  bearing_confidence: Confidence interval in degrees
  classification:    Local ML classification result
  node_id:           Observing node (never transmitted externally)
  node_coordinates:  Observing node position (never transmitted externally)
}
```

The `node_id` and `node_coordinates` fields are **never transmitted**. They exist only in the node's local store for internal triangulation computation.

### 2. RF Fingerprinting (Specific Emitter Identification)

Every physical transmitter has manufacturing imperfections that create a unique signal signature, analogous to a human voiceprint. These imperfections manifest as:

- Carrier frequency offset (the transmitter is never exactly on its target frequency)
- Phase noise characteristics
- I/Q imbalance
- Power amplifier nonlinearities
- Transient turn-on behavior

SPECTER extracts these features and computes a **fingerprint hash** that uniquely identifies a specific physical device, not just its type or frequency. This allows distributed nodes to determine they are observing the **same device** without sharing any location data.

The fingerprint extraction pipeline:

```
Raw IQ samples
  -> Transient detection (isolate turn-on burst)
  -> Feature extraction (carrier offset, phase noise, I/Q stats, PA curve)
  -> Feature vector normalization
  -> SHA-256 hash of normalized feature vector
  -> rf_fingerprint
```

Two observations with matching `rf_fingerprint` values and temporally correlated `timestamp` values are determined to be observations of the same physical emitter.

### 3. Zero-Knowledge Collaborative Triangulation

This is the core invention of SPECTER. It enables two or more nodes to compute the geographic position of an emitter without any node revealing its own position to any other node or to the network.

#### The Problem

Classical triangulation requires combining bearing measurements from known positions. If Node A is at position P_A with bearing B_A, and Node B is at position P_B with bearing B_B, the emitter is at the intersection of the two bearing lines. But computing this intersection requires knowing P_A, P_B, B_A, and B_B, which means every participating node must reveal its position.

#### The SPECTER Solution

SPECTER uses a zero-knowledge proof circuit that computes the bearing intersection inside the proof system. The circuit takes each node's position and bearing as **private inputs** (known only to that node) and produces the emitter's computed position as the **public output**, along with a proof that the computation was performed correctly.

No participating node learns any other node's position. The network learns only the emitter's position. The proof is mathematically verifiable by any node.

**Triangulation Proof Circuit** (`specter:circuit:triangulate:v1`):

```
Public Inputs:
  - rf_fingerprint_hash      (identifies the emitter)
  - timestamp_window          (correlation window)
  - computed_emitter_position (the output: lat, lon)
  - confidence_radius         (accuracy estimate in meters)

Private Inputs (per participating node):
  - node_coordinates          (the node's GPS position)
  - bearing_measurement       (angle of arrival)
  - bearing_confidence        (measurement quality)
  - signal_strength           (RSSI, used for distance estimation)

Constraints:
  1. Each node's bearing line, projected from its coordinates at its
     measured angle, passes within confidence_radius of computed_emitter_position
  2. RSSI-derived distance estimates are consistent with the geometric solution
  3. The geometric solution minimizes residual error across all bearing lines
  4. At least 2 independent nodes contributed observations
  5. Timestamp correlation: all observations fall within timestamp_window
```

The proof is generated collaboratively using a multi-party computation (MPC) protocol layered on top of the proof system, so no single node ever holds all private inputs. Each node contributes its private inputs to the MPC, which produces the proof and the computed position without any party seeing the others' inputs.

#### Protocol Flow

```
1. Node A detects emitter, generates ObservationReport:
   { rf_fingerprint, frequency, timestamp, classification }
   (NO position or bearing data included)

2. Node A broadcasts ObservationReport over mesh

3. Node B detects same emitter (fingerprint + timestamp match),
   responds with its own ObservationReport

4. Nodes A and B initiate MPC triangulation:
   a. Establish encrypted channel (X25519 key agreement)
   b. Each node commits its private inputs (position, bearing)
      using Pedersen commitments
   c. Run MPC protocol to evaluate triangulation circuit
   d. Circuit produces: emitter position + ZK proof
   e. Both nodes receive the emitter position and proof
   f. Neither node learns the other's position

5. Emitter position + proof broadcast to mesh as a LocatedEmitter record
   Any node can verify the proof without participating in the computation

6. If 3+ nodes observed the emitter, additional observations
   refine the position estimate (over-determined system, least-squares fit
   inside the proof circuit)
```

### 4. Classification Engine

Each node runs a lightweight ML model locally for real-time emitter classification. The model categorizes detected emitters into operational types:

| Classification | Indicators |
|---|---|
| `law_enforcement` | P25 trunking, known public safety frequencies, talkgroup patterns |
| `alpr_camera` | Cellular uplink bursts matching known ALPR timing patterns, static position, known vendor SIM ranges |
| `imsi_catcher` | Anomalous cell tower appearance, unusually strong signal for location, characteristic protocol anomalies in GSM/LTE attach procedures |
| `surveillance_drone` | 2.4/5.8 GHz control links, characteristic telemetry patterns (DJI OcuSync, Autel, Skydio protocols) |
| `friendly` | Pre-registered RF fingerprints, BLACKLINK MANET signatures, known alliance devices |
| `civilian` | WiFi APs, Bluetooth devices, car key fobs, consumer cellular, IoT |
| `unknown` | No pattern match, flagged for human review |

**Model architecture**: MobileNetV3-Small adapted for 1D signal classification, running on RPi 5 (ARM Cortex-A76) with ONNX Runtime. Inference time under 50ms per classification.

**Training**: Models are trained on a shared corpus maintained by the alliance. Training happens offline. Trained model weights are distributed through the mesh sync protocol as versioned artifacts. No raw signal data ever leaves any node for training purposes.

### 5. Persistent Tracking and Pattern of Life

Once an emitter is classified and located, SPECTER tracks it over time by correlating successive observations with matching RF fingerprints. This builds a **track** for each distinct emitter:

```
EmitterTrack {
  track_id:          UUID v7
  rf_fingerprint:    SHA-256
  classification:    Emitter type
  first_seen:        Timestamp
  last_seen:         Timestamp
  positions:         TimeSeries<{ timestamp, coordinates, confidence }>
  behavior:          PatternOfLife (computed)
  status:            active | dormant | gone
}
```

**Pattern of Life (PoL) analysis** runs locally on each node against the tracks it has observed. PoL detects:

- **Static emitters**: Devices that never move (Flock cameras, cell towers, fixed surveillance). Mapped permanently after confidence threshold.
- **Patrol patterns**: Emitters that follow recurring routes on predictable schedules. After sufficient observations, SPECTER generates predictive alerts ("based on 14 days of observation, this unit is expected at this intersection in approximately 20 minutes").
- **Anomalies**: Deviations from established patterns. A patrol unit that breaks its route. A new cell tower in an area with existing coverage. A surveillance drone over a location it has never visited.
- **Correlations**: Two emitters that always move together (a police unit and its ALPR-equipped vehicle). Emitters that appear only during certain time windows.

PoL observations are stored as CRDT structures (using VEIL's Mesh Sync Protocol) that merge across the network. Each node contributes partial observations that converge to a complete behavioral profile through eventual consistency.

### 6. SPECTER Map Layer

The operator-facing output is a real-time layer on the BLACKLINK OS tactical map:

- **Emitter icons**: Color-coded by classification (red: law enforcement, orange: surveillance, yellow: unknown, green: friendly, gray: civilian)
- **Tracks**: Historical movement paths for mobile emitters
- **Prediction cones**: Projected future positions based on PoL analysis
- **Coverage zones**: Areas where detected surveillance devices (Flock cameras, cell towers) have line-of-sight or RF coverage
- **Blind spots**: Areas with no detected surveillance coverage
- **Alert zones**: Areas where new, anomalous, or escalated emitters have appeared
- **Heat map mode**: RF density visualization showing electromagnetically "loud" vs "quiet" areas
- **Timeline scrubber**: Replay the electromagnetic history of the area over any observed time window

---

## Architecture

```
+------------------------------------------------------------------+
|                       SPECTER NODE                               |
|                                                                  |
|  +------------------+    +-------------------+                   |
|  | SDR Frontend     |    | Classification    |                   |
|  | (RTL-SDR /       |--->| Engine            |                   |
|  |  HackRF)         |    | (MobileNetV3,     |                   |
|  | Passive sweep    |    |  ONNX Runtime)    |                   |
|  | 24MHz - 1.7GHz   |    +-------------------+                   |
|  +------------------+            |                               |
|          |                       v                               |
|          v               +-------------------+                   |
|  +------------------+    | Track Manager     |                   |
|  | RF Fingerprint   |    | (PoL analysis,    |                   |
|  | Extractor        |    |  prediction,      |                   |
|  | (SEI features    |    |  anomaly detect)  |                   |
|  |  -> SHA-256)     |    +-------------------+                   |
|  +------------------+            |                               |
|          |                       v                               |
|          v               +-------------------+                   |
|  +------------------+    | SPECTER Map       |                   |
|  | Observation      |    | Layer             |                   |
|  | Store            |    | (BLACKLINK OS     |                   |
|  | (Local, CRDT)    |    |  3D map overlay)  |                   |
|  +------------------+    +-------------------+                   |
|          |                                                       |
|          v                                                       |
|  +--------------------------------------------------+           |
|  | ZK Triangulation Engine                           |           |
|  | (MPC + Bulletproofs / Groth16)                    |           |
|  | Collaboratively locates emitters without          |           |
|  | revealing node positions                          |           |
|  +--------------------------------------------------+           |
|          |                                                       |
+----------+-------------------------------------------------------+
           |
   VEIL Mesh Sync Protocol
   (LoRa / MANET / Starlink / HF)
```

---

## Comparison to Existing Systems

| Feature | Military SIGINT (PROPHET, etc.) | Commercial RF Tools | Radar Detectors | SPECTER |
|---|---|---|---|---|
| Deployment cost | $1M+ per platform | $200-5K per device | $30-500 per device | $50-100 per node (SDR + RPi) |
| Network effect | Centralized fusion | None (single device) | None (single device) | Distributed mesh fusion |
| Triangulation | Yes (centralized) | No | No | Yes (zero-knowledge, no position reveal) |
| Persistent tracking | Yes (centralized) | No | No | Yes (CRDT-based, decentralized) |
| Pattern of Life | Yes (analyst-driven) | No | No | Yes (automated, edge-computed) |
| Node privacy | N/A (military hierarchy) | N/A (single device) | N/A (single device) | Cryptographically guaranteed |
| Connectivity required | Dedicated datalinks | None (standalone) | None (standalone) | Mesh-native (works offline, syncs opportunistically) |
| Classification | Expert analysts | Manual/none | Frequency-only | On-device ML, auto-classification |
| Hardware | Purpose-built military | Commercial test equipment | Purpose-built | Commodity SDR + SBC |

---

## Relationship to VEIL

SPECTER and VEIL are complementary but independent protocols:

- **VEIL** handles structured intelligence data federation (entity ontologies, relationships, operational data)
- **SPECTER** handles raw electromagnetic environment sensing (RF detection, classification, geolocation, tracking)

SPECTER uses VEIL's infrastructure for:

- **Zero-knowledge proofs**: SPECTER's triangulation circuits run on VEIL's proof layer (Bulletproofs on field nodes, Groth16 on HQ nodes)
- **Mesh sync**: Observation records and emitter tracks synchronize across nodes using VEIL's CRDT-based Mesh Sync Protocol
- **Federation policies**: SPECTER observation sharing follows VEIL's Federation Membrane policies (a family can choose what RF intelligence to share with the alliance)
- **Node identity**: SPECTER nodes are authenticated using VEIL's Node ID and key hierarchy

SPECTER adds to VEIL:

- **Sensor abstraction**: A framework for heterogeneous sensor data (not just SDR, extensible to cameras, acoustic sensors, radar)
- **Collaborative geolocation**: The ZK triangulation protocol, which is novel to SPECTER
- **Classification at the edge**: On-device ML inference for real-time categorization
- **Passive intelligence**: An entirely passive sensing capability that generates actionable intelligence without any active transmission

---

## Implementation Status

SPECTER is under active development as a subsystem of BLACKLINK OS.

- [ ] Local Observation Engine - SDR integration, observation recording
- [ ] RF Fingerprint Extractor - SEI feature extraction, fingerprint hashing
- [ ] Classification Engine - ML model architecture, training pipeline, ONNX deployment
- [ ] ZK Triangulation - proof circuit design, MPC protocol, collaborative geolocation
- [ ] Track Manager - persistent tracking, pattern of life analysis, prediction
- [ ] SPECTER Map Layer - BLACKLINK OS 3D map integration
- [ ] Mesh Sync Integration - CRDT observation types, VEIL sync protocol adapter
- [ ] Transport Optimization - delta encoding for LoRa bandwidth constraints

---

## Repository Structure

```
specter-protocol/
  README.md                    # This file
  SPEC.md                      # Full technical specification
  LICENSE                      # License
  docs/
    observation-format.md      # Observation Record specification
    fingerprinting.md          # RF fingerprint extraction and matching
    triangulation.md           # ZK collaborative triangulation protocol
    classification.md          # ML classification architecture
    pattern-of-life.md         # PoL analysis algorithms
    map-layer.md               # SPECTER Map Layer specification
    threat-model.md            # Security analysis
```

---

## Legal Notice

SPECTER is designed for lawful passive reception of radio signals. In the United States, the Electronic Communications Privacy Act (18 U.S.C. 2511) generally permits the passive interception of radio communications that are readily accessible to the general public, including unencrypted public safety radio transmissions. Users are responsible for compliance with all applicable federal, state, and local laws regarding radio reception in their jurisdiction.

---

## License

Copyright (c) 2026 Kuester-Kamara Investment LLC. All rights reserved.

This specification is published for prior art documentation and public review. See [LICENSE](LICENSE) for terms.

---

## Author

**Cullen Kuester**
Founder & CEO, Kuester-Kamara Investment LLC

SPECTER Protocol conceived and designed December 2026.
