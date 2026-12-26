# ATmega328P Post-Silicon Validation, 2D Shmoo & Linux 6.x Kernel HIL Stack

Pure CLI, zero-IDE (`0% Arduino.h`) post-silicon bring-up, electrical/timing characterization, hardware fault-injection, Linux 6.x `serdev` kernel driver, and native C++17/20 System-Level Test (SLT) framework executed on live **Arduino Uno Rev3 (`ATmega328P + ATmega16U2`, USB `2341:0043`)** silicon.

- **Full Technical Whitepaper & Interview Defense Playbook (PDF)**: [docs/ATmega328P_Post_Silicon_Validation_Report.pdf](docs/ATmega328P_Post_Silicon_Validation_Report.pdf)
- **Live Silicon Evidence & Traces**: [`evidence/`](evidence/)
- **Offline Zero-Dependency Verifier**: `python -B verify.py` & `python -m pytest -v`

---

## 1. Six-Layer Silicon Validation Architecture

| Layer | Path | Toolchain & Implementation |
| --- | --- | --- |
| **L1. Bare-Metal Silicon Firmware** | [`firmware/`](firmware/) | Pure C11 + AVR Assembly (`avr-gcc -Os -Wall -Wextra -Werror`), 76 direct DS40002061B MMIO macros (`_Static_assert` verified), custom GNU LD linker script ([`atmega328p_psv.ld`](firmware/linker/atmega328p_psv.ld)), `.init0` 2-cycle `WDTCSR` timed disarm, fixed `0x800100 .noinit_blackbox` |
| **L2. Native C++17/20 HIL/SLT Runner** | [`host_cpp_slt/uno_slt_engine.cpp`](host_cpp_slt/uno_slt_engine.cpp) | Native Win32/POSIX serial RAII (`g++ -O3 -Wall -Wextra -Werror`), microsecond round-trip latency ECDF (`P50`, `P95`, `P99`, `P99.9`), 1,000-transaction deterministic mixed regression |
| **L3. GDB-RSP & OpenOCD Debug Audit** | [`debug_openocd_gdb/`](debug_openocd_gdb/) | GNU GDB Remote Serial Protocol (`$g`, `$m`, `$M`) Harvard memory/MMIO live target server, `xPack OpenOCD 0.12.0` IEEE 1149.1 16-state TAP FSM audit, `avr-addr2line` post-mortem crash symbolication |
| **L4. Linux 6.x Kernel Driver Stack** | [`linux_kernel/`](linux_kernel/) | [`uno_psv_kmod.c`](linux_kernel/drivers/misc/uno_psv_kmod.c) (`serdev_device_driver` + `/dev/uno_psv0` `miscdevice` + `sysfs` + 7 typed UAPI `ioctl`s), Device Tree Overlay, `tinyconfig` kernel builder, and host GCC `kshim` unit/fuzz + live hardware harness |
| **L5. 10-Stage Characterization Suite** | [`validation/`](validation/) | Automated 10-stage silicon metrology (`run_silicon_campaign.py`), 300-DPI Matplotlib engineering figures (`generate_plots.py`), and headless Chromium PDF whitepaper generator (`generate_pdf_report.py`) |
| **L6. Deterministic Verification** | [`verify.py`](verify.py), [`tests/`](tests/) | Verifies 76 datasheet MMIO offsets, linker non-overlap, exhaustive 72 single-bit CRC-16 fault counterexamples, kernel `copy_to_user` padding safety, and recorded live hardware evidence |

```mermaid
flowchart LR
    subgraph Host["Host Validation & Linux Kernel Stack"]
        PY["Python 10-Stage Metrology & Shmoo"]
        CPP["Native C++17 SLT Engine (1,000 Tx)"]
        GDB["GNU GDB-RSP TCP Server & avr-addr2line"]
        KMOD["Linux 6.x uno_psv_kmod.c (serdev + /dev/uno_psv0 + sysfs)"]
    end
    subgraph PCB["Arduino Uno Rev3 PCB (USB 2341:0043)"]
        U16["ATmega16U2 USB-CDC Bridge"]
        AREF["100 nF External AREF Cap"]
        XTAL["16.000 MHz Ceramic Resonator"]
        subgraph DIE["ATmega328P Silicon Die (1E 95 0F)"]
            INIT[".init0 Reset Capture & 2-Cyc WDT Disarm"]
            BB["0x800100 .noinit CRC-16 Crash Blackbox"]
            BIST["4,096-Bit 6-Pass March C- & MUL Golden Sig"]
            ADC["10-Bit SAR ADC (14 pF C_S/H + 1.1V Bandgap + ADC8 Temp)"]
            WDT["On-Die 128 kHz WDT RC Osc & Dual-Stage Trap"]
            ICP["Timer1 16 MHz (62.5 ns) + ICP1 & 2-FF Sync"]
        end
    end
    PY & CPP & GDB & KMOD <-->|"CRC-16-CCITT Binary Frames (115,200 bps)"| U16
    U16 <-->|"USART0 (UBRR0 Margining)"| DIE
    AREF --- ADC
    XTAL --- ICP
```

---

## 2. Four Real Silicon, Board & Kernel Discoveries from Bring-Up

1. **Implicit `avr-gcc` Device-Spec `-Tdata 0x800100` Injection vs `.noinit` Post-Mortem Blackbox**:
   Auditing the initial ELF with `avr-readelf -S` revealed that `avr-gcc`'s internal `specs-atmega328p` passes `-Tdata 0x800100` to `avr-ld`, forcing `.bss` onto `0x800100` and causing `crt1`'s `__do_clear_bss` loop to silently zero custom `.noinit` sections placed at the start of SRAM. Overriding `-Wl,-Tdata,0x800120` alongside explicit section placement isolates `.noinit_blackbox` at `0x800100..0x800119` (`26 B`) while `.bss` starts cleanly at `0x800120`.
2. **Board-Level `100 nF AREF` Capacitor RC Discharge Anomaly ($\tau \approx 3.2\text{ ms}$)**:
   Switching `ADMUX` from `REFS=AVcc (5.006 V)` to `REFS=1.1V Internal` for `ADC8` silicon diode temperature readout initially yielded `110 LSB` after a `450 µs` wait instead of the expected `~355 LSB`. Circuit analysis identified the Uno R3 PCB's external `100 nF` `AREF` decoupling capacitor discharging from `5.006 V` to `1.100 V` through the `~32 kΩ` internal bandgap reference impedance ($\tau = 32\text{ k}\Omega \times 100\text{ nF} = 3.2\text{ ms}$). Extending reference settle delay to `24 ms` ($> 7\tau$) immediately restored true room-temperature junction readout (`360 LSB` = `386.7 mV`).
3. **Hardware Bootloader Lock-Bit (`LOCK = 0xCF`, `BLB1 = 0b00`) Flash Sense-Amp Isolation**:
   Reading `[0x0000..0x01FF]` via `LPM` matched the compiled ELF vector table byte-for-byte, whereas executing `LPM` from Application space across `0x7E00` (`BOOTSZ = 256 words`) returned the low byte of the `Z` pointer (`00 01 02...`), experimentally verifying ATmega328P `BLB1` hardware read-isolation protecting Optiboot.
4. **2-Byte Linux Kernel `ioctl` Struct-Padding Stack Out-of-Bounds / Infoleak Prevention**:
   Compiling `uno_psv_kmod.c` under `-O2 -Werror=array-bounds` caught a 2-byte stack out-of-bounds read between the 18-byte packed wire struct `psv_rsp_telemetry` and the 20-byte natural-aligned UAPI struct `uno_psv_ioc_telemetry` (2-byte padding prior to `__u32 uptime_ticks`). All UAPI responses now zero-initialize kernel buffers (`memset`) and assign fields explicitly prior to `copy_to_user`.

---

## 3. Empirical Characterization Figures (Live `COM4` Silicon)

| 2D SAR ADC Shmoo (`2,080` Live Conversions) | Bidirectional UART Baud-Skew Eye |
| --- | --- |
| ![2D SAR ADC Shmoo](docs/figures/fig01_adc_2d_shmoo.png) | ![UART Bathtub](docs/figures/fig02_uart_baud_bathtub.png) |

| Dual-Clock WDT RC & Allan Deviation | 62.5 ns 2-FF Sync & `ICP1` IRQ Immunity |
| --- | --- |
| ![Dual Clock Allan](docs/figures/fig03_dual_clock_wdt_allan.png) | ![ICP1 vs ISR Jitter](docs/figures/fig04_icp1_vs_isr_jitter.png) |

| 18-Pin Pad RC & Dynamic Rail Telemetry | Native C++ 1,000-Tx SLT Latency ECDF |
| --- | --- |
| ![Pin RC & Rail](docs/figures/fig05_pin_rc_and_rail_stress.png) | ![C++ SLT ECDF](docs/figures/fig06_cpp_slt_latency_cdf.png) |

---

## 4. CLI Build, Flash & Verification Commands

```bash
# 1. Zero-dependency offline architectural, CRC-16, linker, kernel-safety & evidence verification
python -B verify.py
python -m pytest -v

# 2. Build bare-metal AVR firmware, native C++17 SLT engine, and Linux kernel driver kshim harness
make firmware host_slt kshim

# 3. Flash to physical Arduino Uno Rev3 over CLI avrdude
make flash PORT=COM4

# 4. Run live GDB-RSP Harvard memory audit, Linux kernel driver live ioctl/sysfs test & 10-stage campaign
python debug_openocd_gdb/avr_gdb_rsp_bridge.py --run-live-audit --port COM4
./build/test_kmod_live_and_fuzz.exe --live-port COM4 --json evidence/linux_kmod_verification.json
python validation/run_silicon_campaign.py --port COM4
python validation/generate_plots.py
python validation/generate_pdf_report.py
```
