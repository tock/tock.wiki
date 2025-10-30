# Session 3 — Under the Hood: Syscalls, Upcalls and Data Movement (+ Debugging)
**Outcome**: Understand `command`, `subscribe`, `allow`, `yield`; learn basic QEMU/VS Code debugging.

**Presentation Details**
1. [The kernel and syscalls](https://book.tockos.org/trd/trd104-syscalls.html)
1. [syscall organization](https://github.com/tock/book/blob/master/src/doc/syscalls.md)
    1. Administrative
        1. Yield - relinquish the CPU and wait for events
        1. Memop - memory management operations for the process's heap/stack allocation
        1. Exit - terminate the process (can also request a restart) 
    1. Capsule-specific
        1. Addressed by a driver number
        1. Subscribe - register an upcall (userspace callback) for an event provided by the driver capsule
        1. Command - ask a driver capsule to do something
            1. Made up of a driver number, command number, two optional 32-bit arguments
            1. Are synchronous and must return an integer result immediately [and not block the kernel](https://book.tockos.org/doc/syscalls#tock-system-call-types)
        1. [Read-Only Allow](https://book.tockos.org/doc/syscalls#userspace--kernel) - A user application can share read only memory with the kernel driver
        1. [Read-Write Allow](https://book.tockos.org/doc/syscalls#kernel--userspace) - A user application can share memory that the kernel driver can write to.
1. Traits
    1. SyscallDriver
        1. Implemented by capsules to expose a system call interface to processes
    1. [SyscallDriverLookup](https://book.tockos.org/course/sensor/boot?highlight=SyscallDriverLookup#syscalldriverlookup)
        1. The [platform](https://github.com/tock/tock/blob/699732f3564025e6adc3ae75905bb69b50d7e049/kernel/src/platform/platform.rs#L108) responsible for mapping driver IDs to actual capsule instances
        1. `fn with_driver(&self, driver_num: usize, f: F) -> R` method, which looks up a driver by its number and calls a provided closure with an `Option<&dyn SyscallDriver>`
    1. [SyscallFilter](https://github.com/tock/tock/blob/699732f3564025e6adc3ae75905bb69b50d7e049/kernel/src/platform/platform.rs#L121)
        1. An optional trait to globally allow or deny certain syscalls. The default implementation
allows all calls, but a board can override `filter_syscall(process, syscall) -> Result<(), ErrorCode>` to enforce restrictions
        1. Based on process TBF headers
1. Understanding context switches
1. Example system call flow
    1. How it is made
    1. How the call is handled and routed by the Tock kernel [kernel.rs](https://github.com/tock/tock/blob/master/kernel/src/kernel.rs)
    1. Timer driver capsule
        1. Implement command() to start or stop a timer
        1. Use subscribe() register an upcall when the timer expires

- <https://book.tockos.org/trd/trd106-completion-codes.html>

**Hands-on Details**
- Trace a button press through **userspace → syscall → capsule → upcall → userspace** <https://book.tockos.org/tutorials/06_qemu_libtockrs> 
- Set breakpoints in VS Code; step over/into; inspect registers/logs <https://book.tockos.org/development/vscode_debugging>