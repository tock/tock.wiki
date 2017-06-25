# Timeline: 6-12 months

## Ideas for implementation
- RPC and interconnected platforms
- Low power
- More networking support

## Growth and Outreach
- Tutorial/workshop for academics/researchers?
  - Mobisys
    - Easier to write BLE applications
- Just a meetup/tutorial (say in the bay area) for whomever?
  - Looking at Rustconf in Portland.
- What's the motivating application platform that explains _why_ I want to use Tock?
  1. BLE so you can interact with your phone.
  2. IPv6 so you can do an actual _internet_ of things.
  3. USB fob.


# Project Ideas


## Documentation
  * Write tutorials (there is a list in tutorials folder readme)

## Applications
  * End-to-end test-bed deployment
  * Smart-watch
    * Pedometer
    * Health monitor
    * ...
  * FIDO U2F fob

## Drivers
  * 6lowpan
  * Port open-source Nest Thread implementation
  * UDP or TCP
  * FAT32/other filesystems
  * Framebuffer
  * Better bi-directional console driver
  * Upgrade LED driver so that other capsules can call on() and off()

## SAM4L Drivers
  * ~~DAC~~
  * ~~SPI Slave~~
  * PWM
  * ~~Internal Flash~~ (https://github.com/helena-project/tock/blob/master/chips/sam4l/src/flashcalw.rs)
  * ~~ADC Continuous~~
  * Fix large transactions in USART SPI
  * Add read_bytes() to SPI to support large reads

## TockOS Features
  * Ability to duplicate driver resources. For example, how would we present two SD cards to userland?
  * Better type for handling buffers in drivers/capsules: https://github.com/helena-project/tock/issues/91
  * Respawn processes on faults or other conditions: https://github.com/helena-project/tock/issues/66 https://github.com/helena-project/tock/issues/146 https://github.com/helena-project/tock/blob/0bb4ca1d5aac6efc50e26c1393639a24e478b10f/kernel/src/process.rs#L274
  * Low power architecture
  * Sub kernels. For instance to support a carrier board for hail without defining an entirely new kernel.
  * GPIO toggling as part of the Debug! interface

## Infrastructure
  * VM with Tock and toolchain installed https://github.com/helena-project/tock/issues/109
  * Port LLVM with PIC support to Rust
  * Support CMSIS DSP in userland apps: http://www.keil.com/pack/doc/CMSIS/DSP/html/index.html
  * Run kernel directly in interrupt handling context
  * Port to STM32 (basis for Nucleo)
  * Port to non-ARM architectures (e.g. RISC-V, AVR, ...)
  * Linux/x86 runtime for testing
  * Process deployment
    * Radio/propagation scheme
    * Signature scheme
  * Tock software bootloader for SAM4L written in Rust.
  * Simulation board target that runs natively on host

## Hardware
  * ~~Minituarized imix (with fewer features, of course). Perhaps Particle Photon form factor.~~ (https://github.com/helena-project/tock/tree/master/boards/hail)

## Research
  * Kernel "processes"
  * Jumbo-capsules (independent kernel threads, each isolated internally with capsules)
  * Access control strategies
    * In the kernel
      * Information-flow-control in capsules
    * For processes
  * Remote Syscalls for a Distributed OS
