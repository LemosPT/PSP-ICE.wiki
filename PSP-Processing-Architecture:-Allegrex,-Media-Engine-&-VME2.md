<html><head></head><body><h1><span>PSP Processing Architecture: Allegrex, Media Engine &amp; VME2</span></h1><h2><span>Introduction</span></h2><p><span>The PlayStation Portable (PSP) contains more processing hardware than its specifications initially suggest. Besides its main processor, the Allegrex, Sony implemented a separate Media Engine (ME), specialised multimedia hardware and the Virtual Mobile Engine (VME).</span></p><p><span>Much of this hardware is not thoroughly documented in publicly available official Sony documentation. Community research, hardware experimentation and reverse engineering have helped uncover its capabilities.</span></p><p><span>This page collects useful research, technical documentation and development projects related to the PSP's processors and specialised processing hardware.</span></p><p><span>The goal is to provide a starting point for understanding the PSP's internal architecture and exploring capabilities that homebrew developers may be able to use.</span></p><div><hr></div><h2><span>1. Main processor — Allegrex</span></h2><p><span>The Allegrex is the PSP's main CPU. It is a 32-bit MIPS-based processor responsible for executing the main application and coordinating the system.</span></p><p><span>Its instruction set includes the MIPS instruction family alongside Allegrex-specific extensions.</span></p><p><span>Areas worth investigating include:</span></p><ul><li><p><span>Integer arithmetic and logic instructions.</span></p></li><li><p><span>Branches and jumps.</span></p></li><li><p><span>Multiplication and accumulation.</span></p></li><li><p><span>Bit manipulation instructions.</span></p></li><li><p><span>Floating-point operations.</span></p></li><li><p><span>COP0 system control.</span></p></li><li><p><span>COP2 Vector Floating Point Unit (VFPU).</span></p></li></ul><h3><span>Instruction set documentation</span></h3><p><span>Useful community references:</span></p><ul><li><p><a href="https://hitmen.c02.at/files/yapspd/psp_doc/chap4.html#sec4.8"><span>Allegrex instruction documentation — Yet Another PSP Documentation</span></a></p></li><li><p><a href="https://github.com/pspdev/vfpu-docs"><span>PSP VFPU documentation</span></a></p></li><li><p><a href="https://github.com/Decompollaborate/rabbitizer"><span>Rabbitizer — MIPS instruction decoder</span></a></p></li></ul><p><span>These references help understand the main processor's instruction encoding, registers and vector operations.</span></p><div><hr></div><h2><span>2. Media Engine (ME)</span></h2><p><span>The Media Engine is a separate processor in the PSP architecture, designed for multimedia-related processing.</span></p><p><span>It provides an additional processing environment alongside the main Allegrex CPU.</span></p><p><span>Research into the Media Engine has uncovered several interesting components:</span></p><ul><li><p><span>Virtual Mobile Engine (VME).</span></p></li><li><p><span>Variable Length Decoder (VLD).</span></p></li><li><p><span>Hardware-assisted video processing.</span></p></li><li><p><span>DMA controllers.</span></p></li><li><p><span>Shared memory and synchronisation mechanisms.</span></p></li><li><p><span>Specialised instructions and hardware interfaces.</span></p></li></ul><p><span>The Media Engine is particularly interesting because homebrew developers can investigate ways to execute custom code on it.</span></p><h3><span>Important research</span></h3><p><a href="https://github.com/mcidclan/psp-media-engine-cracking-the-unknown"><strong><span>PSP Media Engine — Cracking the Unknown</span></strong></a></p><p><span>Research by </span><code><span>mcidclan</span></code><span> investigating the internal workings of the Media Engine.</span></p><p><span>The project explores:</span></p><ul><li><p><span>VME architecture and operations.</span></p></li><li><p><span>Specialised move-to and move-from instructions.</span></p></li><li><p><span>VME configuration bitstreams and contexts.</span></p></li><li><p><span>Processing elements and datapaths.</span></p></li><li><p><span>Local DMA controllers.</span></p></li><li><p><span>VLD hardware.</span></p></li><li><p><span>H.264 decoding hardware.</span></p></li></ul><p><span>The documentation is based partly on hardware experimentation and is an evolving investigation rather than an official hardware specification.</span></p><div><hr></div><h2><span>3. Virtual Mobile Engine (VME / VME2)</span></h2><p><span>One of the most interesting discoveries within the Media Engine is the Virtual Mobile Engine.</span></p><p><span>The VME appears to implement a Coarse-Grained Reconfigurable Array (CGRA), a specialised processing architecture that can be configured to perform different data-processing operations.</span></p><p><span>Unlike a conventional CPU, it is not designed to execute arbitrary general-purpose programs.</span></p><h3><span>Architecture</span></h3><p><span>Research describes four main Processing Elements:</span></p><ul><li><p><span>PE0</span></p></li><li><p><span>PE1</span></p></li><li><p><span>PE2</span></p></li><li><p><span>PE3</span></p></li></ul><p><span>These processing elements can perform operations involving:</span></p><ul><li><p><span>Arithmetic.</span></p></li><li><p><span>Multiplication and accumulation.</span></p></li><li><p><span>Bitwise logic.</span></p></li><li><p><span>Shifts.</span></p></li><li><p><span>Conditional operations.</span></p></li><li><p><span>Data routing between buffers.</span></p></li></ul><p><span>The VME also uses configurable datapaths, internal buffers and synchronisation mechanisms.</span></p><p><span>Its internal data representation and buffer organisation differ from conventional CPU memory.</span></p><h3><span>Further documentation</span></h3><p><a href="https://github.com/mcidclan/psp-media-engine-cracking-the-unknown/blob/main/the-psp-virtual-mobile-engine/the-vme-bitstream-and-datapath.md"><span>The VME Bitstream and Datapath</span></a></p><p><span>This document investigates the VME's processing elements, functional units, opcodes, buffer routing and configuration.</span></p><div><hr></div><h2><span>4. Media Engine research and development projects</span></h2><p><span>The researcher </span><code><span>mcidclan</span></code><span> has published several interconnected repositories exploring different parts of the Media Engine.</span></p><h3><span>4.1 PSP Media Engine Reload</span></h3><p><a href="https://github.com/mcidclan/psp-media-engine-reload"><span>GitHub repository</span></a></p><p><span>Technical documentation and experimental code covering:</span></p><ul><li><p><span>Media Engine memory mapping.</span></p></li><li><p><span>EDRAM and internal buffers.</span></p></li><li><p><span>Primary DMA controllers.</span></p></li><li><p><span>VLD hardware.</span></p></li><li><p><span>VME datapath.</span></p></li><li><p><span>DMACplus.</span></p></li><li><p><span>Colour Space Conversion (CSC).</span></p></li><li><p><span>Synchronisation and interrupts.</span></p></li></ul><p><span>This project provides useful background for understanding how the Media Engine interacts with memory and other hardware components.</span></p><h3><span>4.2 PSP Media Engine Custom Core</span></h3><p><a href="https://github.com/mcidclan/psp-media-engine-custom-core"><span>GitHub repository</span></a></p><p><span>A library intended to make native Media Engine functionality accessible to homebrew developers.</span></p><p><span>It includes:</span></p><ul><li><p><span>Media Engine Core Mapper.</span></p></li><li><p><span>Media Engine custom library (meLib).</span></p></li><li><p><span>VME custom library (vmeLib).</span></p></li><li><p><span>DMACplus support.</span></p></li><li><p><span>Exception and interrupt handling.</span></p></li><li><p><span>Device-specific function mapping.</span></p></li></ul><p><span>It provides an implementation layer between hardware research and actual homebrew development.</span></p><h3><span>4.3 PSP Virtual Mobile Engine Extension</span></h3><p><a href="https://github.com/mcidclan/psp-virtual-mobile-engine-ext"><span>GitHub repository</span></a></p><p><span>Contains practical VME programming examples.</span></p><p><span>Examples include:</span></p><ul><li><p><span>FFT processing.</span></p></li><li><p><span>3×3 and 4×4 matrix multiplication.</span></p></li><li><p><span>Texture processing.</span></p></li><li><p><span>Saturation and clamping.</span></p></li><li><p><span>Buffer operations.</span></p></li><li><p><span>Fixed-point calculations.</span></p></li></ul><p><span>This repository is particularly useful because it demonstrates how the VME can be used for actual computational workloads.</span></p><h3><span>4.4 PSP Media Engine MIST</span></h3><p><a href="https://github.com/mcidclan/psp-media-engine-mist"><span>GitHub repository</span></a></p><p><span>MIST stands for Media Engine Injected Syscall using Transfer.</span></p><p><span>It provides a method for executing custom tasks on the Media Engine while preserving normal system calls dispatched by the System Controller.</span></p><p><span>It supports parallel execution, synchronisation and compatibility with normal system operation.</span></p><h3><span>4.5 PSP Media Engine Safe Task</span></h3><p><a href="https://github.com/mcidclan/psp-media-engine-safe-task"><span>GitHub repository</span></a></p><p><span>An earlier project exploring safe execution of custom Media Engine tasks.</span></p><p><span>It documents several approaches, including Classic, Mini and MIST.</span></p><p><strong><span>Note:</span></strong><span> This repository is no longer maintained. Its successor is PSP Media Engine MIST.</span></p><div><hr></div><h2><span>5. Additional VME development toolkit</span></h2><h3><span>VME2 Next Level — Th6uD1nk</span></h3><p><a href="https://github.com/Th6uD1nk/vme2-next-level"><span>GitHub repository</span></a></p><p><span>An independent development toolkit for experimenting with the PSP's VME2.</span></p><p><span>It provides three main tools:</span></p><p><strong><span>vmeg — Transpiler</span></strong></p><p><span>A graph-like language embedded in C/C++ for describing VME kernels. It translates these descriptions into C/C++ code using the VME library.</span></p><p><strong><span>vmee — Emulator and debugger</span></strong></p><p><span>Allows kernels to be executed against a software model of the VME, with access to buffer contents for debugging.</span></p><p><strong><span>vmeh — Hardware testing</span></strong></p><p><span>Generates code to execute kernels on an actual PSP and dump their buffer contents.</span></p><p><span>The outputs from the emulator and physical hardware can then be compared.</span></p><p><span>This provides an interesting development workflow: write a kernel, test it in an emulator, execute it on a real PSP and compare the results.</span></p><div><hr></div><h2><span>6. Why this research matters</span></h2><p><span>Understanding these components opens possibilities beyond conventional PSP homebrew development.</span></p><p><span>Potential applications include:</span></p><ul><li><p><span>Image processing and colour conversion.</span></p></li><li><p><span>Matrix multiplication.</span></p></li><li><p><span>Audio signal processing.</span></p></li><li><p><span>Video processing.</span></p></li><li><p><span>Parallel computational workloads.</span></p></li><li><p><span>Hardware-assisted rendering operations.</span></p></li></ul><p><span>The VME should be treated as a specialised accelerator rather than a replacement for the Allegrex.</span></p><p><span>Likewise, the Media Engine's dedicated video hardware should be investigated separately from the VME. Discovering the VME's capabilities does not automatically mean that hardware H.264 decoding is accessible through the same interface.</span></p><div><hr></div><h2><span>7. Relevance to PSP-ICE</span></h2><p><span>PSP-ICE aims to explore the PSP as a connected infotainment platform.</span></p><p><span>Understanding the internal processing architecture may help identify opportunities to improve performance and use hardware that is otherwise rarely explored in homebrew applications.</span></p><p><span>Potential areas of investigation:</span></p>
Component | Potential application
-- | --
Allegrex | Main application, networking and interface
VFPU | Vector calculations and graphics operations
Media Engine | Parallel processing
VME2 | Image processing and specialised calculations
VLD / AVC | Investigation of hardware video decoding
DMA | Efficient data transfers

<p><span>These are research opportunities, not implemented PSP-ICE features.</span></p><p><span>The immediate priority is to establish a reliable Allegrex-based application before attempting to integrate specialised hardware acceleration.</span></p><div><hr></div><h2><span>8. References</span></h2><ul><li><p><a href="https://github.com/mcidclan"><span>mcidclan — GitHub profile</span></a></p></li><li><p><a href="https://github.com/mcidclan/psp-media-engine-cracking-the-unknown"><span>PSP Media Engine — Cracking the Unknown</span></a></p></li><li><p><a href="https://github.com/mcidclan/psp-media-engine-reload"><span>PSP Media Engine Reload</span></a></p></li><li><p><a href="https://github.com/mcidclan/psp-media-engine-custom-core"><span>PSP Media Engine Custom Core</span></a></p></li><li><p><a href="https://github.com/mcidclan/psp-virtual-mobile-engine-ext"><span>PSP Virtual Mobile Engine Extension</span></a></p></li><li><p><a href="https://github.com/mcidclan/psp-media-engine-mist"><span>PSP Media Engine MIST</span></a></p></li><li><p><a href="https://github.com/Th6uD1nk/vme2-next-level"><span>VME2 Next Level — Th6uD1nk</span></a></p></li><li><p><a href="https://github.com/pspdev/vfpu-docs"><span>PSP VFPU Documentation</span></a></p></li><li><p><a href="https://hitmen.c02.at/files/yapspd/psp_doc/"><span>Yet Another PSP Documentation</span></a></p></li></ul><p><em><span>This page is intended as a curated collection of community research and technical references. Findings should be interpreted according to their experimental status and the hardware on which they were tested.</span></em></p></body></html># PSP Processing Architecture: Allegrex, Media Engine & VME2

## Introduction

The PlayStation Portable (PSP) contains more processing hardware than its specifications initially suggest. Besides its main processor, the Allegrex, Sony implemented a separate Media Engine (ME), specialised multimedia hardware and the Virtual Mobile Engine (VME).

Much of this hardware is not thoroughly documented in publicly available official Sony documentation. Community research, hardware experimentation and reverse engineering have helped uncover its capabilities.

This page collects useful research, technical documentation and development projects related to the PSP's processors and specialised processing hardware.

The goal is to provide a starting point for understanding the PSP's internal architecture and exploring capabilities that homebrew developers may be able to use.

---

## 1. Main processor — Allegrex

The Allegrex is the PSP's main CPU. It is a 32-bit MIPS-based processor responsible for executing the main application and coordinating the system.

Its instruction set includes the MIPS instruction family alongside Allegrex-specific extensions.

Areas worth investigating include:

- Integer arithmetic and logic instructions.
- Branches and jumps.
- Multiplication and accumulation.
- Bit manipulation instructions.
- Floating-point operations.
- COP0 system control.
- COP2 Vector Floating Point Unit (VFPU).

### Instruction set documentation

Useful community references:

- [[Allegrex instruction documentation — Yet Another PSP Documentation](https://hitmen.c02.at/files/yapspd/psp_doc/chap4.html#sec4.8)](https://hitmen.c02.at/files/yapspd/psp_doc/chap4.html#sec4.8)
- [[PSP VFPU documentation](https://github.com/pspdev/vfpu-docs)](https://github.com/pspdev/vfpu-docs)
- [[Rabbitizer — MIPS instruction decoder](https://github.com/Decompollaborate/rabbitizer)](https://github.com/Decompollaborate/rabbitizer)

These references help understand the main processor's instruction encoding, registers and vector operations.

---

## 2. Media Engine (ME)

The Media Engine is a separate processor in the PSP architecture, designed for multimedia-related processing.

It provides an additional processing environment alongside the main Allegrex CPU.

Research into the Media Engine has uncovered several interesting components:

- Virtual Mobile Engine (VME).
- Variable Length Decoder (VLD).
- Hardware-assisted video processing.
- DMA controllers.
- Shared memory and synchronisation mechanisms.
- Specialised instructions and hardware interfaces.

The Media Engine is particularly interesting because homebrew developers can investigate ways to execute custom code on it.

### Important research

**[[PSP Media Engine — Cracking the Unknown](https://github.com/mcidclan/psp-media-engine-cracking-the-unknown)](https://github.com/mcidclan/psp-media-engine-cracking-the-unknown)**

Research by `mcidclan` investigating the internal workings of the Media Engine.

The project explores:

- VME architecture and operations.
- Specialised move-to and move-from instructions.
- VME configuration bitstreams and contexts.
- Processing elements and datapaths.
- Local DMA controllers.
- VLD hardware.
- H.264 decoding hardware.

The documentation is based partly on hardware experimentation and is an evolving investigation rather than an official hardware specification.

---

## 3. Virtual Mobile Engine (VME / VME2)

One of the most interesting discoveries within the Media Engine is the Virtual Mobile Engine.

The VME appears to implement a Coarse-Grained Reconfigurable Array (CGRA), a specialised processing architecture that can be configured to perform different data-processing operations.

Unlike a conventional CPU, it is not designed to execute arbitrary general-purpose programs.

### Architecture

Research describes four main Processing Elements:

- PE0
- PE1
- PE2
- PE3

These processing elements can perform operations involving:

- Arithmetic.
- Multiplication and accumulation.
- Bitwise logic.
- Shifts.
- Conditional operations.
- Data routing between buffers.

The VME also uses configurable datapaths, internal buffers and synchronisation mechanisms.

Its internal data representation and buffer organisation differ from conventional CPU memory.

### Further documentation

[[The VME Bitstream and Datapath](https://github.com/mcidclan/psp-media-engine-cracking-the-unknown/blob/main/the-psp-virtual-mobile-engine/the-vme-bitstream-and-datapath.md)](https://github.com/mcidclan/psp-media-engine-cracking-the-unknown/blob/main/the-psp-virtual-mobile-engine/the-vme-bitstream-and-datapath.md)

This document investigates the VME's processing elements, functional units, opcodes, buffer routing and configuration.

---

## 4. Media Engine research and development projects

The researcher `mcidclan` has published several interconnected repositories exploring different parts of the Media Engine.

### 4.1 PSP Media Engine Reload

[[GitHub repository](https://github.com/mcidclan/psp-media-engine-reload)](https://github.com/mcidclan/psp-media-engine-reload)

Technical documentation and experimental code covering:

- Media Engine memory mapping.
- EDRAM and internal buffers.
- Primary DMA controllers.
- VLD hardware.
- VME datapath.
- DMACplus.
- Colour Space Conversion (CSC).
- Synchronisation and interrupts.

This project provides useful background for understanding how the Media Engine interacts with memory and other hardware components.

### 4.2 PSP Media Engine Custom Core

[[GitHub repository](https://github.com/mcidclan/psp-media-engine-custom-core)](https://github.com/mcidclan/psp-media-engine-custom-core)

A library intended to make native Media Engine functionality accessible to homebrew developers.

It includes:

- Media Engine Core Mapper.
- Media Engine custom library (meLib).
- VME custom library (vmeLib).
- DMACplus support.
- Exception and interrupt handling.
- Device-specific function mapping.

It provides an implementation layer between hardware research and actual homebrew development.

### 4.3 PSP Virtual Mobile Engine Extension

[[GitHub repository](https://github.com/mcidclan/psp-virtual-mobile-engine-ext)](https://github.com/mcidclan/psp-virtual-mobile-engine-ext)

Contains practical VME programming examples.

Examples include:

- FFT processing.
- 3×3 and 4×4 matrix multiplication.
- Texture processing.
- Saturation and clamping.
- Buffer operations.
- Fixed-point calculations.

This repository is particularly useful because it demonstrates how the VME can be used for actual computational workloads.

### 4.4 PSP Media Engine MIST

[[GitHub repository](https://github.com/mcidclan/psp-media-engine-mist)](https://github.com/mcidclan/psp-media-engine-mist)

MIST stands for Media Engine Injected Syscall using Transfer.

It provides a method for executing custom tasks on the Media Engine while preserving normal system calls dispatched by the System Controller.

It supports parallel execution, synchronisation and compatibility with normal system operation.

### 4.5 PSP Media Engine Safe Task

[[GitHub repository](https://github.com/mcidclan/psp-media-engine-safe-task)](https://github.com/mcidclan/psp-media-engine-safe-task)

An earlier project exploring safe execution of custom Media Engine tasks.

It documents several approaches, including Classic, Mini and MIST.

**Note:** This repository is no longer maintained. Its successor is PSP Media Engine MIST.

---

## 5. Additional VME development toolkit

### VME2 Next Level — Th6uD1nk

[[GitHub repository](https://github.com/Th6uD1nk/vme2-next-level)](https://github.com/Th6uD1nk/vme2-next-level)

An independent development toolkit for experimenting with the PSP's VME2.

It provides three main tools:

**vmeg — Transpiler**

A graph-like language embedded in C/C++ for describing VME kernels. It translates these descriptions into C/C++ code using the VME library.

**vmee — Emulator and debugger**

Allows kernels to be executed against a software model of the VME, with access to buffer contents for debugging.

**vmeh — Hardware testing**

Generates code to execute kernels on an actual PSP and dump their buffer contents.

The outputs from the emulator and physical hardware can then be compared.

This provides an interesting development workflow: write a kernel, test it in an emulator, execute it on a real PSP and compare the results.

---

## 6. Why this research matters

Understanding these components opens possibilities beyond conventional PSP homebrew development.

Potential applications include:

- Image processing and colour conversion.
- Matrix multiplication.
- Audio signal processing.
- Video processing.
- Parallel computational workloads.
- Hardware-assisted rendering operations.

The VME should be treated as a specialised accelerator rather than a replacement for the Allegrex.

Likewise, the Media Engine's dedicated video hardware should be investigated separately from the VME. Discovering the VME's capabilities does not automatically mean that hardware H.264 decoding is accessible through the same interface.

---

## 7. Relevance to PSP-ICE

PSP-ICE aims to explore the PSP as a connected infotainment platform.

Understanding the internal processing architecture may help identify opportunities to improve performance and use hardware that is otherwise rarely explored in homebrew applications.

Potential areas of investigation:

| Component | Potential application |
|---|---|
| Allegrex | Main application, networking and interface |
| VFPU | Vector calculations and graphics operations |
| Media Engine | Parallel processing |
| VME2 | Image processing and specialised calculations |
| VLD / AVC | Investigation of hardware video decoding |
| DMA | Efficient data transfers |

These are research opportunities, not implemented PSP-ICE features.

The immediate priority is to establish a reliable Allegrex-based application before attempting to integrate specialised hardware acceleration.

---

## 8. References

- [[mcidclan — GitHub profile](https://github.com/mcidclan)](https://github.com/mcidclan)
- [[PSP Media Engine — Cracking the Unknown](https://github.com/mcidclan/psp-media-engine-cracking-the-unknown)](https://github.com/mcidclan/psp-media-engine-cracking-the-unknown)
- [[PSP Media Engine Reload](https://github.com/mcidclan/psp-media-engine-reload)](https://github.com/mcidclan/psp-media-engine-reload)
- [[PSP Media Engine Custom Core](https://github.com/mcidclan/psp-media-engine-custom-core)](https://github.com/mcidclan/psp-media-engine-custom-core)
- [[PSP Virtual Mobile Engine Extension](https://github.com/mcidclan/psp-virtual-mobile-engine-ext)](https://github.com/mcidclan/psp-virtual-mobile-engine-ext)
- [[PSP Media Engine MIST](https://github.com/mcidclan/psp-media-engine-mist)](https://github.com/mcidclan/psp-media-engine-mist)
- [[VME2 Next Level — Th6uD1nk](https://github.com/Th6uD1nk/vme2-next-level)](https://github.com/Th6uD1nk/vme2-next-level)
- [[PSP VFPU Documentation](https://github.com/pspdev/vfpu-docs)](https://github.com/pspdev/vfpu-docs)
- [[Yet Another PSP Documentation](https://hitmen.c02.at/files/yapspd/psp_doc/)](https://hitmen.c02.at/files/yapspd/psp_doc/)

*This page is intended as a curated collection of community research and technical references. Findings should be interpreted according to their experimental status and the hardware on which they were tested.*