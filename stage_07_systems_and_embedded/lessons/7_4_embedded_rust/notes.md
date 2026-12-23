# 7.4 Embedded Rust: notes

Read each part, then write your own example in the matching numbered file.

## Microcontrollers

A small computer on one chip: CPU, flash for the program, RAM and peripherals. Often it has only kilobytes of RAM and no operating system.

_Practise in [01_microcontrollers.rs](01_microcontrollers.rs)_

## ARM architecture basics

ARM Cortex-M chips are common in devices; Cortex-A chips run Linux in phones and the Raspberry Pi. Each has its own Rust target, such as `thumbv7em-none-eabihf`.

_Practise in [02_arm_architecture_basics.rs](02_arm_architecture_basics.rs)_

## GPIO

Pins you can set high or low, or read. An input often needs a pull-up or pull-down resistor so it doesn't float. Check the voltage: many chips accept only 3.3 V.

_Practise in [03_gpio.rs](03_gpio.rs)_

## UART

Serial link with two data wires, TX and RX, and no shared clock. Both sides must use the same baud rate. Connect TX to RX, and join the grounds.

_Practise in [04_uart.rs](04_uart.rs)_

## SPI

Fast link with a clock, data out, data in, and one select line per device. Good for displays and memory chips.

_Practise in [05_spi.rs](05_spi.rs)_

## I2C

Two shared wires (data and clock) for many devices, each with an address. It needs pull-up resistors and is slower than SPI.

_Practise in [06_i2c.rs](06_i2c.rs)_

## PWM

Switches a pin quickly. The share of time it is on (*duty cycle*) controls brightness, motor speed or a servo position.

_Practise in [07_pwm.rs](07_pwm.rs)_

## Interrupts

The hardware interrupts the program to run a short handler, for example when a button is pressed. Keep handlers short, and share data through atomics or critical sections.

_Practise in [08_interrupts.rs](08_interrupts.rs)_

## Timers

Hardware counters used for delays, regular tasks, measuring time and PWM. More accurate than counting in a loop.

_Practise in [09_timers.rs](09_timers.rs)_

## Embedded HAL

Common traits for pins, SPI, I2C and others. A sensor driver written against `embedded-hal` works on many chips.

_Practise in [10_embedded_hal.rs](10_embedded_hal.rs)_

## `no_std`

`#![no_std]` leaves out the standard library because there is no OS. `core` stays available. `alloc` adds `Vec` and `String` if you provide an allocator.

_Practise in [11_no_std.rs](11_no_std.rs)_

## `no_main`

`#![no_main]` says there is no normal `main`. A crate such as `cortex-m-rt` provides the start-up code and `#[entry]`. You also need a panic handler.

_Practise in [12_no_main.rs](12_no_main.rs)_

## Cross-compilation

Building on your PC for another chip: `rustup target add ...`, then `cargo build --target ...`. The linker needs the chip's memory layout.

_Practise in [13_cross_compilation.rs](13_cross_compilation.rs)_

## Flashing firmware

Writing the program to the chip's flash, usually over a debug probe. `probe-rs` can flash and show logs with one command.

_Practise in [14_flashing_firmware.rs](14_flashing_firmware.rs)_

## Hardware debugging

A probe lets you pause, step and look at memory. `defmt` gives compact logs. For wiring problems, use a multimeter or logic analyser.

_Practise in [15_hardware_debugging.rs](15_hardware_debugging.rs)_

## Common mistakes

- Connecting a 5 V signal to a 3.3 V pin.
- Waiting in a busy loop where a timer or interrupt fits better.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
