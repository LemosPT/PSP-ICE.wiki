# PSP-ICE Architecture

PSP-ICE is designed as a distributed in-car entertainment system using a Sony PSP as the primary display and input device.

The system separates the lightweight PSP client from the more powerful Linux gateway. This allows computationally expensive tasks such as CarPlay integration, networking, media processing, and vehicle integration to be handled outside the PSP.

The architecture also separates **display, input, and audio paths**. Audio does not have to pass through the PSP when the vehicle can handle it directly.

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
                               ▼
                    ┌──────────────────────┐
                    │    PSP-ICE Gateway   │
                    │       Linux          │
                    │                      │
                    │ Protocol             │
                    │ Video processing     │
                    │ Audio routing        │
                    │ Input handling       │
                    │ Vehicle integration  │
                    └───────┬──────┬───────┘
                            │      │
                         Wi-Fi    Audio
                            │      │
                            ▼      ▼
                    ┌──────────┐  ┌──────────────┐
                    │   PSP    │  │ Car Stereo   │
                    │ Display  │  │              │
                    │ + Input  │  │ AUX / BT     │
                    └──────────┘  └──────────────┘
```

The CarPlay gateway and PSP-ICE gateway may eventually run on the same Linux system. They are logically separated components so that the PSP-ICE transport layer does not depend on a particular CarPlay implementation.

The gateway acts as the central processing system, while the PSP acts primarily as a display and physical input terminal.

---

# Main Components

## PSP Client

The PSP runs a custom homebrew application.

Its primary responsibilities are:

* Connecting to the gateway over Wi-Fi
* Sending controller input
* Receiving display data
* Rendering the user interface/video
* Providing optional audio output when AUX mode is selected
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
* Audio routing
* CarPlay integration
* Input routing
* Vehicle integration
* Connection management
* Diagnostics

The gateway is deliberately separated from the PSP so that future functionality can be added without requiring the PSP to perform computationally expensive work.

The CarPlay and PSP-ICE gateway components may run as separate processes or as part of the same application depending on the final implementation.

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
 │ UDP / Wi-Fi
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

The protocol is designed around low latency and imperfect wireless connectivity.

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

Possible capabilities include:

* Supported video formats
* Audio capabilities
* Input features
* PSP model
* Protocol version
* Display resolution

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

This is preferable for real-time controls because an old input state is generally less useful than the newest state.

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

Video is treated as latency-sensitive data. Stale frames or packets may be dropped rather than blocking newer video or input traffic.

---

# Audio Architecture

Audio is intentionally independent from the PSP display and input paths.

PSP-ICE supports multiple possible audio routes depending on the vehicle hardware.

The main planned modes are:

```text
AUX / PSP
Bluetooth → Car
Automatic
```

The selected audio mode should be configurable rather than hard-coded into the PSP client.

---

## AUX / PSP Mode

In AUX mode, audio is delivered to the PSP and the PSP's audio output is connected to the vehicle stereo.

```text
                         iPhone
                           │
                           │ CarPlay
                           ▼
                    ┌───────────────┐
                    │ Linux Gateway │
                    └───────┬───────┘
                            │
                    Video / Input
                            │
                           Wi-Fi
                            │
                            ▼
                          PSP
                            │
                          Audio
                            │
                           AUX
                            │
                            ▼
                      Car Stereo
```

Advantages:

* Works with vehicles that only provide AUX
* Does not require Bluetooth audio support
* Keeps the audio path simple
* Useful for development and older vehicles

The PSP is only responsible for local audio playback in this mode.

---

## Bluetooth → Car Mode

Bluetooth mode allows the phone's audio to bypass the PSP.

The display and input connection remains:

```text
iPhone
  │
  │ CarPlay
  ▼
PSP-ICE Gateway
  │
  │ Wi-Fi
  ▼
PSP
```

while the phone can separately connect to a compatible car stereo:

```text
iPhone
  │
  │ Bluetooth
  ▼
Car Stereo
```

Combined:

```text
                         ┌──────────────┐
                         │    iPhone    │
                         └──────┬───────┘
                                │
                 ┌──────────────┴──────────────┐
                 │                             │
              CarPlay                      Bluetooth
                 │                             │
                 ▼                             ▼
       ┌──────────────────┐          ┌────────────────┐
       │ PSP-ICE Gateway  │          │  Car Stereo    │
       └────────┬─────────┘          │                │
                │                    │ Audio          │
              Wi-Fi                  │ Hands-free*    │
                │                    │ AVRCP*         │
                ▼                    └────────────────┘
             PSP
          Display/Input
```

In this mode:

* Music/audio can be handled directly by the car stereo
* The PSP does not need to receive audio
* The PSP can remain focused on display and input
* Hands-free calling may be available through the stereo
* AVRCP media controls may be available
* Steering-wheel media controls may continue to work through the car stereo

`*` Availability depends on the specific car stereo and Bluetooth profiles it supports.

PSP-ICE should not assume that every Bluetooth head unit supports HFP, AVRCP, or steering-wheel integration.

---

## Why Bluetooth Mode Exists

Routing all audio through the PSP is unnecessary when the vehicle already has a capable Bluetooth audio system.

Bluetooth mode allows PSP-ICE to use the PSP for what it is good at:

```text
Display
Input
User interface
```

while allowing the vehicle stereo to handle:

```text
Audio
Calls
Media controls
Steering-wheel controls
```

where supported.

This also avoids unnecessary audio encoding, transport, decoding, and playback work on the PSP.

---

# Audio Mode Selection

A future PSP-ICE settings interface should expose an audio output selection such as:

```text
Audio Output

● AUX / PSP
○ Bluetooth → Car
○ Automatic
```

### AUX / PSP

Audio is sent through the PSP and connected to the stereo through AUX.

### Bluetooth → Car

The phone connects directly to the compatible car stereo for audio.

### Automatic

PSP-ICE may select the appropriate route based on the configured vehicle and available connections.

Explicit manual selection should always remain available.

---

# Audio Channel

The PSP-ICE protocol reserves an audio channel:

```text
CONTROL
VIDEO
INPUT
AUDIO
```

The audio channel can be used when the PSP is acting as the audio endpoint.

Bluetooth car mode does not require audio packets to be transported to the PSP.

This distinction is important:

```text
AUX mode:

Gateway ──Audio──► PSP ──AUX──► Stereo


Bluetooth mode:

Gateway ──Video/Input──► PSP

iPhone ──Bluetooth──► Stereo
```

The audio subsystem should therefore be implemented as an abstraction rather than being permanently tied to the PSP.

---

# Input and Vehicle Controls

PSP buttons and analog input are transported from the PSP to the gateway.

```text
PSP
 │
 │ Input
 ▼
PSP-ICE Gateway
 │
 ├──► CarPlay controls
 ├──► Application controls
 └──► Vehicle integration
```

Bluetooth car mode introduces another independent control path.

A compatible car stereo may communicate with the phone using Bluetooth media/call profiles.

For example:

```text
Steering wheel
      │
      ▼
Car Stereo
      │
      │ AVRCP / Bluetooth
      ▼
iPhone
```

This means steering-wheel media controls can potentially continue working without every control event passing through the PSP.

Vehicle-specific controls that are not exposed through Bluetooth can be handled through future vehicle interfaces.

---

# CarPlay Integration

CarPlay integration is intentionally separated from the PSP client.

The expected logical architecture is:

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

PSP-ICE is responsible for transporting the resulting display and input data between the gateway and PSP.

Audio may either be handled by the gateway/PSP or bypass the PSP entirely depending on the selected audio mode.

The CarPlay implementation should therefore remain replaceable.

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
* Steering-wheel controls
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

## Stage 5 — Audio Abstraction

The audio subsystem should first be implemented independently of CarPlay.

```text
                    Audio System
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
         AUX / PSP            Bluetooth / Car
              │                     │
              ▼                     ▼
             PSP                Car Stereo
```

This allows audio routing to be tested separately from the CarPlay implementation.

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
  │
  └────► Audio routing
              │
              ├──► PSP / AUX
              │
              └──► Direct Bluetooth → Car
```

At this point the individual development components become a complete system.

---

## Stage 7 — Vehicle Integration

Vehicle-specific functionality can then be introduced.

```text
PSP-ICE Gateway
       │
       ├── PSP
       ├── CarPlay
       ├── Audio
       │
       └── Vehicle Interface
                │
                ├── Power
                ├── Ignition
                ├── Controls
                └── Future ESP32
```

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
CarPlay / Application / Vehicle
```

## Audio — AUX Mode

```text
iPhone / CarPlay
       ↓
Gateway
       ↓
Audio
       ↓
PSP
       ↓
AUX
       ↓
Car Stereo
```

## Audio — Bluetooth Mode

```text
iPhone
   │
   ├── CarPlay → PSP-ICE Gateway → Wi-Fi → PSP
   │
   └── Bluetooth ───────────────────────→ Car Stereo
```

In Bluetooth mode, the PSP does not need to receive or decode the audio stream.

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
Audio routing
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

A failure in the audio subsystem should not require the PSP display or input subsystem to stop functioning.

---

# Future Hardware

The initial development environment uses a normal Linux PC.

The final gateway does not necessarily need to be the development PC.

Possible production hardware could be a compact Linux computer capable of:

* Wi-Fi
* Video processing
* Audio output
* CarPlay communication
* Bluetooth connectivity where required
* Low-power operation
* Automotive startup/shutdown

Possible hardware includes a Raspberry Pi or another Linux-capable SBC.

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

Networking, media, CarPlay, audio, and vehicle functionality should remain modular.

### Keep audio independent

The system should not require audio to pass through the PSP when the vehicle can handle audio directly.

### Design for unreliable Wi-Fi

Video and other latency-sensitive data should tolerate packet loss.

### Develop incrementally

Every major subsystem should be testable independently.

### Keep the vehicle layer optional

The core system should work on a development PC without requiring the Mercedes hardware.

### Support multiple vehicle configurations

A vehicle may provide:

```text
AUX only
Bluetooth
AUX + Bluetooth
Future custom audio/control hardware
```

PSP-ICE should be able to adapt to these configurations without changing the core PSP client.

---

# Current vs. Final Architecture

The current prototype is much smaller than the planned final system.

## Current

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

## Planned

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
                           Wi-Fi    Audio
                             │      │
                             ▼      ▼
                         ┌──────┐ ┌─────────────┐
                         │ PSP  │ │ Car Stereo  │
                         │      │ │             │
                         │      │ │ AUX / BT    │
                         └──────┘ └─────────────┘
```

With Bluetooth mode, the final system can additionally provide:

```text
                         ┌─────────────┐
                         │   iPhone    │
                         └──────┬──────┘
                                │
                  ┌─────────────┴─────────────┐
                  │                           │
               CarPlay                    Bluetooth
                  │                           │
                  ▼                           ▼
          PSP-ICE Gateway              Car Stereo
                  │
                Wi-Fi
                  │
                  ▼
                 PSP
```

## The architecture therefore evolves from a simple PSP networking prototype into a modular in-car multimedia system capable of supporting multiple audio and vehicle configurations.

# Related Documentation

* [[Getting Started]]
* [[Protocol]]
* [[Hardware]]
* [[PSP Client]]
* [[Gateway]]
