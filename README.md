# RAIOS — RAN AI Optimisation: Secure and Open Source

RAIOS is an AI-enabled platform for optimising and securing private 5G Open RAN deployments. It combines locally-hosted open-source large language models, an interactive digital twin, and an AI-driven cybersecurity sentinel to give smaller telecoms operators access to advanced network management tools — without vendor lock-in or expensive cloud dependencies.

## Overview

Private 5G networks are increasingly vital for industrial sites, venues, logistics hubs, and campus environments. However, the AI and automation tools needed to run them effectively have historically been available only to large mobile network operators with deep pockets.

RAIOS changes that. Built on open-source foundations and designed for Open RAN architectures, it delivers three integrated capabilities:

- **LLM-Based Network Optimisation** — Open-source language models run locally and integrate into the Open RAN control layer via xApps and rApps on a RAN Intelligent Controller (RIC). They dynamically manage coverage, capacity, energy efficiency, and quality of service within safe, rule-based boundaries.

- **Interactive Digital Twin** — A game-engine-powered visualisation environment that lets operators see how the AI makes decisions before changes reach the live network. This bridges the gap between machine autonomy and human oversight, reducing the need for costly physical trials.

- **AI-Driven Security Sentinel** — A cybersecurity layer that continuously monitors, predicts, and mitigates threats in real time. It supports Zero Trust Network Access aligned with NCSC's eight ZTA principles and explores quantum-safe readiness.

## Architecture

```
┌─────────────────────────────────────────────────┐
│                  Digital Twin UI                │
│           (Game-engine visualisation)            │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│              AI Orchestration Layer              │
│     ┌──────────────┐    ┌────────────────────┐  │
│     │  Open-Source  │    │  Security Sentinel │  │
│     │     LLMs      │    │   (Zero Trust /    │  │
│     │  (Local host) │    │   Threat Detection)│  │
│     └──────┬───────┘    └────────┬───────────┘  │
└────────────┼─────────────────────┼──────────────┘
             │                     │
┌────────────▼─────────────────────▼──────────────┐
│           RAN Intelligent Controller (RIC)       │
│         ┌─────────┐       ┌──────────┐          │
│         │  xApps  │       │  rApps   │          │
│         └────┬────┘       └────┬─────┘          │
└──────────────┼─────────────────┼────────────────┘
               │                 │
┌──────────────▼─────────────────▼────────────────┐
│              Open RAN Infrastructure             │
│          (Private 5G network elements)           │
└─────────────────────────────────────────────────┘
```

## Key Features

- **Open source throughout** — no licence fees, no vendor lock-in
- **Local AI inference** — LLMs run on-premise rather than via cloud APIs, preserving data sovereignty and reducing cost
- **Safe autonomy** — rule-based boundaries constrain AI decisions; the digital twin allows testing before deployment
- **Real-time cyber defence** — continuous threat monitoring with Zero Trust and quantum-safe exploration
- **Energy-aware optimisation** — intelligent resource management to reduce network power consumption
- **Horizontal scalability** — designed to operate across multiple private network sites

## Getting Started

> **Note:** RAIOS is currently in active development. Setup instructions and release artefacts will be published here as the project progresses.

### Prerequisites

- A private 5G Open RAN testbed or lab environment
- RAN Intelligent Controller (RIC) deployment
- Python 3.10+
- Docker / container runtime

### Installation

Installation guides, configuration documentation, and example deployments will be added to this repository as components reach maturity. Watch this repo for updates.

## Project Partners

| Partner | Role |
|---|---|
| **Aerix Limited** | Project lead — Open RAN architecture and integration |
| **Liverpool 5G Ltd** | Delivery partner — 5G Lab at Toxteth TV, project coordination |
| **CGA Simulation** | Digital twin development, AI sentinel, xApp/rApp testing |

## Repository Structure

```
raios/
├── docs/           # Documentation and design notes
├── src/            # Source code
│   ├── llm/        # LLM integration and optimisation modules
│   ├── twin/       # Digital twin components
│   ├── sentinel/   # Security sentinel
│   └── ric/        # RIC xApps and rApps
├── tests/          # Test suites
├── examples/       # Example configurations and demos
└── README.md
```

## Contributing

We welcome contributions from the Open RAN, AI, and cybersecurity communities. Contribution guidelines will be published shortly. In the meantime, feel free to open an issue or reach out to the project team.

## Licence

Licence details will be confirmed and added to this repository. RAIOS is committed to open-source principles.

## Acknowledgements

This project is supported by Innovate UK through the Growth Catalyst Early Stage funding programme.

---

*Developed and tested at the Liverpool 5G Lab, Toxteth TV, Liverpool.*
