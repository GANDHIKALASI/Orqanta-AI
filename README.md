<div align="center">

![Orqanta AI](assets/banner.svg)

# Orqanta AI
### Lightweight ~121M Edge Model Experiment for Electric & Petrol Vehicles

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-buggandhi%2FOrqanta--AI-ffcc00.svg)](https://huggingface.co/buggandhi/Orqanta-AI)
[![Parameters](https://img.shields.io/badge/Parameters-121M_(121%2C021%2C910)-8a2be2.svg)](#-exact-model-parameters--specifications)
[![Model Size](https://img.shields.io/badge/Model_Size-33.7_MB_(.cact)-00f2fe.svg)](#-exact-model-parameters--specifications)
[![GPU Requirement](https://img.shields.io/badge/GPU-0%25_CPU_Only-green.svg)](#-performance-benchmarks)
[![Target Mobility](https://img.shields.io/badge/Mobility-Cars_(EV_%26_ICE)_%7C_Two--Wheelers_(EV_%26_Petrol)-orange.svg)](#-supported-vehicle-domains)
[![Python](https://img.shields.io/badge/Python-3.9+-3776ab.svg)](pyproject.toml)

</div>

---

## ⚡ Executive Summary

**Orqanta AI** is an automotive-focused layer built on the open-source **Needle edge-model stack by Cactus-Compute** (see [Attribution](#-attribution--upstream) and [NOTICE](NOTICE)). It packages a ~121M-parameter model (`models/orqanta.cact`, 33.7 MB on disk), prebuilt inference binaries, a Python SDK, and synthetic vehicle datasets for experimentation with offline, CPU-only structured tool calling.

> **Status:** research / prototype. Performance numbers in earlier versions of this README were not backed by a reproducible benchmark in this repo and have been removed until measured. **Not for direct vehicle control, safety-critical use, or production deployment** — see the dataset cards.

### Key Highlights
- 🧠 **~121M Parameter Architecture**: 20-layer Grouped-Query Attention (GQA) transformer with 18,432-slot associative Engram memory (parameter count as configured; derivation script pending).
- 🏎️ **CPU-Only Inference**: prebuilt Linux x86_64 / Android ARM64 binaries; latency and RAM targets are being benchmarked — no guaranteed figures yet.
- 🚫 **Offline After Setup**: inference runs locally with no cloud calls. Note: first-run setup may download the model/engine (e.g. from Hugging Face) if they are not already present.
- 🛡️ **Structured Tool Calling**: grammar-constrained decoding aims for schema-valid JSON function calls; validity rate is not yet independently measured in this repo.
- 🔌 **Zero External GPU/NPU Needed**: runs on pure CPU cores without specialized accelerators.

---

## 🚗 Supported Vehicle Domains

Orqanta AI provides out-of-the-box support for four primary mobility segments:

| Vehicle Type | Propulsion | Target Hardware | Supported Telemetry & Controls |
| :--- | :--- | :--- | :--- |
| **Cars** | **Electric (EV)** | Android Automotive OS (AAOS), Linux IVI | Battery thermal telemetry (`BAT-015`), SOC degradation, charging curves, regen braking, cabin HVAC |
| **Cars** | **Petrol / ICE / Hybrid** | Head Units, OBD-II Gateway | Fuel flow rate, engine RPM, coolant temp, DTC fault codes (`P0420`, `P0128`, `U0100`), service intervals |
| **Two-Wheelers** | **Electric Scooters** | ARM64 Digital TFT Cluster | Battery SOC %, real-time range estimation by riding mode (Eco / Ride / Sport), motor temp, TPMS alerts |
| **Two-Wheelers** | **Petrol Motorcycles** | Smart Digital Cluster / Speedo | Fuel tank level, Distance-To-Empty (DTE), real-time mileage (km/L), trip telemetry, chain slack warnings |

---

## 🔬 Exact Model Parameters & Specifications

The model configuration defaults in `orqanta_ai/model/architecture.py` are below. The shipped `.cact` may use a different config; treat these as code defaults, not audited shipped values:

```text
================================================================================
  Orqanta AI — 121M Architecture Specification
================================================================================
  • Total Parameters:          121,021,910 (~121.02 Million / 121M)
  • Quantized Weights (CQ):    120,394,752 (~120.39M) [Codebook Quantized 4-bit]
  • High-Precision Weights:    625,110 (~0.63M) [FP16 Norms, Gates & Embeddings]
  • Transformer Layers:        20 Layers
  • Hidden Dimension (d_model):768
  • Attention Heads:           12 Query Heads (qk_dim = 48, v_dim = 64)
  • Key-Value Heads:           2 Heads (Grouped-Query Attention for low bandwidth)
  • Context Window:            4,096 Tokens (code default `max_seq_len`)
  • Vocabulary Size:           16,384 Tokens (code default `vocab_size`)
  • Engram Memory Slots:       18,432 Associative Gathering Slots
  • On-Disk Binary Size:       33.70 MB (Direct mmap, zero parsing overhead)
================================================================================
```

---

## 📊 Performance Benchmarks

No reproducible benchmark is published in this repo yet, so no latency, RAM, decode-speed, or accuracy figures are claimed here. A proper benchmark (fixed prompts, named hardware, raw results committed under `benchmarks/`) is planned. Earlier comparison tables were removed because they had no methodology.

---

## 🏛️ Model Architecture

```
[ Natural Language Voice / Telemetry Input ]
                    │
                    ▼
┌────────────────────────────────────────────────────────┐
│             SentencePiece BPE Tokenizer                │
│             (vocabulary partition; 16,384 by code default)               │
└────────────────────────────────────────────────────────┘
                    │
                    ▼
┌────────────────────────────────────────────────────────┐
│     20-Layer Laddered Attention Network (d=768)        │
│                                                        │
│  ├── Grouped-Query Attention (12 Q-Heads / 2 KV-Heads) │
│  ├── Monarch Hadamard Fast Feed-Forward Blocks        │
│  └── 18,432-Slot Associative Engram Memory Layers      │
└────────────────────────────────────────────────────────┘
                    │
                    ▼
┌────────────────────────────────────────────────────────┐
│       Byte-Level Grammar Constrained Decoder           │
│   (Forced JSON Schema Output Matching Tool Rules)      │
└────────────────────────────────────────────────────────┘
                    │
                    ▼
[ Structured Tool Calls — for review/simulation, not direct vehicle control ]
```

1. **Monarch Hadamard Factorization**: Replaces dense projection matrices with block-diagonal butterfly structures, retaining rich parameter representation while minimizing floating-point compute.
2. **Grouped Query Attention (GQA)**: Pairs 12 query heads with 2 KV heads, dramatically reducing the KV-cache footprint during autoregressive token generation.
3. **Engram Associative Memory**: Incorporates n-gram associative memory tables that perform fast memory gathers, which is designed to improve small-model accuracy (not yet independently evaluated here).
4. **Byte-Level Constrained Decoding**: Applies grammar masks directly to output logits, ensuring that generated tokens strictly follow valid JSON syntax and match vehicle function signatures.

---

## 📦 Repository Structure

```text
Orqanta-AI/
├── bin/
│   ├── linux-x86_64/orqanta     # Native x86_64 C++ binary (Linux IVI & Dev testing)
│   └── android-arm64/orqanta    # Native ARM64 C++ binary (AAOS & Instrument Clusters)
├── models/
│   └── orqanta.cact             # Base model binary (33.7 MB, ~121M parameters)
├── Orqanta_AI_Dataset_v1/        # 360-record SFT Car Telemetry Dataset (EV & Petrol)
│   ├── train.jsonl              # 288 training chat dialogues
│   ├── validation.jsonl         # 36 validation dialogues
│   ├── test.jsonl               # 36 held-out test dialogues
│   ├── orqanta_ai_dataset.csv   # Flat CSV representation
│   └── DATASET_CARD.md          # Dataset schema & safety specifications
├── Orqanta_TwoWheeler_Dataset_v1/# 380-record SFT Two-Wheeler Dataset (Bikes & Scooters)
│   ├── train.jsonl              # 304 training dialogues
│   ├── validation.jsonl         # 35 validation dialogues
│   ├── test.jsonl               # 41 held-out test dialogues
│   ├── two_wheeler_dataset.csv  # Flat CSV representation
│   └── DATASET_CARD.md          # Maintenance, battery & TPMS specifications
├── include/
│   └── orqanta.h                # C/C++ Header for embedded firmware integration
├── lib/
│   ├── linux-x86_64/liborqanta.a# Static C++ engine library for Linux x86_64
│   └── android-arm64/liborqanta.a# Static C++ engine library for Android ARM64
├── orqanta_ai/                  # Python SDK & fine-tuning runtime
│   ├── model/                   # Architecture, fine-tuning & export pipelines
│   │   ├── finetune.py          # Standalone LoRA fine-tuning CLI
│   │   ├── architecture.py      # JAX/Flax 121M Transformer definition
│   │   └── export.py            # .cact deployment packager
│   └── runner.py                # Subprocess & binary bridge
├── examples/
│   ├── car_android/             # In-car HVAC, GPS navigation & EV/ICE telemetry
│   │   ├── orqanta_car_assistant.py # Offline car telemetry & DTC diagnostic assistant
│   │   ├── car_assistant.py     # Real-time climate, windows, and navigation controller
│   │   ├── car_tools.json       # Automotive vehicle property schemas
│   │   └── deploy_car_adb.sh    # ADB push script for Android Automotive
│   ├── two_wheeler/             # Scooter & Motorcycle cluster assistant
│   │   ├── two_wheeler_assistant.py # EV battery range & petrol mileage cluster assistant
│   │   └── two_wheeler_tools.json # Two-wheeler instrument cluster schemas
│   └── voice_assistant.py       # Vehicle cockpit mic & helmet intercom voice pipeline
└── scripts/
    └── eval_dataset.py          # Dataset summary script
```

---

## ⚡ 1-Command Download & Run

No compilation, no pip dependencies, and zero cloud API keys needed. You can clone and run Orqanta AI on your Linux PC, laptop, or embedded Linux device in a single copy-paste command (prototype use only; not for direct vehicle control):

### 🚗 Car Assistant: DTC Diagnostics & AC Control (1-Command)
```bash
git clone --depth 1 https://github.com/GANDHIKALASI/Orqanta-AI.git && cd Orqanta-AI && ./bin/linux-x86_64/orqanta --model models/orqanta.cact --tools examples/car_android/car_tools.json --prompt "Check diagnostic trouble codes and set temperature to 21 degrees"
```

### 🛵 Two-Wheeler Cluster: EV Battery & Range (1-Command)
```bash
git clone --depth 1 https://github.com/GANDHIKALASI/Orqanta-AI.git && cd Orqanta-AI && ./bin/linux-x86_64/orqanta --model models/orqanta.cact --tools examples/two_wheeler/two_wheeler_tools.json --prompt "Check my electric scooter battery percentage and estimated range in Eco mode"
```

### 📱 Android Automotive / ARM64 Cluster (1-Command ADB Deploy)
```bash
adb push bin/android-arm64/orqanta models/orqanta.cact examples/car_android/car_tools.json /data/local/tmp/ && adb shell "chmod +x /data/local/tmp/orqanta && /data/local/tmp/orqanta --model /data/local/tmp/orqanta.cact --tools /data/local/tmp/car_tools.json --prompt 'Check high voltage battery temperature and set AC to 20'"
```

---

## 🤗 Download Base Model from Hugging Face Hub

The ~121M base weights are published on **[Hugging Face: buggandhi/Orqanta-AI](https://huggingface.co/buggandhi/Orqanta-AI)**.

#### 1. Download in 1 line using Hugging Face CLI:
```bash
hf download buggandhi/Orqanta-AI models/orqanta.cact --local-dir .
```

#### 2. Or download directly in Python:
```python
from huggingface_hub import hf_hub_download

# Downloads models/orqanta.cact (33.7 MB) directly from Hugging Face
model_path = hf_hub_download(repo_id="buggandhi/Orqanta-AI", filename="models/orqanta.cact")
```

---

## 🚀 Quickstart & Usage

### 1. Standalone Binary CLI (Zero Dependencies)

Run directly from your terminal:

```bash
./bin/linux-x86_64/orqanta \
  --model models/orqanta.cact \
  --tools examples/car_android/car_tools.json \
  --prompt "Check diagnostic trouble codes and set temperature to 21 degrees"
```

**Illustrative example response (not a measured result):**
```json
{
  "type": "call",
  "success": true,
  "function_calls": [
    {"name": "query_diagnostic_trouble_codes", "arguments": {"subsystem": "all"}},
    {"name": "set_climate", "arguments": {"temperature": 21}}
  ],
  "reasoning": "DTC diagnostics -> query_diagnostic_trouble_codes; temp 21 -> set_climate 21.",
  "confidence": 0.94
}
```

---

### 2. Python SDK

Install in development mode:

```bash
pip install -e .
```

Define vehicle tools with type hints and run:

```python
import orqanta

@orqanta.tool
def adjust_cabin_climate(temperature: int, fan_speed: int = 3):
    """Adjust in-car climate temperature in Celsius and blower fan speed."""
    print(f"Applying HVAC target: {temperature}°C (Fan: {fan_speed})")
    return {"status": "applied", "target_temp": temperature}

# Initialize agent (automatically links local binary & models/orqanta.cact)
agent = orqanta.Orqanta(tools=[adjust_cabin_climate])

# Execute command
result = agent.run("Set the car AC to 20 degrees with fan speed 4")
print(result["results"])
# [{'status': 'applied', 'target_temp': 20}]
```

---

### 3. Interactive Demos

#### 🚗 In-Car Diagnostic & Climate Assistant
```bash
python3 examples/car_android/orqanta_car_assistant.py
```

#### 🛵 Two-Wheeler Cluster (EV Range & Petrol Mileage)
```bash
python3 examples/two_wheeler/two_wheeler_assistant.py
```

#### 🎙️ Cockpit & Bluetooth Helmet Intercom Voice Pipeline
```bash
python3 examples/voice_assistant.py
```

---

## 📊 Dual SFT Vehicle Datasets

Orqanta AI includes **740 curated vehicle dialogue records** partitioned for training, validation, and testing:

```bash
python3 scripts/eval_dataset.py
```

```text
====================================================================
  🚗 Car (EV & Petrol) SFT Dataset Overview (Orqanta_AI_Dataset_v1)
====================================================================
  • Total Examples:    360 (Train: 288 | Val: 36 | Test: 36)
  • Coverage:          DTC diagnostics (P0420, P0128, U0100), battery thermal 
                       alarms, energy curves, ADAS event filtering, CAN/HAL.

====================================================================
  🛵 Two-Wheeler SFT Dataset Overview (Orqanta_TwoWheeler_Dataset_v1)
====================================================================
  • Total Examples:    380 (Train: 304 | Val: 35 | Test: 41)
  • Coverage:          EV scooter battery SOC & range by mode (Eco/Ride/Sport),
                       petrol motorcycle mileage (km/L), TPMS tyre pressure.
====================================================================
```

### Fine-Tuning CLI

To train custom vehicle adapters on your proprietary fleet telemetry:

```bash
python3 -m orqanta_ai.model.finetune Orqanta_AI_Dataset_v1/train.jsonl \
  --epochs 3 \
  --batch-size 16 \
  --lr 1e-4 \
  --lora-rank 16
```

---

## 🔧 C / C++ Embedded Integration

Embed Orqanta AI into prototype firmware/daemons for experimentation (not safety-critical or direct vehicle control) using `include/orqanta.h` and `lib/liborqanta.a`:

```c
#include "orqanta.h"
#include <stdio.h>

int main() {
    char out_buffer[4096];
    int rc = orqanta_complete("Check battery temperature and range", NULL, 0, 512, out_buffer, sizeof(out_buffer));
    if (rc >= 0) {
        printf("Vehicle Action: %s\n", out_buffer);
    }
    return 0;
}
```

Compile with zero external dependencies:
```bash
gcc -O3 main.c -Iinclude -Llib/linux-x86_64 -lorqanta -lm -lpthread -o vehicle_agent
```

---

## 👨‍💻 Developer & Maintainer

<table align="center" style="border-collapse: collapse; border: none;">
  <tr>
    <td align="center" width="160">
      <a href="https://github.com/GANDHIKALASI">
        <img src="https://github.com/GANDHIKALASI.png" width="130" height="130" style="border-radius: 50%; box-shadow: 0 4px 14px rgba(0,242,254,0.35); border: 3px solid #00f2fe;" alt="Gandhi Kalasi"/>
      </a>
    </td>
    <td style="padding-left: 20px;">
      <h3 style="margin: 0; color: #00f2fe;">Gandhi Kalasi</h3>
      <p style="margin: 4px 0 10px 0; font-size: 14px; color: #94a3b8;">
      
<p>
  <b>AI Product Engineer Aspirant</b> | Creator &amp; Maintainer of <i>Orqanta AI</i>
</p>
<p style="margin: 0 0 12px 0; font-size: 13.5px; line-height: 1.5;">
  Passionate about building AI-powered products, exploring large language models (LLMs) and AI agents, and developing practical software solutions that turn complex ideas into useful, real-world applications.
</p>
      </p>
      <div>
        <a href="https://github.com/GANDHIKALASI">
          <img src="https://img.shields.io/badge/GitHub-@GANDHIKALASI-181717?style=flat&logo=github&logoColor=white" alt="GitHub Profile"/>
        </a>
        &nbsp;
        <a href="https://instagram.com/bug_gandhi">
          <img src="https://img.shields.io/badge/Instagram-@bug__gandhi-E4405F?style=flat&logo=instagram&logoColor=white" alt="Instagram"/>
        </a>
        &nbsp;
        <a href="https://huggingface.co/buggandhi/Orqanta-AI">
          <img src="https://img.shields.io/badge/Hugging_Face-buggandhi-yellow?style=flat&logo=huggingface&logoColor=black" alt="Hugging Face"/>
        </a>
        &nbsp;
        <a href="https://github.com/GANDHIKALASI/Orqanta-AI">
          <img src="https://img.shields.io/badge/Repository-Orqanta--AI-00f2fe?style=flat&logo=git&logoColor=black" alt="Repository"/>
        </a>
        &nbsp;
        <a href="https://github.com/GANDHIKALASI/Orqanta-AI/issues">
          <img src="https://img.shields.io/badge/Issues-Report_or_Suggest-orange?style=flat&logo=github" alt="Issues"/>
        </a>
      </div>
    </td>
  </tr>
</table>

---

## 🙏 Attribution & Upstream

Orqanta AI is built on the **Needle** edge-model stack by **Cactus-Compute** (https://github.com/Cactus-Compute). The inference engine binaries, base model format (`.cact`), and parts of the Python architecture/training code originate upstream; some internal names (`needle_*` C API, fetch helpers) still reflect that origin. Orqanta's contribution is the automotive packaging: vehicle datasets, tool schemas, examples, and documentation. See [NOTICE](NOTICE) for upstream attribution. Upstream components remain under their original Apache-2.0 license.

## 📄 License

This project is licensed under the **Apache-2.0 License** - see the [LICENSE](LICENSE) file for details.
