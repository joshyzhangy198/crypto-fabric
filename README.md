# crypto-fabric

A hardware security and graphics abstraction layer integrating TPM operations with GPU and memory fabric controls.

## Overview

`crypto-fabric` is a low-level abstraction layer designed to manage the secure interaction between Trusted Platform Module (TPM) operations, hardware security primitives, and high-performance computing units (GPU and Memory Fabric). This repository provides the core logic for managing secure compute contexts, hardware device control, and memory management within a unified fabric environment.

## Features

*   **TPM Integration:** Provides mechanisms for managing TPM operations, including key management and parametric encoding/decoding.
*   **GPU/Memory Fabric Control:** Abstracts the control plane for GPU architectures and the memory fabric, enabling fine-grained control over hardware resource allocation.
*   **Hardware Abstraction:** Implements drivers and functional modules for various hardware components, including SPDM, NV/NVIDIA, and control mechanisms.
*   **Context Management:** Manages complex compute and video capture contexts.
*   **Secure Computation Support:** Includes components for custom multi-precision arithmetic and secure measurement (DP-CRC).

## Setup and Build

This repository contains low-level C and configuration files, indicating it is designed to be compiled as part of a larger system (likely firmware, an OS module, or a bare-metal context).

### Dependencies

The build process requires a suitable compiler environment (e.g., GCC) and understanding of the underlying hardware architecture definitions (implied by files like `src/spdm_nuvoton.c` and `src/gpu_architecture.c`).

### Build Instructions

1.  **Compilation:** Compile the source files using the appropriate compiler targeting the defined hardware architecture.
2.  **Configuration:** Utilize the included YAML configuration files (`schema.yaml`, `doorkeeper_config.yaml`, `doctrine_routes.yaml`) to initialize and configure the runtime environment.
3.  **Linking:** Link the compiled modules with the necessary hardware access libraries for deployment in the target system.

## Project Structure

The repository is structured around configuration files and source files related to system definitions, hardware access, security mechanisms, and core computational functions.

**Configuration Files:**
*   `schema.yaml`
*   `doorkeeper_config.yaml`
*   `doctrine_routes.yaml`

**Source Files (Logic and Drivers):**
*   `src/` directory contains all implementation details for hardware interaction, GPU functions, memory management, TPM interfacing, video capture, and internal security routines.