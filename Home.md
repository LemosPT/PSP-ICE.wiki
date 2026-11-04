<img width="1280" height="720" alt="Tumbnail" src="https://github.com/user-attachments/assets/2c5b7b9d-56bb-4b64-93c8-7d2efa956bce" />

# PSP-ICE

**PSP-ICE (PSP In-Car Entertainment)** is an open-source in-car entertainment system that uses a Sony PSP as the vehicle's display and controller.

The system is designed around a Linux-based gateway that communicates with the PSP over Wi-Fi and provides the processing and connectivity required for modern in-car features.

## Concept

```text
iPhone
   │
   │ CarPlay
   ▼
CarPlay Gateway
   │
   ▼
PSP-ICE Gateway
   │
   ├── Wi-Fi ──► PSP
   │
   └── Audio ──► Car Stereo
```

The PSP acts as the user-facing interface, while the gateway handles networking, media processing, and integration with external devices.

## Current Status

PSP-ICE is currently in the early development stage.

The current prototype has established:

* A custom binary communication protocol
* A Linux gateway
* A PSP client
* PSP Wi-Fi networking
* PSP controller input transmission
* Gateway-side input reception
* PC-based protocol testing

Video, audio, CarPlay integration, and automotive hardware integration are planned for later development.

## Design Goals

* Use existing PSP hardware rather than replacing it with a modern display
* Keep latency low enough for interactive use
* Keep the protocol lightweight and efficient
* Separate the PSP client from the gateway
* Make the system modular and replaceable
* Document the hardware and software so the project can be reproduced

## Repository

The source code is available in the PSP-ICE GitHub repository.

For development information, see [[Getting Started]].

For the communication protocol, see [[Protocol]].

For the system design, see [[Architecture]].

If you have any specific question, you can open and [Issue](https://github.com/LemosPT/PSP-ICE/issues) or Join our [Discord Community](https://discord.gg/FMMStG2TrB) to access our Forum and get Support

