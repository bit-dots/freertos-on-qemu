# FreeRTOS on QEMU

<div align="center">

[![English](https://img.shields.io/badge/lang-English-blue)](README.md)
[![中文](https://img.shields.io/badge/lang-中文-red)](README_zh.md)

</div>

---

一套基于 QEMU 仿真的 FreeRTOS 开发环境，目标平台为 ARM Cortex-M3（MPS2-AN385）。
提供从交叉编译、构建、运行到 GDB 调试的完整工作流，无需真实硬件即可构建、运行和调试 FreeRTOS。

## 工程特性

- **分层架构**：内核 → 板级支持 → 驱动 → 运行时适配 四层解耦、单向依赖，示例只依赖上层抽象
- **newlib 系统调用重定向**：`printf` 直接输出到 UART，完整 syscall 桩消除半主机依赖与链接告警
- **weak 兜底设计**：runtime 层为 `vApplicationIdleHook` 等内核回调提供 weak 空实现，示例按需强定义覆盖
- **一键构建 / 运行 / 调试**：CMakePresets + VS Code Tasks/Launch + QEMU GDB stub，免硬件全流程
- **模板化扩展**：新增示例只需复制模板并登记，构建、运行、调试自动接入

## 环境要求

- ARM 交叉工具链：`arm-none-eabi-gcc`（含 `objcopy`、`size`）
- CMake ≥ 3.20
- Ninja
- QEMU：`qemu-system-arm`（支持 `mps2-an385` 机型）
- （可选）VS Code + CMake Tools + Cortex-Debug 插件

## 获取项目

```bash
# 克隆到本地（可用 git clone <url> <dir> 自定义目录名）
git clone https://github.com/bit-dots/freertos-on-qemu.git
cd freertos-on-qemu
```

## 快速开始

### 命令行

```bash
# 1. 配置工程（首次或清理后执行一次）
cmake --preset freertos-qemu

# 2. 构建（默认构建全部示例）
cmake --build build

# 只构建单个示例：通过 BUILD_LABS 指定示例目录
cmake -B build -DBUILD_LABS=01-task-management/01-create
cmake --build build

# 3. 运行（以 hello 示例为例）
qemu-system-arm -machine mps2-an385 -cpu cortex-m3 \
  -kernel build/labs/00-hello-freertos/hello_freertos.elf \
  -nographic
```

在 `-nographic` 模式下退出 QEMU：`Ctrl+A` 然后 `X`。

### VS Code

- **构建**：`Ctrl+Shift+B`
- **运行**：`Ctrl+Shift+P` → `Tasks: Run Task` → `run-qemu`，下拉选择要运行的固件
- **调试**：底部状态栏 CMake Tools 选择要调试的 target → `F5`（经 QEMU GDB stub 单步调试）

## 目录结构

| 目录 | 职责 |
|---|---|
| `FreeRTOS/` | FreeRTOS 内核源码（Cortex-M3 port + heap_4） |
| `bsp/` | 板级支持包：MPS2-AN385 启动/链接脚本 + CMSDK 外设库 |
| `drivers/` | 设备驱动层：UART 驱动 + `printf` 重定向 |
| `runtime/` | 运行时适配层：newlib syscall 桩 + FreeRTOS hooks（weak 兜底） |
| `config/` | `FreeRTOSConfig.h` 内核配置（全工程共享） |
| `cmake/` | ARM 交叉编译工具链定义 |
| `labs/` | 示例程序（按章节组织，每个示例是独立可执行固件） |

## FreeRTOS 特性覆盖

| FreeRTOS 特性 | 示例目录 |
|---|---|
| 任务创建 | `labs/00-hello-freertos`、`labs/01-task-management/01-create` |
| 任务参数传递 | `labs/01-task-management/02-parameter` |
| 优先级与抢占 | `labs/01-task-management/03-priority` |
| 相对延时（`vTaskDelay`） | `labs/01-task-management/04-relative-delay` |
| 绝对延时（`vTaskDelayUntil`） | `labs/01-task-management/05-absolute-delay` |
| 阻塞与非阻塞 | `labs/01-task-management/06-blocking-nonblocking` |
| 空闲任务钩子 | `labs/01-task-management/07-idle-task-hook` |

## 如何新增示例

1. 在 `labs/<章节>/<NN-topic>/` 下新建目录，编写 `main.c`
2. 复制任一示例的 `CMakeLists.txt`，修改 target 名与源文件列表
3. 在根 `CMakeLists.txt` 的 `BUILD_LABS` 分支里添加 `add_subdirectory(...)`
4. 在 `.vscode/tasks.json` 的 `runTarget` 选项中登记固件路径
5. 重新配置并构建，运行与调试即自动接入