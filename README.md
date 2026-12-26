# ATmega328P Full-Die (16/16 Block) Post-Silicon Validation, 2D Shmoo, Digital Twin & Linux 6.x Kernel HIL Stack

Pure CLI, zero-IDE (`0% Arduino.h`) post-silicon bring-up, 100% full-die hardware block characterization (`16/16` physical blocks on the ATmega328P silicon die), pre-silicon behavioral Digital Twin parameter extraction, hardware fault-injection, Linux 6.x `serdev` kernel driver, and native C++17/20 System-Level Test (SLT) framework executed on live **Arduino Uno Rev3 (`ATmega328P + ATmega16U2`, USB `2341:0043`, Die Lot `W78392`)** silicon.

- **14-Page Technical Whitepaper & Interview Defense Playbook (PDF)**: [docs/ATmega328P_Post_Silicon_Validation_Report.pdf](docs/ATmega328P_Post_Silicon_Validation_Report.pdf)
- **Live Silicon Evidence, CSV Matrices & Digital Twin Correlation**: [`evidence/`](evidence/)
- **Offline Zero-Dependency Verifier & Regression Suite**: `python -B verify.py` & `python -m pytest -v` (`9/9` passed)

---

## 1. Seven-Layer Full-Die Silicon Validation Architecture

| Layer | Path | Toolchain & Implementation |
| --- | --- | --- |
| **L1. Bare-Metal Full-Die Firmware** | [`firmware/`](firmware/) | Pure C11 + AVR Assembly (`avr-gcc -Os -Wall -Wextra -Werror`, `11,558 B` Flash), **91 direct DS40002061B MMIO macros** (`_Static_assert` verified), custom GNU LD linker script ([`atmega328p_psv.ld`](firmware/linker/atmega328p_psv.ld)), `.init0` 2-cycle `WDTCSR` timed disarm, fixed `0x800100 .noinit_blackbox` |
| **L2. Native C++17/20 HIL/SLT Runner** | [`host_cpp_slt/uno_slt_engine.cpp`](host_cpp_slt/uno_slt_engine.cpp) | Native Win32/POSIX serial RAII (`g++ -O3 -static -Wall -Wextra -Werror`), microsecond round-trip latency ECDF (`P50 = 15.73 ms`, `P99 = 59.85 ms`), **1,000-transaction multi-block mixed regression (`100.00%` yield, 0 CRC/invariant errors)** |
| **L3. GDB-RSP & OpenOCD Debug Audit** | [`debug_openocd_gdb/`](debug_openocd_gdb/) | GNU GDB Remote Serial Protocol (`$g`, `$m`, `$M`) Harvard memory/MMIO live target server, `xPack OpenOCD 0.12.0` IEEE 1149.1 16-state TAP FSM audit, `avr-addr2line` post-mortem crash symbolication (`watchdog_blackbox.c:158`) |
| **L4. Linux 6.x Kernel Driver Stack** | [`linux_kernel/`](linux_kernel/) | [`uno_psv_kmod.c`](linux_kernel/drivers/misc/uno_psv_kmod.c) (`serdev_device_driver` + `/dev/uno_psv0` `miscdevice` + `sysfs` + **9 typed UAPI `ioctl`s** covering `BIST`, `TELEMETRY`, `ACOMP`, `SPI/I2C`, `PWM/ET-DSO`), Device Tree Overlay, `tinyconfig` kernel builder, and host GCC `kshim` 7-case fuzz + live `COM4` harness |
| **L5. 16-Stage Silicon Characterization** | [`validation/run_silicon_campaign.py`](validation/run_silicon_campaign.py) | Automated 16-stage live silicon metrology spanning all `16/16` hardware blocks on the ATmega328P die, 10 publication-grade 300-DPI figures (`generate_plots.py`), and headless Chromium 14-page PDF whitepaper (`generate_pdf_report.py`) |
| **L6. Pre-Silicon Behavioral Digital Twin** | [`validation/silicon_digital_twin.py`](validation/silicon_digital_twin.py) | Cycle-accurate & mixed-signal behavioral model extracting die-specific physical parameters ($R_{\text{BG,eff}} = 1339.9\text{ k}\Omega$, 3-oscillator triangulation, comparator overdrive dispersion, `CLKPR`/`SPI`/`ET-DSO` RTL residuals) |
| **L7. Deterministic Verification** | [`verify.py`](verify.py), [`tests/`](tests/) | Verifies 91 datasheet MMIO offsets, linker `.noinit`/`.bss` non-overlap, exhaustive 72 single-bit CRC-16 fault counterexamples, 9 Linux UAPI `ioctl`s & `copy_to_user` padding safety, and all 16 stages of recorded live hardware evidence |

```mermaid
flowchart LR
    subgraph Host["Host Validation, Digital Twin & Linux 6.x Kernel Stack"]
        PY["Python 16-Stage Metrology & Digital Twin"]
        CPP["Native C++17 SLT Engine (1,000 Tx, 100% Yield)"]
        GDB["GNU GDB-RSP TCP Server & avr-addr2line"]
        KMOD["Linux 6.x uno_psv_kmod.c (serdev + 9 UAPI ioctls + sysfs)"]
    end
    subgraph PCB["Arduino Uno Rev3 PCB (USB 2341:0043)"]
        U16["ATmega16U2 USB-CDC Bridge"]
        AREF["100 nF External AREF Cap"]
        XTAL["16.000 MHz Ceramic Resonator"]
        subgraph DIE["ATmega328P Full Silicon Die (16/16 Physical Blocks — Lot W78392)"]
            CORE["AVR Core + 8x8 MUL + .init0 + 0x800100 .noinit Blackbox"]
            MEM["32KB Flash (SPM/LPM/BLB1) + 2KB 6T SRAM BIST + 1KB Split-Pump EEPROM"]
            CLK["CLKPR DFS (/1../64) + Idle/Standby/Power-Down + 3 Oscillators (16M / 8.08M / 110.9k)"]
            ANALOG["10-Bit SAR ADC (14 pF C_S/H, ADC8 Temp) + ACME Crossbar + Analog Comparator"]
            TIMERS["Timer1 16MHz ICP1 + Timer2 PWM + gcd(37,2048)=1 ET-DSO + INT0 Edge Matrix"]
            BUS["USART0 (UBRR0 Eye) + Hardware SPI (8MHz + WCOL) + TWI/I2C (400kHz FSM)"]
        end
    end
    PY & CPP & GDB & KMOD <-->|"CRC-16-CCITT Binary Frames (115,200 bps)"| U16
    U16 <-->|"USART0"| DIE
    AREF --- ANALOG
    XTAL --- CLK
```

---

## 2. Complete 16/16 On-Die Silicon Block Coverage Summary

| Stage | On-Die Physical Silicon Block | Live Silicon Measurement (`COM4`, Die `W78392`) | Verdict |
| --- | --- | --- | --- |
| **01** | `SPMCSR` Fuse/Lock/Signature Row & `BLB1` Flash Firewall | `Sig = 0x1E950F`, `L/H/E/LOCK = 0xFF/0xDE/0xFD/0xCF`, `BLB1` clamps App `LPM @ 0x7E00` to `Z_low` | **PASS** |
| **02** | 6T SRAM 6-Pass Bit-Level March C- + `8x8 MUL` Datapath | `4,096` bits × 10 passes (`0` errors) + 1-bit fault injection caught `10/10` + `MUL` sig `0xDC087A7B` | **PASS** |
| **03** | 2-FF GPIO Synchronizer & `ICP1` Hardware Capture Unit | `62.5 ns` 2-FF delay (`PINB0: t+0=0 -> t+1=1`) + `ICR1` immune to `10.75 µs` IRQ contention tail jitter | **PASS** |
| **04** | 18-Pin Physical CMOS Pad Drivers & Pull-Up Network | All 18 pads (`PB0..5`, `PC0..5`, `PD2..7`) `0` stuck-at faults, `62.5 ns` (`1 cyc`) `V_IH` pull-up crossing | **PASS** |
| **05** | `16 MHz` Resonator vs `128 kHz` WDT RC + Allan Deviation | `f_WDT = 110,938.51 Hz` (`-13.33%` uncalibrated die offset), `21.7 ppm` Allan stability floor | **PASS** |
| **06** | 10-Bit SAR ADC 2D Overclocking × `14 pF C_S/H` Shmoo | `63` grid points (`2,080` conversions): accurate up to `1.0 MHz` (`5×` spec), SAR collapse at `4–8 MHz` | **PASS** |
| **07** | `USART0` ↔ `ATmega16U2` Bidirectional Baud-Skew Eye | `U2X0=1, UBRR0=16` (`0.00%` diff skew, `100%` yield) vs `U2X0=0, UBRR0=8` (`5.67%` diff skew, `FE0` cliff) | **PASS** |
| **08** | On-Die `1.1V` Bandgap Supply Rail & `ADC8` Temp Diode | Settled `24 ms` (> $7\tau$ of external `100 nF AREF`): `V_CC = 5,028 mV`, `ADC8 = 357.5 LSB` | **PASS** |
| **09** | Dual-Stage Watchdog (`ISR_NAKED` + Reset) & `.noinit` Dump | Physical silicon reset recovered `PC = 0x0C54` → `psv_fault_deadlock_target at watchdog_blackbox.c:158` | **PASS** |
| **10** | Native C++17 1,000-Tx Multi-Block High-Rate SLT Burn-In | `1,000 / 1,000` (`100.00%` yield), `0` CRC errors, `P50 = 15.73 ms`, `P99 = 59.85 ms` | **PASS** |
| **11** | `CLKPR` Clock Prescaler (`/1../64`) & 512-Switch Glitch Torture | 7 gears within `0.318%` of ideal $N_0/2^k$; `512` non-adjacent live clock switches with `0` ALU/SRAM errors | **PASS** |
| **12** | Sleep Controller (`Idle` vs `Standby` vs `Power-Down`) | `clk_I/O` active in `Idle` (`294,836 cyc`) vs `99.939%` gated in `Power-Down` (`180 cyc`), `0/64` SRAM canary errors | **PASS** |
| **13** | Split Floating-Gate EEPROM Pump & 3rd Osc (`8 MHz` NVM RC) | `Erase = 1.774 ms`, `Write = 1.774 ms`, un-erased `0xA5 & 0x5A -> 0x00`, NVM RC `8.083 MHz` (`OSCCAL ±24`: `26.29%`) | **PASS** |
| **14** | Internal Analog Comparator + `ACME` Mux Crossbar (`62.5 ns`) | Zero-wire `PC0..5` `0x3F/0x3F`; overdrive dispersion: `+3.9V` step `187.5 ns (3 cyc)` vs `-1.1V` step `312.5 ns (5 cyc)` | **PASS** |
| **15** | Hardware `SPI` (`8 MHz..125 kHz` + `WCOL`) & `TWI/I2C` (`400 kHz`) | All 7 SPI gears + mid-shift `SPSR.WCOL` fault caught; `100/400 kHz` I2C `0x08 -> 0x10 -> 0x20` + Stuck-SDA caught | **PASS** |
| **16** | Coherent `ET-DSO` (`gcd(37,2048)=1`) PWM, `INT0` & Pattern BIST | 5 Fast-PWM duty points reconstructed within `±0.195%`; `INT0` edge matrix `0x1F`; Checker/Walk/Disturb SRAM `0x0F` | **PASS** |

---

## 3. Five Real Silicon, Board & Kernel Discoveries from Bring-Up

1. **Order-Dependent `ADMUX` `clk_ADC` Synchronizer Latch Freeze onto Unbonded PDIP-28 `ADC6` Die Pad (Caught by Multi-Block SLT)**:
   Immediately after cold boot, scanning `PC0..PC5` through the shared SAR-ADC / Analog-Comparator crossbar (`ADEN=0, ACME=1`) passed `0x3F / 0x3F`. However, running `ACOMP_CROSS` *after* sampling the `1.1V` bandgap via the SAR ADC (`ADMUX = 0x4E, ADEN = 1`) caused `ACO` to stick HIGH across all 6 channels (`aco_5v_low_mask = 0x00`). Isolating state transitions across opcodes proved that once `ADEN=1` has executed a conversion, `ADMUX` is buffered by a `clk_ADC`-clocked synchronizer latch: clearing `ADEN=0` *before* writing `ADMUX` halts `clk_ADC` and freezes `MUX[2:0] = 3'b110` (`ADC6` — an unbonded floating pad inside the 28-pin PDIP package!) onto `AIN-`. Clocking each `ADMUX` update across $\ge 8$ `clk_ADC` edges at `ADEN=1` (`/4 = 4 MHz`) prior to clearing `ADEN=0` restored `100.00%` (`1,000/1,000`) order-independent SLT yield.
2. **Implicit `avr-gcc` Device-Spec `-Tdata 0x800100` Injection vs `.noinit` Post-Mortem Blackbox**:
   Auditing the ELF with `avr-readelf -S` revealed that `avr-gcc`'s `specs-atmega328p` passes `-Tdata 0x800100` to `avr-ld`, overlapping `.bss` onto `0x800100` and causing `crt1`'s `__do_clear_bss` loop to wipe custom `.noinit` sections. Passing `-Wl,-Tdata,0x800120` isolates `.noinit_blackbox` at `0x800100..0x800119` (`26 B`) while `.bss` begins at `0x800120`.
3. **Board-Level `100 nF AREF` Capacitor RC Discharge Anomaly ($\tau \approx 3.2\text{ ms}$)**:
   Switching `ADMUX` from `AVcc (5.006 V)` to `1.1V Internal` for `ADC8` silicon temperature readout initially yielded `110 LSB` after `450 µs` instead of `~357 LSB`, because the Uno R3 PCB's external `100 nF` `AREF` capacitor discharges through the `~32 kΩ` on-die bandgap reference ($\tau \approx 3.2\text{ ms}$). Extending settle time to `24 ms` ($> 7\tau$) converged `ADC8` to `357.5–360 LSB`.
4. **Hardware Bootloader Lock-Bit (`LOCK = 0xCF`, `BLB1 = 0b00`) Flash Sense-Amp Isolation**:
   Executing `LPM` from Application Flash (`0x0000..0x7DFF`) into Optiboot (`0x7E00..0x7FFF`) clamped the flash read bus to `Z_low` (`00 01 02...`), experimentally verifying ATmega328P `BLB1` hardware sense-amp read protection.
5. **2-Byte Linux Kernel `ioctl` Struct-Padding Stack Out-of-Bounds / Infoleak Prevention**:
   Compiling `uno_psv_kmod.c` under `-O2 -Werror=array-bounds` caught a 2-byte stack out-of-bounds read between packed 18-byte `psv_rsp_telemetry` and aligned 20-byte `uno_psv_ioc_telemetry`. All 9 kernel `ioctl` handlers zero-initialize stack buffers (`memset`) and assign fields explicitly prior to `copy_to_user`.

---

## 4. Ten Empirical Characterization Figures (Live `COM4` Silicon)

| 2D SAR ADC Shmoo (`2,080` Conversions) | Bidirectional UART Baud-Skew Eye |
| --- | --- |
| ![2D SAR ADC Shmoo](docs/figures/fig01_adc_2d_shmoo.png) | ![UART Bathtub](docs/figures/fig02_uart_baud_bathtub.png) |

| Dual-Clock WDT RC & Allan Deviation | 62.5 ns 2-FF Sync & `ICP1` IRQ Immunity |
| --- | --- |
| ![Dual Clock Allan](docs/figures/fig03_dual_clock_wdt_allan.png) | ![ICP1 vs ISR Jitter](docs/figures/fig04_icp1_vs_isr_jitter.png) |

| 18-Pin Pad RC & Dynamic Rail Telemetry | Native C++ 1,000-Tx SLT Latency ECDF (`100%` Yield) |
| --- | --- |
| ![Pin RC & Rail](docs/figures/fig05_pin_rc_and_rail_stress.png) | ![C++ SLT ECDF](docs/figures/fig06_cpp_slt_latency_cdf.png) |

| `CLKPR` DFS Glitch Torture & Sleep Clock Gating | Split Floating-Gate EEPROM Pump & `8.08 MHz` NVM RC |
| --- | --- |
| ![CLKPR DFS & Sleep](docs/figures/fig07_dfs_and_sleep_sut.png) | ![EEPROM & OSCCAL](docs/figures/fig08_nvm_chargepump_and_osccal.png) |

| Analog Comparator `62.5 ns` Overdrive Dispersion | `8 MHz` SPI / `400 kHz` I2C & Coherent `ET-DSO` PWM |
| --- | --- |
| ![Analog Comparator](docs/figures/fig09_acomp_crossbar_overdrive.png) | ![SPI I2C & ET-DSO](docs/figures/fig10_spi_twi_etdso_twin.png) |

---

## 5. CLI Build, Flash & Verification Commands

```bash
# 1. Zero-dependency offline architectural, CRC-16, linker, kernel-safety, Digital Twin & evidence verification
python -B verify.py
python -m pytest -v

# 2. Build bare-metal AVR firmware, native C++17 SLT engine, and Linux kernel driver kshim harness
make firmware host_slt kshim

# 3. Flash to physical Arduino Uno Rev3 over CLI avrdude
make flash PORT=COM4

# 4. Run live GDB-RSP Harvard memory audit, Linux kernel driver live ioctl/sysfs test & 16-stage campaign
python debug_openocd_gdb/avr_gdb_rsp_bridge.py --run-live-audit --port COM4
./build/test_kmod_live_and_fuzz.exe --live-port COM4
python validation/run_silicon_campaign.py --port COM4
python validation/generate_plots.py
python validation/generate_pdf_report.py
```
