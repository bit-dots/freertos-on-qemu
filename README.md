# FreeRTOS on QEMU

<div align="center">

[![English](https://img.shields.io/badge/lang-English-blue)](README.md)
[![中文](https://img.shields.io/badge/lang-中文-red)](README_zh.md)

</div>

---

A FreeRTOS development environment built on QEMU emulation, targeting ARM Cortex-M3 (MPS2-AN385).
It provides a complete workflow from cross-compilation and building to running and GDB debugging — no real hardware required.

## Key Features

- **Layered architecture**: kernel → BSP → drivers → runtime adaptation, four layers with unidirectional dependencies; examples depend only on upper abstractions
- **newlib syscall retargeting**: `printf` outputs directly to UART; complete syscall stubs remove semihosting dependency and linker warnings
- **weak fallback design**: the runtime layer provides weak empty implementations for kernel callbacks such as `vApplicationIdleHook`, which examples override with strong definitions as needed
- **One-click build / run / debug**: CMakePresets + VS Code Tasks/Launch + QEMU GDB stub, a full hardware-free workflow
- **Template-based extension**: adding an example is a matter of copying a template and registering it; build, run, and debug hook up automatically

## Prerequisites

- ARM cross toolchain: `arm-none-eabi-gcc` (with `objcopy`, `size`)
- CMake ≥ 3.20
- Ninja
- QEMU: `qemu-system-arm` (with `mps2-an385` machine support)
- (Optional) VS Code + CMake Tools + Cortex-Debug extensions

## Getting the Project

```bash
# Clone locally (optionally: git clone <url> <dir> to pick a folder name)
git clone https://github.com/bit-dots/freertos-on-qemu.git
cd freertos-on-qemu
```

## Getting Started

### Command Line

```bash
# 1. Configure the project (once, or after a clean)
cmake --preset freertos-qemu

# 2. Build (builds all examples by default)
cmake --build build

# Build a single example: pass its directory via BUILD_LABS
cmake -B build -DBUILD_LABS=01-task-management/01-create
cmake --build build

# 3. Run (using the hello example)
qemu-system-arm -machine mps2-an385 -cpu cortex-m3 \
  -kernel build/labs/00-hello-freertos/hello_freertos.elf \
  -nographic
```

To exit QEMU in `-nographic` mode: press `Ctrl+A`, then `X`.

### VS Code

- **Build**: `Ctrl+Shift+B`
- **Run**: `Ctrl+Shift+P` → `Tasks: Run Task` → `run-qemu`, then pick the firmware from the dropdown
- **Debug**: select the target in the CMake Tools status bar → `F5` (single-stepping via the QEMU GDB stub)

## Directory Layout

| Directory | Responsibility |
|---|---|
| `FreeRTOS/` | FreeRTOS kernel source (Cortex-M3 port + heap_4) |
| `bsp/` | Board support package: MPS2-AN385 startup/linker script + CMSDK peripheral library |
| `drivers/` | Device drivers: UART driver + `printf` retargeting |
| `runtime/` | Runtime adaptation: newlib syscall stubs + FreeRTOS hooks (weak fallback) |
| `config/` | `FreeRTOSConfig.h` kernel configuration (shared across the project) |
| `cmake/` | ARM cross-compilation toolchain definition |
| `labs/` | Examples (organized by chapter; each example is a standalone firmware) |

## FreeRTOS Coverage

| FreeRTOS feature | Example directory |
|---|---|
| Task creation | `labs/00-hello-freertos`, `labs/01-task-management/01-create` |
| Task parameters | `labs/01-task-management/02-parameter` |
| Priority and preemption | `labs/01-task-management/03-priority` |
| Relative delay (`vTaskDelay`) | `labs/01-task-management/04-relative-delay` |
| Absolute delay (`vTaskDelayUntil`) | `labs/01-task-management/05-absolute-delay` |
| Blocking vs. non-blocking | `labs/01-task-management/06-blocking-nonblocking` |
| Idle task hook | `labs/01-task-management/07-idle-task-hook` |

## Adding an Example

1. Create a directory under `labs/<chapter>/<NN-topic>/` and write `main.c`
2. Copy an existing example's `CMakeLists.txt` and adjust the target name and source list
3. Add `add_subdirectory(...)` under the `BUILD_LABS` branch in the root `CMakeLists.txt`
4. Register the firmware path in the `runTarget` options of `.vscode/tasks.json`
5. Reconfigure and rebuild — run and debug are wired up automatically