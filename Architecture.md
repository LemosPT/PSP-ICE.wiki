# PSP-ICE Architecture

PSP-ICE is designed as a distributed in-car entertainment system using a Sony PSP as the primary display and input device.

The system separates the lightweight PSP client from the more powerful Linux gateway. This allows computationally expensive tasks such as CarPlay integration, networking, media processing, and vehicle integration to be handled outside the PSP.

---

# System Overview

The long-term architecture is:

```text
                         ┌──────────────┐
                         │    iPhone    │
                         │   CarPlay    │
                         └──────┬───────┘
                                │
                                │ CarPlay
                                ▼
                    ┌──────────────────────┐
                    │   CarPlay Gateway    │
                    │                      │
                    │ CarPlay handling     │
                    │ Media / networking   │
                    └──────────┬───────────┘
                               │
                               │
                               ▼
                    ┌──────────────────────┐
                    │    PSP-ICE Gateway   │
                    │       Linux          │
                    │                      │
                    │ Protocol             │
                    │ Video processing     │
                    │ Audio processing     │
                    │ Input handling       │
                    │ Vehicle integration  │
                    └───────┬───────┬──────┘
                            │       │
                         Wi-Fi      │ AUX
                            │       │
                            ▼       ▼
                    ┌──────────┐  ┌──────────────┐
                    │   PSP    │  │ Mercedes     │
                    │ Display  │  │ Stereo       │
                    │ + Input  │  │              │
                    └──────────┘  └──────────────┘
```

The gateway acts as the central processing system.

---

# Main Components

## PSP Client

The PSP runs a custom homebrew application.

Its primary responsibilities are:

* Connecting to the gateway over Wi-Fi
* Sending controller input
* Receiving display data
* Rendering the user interface/video
* Receiving future audio data
* Maintaining the PSP-side protocol state

The PSP is intentionally kept lightweight.

It should primarily function as:

```text
Display + Controller + Network Terminal
```

rather than performing the heavy processing itself.

Current PSP implementation:

```text
psp/
├── src/
├── include/
├── assets/
└── Makefile
```

Important modules include:

```text
main.c
    Application entry point

network.c
    PSP Wi-Fi and UDP networking

input.c
    PSP controller → PSP-ICE input conversion

protocol.h
    PSP-side protocol definitions
```

---

# Linux Gateway

The Linux gateway is the main processing node.

Its responsibilities will eventually include:

* PSP network communication
* Protocol handling
* Video processing
* Audio processing
* CarPlay integration
* Input routing
* Vehicle integration
* Connection management

The gateway is deliberately separated from the PSP so that future functionality can be added without requiring the PSP to perform computationally expensive work.

Current gateway structure:

```text
gateway/
├── src/
│   ├── server.py
│   └── protocol.py
├── config/
├── scripts/
└── README.md
```

The current implementation is a development UDP gateway rather than the final production gateway.

---

# Communication Layer

The PSP and gateway communicate using the PSP-ICE protocol over UDP.

```text
PSP
 │
 │ UDP
 │
 ▼
PSP-ICE Gateway
```

The default development port is:

```text
UDP 39000
```

The protocol defines separate logical channels:

```text
CONTROL
VIDEO
INPUT
AUDIO
```

This allows different types of traffic to be handled independently.

---

# Control Channel

The control channel is bidirectional.

```text
PSP ◄──────────────► Gateway
```

It is responsible for connection management and future session negotiation.

Examples include:

```text
HELLO
PING
PONG
```

The connection begins with a basic handshake:

```text
PSP                         Gateway
 │                            │
 │──────── HELLO ────────────►│
 │                            │
 │◄──────── PONG ─────────────│
 │                            │
```

Future versions can extend this handshake with capability negotiation.

---

# Input Path

Input originates on the PSP.

```text
PSP controller
      │
      ▼
PSP input system
      │
      ▼
PSP-ICE input protocol
      │
      │ UDP
      ▼
Linux gateway
      │
      ▼
Application / CarPlay / vehicle logic
```

The PSP periodically sends the complete current controller state.

This includes:

* Buttons
* Analog X
* Analog Y

The gateway can therefore use the newest valid input state without requiring every individual packet to arrive.

---

# Video Path

Video travels in the opposite direction.

```text
CarPlay / Application
        │
        ▼
Linux gateway
        │
        │ Video processing
        ▼
PSP-ICE video transport
        │
        │ UDP / Wi-Fi
        ▼
PSP
        │
        ▼
PSP display
```

The target PSP display resolution is:

```text
480 × 272
```

The exact video codec and packetization system are not yet finalized.

The architecture is intentionally designed so that the video implementation can change without requiring a complete redesign of the rest of the system.

---

# Audio Path

Audio is intended to be handled primarily by the gateway.

The long-term path is:

```text
iPhone / CarPlay
       │
       ▼
Linux gateway
       │
       ├──────────────► PSP
       │
       ▼
      AUX
       │
       ▼
Mercedes stereo
```

The PSP-ICE protocol reserves an audio channel for future digital audio transport.

The initial vehicle design is expected to use the gateway's audio output directly into the car stereo through AUX where possible.

This avoids requiring the PSP to act as the primary audio device.

---

# CarPlay Integration

CarPlay integration is intentionally separated from the PSP client.

The expected architecture is:

```text
                         iPhone
                           │
                           │ CarPlay
                           ▼
                 ┌────────────────────┐
                 │  CarPlay Gateway   │
                 └─────────┬──────────┘
                           │
                           ▼
                 ┌────────────────────┐
                 │   PSP-ICE Gateway  │
                 └─────────┬──────────┘
                           │
                           ▼
                          PSP
```

The CarPlay layer is responsible for communicating with the iPhone.

PSP-ICE is responsible for transporting the resulting display, input, and audio data to and from the PSP/gateway system.

This separation allows the PSP-ICE transport protocol to remain independent of the specific CarPlay implementation.

---

# Vehicle Integration

The final system is intended to operate inside a Mercedes vehicle.

Vehicle-specific functionality should remain separate from the core PSP-ICE protocol.

Potential vehicle integrations include:

* Power management
* Ignition/accessory detection
* Automatic system startup
* Display startup/shutdown
* Audio routing
* Vehicle status
* Future ESP32-based electronics

The architecture should therefore look like:

```text
                    PSP-ICE Gateway
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
           Network       Media       Vehicle
           System       System       Interface
```

Vehicle hardware should not be required for normal development.

---

# Development Architecture

Development is performed incrementally.

The system is divided into independent stages so that each layer can be tested before the next one is introduced.

## Stage 1 — PC Gateway ↔ PC Test Client

```text
PC Test Client
      │
      │ UDP
      ▼
PSP-ICE Gateway
```

This validates the protocol and gateway before involving the PSP.

---

## Stage 2 — PSP ↔ Gateway

```text
PSP
 │
 │ Wi-Fi / UDP
 ▼
Linux Gateway
```

This validates:

* PSP networking
* Wi-Fi connectivity
* Packet transmission
* Input transport
* Protocol compatibility

This stage is currently operational for the input prototype.

---

## Stage 3 — PSP Input

```text
PSP buttons / analog
          │
          ▼
     INPUT_STATE
          │
          ▼
       Gateway
```

The gateway receives and decodes the PSP controller state.

---

## Stage 4 — Video

```text
Gateway
   │
   │ Video
   ▼
 PSP display
```

Video decoding and rendering can then be developed independently of CarPlay.

---

## Stage 5 — Audio

```text
Gateway
   │
   ├────► PSP audio
   │
   └────► Car stereo
```

Audio transport and synchronization can be developed after video.

---

## Stage 6 — CarPlay

```text
iPhone
  │
  ▼
CarPlay Gateway
  │
  ▼
PSP-ICE Gateway
  │
  ├────► Video → PSP
  ├────► Input ← PSP
  └────► Audio → Stereo
```

At this point the individual development components become a complete system.

---

# Data Flow

The complete system has three primary data flows.

## Display

```text
iPhone / Applications
        ↓
CarPlay Gateway
        ↓
PSP-ICE Gateway
        ↓
Wi-Fi
        ↓
PSP
        ↓
Display
```

## Input

```text
PSP
 ↓
Buttons / Analog
 ↓
PSP-ICE Protocol
 ↓
Wi-Fi
 ↓
PSP-ICE Gateway
 ↓
CarPlay / Application
```

## Audio

```text
iPhone / CarPlay
       ↓
Gateway
       ↓
Audio processing
       ↓
Mercedes stereo
```

---

# Why Use a Gateway?

The PSP has significant hardware limitations compared with a modern Linux computer.

The gateway provides:

* More CPU performance
* More RAM
* Modern networking libraries
* Easier software development
* Access to modern codecs
* Easier CarPlay integration
* Easier hardware expansion
* Better debugging capabilities

This allows the PSP to remain focused on the tasks it is good at:

```text
Input
Display
Simple networking
```

while the gateway handles:

```text
Networking
Media
CarPlay
Processing
Vehicle integration
```

---

# Failure Isolation

One of the goals of the architecture is to prevent failures in one subsystem from taking down the entire system.

For example:

```text
CarPlay
   │
   X
   │
Gateway still running
   │
   └──── PSP connection remains available
```

Similarly, a lost video packet should not necessarily affect input traffic.

The protocol's logical channels allow the implementation to treat:

```text
CONTROL
VIDEO
INPUT
AUDIO
```

as separate traffic classes.

---

# Future Hardware

The initial development environment uses a normal Linux PC.

The final gateway does not necessarily need to be the development PC.

Possible production hardware could be a compact Linux computer capable of:

* Wi-Fi
* Video processing
* Audio output
* CarPlay communication
* Low-power operation
* Automotive startup/shutdown

The architecture is designed so the software can eventually move from:

```text
Development PC
      ↓
Dedicated Linux gateway
```

without changing the PSP's fundamental role.

---

# Design Principles

PSP-ICE follows several architectural principles:

### Keep the PSP lightweight

Avoid unnecessary processing on the PSP.

### Keep transport independent

The PSP-ICE protocol should not depend on a specific CarPlay implementation.

### Separate subsystems

Networking, media, CarPlay, and vehicle functionality should remain modular.

### Design for unreliable Wi-Fi

Video and other latency-sensitive data should tolerate packet loss.

### Develop incrementally

Every major subsystem should be testable independently.

### Keep the vehicle layer optional

The core system should work on a development PC without requiring the Mercedes hardware.

---

# Current vs. Final Architecture

The current prototype is much smaller than the planned final system.

### Current

```text
┌─────────┐
│   PSP   │
└────┬────┘
     │
     │ UDP
     ▼
┌─────────────┐
│ Linux PC    │
│             │
│ UDP Gateway │
│ Protocol    │
└─────────────┘
```

### Planned

```text
                         ┌─────────────┐
                         │   iPhone    │
                         └──────┬──────┘
                                │
                           CarPlay
                                │
                                ▼
                     ┌────────────────────┐
                     │  CarPlay Gateway   │
                     └─────────┬──────────┘
                               │
                               ▼
                     ┌────────────────────┐
                     │   PSP-ICE Gateway  │
                     │                    │
                     │ Network            │
                     │ Video              │
                     │ Audio              │
                     │ Input              │
                     │ Vehicle Interface  │
                     └───────┬──────┬─────┘
                             │      │
                           Wi-Fi    AUX
                             │      │
                             ▼      ▼
                         ┌──────┐ ┌─────────┐
                         │ PSP  │ │ Mercedes│
                         │      │ │ Stereo  │
                         └──────┘ └─────────┘
```

The architecture therefore evolves from a simple PSP networking prototype into a modular in-car multimedia system.

---

# Related Documentation

* [[Getting Started]]
* [[Protocol]]
* [[Hardware]]
* [[PSP Client]]
* [[Gateway]]
