# Session 1 — Setup Tock Tooling & First Boot on QEMU (Blink)
**Outcome**: Boot Tock under QEMU, install/run a Rust app, see the event loop.

**Presentation Details**
1. Rust embedded ecosystem: bare metal, Oxide Computer's Hubris, Ariel OS
1. Tock overview
    1. Embedded single threaded operating system that  runs concurrent, mutually distrustful applications
    1. Not preemptive
    1. Kernel does not need a heap
    1. Need a no_std Rust mindset
    1. Async concepts used to support devices
1. Tock components
    1. Kernel
        1.  Policies
        1.  Scheduler
        1.  Syscall router
    1. Hardware
    1. Drivers
    1. Capsules
        1. Examples: LEDs, buttons, timer
    1. Trust levels for different components
1. Tock memory
1. Tock processes
    1. Memory limits
1. Boards
    1. Board crates: selects chips, instantiates capsules.

Kernel configs https://book.tockos.org/doc/configuration.html
Kernel memory layout https://book.tockos.org/doc/memory_layout.html
Hands-on:

Hands on Details:
Run the QEMU tutorial board https://book.tockos.org/getting_started.html
Build and install a blink app; verify output; exit QEMU gracefully https://book.tockos.org/tutorials/06_qemu_libtockrs.html