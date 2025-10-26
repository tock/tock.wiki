# Session 1 — Setup Tock Tooling & First Boot on QEMU (Blink)
**Outcome**: Boot Tock under QEMU, install/run a Rust app, see the event loop.

**Presentation Details**
1. Rust embedded ecosystem: bare metal, Oxide Computer's Hubris, Ariel OS
1. [Tock overview](https://book.tockos.org/doc/overview#tock-overview)
    1. Embedded single threaded operating system that runs concurrent, mutually distrustful applications
    1. Not preemptive
    1. Kernel does not need a heap
    1. Need a no_std Rust mindset
    1. Async concepts used to support devices
    1. Requires a processor that includes a memory protection unit (MPU).
    1. Kernel and applications built and loaded separate, better manageability and separability 
1. Tock components
    1. Kernel
        1. Policies
        1. Scheduler
        1. Syscall router
        1. [Configuration](https://book.tockos.org/doc/configuration.html)
    1. Hardware Interface Layer (HIL)
        1. Common hardware resources: times, GPIO, I2C, SPI, etc
        1. Example traits: kernel::hil::gpio::Pin, SpiMasterDevice
    1. Capsules as Drivers
        1. Overview and examples: LEDs, buttons, timer
        1. Capsules implement drivers which are accessible via syscalls.
        1. Code located in the capsule crate
        1. Interact with user applications
            1. Capsules are identified by a drive number which are used by user applications when invoking a syscall
            1. Implement the Syscall Driver trait which defines how they respond to system calls from applications.
                1. Operations: command (direct), subscribe and allow (indirect)
        1. Interact with kernel
            1. Execution model is running in the kernel's single thread event loop
                1. A fault in one capsule can [block the kernel](https://www.tockos.org/documentation/design/)
                1. All capsules run in the same loop
            1. Isolated by Rust's type system not hardware memory protection
                1. Cannot use unsafe operations or bypass type system
                1. Language sandbox with compile time checks #![forbid(unsafe_code)]
            1. Capsules do not share mutable state
            1. Sensitive operations restricted by the kernel using [a capability system](https://github.com/tock/tock/blob/master/kernel/src/capabilities.rs)
        1. Interact with hardware
             1. Interact with hardware through HIL traits
             1. Capsule policy/logic abstraction vs hardware driver mechanism 
             1. Hardware platform independent if using HIL traits
    1. User-space processes
             1. Isolated with hardware memory protection.
    1. Trust levels for different components
        1. Trusted: kernel and HAL
        1. Privileged: Capsules
        1. Unprivileged: User-space processes
1. Tock memory
    1. [Memory overview](https://book.tockos.org/doc/memory_layout)
        1. Flash (.text) (.relocate)
        2. RAM kernel stack/data/bss - plus fixed regions per process (stack, data, heap, grant).
    1. TBF file overview and header relation
    1. Sample multiple program layout: | .text | .relocate | App0 [TBF + code] | App1 [TBF + code] | ... | 0xFF/0x00 pad |
    1. [Kernel memory layout](https://book.tockos.org/doc/memory_layout.html)
1. Tock processes
    1. Memory limits
    1. User applications vs services
1. Boards
    1. Board crates: selects chips, instantiates capsules.
**Hands on Details**:
Run the QEMU tutorial board https://book.tockos.org/getting_started.html
Build and install a blink app; verify output; exit QEMU gracefully https://book.tockos.org/tutorials/06_qemu_libtockrs.html