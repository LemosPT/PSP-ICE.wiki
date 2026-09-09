# Getting Started

This page explains how to set up a PSP-ICE development environment and run the current prototype.

> **Project status:** PSP-ICE is currently under active development. Some components described here are development/test implementations rather than the final in-car system.

## Overview

The current prototype consists of:

* **PSP client** — C homebrew application running on the PSP
* **PSP-ICE gateway** — Python UDP server running on a Linux PC
* **Protocol implementation** — shared definition of the PSP ↔ gateway packet format
* **Test tools** — utilities for testing the protocol without requiring the PSP

At the current stage, the main working path is:

```text
PSP
 │
 │ UDP
 ▼
PSP-ICE Gateway
 │
 ▼
Input / protocol diagnostics
```

The eventual system will expand this into video, audio, CarPlay, and vehicle integration.

---

# Requirements

## PSP

The current target hardware is:

* Sony PSP-2004
* PSP firmware 6.61
* ARK-4 or another compatible custom firmware
* Working PSP Wi-Fi connection
* Memory Stick with enough space for the homebrew application

## Development PC

A Linux development system is recommended.

The PSP client requires:

* PSP SDK / PSPSDK
* `psp-gcc`
* `make`
* PSP toolchain binaries available in `PATH`

The gateway requires:

* Python 3
* Standard Python library modules used by the gateway

No external Python packages are currently required for the basic UDP gateway.

---

# Repository Structure

The main components are organized as follows:

```text
PSP-ICE/
├── psp/
│   ├── src/          # PSP client source
│   ├── include/      # PSP headers
│   ├── assets/       # PSP assets
│   ├── scripts/      # PSP-related scripts
│   └── Makefile      # PSP build system
│
├── gateway/
│   ├── src/
│   │   ├── server.py     # UDP gateway
│   │   └── protocol.py   # Protocol implementation
│   └── config/
│
├── protocol/          # Protocol documentation
├── tools/             # Development and testing tools
├── hardware/          # Hardware and automotive documentation
└── docs/              # Project documentation
```

---

# Setting up the PSP SDK

Make sure the PSP development toolchain is installed and available.

A typical PSPSDK installation may use:

```bash
export PSPDEV=/usr/local/pspdev
export PATH="$PSPDEV/bin:$PATH"
```

Verify that the compiler is available:

```bash
psp-gcc --version
```

Also verify the SDK path:

```bash
psp-config --pspsdk-path
```

If these commands are not found, the PSP toolchain is either not installed or is not in `PATH`.

---

# Building the PSP Client

Enter the PSP project directory:

```bash
cd PSP-ICE/psp
```

Build the application:

```bash
make
```

A successful build produces:

```text
EBOOT.PBP
```

To perform a clean rebuild:

```bash
make clean
make
```

The PSP Makefile contains the PSP SDK libraries and packages the resulting application as an `EBOOT.PBP`.

---

# Installing the PSP Client

Create a directory for the application on the PSP Memory Stick:

```text
PSP/GAME/PSP-ICE/
```

Copy the generated file:

```text
EBOOT.PBP
```

into that directory:

```text
PSP/GAME/PSP-ICE/EBOOT.PBP
```

The application should then appear in the PSP's Game menu.

---

# Configuring the Gateway Address

The PSP client currently has the gateway address defined in its source code.

In:

```text
psp/src/main.c
```

look for:

```c
static const char *gateway_host = "192.168.1.143";
```

Change the address to the local IP address of the PC running the PSP-ICE gateway.

For example:

```c
static const char *gateway_host = "192.168.1.100";
```

The current gateway listens on UDP port:

```text
39000
```

After changing the address, rebuild the PSP application.

---

# Running the Gateway

From the gateway source directory:

```bash
cd PSP-ICE/gateway/src
```

Start the development gateway:

```bash
python3 server.py
```

The default configuration listens on:

```text
0.0.0.0:39000
```

The gateway should display:

```text
PSP-ICE gateway listening on UDP 0.0.0.0:39000
Waiting for a PC/PSP test client...
```

The gateway can also be configured with a different host or port:

```bash
python3 server.py --host 0.0.0.0 --port 39000
```

---

# Testing the Connection

Once the gateway is running:

1. Connect the PSP to the same Wi-Fi network as the gateway PC.
2. Launch the PSP-ICE application.
3. The PSP initializes its network connection.
4. The PSP sends a `HELLO` packet.
5. The gateway responds with `PONG`.
6. The PSP begins sending controller state packets.

The gateway should report received packets similar to:

```text
RX ('192.168.1.xxx', xxxxx) channel=2 type=10 seq=1 bytes=4
INPUT seq=1 buttons=NONE analog=(128,128)

RX ('192.168.1.xxx', xxxxx) channel=2 type=10 seq=2 bytes=4
INPUT seq=2 buttons=UP analog=(128,0)
```

The exact source port and IP address will depend on the PSP's network connection.

---

# Network Requirements

The PSP and gateway must be able to communicate over UDP.

The current gateway uses:

```text
Protocol: UDP
Port:     39000
```

Make sure the PC firewall allows incoming UDP traffic on port `39000`.

For the initial development setup, both devices should be connected to the same local network.

```text
┌─────────────┐
│     PSP     │
└──────┬──────┘
       │
       │ Wi-Fi / UDP
       │ port 39000
       ▼
┌─────────────┐
│   Gateway   │
│    Linux    │
└─────────────┘
```

---

# PC-Based Protocol Testing

The protocol can be tested without a PSP.

This is useful when developing the gateway or protocol implementation.

The test tools are located in:

```text
tools/
```

Use these tools to verify packet encoding, decoding, input transport, and gateway behavior before testing on real PSP hardware.

This allows development to be separated into:

```text
Protocol development
        ↓
PC ↔ Gateway testing
        ↓
PSP ↔ Gateway testing
        ↓
Full PSP-ICE system
```

---

# Troubleshooting

## `psp-gcc: command not found`

Check that the PSP toolchain is installed and that its `bin` directory is in `PATH`:

```bash
export PSPDEV=/usr/local/pspdev
export PATH="$PSPDEV/bin:$PATH"
```

Then verify:

```bash
psp-gcc --version
```

---

## `EBOOT.PBP` is not generated

Try a clean build:

```bash
make clean
make
```

Check the compiler and linker output for errors.

---

## PSP cannot connect to the gateway

Check:

* PSP and gateway are on the same network
* `gateway_host` in `psp/src/main.c` contains the gateway PC's correct IP address
* UDP port `39000` is allowed through the PC firewall
* The gateway is running before launching the PSP client

---

## Gateway starts but receives nothing

Verify that the gateway is listening:

```bash
python3 server.py
```

Then check the PC's network configuration and firewall.

The gateway listens on all interfaces by default:

```text
0.0.0.0:39000
```

---

# Next Steps

Once the basic PSP ↔ gateway connection works, development can continue with:

* Input transport improvements
* PSP video reception
* Video decoding and rendering
* Audio transport
* Audio playback
* CarPlay gateway integration
* Car stereo integration
* Automotive hardware
* Vehicle power management

See [[Architecture]] for the overall system design and [[Protocol]] for the PSP-ICE communication protocol.
