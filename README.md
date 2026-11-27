<p align="center">
  <img src="assets/logo.png" alt="漓光战队" width="260">
</p>

# 漓光战队-机器人控制系统开源

> **主控(STM32H723) + 从板(STM32F407) 双 MCU + miniPC** · 主从之间 485 一发一回（阀位图/测距/心跳，见 `Device/comMCU/cmd_485.md`） · 一套代码 `robot_def.h` 一行切板 · 配套 PC/Ubuntu/Android 调试助手

> **术语**：文档里的 **「上板」= 主控（MASTER）**、**「下位机 / 下板」= 从板（SLAVE）**。
> **RC 目前没有裁判系统**（`ROBOT_HAVE_REFEREE = 0`：USART1 不初始化、不调 `Referee_Task()`）。

本仓库是 **RoboCon（RC）** 分支的发布包，固件工程名 **`LGRobotSystem`**（跑在**主控 H723** 上）。
与 **RoboMaster（RM）** 分支同源（同一套分层、485 链路、调试助手），差异见 [§4 RC / RM 差异](#4-rc--rm-差异)。

```c
#define ROBOT_BOARD_SEL   ROBOT_BOARD_MASTER   // 主控(H723) ← 默认烧这块
#define ROBOT_BOARD_SEL   ROBOT_BOARD_SLAVE    // 从板(F407,另一套工程,见 §4)
```

| | MCU | 职责 | 挂的东西 |
|---|---|---|---|
| **主控** | STM32**H723** | 遥控接收、**miniPC 上位机**、**上层机构（升降 / 4×灵足、机械臂）**、**4×麦轮**控制、485 主站、调试转发 | 遥控接收机、miniPC(USB CDC)、灵足升抬电机、麦轮电机、板载 IMU |
| **从板** | STM32**F407** | **激光测距** + **继电器控空气阀**，只做这两件事；485 从机 | 激光测距模块、继电器/气阀组 |

```text
  miniPC(上位机) ──USB CDC──►┐
  遥控器(SBUS) ────────────►│
                            │  主控 H723(主)                         从板 F407(从)
                            │  ├ 遥控解析 / miniPC 协议              ├ 激光测距 N 路
                            │  ├ 上层机构: 升降 / 4×灵足抬升        ├ 继电器 → 空气阀 M 路
                            │  ├ 4×麦轮(底盘)                        ├ 阀状态回读
                            │  ├ 板载 IMU                            └ 485 从机(应答)
                            │  └ 调试分片转发
                            └──────── 485 4 Mbps · 500 Hz 一发一回 ────────►

  PC 调试助手 ◄── 主控 UART7 / USART10 (921600)   ← 从板的测距/阀状态由 485 上送、主控转出
  裁判系统:  RC 没有(ROBOT_HAVE_REFEREE = 0)
```


---

## 1. 目录

```text
RC/
├─ LGRobotSystem/      固件工程(从板 / 主控 同一份,robot_def.h 切换)
│  ├─ User/App/robot/robot_def.h   ← ★ 换车 / 换板 / 调参只改这里
│  ├─ User/algorithm/RobotSlutionCalculation/  底盘解算(独立模块)
│  └─ tools/                      串口抓数据 / 阶跃测试 / CubeMX 导出后处理
├─ 调试助手/            PC / Ubuntu / Android 调试工具(单源码)
├─ 文档/                标定与联调记录
└─ assets/logo.png
```

---

## 2. 快速开始

### 2.1 编译

需要 `arm-none-eabi-gcc` 和 **CMake ≥ 4.3**（STM32CubeCLT 1.21 / CLion 自带）。

```powershell
cd RC\LGRobotSystem
cmake -S . -B build -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 8
# 产物: build/LGRobotSystem.elf / .hex / .bin
```

**编哪块板**：`User/App/robot/robot_def.h` 改一行

```c
#define ROBOT_BOARD_SEL  ROBOT_BOARD_SLAVE    /* 从板(默认) */
#define ROBOT_BOARD_SEL  ROBOT_BOARD_MASTER   /* 主控 */
```

> ⚠️ **必须放在纯 ASCII 路径下构建**（如 `D:\opensource\`）。路径带中文时 `mingw32-make` 会报
> `No rule to make target '.../Core/Src/adc.c'`（make 的非 ASCII 路径限制）；换 `-G Ninja` 会直接卡住。

### 2.2 烧录

```powershell
openocd -f daplink.cfg -c "program build/LGRobotSystem.elf verify reset exit"
```

`daplink.cfg` = CMSIS-DAP（推荐）；`stlink.cfg` = ST-LINK 的 `dapdirect` 模式。
**别用** `interface/stlink-v2.cfg` + `hla_swd`（hla 不支持 STM32H7，会卡在 `clock speed`）。

### 2.3 调试助手

```powershell
python RC\调试助手\调试助手.py        # 需要 pyserial
```

用法见 [调试助手/README.md](调试助手/README.md)：`0x5A` 遥测解析、VOFA 风格波形、`0x5C` 在线调参、CSV/HEX 导出。
仓库只放源码，`调试助手.exe` 按 `windows/build.ps1` 自行打包。

---

## 3. ★ 本机配置总表（`User/App/robot/robot_def.h`）

换车 / 换板 / 调参都只改这一段；各模块用**自己的老名字**引用这些值。

| 段 | 宏 | 说明 |
|---|---|---|
| 板卡 | `ROBOT_BOARD_SEL` | 一行切**从板 / 主控**（`ROBOT_BOARD_SLAVE` / `ROBOT_BOARD_MASTER`）|
| 底盘几何 | `CFG_CHASSIS_HALF_A/_B/_OMNI/_WHEEL_R/_HALF_DIAG` | 轴距 / 轮距 / 被动轮半距 / 轮半径 / 对角半径（改 A/B 要跟着改 DIAG）|
| 舵向标定 | `CFG_STICK_TO_BODY_YAW_DEG`、`CFG_GIMBAL_POS_SIGN`、`CFG_SEAT_TRIM_DEG_202/_204`、`CFG_6020_ZERO_ENC` | 摇杆 y+ 角度、云台同向符号、202/204 微调、6020 零点 |
| 速度功率 | `CFG_MAX_VX/_VY/_W`、`CFG_POWER_LIMIT` | m/s、rad/s、W |
| 末端机构 | `HIGHRISE_MECH` | **RC 用 `HIGHRISE_MECH_LIFT`（升降）**，RM 用 `HIGHRISE_MECH_SHOOT`（发射）|

---

## 4. RC / RM 差异

| 项 | **RC 分支（本仓库）** | RM 分支（`TSRobotSystem` 仓库） |
|---|---|---|
| 固件工程名 | **`LGRobotSystem`**（主控 H723）| `TSRobotSystem`（下位机 H723）|
| 末端机构 | **升降/抬升**：`HIGHRISE_MECH = HIGHRISE_MECH_LIFT`（`HIGHRISE_LIFT_KP/KD/MIN/MAX/RATE`）| 发射：摩擦轮 0x207/0x208 + 拨弹盘 0x206 |
| 裁判系统 | **没有**（`ROBOT_HAVE_REFEREE = 0`：USART1 不初始化、不调 `Referee_Task()`）| 接在主控，功率上限经 485 `Reserved` 下发 |
| **云台任务** | **没有**（`App/gimbal/` 已删除）| 有（yaw/pitch 关节角 + 重力前馈）|
| 上层机构 | `highRise` 驱动升降/机械臂，解算在 `algorithm/RobotSlutionCalculation` | `highRise` 驱动摩擦轮+拨弹 |
| 其余（底盘/云台/485/调试协议/RTOS） | 完全相同 | 完全相同 |

> 末端机构是**唯一**的 app 层差异点：`robot_def.h` 里 `HIGHRISE_MECH` 一个宏切换两套分支，
> `highRise_task.cpp` 里分别实现（`#if (HIGHRISE_MECH == HIGHRISE_MECH_SHOOT)` / `_LIFT`）。
> 其余 9 个任务、`msg_center`、485 帧格式、`0x5A` 遥测全部一致 —— 两个仓库的代码可以互相 patch。

---

## 5. 代码结构与本机配置

```text
User/
├─ App/        robot(决策/模式/门控) chassis(D2Q2 解算) cmd(遥控+485) motor_task
│              debug(遥测/调参) imu error_task(日志) msg_center(话题) highRise(上层机构)
├─ Algorithm/  chassis_control(舵轮解算) RobotSlutionCalculation PID Kalman math_support crc
├─ Bsp/        fdcan uart spi ospi adc pwm rc power dwt timestamp flash fault
└─ Device/     motor(DJ/DM/LZ/YS + MIT) bmi088 remote minipc comMCU(485) log ws2812 buzzer
```

分层铁律：`Bsp` 只包 HAL（不许出现"底盘/云台"业务词）；`Device` 只管协议/寄存器；
**算法只在 `User/algorithm/`**（App 里不许写公式）；App 只负责"取参数 → 调算法 → 写电机目标/发话题"。

### 运行时：FreeRTOS V10.6.2 + CMSIS-RTOS2

8 个周期任务（`motor`/`imu` 1 kHz；`robot`/`cmd`/`chassis`/`highRise` 500 Hz；`error`/`debug` 100 Hz），
全部 `osDelayUntil` **绝对时刻**调度；任务栈从 32 KB `heap_4` 里分；任务间用 `msg_center`
静态环形 + `__disable_irq()` 临界区（不用 queue/mutex）。

**注意事项**：

1. `osThreadNew` 失败是**静默**的（堆不够只返回 `NULL`）—— 每次都判空，失败计入 `g_thread_create_failed`
2. 栈单位是**字节**（`attr.stack_size = 2048` = 2 KB）
3. 建任务不能在 `Robot_Init()` 里 —— 要在 `OSTaskInit()`（`MX_FREERTOS_Init` 调）
4. ISR 里不调 FreeRTOS API（含 `*FromISR`）
5. 1 kHz 任务里不许 `HAL_Delay` / 忙等 / 阻塞发串口
6. 看 `*_overrun`（某拍没算完）与 `hwm_*`（栈水位，单位 4 B，**< 32 word 就该加栈**）
7. 默认钩子是 `for(;;)` —— 本工程在 `Core/Src/freertos.c` 实现了栈溢出 / 堆失败钩子并打标记

完整说明见 [User/RTOS说明.md](LGRobotSystem/User/RTOS说明.md)。

---

## 6. ❌ 红线速查

| 红线 | 一句话 | 在哪 |
|---|---|---|
| **算法不许挤进应用层** | App 里只许"取参数 → 调 `algorithm/` → 写目标/发话题" | [代码架构框架.md §5.3](LGRobotSystem/User/代码架构框架.md) |
| **分层只许单向下** | `App → Device → Bsp`；`algorithm` 谁也不许依赖 | [代码架构框架.md §10.1](LGRobotSystem/User/代码架构框架.md) |
| **任务间只走话题** | App 之间不许互相 include 对方 task 头调函数 | [代码架构框架.md §3](LGRobotSystem/User/代码架构框架.md) |
| **实时不许阻塞** | 周期任务里不许 `HAL_Delay`/忙等/`osDelay(1)` 当周期 | [RTOS说明.md §8](LGRobotSystem/User/RTOS说明.md) |
| **上层机构只在 highRise** | 升降/机械臂的**执行**在 `App/highRise/`，**解算**在 `algorithm/RobotSlutionCalculation/` | [highRise_task.md](LGRobotSystem/User/App/highRise/highRise_task.md) |
| **单位只有一处换算** | 关节侧 `rad`、轮侧 `rpm`；只在 `motor_task` 换 | [代码风格与模板.md §5](LGRobotSystem/User/代码风格与模板.md) |
| **协议不许静默变** | 改帧/字段必须同时改文档；复用字段必须写注释 | [通信协议.md §4.5](LGRobotSystem/User/通信协议.md) |
| **配置只有一个地方** | 几何/标定/速度/末端机构都在 `robot_def.h` | [§3](#3-本机配置总表userapprobotrobot_defh) |

---

## 7. 文档索引

| 文档 | 内容 |
|---|---|
| [User/RTOS说明.md](LGRobotSystem/User/RTOS说明.md) | FreeRTOS V10.6.2 + CMSIS-RTOS2：内核配置、9 任务表、栈与堆、消息中枢、RTOS 红线 |
| [User/代码架构框架.md](LGRobotSystem/User/代码架构框架.md) | 分层、任务、数据流 + 算法/应用分界 + 禁止清单 |
| [User/通信协议.md](LGRobotSystem/User/通信协议.md) | `0x5A`/`0xA5`/`0x5C` 全部帧格式 + **RC 的 `0x0105`（阀状态+激光测距）** + 协议红线 |
| [User/Device/comMCU/cmd_485.md](LGRobotSystem/User/Device/comMCU/cmd_485.md) | **主控↔从板(F407)** 485 帧：RC 的阀位图/测距/心跳语义 |
| [User/写代码的思想.md](LGRobotSystem/User/写代码的思想.md) | 设计原则 + 我们不做的事 |
| [User/代码风格与模板.md](LGRobotSystem/User/代码风格与模板.md) | 命名/注释/单位 + 提交前自检 + 一律禁止 |
| [User/模板/README.md](LGRobotSystem/User/模板/README.md) | 复制即用的骨架 + 选模板别选错层 |
| [User/algorithm/RobotSlutionCalculation.md](LGRobotSystem/User/algorithm/RobotSlutionCalculation/RobotSlutionCalculation.md) | **机械臂/底盘解算（纯数学层）**：哪个公式该放这里 |
| [User/算法/chassis_control/舵轮_舵向定义.md](LGRobotSystem/User/algorithm/chassis_control/舵轮_舵向定义.md) | seat 定义、2π 归一、优劣弧、减速比 |
| [User/App/chassis/chassis_task.md](LGRobotSystem/User/App/chassis/chassis_task.md) | 底盘任务：解算、航向环、功率 |
| [User/App/highRise/highRise_task.md](LGRobotSystem/User/App/highRise/highRise_task.md) | **末端机构（RC 升降 / RM 发射）** |
| [User/Device/comMCU/cmd_485.md](LGRobotSystem/User/Device/comMCU/cmd_485.md) | 上下链路 500 Hz 一发一回 |
| [User/Device/motor/电机使用说明.md](LGRobotSystem/User/Device/motor/电机使用说明.md) | DJ/DM/LZ/YS 四品牌单位与命令位 |
| [文档/标定与联调记录.md](文档/标定与联调记录.md) | 6020 零点、toe-in、202/204 标定的实测数据 |
| [调试助手/README.md](调试助手/README.md) | 调试助手全功能说明 |

---

## 8. 许可

MIT，见 [LICENSE](LICENSE)。
