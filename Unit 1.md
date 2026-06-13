# What is Zephyr and Preparing Environment 

##  Who is this for ?
- Basic C/C++ Programming knowledge
- Embedded systems concept (MCU,Memory,Peripherals)
- command line/terminal
- Basic knowledge of CMake And GIT

## Course Schedule

| Lecture  | English                        |
| -------- | ------------------------------ |
| L01      | What is Zephyr                 |
| L02      | West & topologies              |
| L03      | App configuration: Kconfig     |
| L04      | App configuration: Device tree |
| Gap week |                                |
| L05      | Zephyr custom board            |
| L06      | Driver development             |
| L07      | Shell integration              |
| L08      | Unit testing                   |
## Home Works 

- Fork The Provided Course repository
- share your fork
- after completing each lectures tasks - push a tag

## What Is Zephyr ?

- **RTOS for embedded systems**, hosted by the Linux Foundation
    
- Supports **multiple CPU architectures** (ARM, RISC-V, x86, ARC, Xtensa...)
    
- **Modular configuration** using Kconfig and Devicetree
    
- Built-in **driver model** with extensive hardware abstraction
    
- Backed by an **active open-source community**


##  Zephyr vs FreeRTOS

### Philosophy

|            | FreeRTOS                          | Zephyr                         |
| ---------- | --------------------------------- | ------------------------------ |
| Model      | Lightweight kernel                | Full-featured RTOS framework   |
| Philosophy | Minimal core, add libs externally | Everything integrated, modular |
| Governance | AWS-led                           | Linux Foundation               |
| Licensing  | MIT                               | Apache 2.0                     |
### Workflow and Tooling

| Area               | FreeRTOS               | Zephyr                                   |
| ------------------ | ---------------------- | ---------------------------------------- |
| Build system       | Manual                 | Unified via `west`                       |
| Configuration      | Manual                 | Kconfig + Devicetree                     |
| BSP support        | Manual per vendor      | Unified + community maintained           |
| Getting started    | Very fast              | Steeper learning curve                   |
| Debug and analysis | Vendor-specific or DIY | Built-in: `ram_report`, `menuconfig` ... |

### Runtime Comparison 
![Zephyr vs FreeRTOS Mutex and Message Queue Performance](./imgs/Pasted%20image%2020260613133252.png)

**Zephyr (red)** is faster at:

- **Mutex Block**: 950 vs 1950 cycles (~2x faster)
    
- **Message Queue Block**: 720 vs 1650 cycles (~2.3x faster)
    
- **Message Queue Unblock**: 920 vs 1050 cycles
    

**FreeRTOS (dark blue)** is faster at:

- **Context Switch**: 250 vs 550 cycles (~2x faster)
    
- **Interrupt Latency**: 100 vs 150 cycles
    
- **Mutex Unblock**: 1200 vs 1300 cycles (slight edge)

![Runtime Comparison Benchmark](./imgs/Pasted%20image%2020260613133614.png)

**Key Takeaways:**

- **Lower % = Faster** (less execution time than Zephyr 4.1 baseline)
    
- **FreeRTOS** dominates in speed for: Memory Allocation (29%), Message Processing (49%), Preemptive Scheduling (51%)
    
- **Eclipse ThreadX** is faster for: Synchronization (83%), Preemptive Scheduling (83%)
    
- **Zephyr 4.1 (MULTIQ)** only improves Preemptive Scheduling (92%) but worsens Cooperative Scheduling (138%)
    
- **Zephyr 4.1** baseline wins only in Cooperative Scheduling vs competitors


## What's inside Zephyr

- **Drivers** For SPI ,I2C,UART,PWM,ADC,etc
-  **Drivers** For displays ,sensors and others
-  **USB** device & host stack
### 3rd party Integration

- **Lvgl** -UI/graphics library
- **Protobuf**  -serilization
- **Filesystems** (LittleFS ,FAT,NVS)

###  Subsystems and Tooling

 **Logging** System diagnostics
 **OTA** Update module (MCUboot)
 **Testing** debugging and analysis tools 


## zephyr architecture

![Zephyr Architecture Overview](./imgs/Pasted%20image%2020260613134551.png)


## Environment Setup (Ubuntu)

> This guide covers Ubuntu 24.04 LTS and later.

### 1. Update System

```bash
sudo apt update
sudo apt upgrade
```

### 2. Install Dependencies

Minimum required versions:

| Tool | Min. Version |
|---|---|
| CMake | 3.20.5 |
| Python | 3.12 |
| Devicetree compiler | 1.4.6 |

Install required packages:

```bash
sudo apt install --no-install-recommends git cmake ninja-build gperf \\
  ccache dfu-util device-tree-compiler wget python3-dev python3-venv python3-tk \\
  xz-utils file make gcc gcc-multilib g++-multilib libsdl2-dev libmagic1
```

> **Note:** On AArch64 (ARM64) systems, omit `gcc-multilib` and `g++-multilib` as they are unavailable.

Verify versions:

```bash
cmake --version
python3 --version
dtc --version
```

### 3. Get Zephyr and Install Python Dependencies

Create a new virtual environment:

```bash
python3 -m venv ~/zephyrproject/.venv
source ~/zephyrproject/.venv/bin/activate
```

> **Remember:** Activate the virtual environment every time you start working.

Install `west`:

```bash
pip install west
```

Get the Zephyr source code:

```bash
west init ~/zephyrproject
cd ~/zephyrproject
west update
```

Export Zephyr CMake package:

```bash
west zephyr-export
```

Install Python dependencies:

```bash
west packages pip --install
```

> **Note:** This could downgrade or upgrade `west` itself.

### 4. Fix Common Build Errors

If you encounter the error:
```
Exception: pkg-config package 'libusb-1.0 >= 1.0.9' not found
```

Install the missing system library:

```bash
sudo apt install -y libusb-1.0-0-dev pkg-config
```

Then retry:

```bash
west packages pip --install
```

### 5. Install the Zephyr SDK

The Zephyr SDK contains toolchains for all supported architectures.

```bash
cd ~/zephyrproject/zephyr
west sdk install
```

> **Tip:** Use `west sdk install --help` to specify installation destination and target architectures.

### 6. Build the Blinky Sample

```bash
cd ~/zephyrproject/zephyr
west build -p always -b <your-board-name> samples/basic/blinky
```

> **Tip:** Use `west boards` to list all supported boards.

### 7. Flash the Sample

Connect your board via USB, then:

```bash
west flash
```

> **Note:** Check your board's page in [Supported Boards](https://docs.zephyrproject.org/latest/boards/index.html) for specific instructions.

---

## Additional Resources

- [Zephyr Documentation](https://docs.zephyrproject.org/)
- [Zephyr GitHub](https://github.com/zephyrproject-rtos/zephyr)
- [West Documentation](https://docs.zephyrproject.org/latest/develop/west/index.html)
