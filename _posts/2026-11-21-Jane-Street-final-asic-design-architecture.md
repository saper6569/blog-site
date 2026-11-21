---
layout: post
author: "Sanija Perera"
github: "https://github.com/saper6569"
title: "Jane Street Final ASIC Design Architecture"
date: 2026-11-21
tags: [Asic, Verilog]
---

## Architecture

### Overview

A master microcontroller (RP2040) controls the chip over an SPI-like serial link. It sends configuration, programs and data to the chip and exchanges data with it at run time. The chip is a small programmable processor that executes bit-level instructions to emulate communication protocols on its GPIO pins.

![ASIC architecture block diagram]({{ 'assets/images/2026-11-21 asic architecture.svg' | relative_url }})

### Master interface

The master sends a bitstream to the chip over an SPI-like protocol. Data moves in 8-bit words, and the stream is divided into frames. The first word of each frame is a command byte (see [Master Data Framing](#1-master-data-framing)).

### Parser

The parser receives the words from the master and combines them into actions. It is the main controller of data entering the chip. An action can be:

- **Configuring** the chip by setting the config registers.
- **Writing instructions** into instruction memory.
- **Controlling the processor**, such as running or stopping it.
- **Passing raw data** through to the processor.

### FIFO buffers

The processor and the master run at different speeds, so both directions are buffered with FIFOs.

| FIFO | Direction | Purpose |
|------|-----------|---------|
| **RX** | master → processor | Holds data from the master until the processor reads it. |
| **TX** | processor → master | Holds data from the processor until the master reads it. |

If the processor consumes data faster than the master supplies it, or the master sends faster than the processor reads, the FIFO absorbs the difference. This gives both sides some latency tolerance without losing data. The processor can check the `tx_full` and `rx_empty` flags (see [Address space](#address-space)).

### Config registers

The config registers store the values sent in CONFIG frames, and the parser writes them. They control:

- **Pin behavior:** receive enable, push-pull or open-drain, and single-ended or differential (see [Pin config](#pin-config)).
- **Timer values:** the 16-bit countdown for each timer (see [Timer config](#timer-config)).
- **Processor state:** whether the processor is enabled (running) or idle.

### Processor and peripherals

The processor executes instructions from instruction memory and works with three peripherals:

- **Instruction memory:** 256 × 8-bit words, broken into equal-sized blocks that Jump can target. The master loads it with PROGRAM frames.
- **Timers:** two hardware countdown timers. Each counts down from its configured value and signals when it reaches 0, which the WaitTime instruction uses.
- **GPIO pins:** configurable I/O pins (see [Config registers](#config-registers)). They are bidirectional, and the hardware handles the read and write direction automatically based on the instruction being executed. The program never sets a direction explicitly.

## Protocol Emulator: Master Interface & Instruction Set

## 1. Master Data Framing

The master talks to the chip in frames. The first byte of each frame is a command byte (`CMD`). Its top two bits select the command, and the following bytes are that command's payload.

| Bits | Command | Frame layout | Description |
|------|---------|--------------|-------------|
| `00` | **RUN** | `[CMD]` | Sets `enable`, so the processor runs. |
| `01` | **PROGRAM** | `[CMD] [ADDR] [I0] [I1] ...` | Holds the processor in reset (`prog_hold`), then writes `I0` to `ADDR`, `I1` to `ADDR+1`, and so on. The address wraps from 255 to 0. |
| `10` | **CONFIG** | `[CMD] [CFG0] [CFG1] ...` | Configures the I/O pins (see [Pin config](#pin-config)). With the timer bit set in `CMD`, it instead takes two bytes and loads a 16-bit countdown into timer 1 or 2 (see [Timer config](#timer-config)). |
| `11` | **IDLE** | `[CMD]` | Clears `enable`, so the processor stops. |

## 2. Configuration

### Pin config

Each pin is configured with the following fields.

| Field | Values | Description |
|-------|--------|-------------|
| Receive | on / off | Enables or disables receiving on the pin. |
| `mode` | `0` = push-pull, `1` = open-drain | Output driver type. |
| Differential | pin number of the negative pin | Each pin can be assigned a *negative* pin. If the negative pin is the pin itself, the pin is **single-ended**. If it is a different pin, the pair is **differential**, and the negative pin is always driven as the inverse of the positive pin. |

### Timer config

There are two independently configurable timers (timer 1 and timer 2). To configure one, send a `CONFIG` command with the timer bit set, followed by two bytes: `TIMER_HIGH`, then `TIMER_LOW`. Together they form a 16-bit countdown value.

## 3. Instruction Set

### Address space

Addresses are 5 bits, so there are 32 of them. They map to:

| Count | Contents |
|-------|----------|
| 8 | GPIO pins |
| 1 | Input from FIFO |
| 1 | Output to FIFO |
| 1 | `data_ready` flag |
| 1 | Constant `1` |
| 1 | Constant `0` |
| 1 | `tx_full` flag |
| 1 | `rx_empty` flag |
| 17 | General-purpose registers (the remainder) |

### Instruction summary

The top two bits of each instruction are the opcode.

| Opcode | Instruction | Operands | Summary |
|--------|-------------|----------|---------|
| `00` | **WaitBit** | `address`, `value` | Waits until the bit at `address` equals `value`. |
| `00` | **WaitTime** | `N` | Sub-instruction of `00`, encoded as `00_11111_N`. Waits for timer `N` to count down to zero. |
| `01` | **Shift** | `address`, `direction` | Moves a bit between `address` and the shift register. |
| `10` | **Math** | `address`, `operation` | Combines the shift register's first bit with the bit at `address`. |
| `11` | **Jump** | `section`, `value` | Jumps to a block of instruction memory. |

### WaitBit: `00`

Stalls until the bit at `address` equals `value`. Use it to wait on a GPIO pin, the `data_ready` flag, `rx_empty`, and so on.

### WaitTime: `00_11111_N`

Because address `11111` is reserved for this sub-instruction, it can't be used by WaitBit.

- `N = 0`: wait for timer 0
- `N = 1`: wait for timer 1

The timer counts down from its configured value. Each timer is configured separately (see [Timer config](#timer-config)).

### Shift: `01`

| `direction` | Behavior |
|-------------|----------|
| `0` | Shift from `address` **into** the shift register. |
| `1` | Shift from the shift register **out to** `address`. |

`address` can be any address in the space, including the constant `0` and `1` bits and the general-purpose registers. Shifting to or from the FIFO addresses is how the processor communicates with the master through the TX/RX FIFOs.

### Math: `10`

Encoding: `10_AAAAA_O`, where `AAAAA` is the 5-bit `address` and `O` is the `operation` bit.

| `operation` | Name | Result |
|-------------|------|--------|
| `0` | **XOR** | `result = SR[0] XOR bit(address)` |
| `1` | **AND** | `result = SR[0] AND bit(address)` |

`SR[0]` is the first bit of the shift register, and `bit(address)` is the bit at `address`. The result is shifted into the shift register.

These two operations, together with the constant `0` and `1` addresses, can build every other boolean function:

| Function | How to build it |
|----------|-----------------|
| NOT | XOR with the constant `1` address |
| Copy | XOR with the constant `0` address |
| Clear | AND with the constant `0` address |
| Equality (XNOR) | XOR, then XOR with the constant `1` address |
| OR | `A XOR B XOR (A AND B)` |
| Full adder | sum = `a XOR b XOR carry`, carry = `(a AND b) XOR (carry AND (a XOR b))` |

### Jump: `11`

Instruction memory is divided into equal-sized blocks. `section` selects the target block.

| `value` | Behavior |
|---------|----------|
| `0` | Unconditional jump. |
| `1` | Conditional jump. Only jumps if the first bit of the shift register is `1`. |
