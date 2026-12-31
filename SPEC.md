# SPECTER Protocol Technical Specification

**Version**: 0.1.0-draft
**Date**: December 2026
**Author**: Cullen Kuester, Kuester-Kamara Investment LLC
**Status**: Initial specification

---

## 1. Introduction

### 1.1 Purpose

SPECTER (Spectrum Passive Electromagnetic Collection, Triangulation, and Environmental Reconnaissance) is a protocol for distributed passive signals intelligence across mesh-networked nodes. It enables a network of commodity SDR-equipped devices to collaboratively detect, classify, geolocate, and track RF emitters while cryptographically preserving the position privacy of each sensing node.

### 1.2 Scope

This specification defines:

- The Observation Record format and local storage model
- The RF fingerprinting pipeline (Specific Emitter Identification)
- The Zero-Knowledge Collaborative Triangulation protocol, including proof circuit definitions and the multi-party computation layer
- The Classification Engine architecture and model deployment
- The Track Manager, including persistent tracking and Pattern of Life analysis
- The SPECTER Map Layer interface to BLACKLINK OS
- Integration points with the VEIL protocol

### 1.3 Terminology

| Term | Definition |
|---|---|
| **Emitter** | Any device that transmits RF energy. Includes radios, cellular devices, cameras with data uplinks, drones, IoT devices, and infrastructure equipment. |
| **Observation** | A single detection event: one node detecting one emitter at one moment in time. |
| **RF Fingerprint** | A cryptographic hash derived from a transmitter's unique physical-layer characteristics (Specific Emitter Identification features). Two observations with matching fingerprints are from the same physical device. |
| **Track** | A time-ordered sequence of geolocated positions for a single emitter, identified by its RF fingerprint. |
| **Pattern of Life (PoL)** | A behavioral profile derived from a track: recurring routes, schedules, dwell times, and associations with other emitters. |
| **Observation Report** | The subset of an Observation Record that is safe to broadcast: contains no node position or bearing data. |
| **Located Emitter** | An emitter whose geographic position has been computed through collaborative triangulation, accompanied by a verifiable zero-knowledge proof. |
| **SPECTER Node** | Any BLACKLINK OS node equipped with an SDR and running the SPECTER observation stack. |

### 1.4 Design Principles

1. **Entirely passive.** SPECTER nodes never transmit RF energy for sensing purposes. All intelligence is derived from passive reception. The only transmissions are mesh protocol communications carrying observation data.
2. **Node position is sovereign.** No SPECTER operation reveals a node's geographic position to any other node, to the mesh, or to any external party. Position privacy is enforced cryptographically, not by policy.
3. **Edge-first processing.** Classification, fingerprinting, and pattern analysis run locally on each node. Raw IQ samples never leave the device. Only derived, privacy-safe data products (observation reports, located emitter records, tracks) are shared.
4. **Mesh-native.** SPECTER is designed for intermittent, low-bandwidth mesh networks. All protocols function over LoRa (5 KB/s) and degrade gracefully as bandwidth decreases.
5. **Commodity hardware.** The reference implementation runs on a Raspberry Pi 5 with an RTL-SDR v4 dongle ($50 total). No specialized SIGINT hardware required.

---

## 2. Local Observation Engine

### 2.1 SDR Configuration

The observation engine drives the SDR in a continuous sweep pattern across configured frequency bands. The sweep is configurable per-node based on operational requirements and local RF environment.

**Default Sweep Configuration:**

| Band | Frequency Range | Purpose | Dwell Time |
|---|---|---|---|
| VHF Public Safety | 136-174 MHz | Police, fire, EMS radio | 500ms |
| UHF Public Safety | 380-512 MHz | Police, fire, EMS radio (UHF), P25 trunking | 500ms |
| Cellular 700 | 698-798 MHz | LTE Band 12/13/14/17, FirstNet | 200ms |
| Cellular 850 | 824-894 MHz | LTE/GSM Band 5/26 | 200ms |
| Cellular 1900 | 1850-1990 MHz | LTE/GSM Band 2/25 | 200ms |
| ISM 915 | 902-928 MHz | LoRa, Meshtastic, IoT | 200ms |
| ISM 2.4G | 2400-2483 MHz | WiFi, Bluetooth, drone control | 300ms |
| ISM 5.8G | 5725-5875 MHz | WiFi 5/6, drone video | 300ms |

**Note**: RTL-SDR v4 covers approximately 24 MHz to 1.766 GHz natively. The 2.4 GHz and 5.8 GHz bands require either a HackRF One (which covers up to 6 GHz) or a dedicated 2.4/5.8 GHz receiver module. The reference implementation supports both configurations.

### 2.2 Signal Detection

Signal detection uses an energy detection algorithm with adaptive thresholding:

1. Compute power spectral density (PSD) via FFT (2048-point, Blackman-Harris window)
2. Estimate noise floor using median absolute deviation (MAD) of PSD bins
3. Flag bins exceeding noise floor + configurable threshold (default: 10 dB)
4. Group adjacent flagged bins into candidate signals
5. For each candidate: estimate center frequency, bandwidth, and peak power
6. Apply persistence filter: candidate must be present for minimum duration (default: 10ms) to register as a detection

### 2.3 Observation Record Format

Each detection produces an Observation Record stored locally:

```
ObservationRecord {
  // Identity
  observation_id:      UUID v7 (time-ordered)
  node_id:             VEIL NodeID (256-bit, LOCAL ONLY)

  // Temporal
  timestamp:           uint64 (GPS-synchronized UTC nanoseconds since epoch)
  duration:            uint32 (observed transmission duration in microseconds)

  // Spectral
  frequency:           float64 (center frequency in Hz)
  bandwidth:           float32 (occupied bandwidth in Hz)
  modulation:          enum ModulationType
  signal_strength:     float32 (peak RSSI in dBm)
  snr:                 float32 (signal-to-noise ratio in dB)

  // Temporal Pattern
  burst_pattern: {
    type:              enum { continuous, periodic, sporadic, single }
    period:            float32 (if periodic, interval in ms)
    duty_cycle:        float32 (if periodic, on-time / period)
  }

  // Fingerprint
  rf_fingerprint:      bytes[32] (SHA-256 of SEI feature vector)
  fingerprint_quality: float32 (0.0 - 1.0, confidence in fingerprint extraction)

  // Geospatial (LOCAL ONLY - never transmitted)
  node_coordinates: {
    latitude:          float64
    longitude:         float64
    altitude:          float32
    hdop:              float32 (GPS horizontal dilution of precision)
  }
  bearing: {
    angle:             float32 (degrees from true north, if dual-antenna)
    confidence:        float32 (confidence interval in degrees)
    method:            enum { rssi_gradient, aoa_dual_antenna, aoa_array, none }
  }

  // Classification
  classification: {
    type:              enum EmitterClassification
    confidence:        float32 (0.0 - 1.0)
    model_version:     string (classifier model version)
    sub_type:          string (optional, e.g., "P25_Phase2", "DJI_OcuSync3")
  }
}
```

### 2.4 Modulation Types

```
enum ModulationType {
  FM_ANALOG,
  FM_NARROW,
  AM,
  P25_PHASE1,       // FDMA, C4FM
  P25_PHASE2,       // TDMA, H-DQPSK
  DMR,              // Digital Mobile Radio
  NXDN,
  TETRA,
  GSM,
  LTE_OFDMA,
  LTE_SC_FDMA,
  NR_5G,
  WIFI_OFDM,
  BLUETOOTH_FHSS,
  BLUETOOTH_LE,
  LORA_CSS,         // Chirp Spread Spectrum
  FSK,
  GFSK,
  QPSK,
  OFDM_GENERIC,
  DSSS,
  FHSS_GENERIC,
  UNKNOWN
}
```

### 2.5 Emitter Classification Types

```
enum EmitterClassification {
  LAW_ENFORCEMENT,     // Public safety radio, police-associated transmitters
  ALPR_CAMERA,         // Automated License Plate Reader / Flock camera
  IMSI_CATCHER,        // Cell-site simulator / Stingray
  SURVEILLANCE_DRONE,  // Non-friendly drone with active control/video link
  FRIENDLY,            // Pre-registered alliance device
  CELLULAR_INFRA,      // Cell tower, small cell, repeater (non-anomalous)
  CIVILIAN_DEVICE,     // Consumer electronics, IoT, vehicles
  JAMMER,              // Intentional RF interference source
  UNKNOWN              // No classification match, flagged for review
}
```

---

## 3. RF Fingerprinting

### 3.1 Specific Emitter Identification (SEI)

SEI exploits the fact that no two transmitters are physically identical. Manufacturing tolerances in oscillators, power amplifiers, filters, and DACs create device-specific signal imperfections that persist across transmissions and are extremely difficult to forge.

### 3.2 Feature Extraction Pipeline

```
Input: Raw IQ samples of detected signal (minimum 10ms capture)

Stage 1: Transient Isolation
  - Detect signal turn-on event (power ramp)
  - Extract transient window (typically 1-5ms)
  - Transient features:
    - Rise time (10% to 90% power)
    - Overshoot magnitude
    - Settling time
    - Frequency trajectory during turn-on

Stage 2: Steady-State Analysis
  - Carrier frequency offset (CFO):
    Measured deviation from nominal center frequency
    Resolution: 0.1 Hz (achievable with GPS-disciplined sampling)
  - Phase noise profile:
    Power spectral density of phase fluctuations at offsets
    [100Hz, 1kHz, 10kHz, 100kHz, 1MHz] from carrier
  - I/Q imbalance:
    Amplitude imbalance (dB)
    Phase imbalance (degrees)
    DC offset (I and Q components)
  - Power amplifier characteristics:
    AM/AM curve (input power vs output power)
    AM/PM curve (input power vs output phase shift)
    Third-order intermodulation distortion (IP3)
  - Symbol timing jitter:
    Standard deviation of symbol transition timing (for digital signals)

Stage 3: Feature Vector Construction
  Feature vector F = [
    transient_rise_time,          # float32
    transient_overshoot,          # float32
    transient_settling_time,      # float32
    transient_freq_trajectory[8], # float32[8] (8-point sampled trajectory)
    carrier_freq_offset,          # float64
    phase_noise[5],               # float32[5] (at 5 offset frequencies)
    iq_amplitude_imbalance,       # float32
    iq_phase_imbalance,           # float32
    iq_dc_offset_i,               # float32
    iq_dc_offset_q,               # float32
    pa_am_am_coefficients[4],     # float32[4] (polynomial fit)
    pa_am_pm_coefficients[4],     # float32[4] (polynomial fit)
    pa_ip3,                       # float32
    symbol_timing_jitter          # float32
  ]
  Total: 32 float values = 128 bytes raw

Stage 4: Normalization and Hashing
  - Normalize each feature to zero mean, unit variance
    (using per-feature statistics from calibration dataset)
  - Quantize to 16-bit fixed point (reduces noise sensitivity)
  - Compute SHA-256 hash of quantized vector
  - Output: rf_fingerprint (32 bytes)
```

### 3.3 Fingerprint Matching

Two observations are from the same physical emitter if:

1. `rf_fingerprint` values match exactly (SHA-256 collision probability is negligible)
2. `timestamp` values fall within a correlation window (configurable, default: 60 seconds)
3. `frequency` values are within the expected carrier frequency offset range for a single device (default: +/- 500 Hz)

**Fingerprint stability**: SEI features drift slowly over time (temperature, aging, voltage changes). The fingerprint hash is stable over approximately 24-72 hours under field conditions. Longer-term tracking uses a **fingerprint chain**: a sequence of fingerprints linked by overlapping observation windows where both the old and new fingerprint are observed for the same emitter simultaneously.

### 3.4 Anti-Spoofing

An adversary may attempt to forge a fingerprint to impersonate a trusted device or create phantom emitters. SPECTER mitigates this through:

- **Transient analysis**: The turn-on transient is extremely difficult to replicate because it arises from physical component interactions, not baseband processing
- **Multi-feature consistency**: All SEI features must be internally consistent (e.g., PA characteristics must match I/Q imbalance patterns for the same device type)
- **Temporal consistency**: A fingerprint that appears at two widely separated locations within a time window shorter than physically possible travel time is flagged as a spoof
- **Mesh corroboration**: Multiple nodes independently extracting the same fingerprint from the same emitter provides redundancy against single-node spoofing

---

## 4. Zero-Knowledge Collaborative Triangulation

### 4.1 Overview

Collaborative triangulation is the process by which two or more SPECTER nodes compute the geographic position of an emitter using their independent bearing measurements, without any node revealing its own position.

This section specifies the cryptographic protocol that achieves this.

### 4.2 Mathematical Foundation

**Classical bearing intersection (two nodes):**

Given:
- Node A at position (x_A, y_A) with bearing angle theta_A
- Node B at position (x_B, y_B) with bearing angle theta_B

The emitter position (x_E, y_E) is the intersection of:
- Line A: passing through (x_A, y_A) at angle theta_A
- Line B: passing through (x_B, y_B) at angle theta_B

```
x_E = (y_B - y_A + x_A * tan(theta_A) - x_B * tan(theta_B)) / (tan(theta_A) - tan(theta_B))
y_E = y_A + (x_E - x_A) * tan(theta_A)
```

**Problem**: Computing this requires knowing (x_A, y_A, x_B, y_B), which reveals both nodes' positions.

**SPECTER solution**: Compute the intersection inside a secure multi-party computation (MPC), where each node contributes its private inputs and receives only the computed emitter position. The correctness of the computation is then proven in zero knowledge so that any third party can verify the result without access to any private inputs.

### 4.3 Multi-Party Computation Protocol

SPECTER uses a two-party computation (2PC) protocol based on garbled circuits (Yao's protocol) for the two-node case, extended to multi-party via GMW for three or more nodes.

**Two-Node Triangulation (Yao's Garbled Circuits):**

```
Setup:
  Node A (Garbler):
    - Constructs boolean circuit C for bearing intersection computation
    - Garbles C: assigns random labels to each wire for 0 and 1
    - Sends garbled circuit GC to Node B

  Node B (Evaluator):
    - Receives GC
    - Obtains garbled labels for its own inputs via Oblivious Transfer (OT):
      For each of Node B's input bits:
        Node A holds labels (L_0, L_1) for that wire
        Node B holds bit value b
        OT protocol: Node B learns L_b without Node A learning b,
                     and without Node B learning L_(1-b)

Evaluation:
  Node B:
    - Has garbled labels for Node A's inputs (sent directly by A, since A is the garbler)
    - Has garbled labels for its own inputs (obtained via OT)
    - Evaluates GC gate by gate using the labels
    - Obtains garbled output labels
    - Decodes output using output mapping table (provided by A)
    - Output: (x_E, y_E) = emitter position

  Node B sends (x_E, y_E) to Node A

Post-Computation:
  Both nodes independently generate a ZK proof that the computation was correct:
    - Each node proves (in zero knowledge) that its contributed inputs
      produce the declared output when evaluated through the circuit
    - Proofs are generated using Bulletproofs over Ristretto
    - Proofs are broadcast to the mesh as part of the LocatedEmitter record
```

**Three+ Node Triangulation (GMW Protocol):**

For over-determined systems (3+ bearing measurements), SPECTER uses the GMW protocol with arithmetic secret sharing:

1. Each node secret-shares its private inputs among all participants
2. The bearing intersection with least-squares residual minimization is computed interactively through share-level operations
3. The output (emitter position + confidence radius) is reconstructed from output shares
4. Each participant generates a ZK proof of correct participation

### 4.4 Triangulation Proof Circuit

After MPC computes the emitter position, each participating node generates a zero-knowledge proof that its inputs were valid and consistent with the computed output.

**Circuit**: `specter:circuit:triangulate:v1`

```
Public Inputs:
  emitter_position:    (float64, float64)   // Computed lat, lon
  confidence_radius:   float32              // Meters
  rf_fingerprint:      bytes[32]            // Emitter identity
  timestamp_window:    (uint64, uint64)     // Start, end of correlation window
  num_participants:    uint8                // Number of contributing nodes

Private Inputs (per node):
  node_position:       (float64, float64)   // Node's GPS lat, lon
  bearing_angle:       float32              // Measured angle of arrival (degrees)
  bearing_confidence:  float32              // Confidence interval (degrees)
  signal_strength:     float32              // RSSI (dBm)
  observation_id:      UUID                 // Links to local observation record

Constraints:
  C1: Bearing line from node_position at bearing_angle passes within
      confidence_radius of emitter_position
      (geometric constraint: point-to-line distance <= confidence_radius)

  C2: RSSI-derived distance estimate is geometrically consistent
      (distance from node_position to emitter_position falls within
       RSSI-to-distance model bounds, accounting for path loss uncertainty)

  C3: GPS quality check
      (node's reported HDOP is below threshold, confirming position accuracy)

  C4: Temporal validity
      (observation timestamp falls within timestamp_window)

  C5: Fingerprint consistency
      (the observation's rf_fingerprint matches the declared fingerprint)
```

### 4.5 LocatedEmitter Record

The output of a successful triangulation is a LocatedEmitter record, broadcast to the mesh:

```
LocatedEmitter {
  record_id:           UUID v7
  rf_fingerprint:      bytes[32]
  emitter_position: {
    latitude:          float64
    longitude:         float64
    confidence_radius: float32 (meters)
  }
  timestamp:           uint64 (UTC nanoseconds)
  num_contributors:    uint8
  classification:      EmitterClassification (consensus of contributing nodes)
  proofs:              [ZKProof] (one per contributing node)
  expiration:          uint64 (proof validity window end)
}
```

Any node can verify a LocatedEmitter by checking each attached proof against the public inputs. No trust in the contributing nodes is required beyond the mathematical validity of the proofs.

### 4.6 Bandwidth Considerations

The triangulation protocol is designed to operate within LoRa bandwidth constraints:

| Message | Size (compressed) | Notes |
|---|---|---|
| ObservationReport (broadcast) | ~128 bytes | No position/bearing data |
| Garbled circuit (2PC setup) | ~8-12 KB | Sent once per triangulation, can fragment across LoRa frames |
| OT messages (per input bit) | ~64 bytes each | ~50 input bits = ~3.2 KB total |
| LocatedEmitter (with 2 proofs) | ~2-4 KB | Bulletproofs ~1 KB each |

Total triangulation exchange: approximately 15-20 KB. At LoRa throughput of ~5 KB/s, a triangulation completes in approximately 3-4 seconds under ideal conditions.

For bandwidth-constrained scenarios, SPECTER supports **deferred triangulation**: nodes store observations locally and perform triangulation when a higher-bandwidth transport (MANET, Starlink) becomes available.

---

## 5. Classification Engine

### 5.1 Model Architecture

The classification model is based on MobileNetV3-Small, adapted for 1D signal classification:

```
Input: Spectrogram slice (128 frequency bins x 64 time steps x 1 channel)
       Derived from 10ms of IQ samples at the detected signal's center frequency

Architecture:
  Conv1D(1, 16, kernel=3, stride=2) + BN + HardSwish
  InvertedResidual(16, 16, kernel=3, expand=1, SE=True)
  InvertedResidual(16, 24, kernel=3, expand=4.5, SE=False, stride=2)
  InvertedResidual(24, 24, kernel=3, expand=3.67, SE=False)
  InvertedResidual(24, 40, kernel=5, expand=4, SE=True, stride=2)
  InvertedResidual(40, 40, kernel=5, expand=6, SE=True)
  InvertedResidual(40, 40, kernel=5, expand=6, SE=True)
  InvertedResidual(40, 48, kernel=5, expand=3, SE=True)
  InvertedResidual(48, 48, kernel=5, expand=3, SE=True)
  InvertedResidual(48, 96, kernel=5, expand=6, SE=True, stride=2)
  InvertedResidual(96, 96, kernel=5, expand=6, SE=True)
  InvertedResidual(96, 96, kernel=5, expand=6, SE=True)
  Conv1D(96, 576, kernel=1) + BN + HardSwish
  GlobalAvgPool
  Linear(576, 1024) + HardSwish
  Dropout(0.2)
  Linear(1024, num_classes)

Output: Softmax over EmitterClassification enum (9 classes)

Model size: ~2.5 MB (quantized INT8)
Inference time: <50ms on RPi 5 (ARM Cortex-A76, ONNX Runtime)
```

### 5.2 Training Data

The classification model is trained on a labeled dataset of RF captures. Data sources:

- **Public safety**: Recorded P25/DMR/NXDN transmissions from public scanner feeds (legal in US)
- **Cellular**: Controlled captures of GSM/LTE/5G base station broadcasts
- **Surveillance devices**: Laboratory captures of known ALPR uplink patterns, IMSI catcher signatures
- **Drones**: Captured control link and telemetry patterns from DJI, Autel, Skydio, and ArduPilot-based systems
- **Consumer devices**: WiFi, Bluetooth, IoT captures from controlled environments
- **Synthetic**: GAN-generated augmentation for underrepresented classes (IMSI catchers, jammers)

Training happens offline on HQ-class hardware. Trained model weights (INT8 quantized ONNX) are distributed to nodes through VEIL's mesh sync as versioned artifacts.

### 5.3 Classification Confidence and Escalation

| Confidence Range | Action |
|---|---|
| >= 0.90 | High confidence classification. Recorded as-is. |
| 0.70 - 0.89 | Moderate confidence. Recorded with flag for corroboration. If 2+ nodes independently classify the same emitter (by RF fingerprint) with the same type, confidence is elevated. |
| 0.50 - 0.69 | Low confidence. Recorded as UNKNOWN with the top-2 candidate types. Flagged for human review. |
| < 0.50 | No classification. Recorded as UNKNOWN. |

### 5.4 Model Updates

Model updates follow a federated approach:

1. Alliance members contribute labeled observation data (spectrograms + human-verified classifications) to a shared training corpus
2. Retraining runs on HQ nodes or designated training infrastructure
3. Updated model weights are packaged as a versioned artifact
4. Artifact is distributed through VEIL mesh sync to all SPECTER nodes
5. Nodes validate the new model against a local test set before switching (automated A/B: new model must match or exceed old model accuracy on local test data)
6. Rollback is automatic if the new model underperforms

No raw IQ samples or spectrograms leave any node during this process. Only pre-extracted, labeled spectrograms are contributed to the training corpus, and contribution is opt-in per node.

---

## 6. Track Manager

### 6.1 Track Lifecycle

```
State Machine:

  [NEW] -> [TENTATIVE] -> [CONFIRMED] -> [ACTIVE] -> [DORMANT] -> [GONE]
                |                            |            |
                v                            v            v
            [DROPPED]                    [DORMANT]    [ACTIVE]
                                             |
                                             v
                                          [GONE]

Transitions:
  NEW -> TENTATIVE:        First observation of a new RF fingerprint
  TENTATIVE -> CONFIRMED:  3+ observations over 2+ minutes (not a transient)
  TENTATIVE -> DROPPED:    <3 observations within timeout (5 minutes), likely noise
  CONFIRMED -> ACTIVE:     Successfully geolocated via triangulation
  ACTIVE -> DORMANT:       No observations for dormancy_timeout (default: 30 minutes)
  DORMANT -> ACTIVE:       New observation with matching fingerprint
  DORMANT -> GONE:         No observations for gone_timeout (default: 24 hours)
  ACTIVE -> DORMANT:       No observations for dormancy_timeout
```

### 6.2 Track Storage

```
EmitterTrack {
  track_id:            UUID v7
  rf_fingerprint:      bytes[32] (current)
  fingerprint_chain:   [bytes[32]] (historical fingerprints linked to this emitter)
  classification:      EmitterClassification
  classification_confidence: float32
  
  first_seen:          uint64 (UTC nanoseconds)
  last_seen:           uint64 (UTC nanoseconds)
  total_observations:  uint32 (G-Counter CRDT)
  
  positions:           TimeSeries<LocatedPosition> (LWW-Register per timestamp)
  current_position:    LocatedPosition (LWW-Register)
  velocity:            Vector2D (derived: direction + speed)
  
  pattern_of_life:     PatternOfLife (computed locally)
  associations:        [TrackID] (emitters that co-travel or co-locate)
  
  status:              enum TrackStatus (LWW-Register)
  threat_level:        enum { NONE, LOW, MEDIUM, HIGH, CRITICAL } (LWW-Register)
  
  notes:               [UserAnnotation] (OR-Set CRDT, human-added context)
}
```

### 6.3 Pattern of Life Analysis

PoL analysis runs locally on each node against its accumulated track data. The analysis produces:

**Spatial patterns:**
- **Home location**: Where the emitter spends the most time (dwell-time weighted centroid)
- **Frequent locations**: Locations visited repeatedly (DBSCAN clustering of position history)
- **Route corridors**: Common paths between frequent locations (trajectory clustering)

**Temporal patterns:**
- **Active hours**: Time-of-day distribution of observations (histogram, 15-minute bins)
- **Schedule detection**: Recurring patterns in appearance/disappearance times (autocorrelation analysis)
- **Periodicity**: Regular intervals between appearances at a given location (FFT of observation timestamps)

**Behavioral patterns:**
- **Static vs mobile**: Classification based on position variance
- **Patrol detection**: Recurring route + schedule combination
- **Anomaly score**: Deviation of current behavior from established PoL (Mahalanobis distance from learned distribution)

**Association patterns:**
- **Co-travel**: Two emitters whose positions are correlated over time (within distance threshold and temporal overlap > 80%)
- **Co-location**: Two emitters that repeatedly appear at the same location but do not travel together
- **Temporal association**: Two emitters whose active periods are correlated (one appears when the other does)

### 6.4 Predictive Alerts

When sufficient PoL data has accumulated (minimum 7 days of observations or 20+ position fixes), SPECTER generates predictive alerts:

```
PredictiveAlert {
  track_id:            TrackID
  prediction_type:     enum { arrival, departure, route_deviation, new_behavior }
  predicted_event: {
    location:          Coordinates
    time_window:       (uint64, uint64) (earliest, latest expected)
    confidence:        float32
  }
  basis:               string (human-readable: "Based on 14 days of observation,
                       this unit follows Route A on weekday evenings between 2300-0300")
  generated_at:        uint64
}
```

Alerts are distributed through VEIL mesh sync to nodes whose operational area overlaps with the predicted event location.

---

## 7. SPECTER Map Layer

### 7.1 Map Integration

The SPECTER Map Layer renders on the existing BLACKLINK OS 3D tactical map as a toggleable overlay. It presents:

**Emitter Layer** (always-on when SPECTER overlay is active):
- Icons for each active track, color-coded by classification
- Icon size scales with threat level
- Pulsing animation for emitters currently transmitting
- Dimmed icons for dormant tracks

**Track Layer** (toggle):
- Historical movement paths rendered as fading trails
- Velocity vectors on mobile emitters
- Dwell-time heat spots at frequent locations

**Prediction Layer** (toggle):
- Prediction cones showing projected movement corridors
- Arrival/departure time estimates at key locations
- Route prediction paths (dashed lines along expected patrol routes)

**Coverage Layer** (toggle):
- Surveillance coverage zones (computed RF line-of-sight from known static emitters)
- Blind spots highlighted (areas with no detected surveillance coverage)
- Cell tower coverage footprints

**Electromagnetic Layer** (toggle):
- RF density heat map (aggregate signal strength across all bands)
- Band-specific heat maps (cellular only, public safety only, etc.)
- Anomaly overlay (areas where RF environment has changed from baseline)

**Alert Layer** (toggle):
- Alert icons for new, anomalous, or escalated emitters
- Predictive alert markers with countdown timers
- Geofence violation indicators

### 7.2 Interaction Model

Clicking an emitter icon opens a detail panel showing:
- Classification and confidence
- RF fingerprint (abbreviated hash)
- First/last seen timestamps
- Position history (mini-map)
- Pattern of life summary
- Associated emitters
- Threat level (adjustable by operator)
- Operator notes (synced via CRDT)

---

## 8. VEIL Integration

### 8.1 Shared Infrastructure

| VEIL Component | SPECTER Usage |
|---|---|
| Node Identity (Ed25519) | Authenticates SPECTER observation reports and located emitter records |
| Federation Membrane | Controls which RF intelligence is shared with which alliance members |
| ZKP Layer (Bulletproofs/Groth16) | Provides proof system for triangulation verification |
| Mesh Sync (CRDTs) | Synchronizes tracks, located emitters, and PoL data across nodes |
| Transport Adapters | Carries SPECTER protocol messages over LoRa/MANET/Starlink/HF |

### 8.2 SPECTER-Specific CRDT Types

SPECTER extends VEIL's CRDT schema with:

| Type | CRDT | Usage |
|---|---|---|
| `specter:observation_count` | G-Counter | Total observations per track |
| `specter:track_status` | LWW-Register | Current track lifecycle state |
| `specter:current_position` | LWW-Register | Most recent geolocated position |
| `specter:position_history` | OR-Set | Set of all geolocated positions (pruned by age) |
| `specter:classification` | LWW-Register | Current classification (most recent wins) |
| `specter:threat_level` | LWW-Register | Operator-assigned threat level |
| `specter:notes` | OR-Set | Operator annotations |
| `specter:associations` | OR-Set | Associated track IDs |

### 8.3 Federation Policies for RF Intelligence

SPECTER observation data follows VEIL federation policies. Example:

```yaml
federation_policy:
  name: "Alliance RF Sharing"
  share_with:
    - alliance_id: "aura-alliance"
  
  projections:
    - entity_class: "specter:LocatedEmitter"
      expose:
        - property: "classification"
        - property: "emitter_position"
        - property: "threat_level"
        - property: "pattern_of_life.patrol_schedule"
      withhold:
        - property: "rf_fingerprint"       # Fingerprint could reveal collection capability
          transform: "hash_pseudonym"      # Share a pseudonym for correlation, not the raw fingerprint
        - property: "first_seen"           # Could reveal when a node was active in an area
          transform: "time_bucket_day"     # Round to nearest day
      aggregate:
        - function: "count"
          filter: "classification = LAW_ENFORCEMENT"
          
    - entity_class: "specter:EmitterTrack"
      block: true  # Full track histories are sovereign; only LocatedEmitter snapshots are shared
```

---

## 9. Security Considerations

### 9.1 Passive Operation Security

SPECTER's passive-only design provides inherent operational security: a SPECTER node does not emit any RF energy for sensing purposes and therefore cannot be detected by its sensing activity. The only emissions are mesh protocol communications (LoRa, MANET), which are encrypted and attributable only to the mesh network, not to SPECTER-specific activity.

### 9.2 Fingerprint Security

RF fingerprints are stored as SHA-256 hashes, not raw feature vectors. This prevents an adversary who gains access to a node's storage from learning the precise RF characteristics of tracked emitters (which could be used to build spoofing hardware). The hash is sufficient for matching but not for reconstruction.

### 9.3 Triangulation Privacy

The collaborative triangulation protocol provides information-theoretic privacy for node positions:

- In the garbled circuit (2PC) protocol, the evaluator (Node B) learns only the output (emitter position) and nothing about the garbler's (Node A's) inputs, by the security of Yao's protocol
- The garbler (Node A) learns nothing about Node B's inputs because they are obtained via Oblivious Transfer
- The ZK proofs attached to the LocatedEmitter record reveal nothing about any node's position, by the zero-knowledge property of Bulletproofs/Groth16

### 9.4 Anti-Analysis Measures

An adversary observing SPECTER mesh traffic may attempt to infer node positions from the pattern of observation reports (a node reporting a strong signal is likely near the emitter). SPECTER mitigates this through:

- **Observation reports contain no signal strength**: RSSI is a private input to the triangulation, never broadcast
- **Observation timing jitter**: Reports are delayed by a random interval (0-5 seconds) to prevent timing-based position inference
- **Dummy reports**: Nodes periodically broadcast observation reports for non-existent emitters (distinguishable only by participating nodes that also fail to detect the emitter)
- **Report batching**: Multiple observations are batched into single transmissions to prevent per-emitter timing analysis

### 9.5 Data Retention

SPECTER observation data is retained according to configurable policies:

| Data Type | Default Retention | Notes |
|---|---|---|
| Raw IQ samples | Not stored | Processed in real-time, discarded after feature extraction |
| Observation Records | 30 days | Local only, includes node position |
| Located Emitter records | 90 days | Shared via mesh sync |
| Emitter Tracks | 180 days | Pruned: positions older than 90 days are aggregated to daily summaries |
| Pattern of Life | Indefinite | Derived statistics only, no raw positions |

Retention policies are enforced locally. Nodes may set shorter retention periods. Alliance policies may set minimum retention requirements for shared data.

---

## 10. Hardware Reference

### 10.1 Minimum SPECTER Node

| Component | Specification | Estimated Cost |
|---|---|---|
| Compute | Raspberry Pi 5 (4GB) | $60 |
| SDR | RTL-SDR Blog V4 | $30 |
| GPS | u-blox NEO-M9N module | $25 |
| Antenna | Wideband discone (25-1300 MHz) | $40 |
| Storage | 64GB microSD | $10 |
| Power | USB-C PD power supply or vehicle 12V adapter | $15 |
| **Total** | | **~$180** |

### 10.2 Enhanced SPECTER Node (Vehicle Mount)

| Component | Specification | Estimated Cost |
|---|---|---|
| All minimum components | As above | $180 |
| Extended SDR | HackRF One (1 MHz - 6 GHz) | $300 |
| Dual antenna | Two wideband antennas for angle-of-arrival | $80 |
| Weatherproof enclosure | IP67 rated | $40 |
| LTE modem | For cellular band monitoring reference | $50 |
| **Total** | | **~$650** |

### 10.3 Integration with BLACKLINK Vehicle Node

The BLACKLINK vehicle node already includes an RPi 5, RTL-SDR, u-blox GPS, and antenna infrastructure. SPECTER runs as a software module alongside the existing BLACKLINK OS stack, requiring no additional hardware for basic capability. The enhanced configuration (HackRF + dual antenna) is an optional upgrade for nodes designated as primary SPECTER sensors.

---

**End of Specification**

Copyright (c) 2026 Kuester-Kamara Investment LLC. All rights reserved.
