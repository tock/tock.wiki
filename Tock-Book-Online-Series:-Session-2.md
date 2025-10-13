Session 2 — Multiple Apps on QEMU and tockloader Essentials (Blink + Buttons)
Outcome: Run multiple apps; manage them with tockloader; observe interaction with capsules.

**Presentation**: Processes, memory limits, and basic capsules (LEDs, Buttons).
1. Program flow
    1. Example
        * User code to toggle the LEDs   libtock-rs/examples/leds.rs
        * Libtock-rs API translate toggle to   syscalls   libtock-rs/apis/leds/src/lib.rs
        * Tock LED Capsule takes syscalls and   interacts with the hardware   tock/capsules/src/led.rs
        * Tock Hardware Interface Layer maps LED   call to GPIO   tock/kernel/src/hil/led.rs
        * Tock Hardware Interface Layer maps GPIO   to physical signals   tock/kernel/src/hil/gpio.rs
1. [Tock processes](https://book.tockos.org/doc/processes.html)
1. [Capsules on buttons and LEDs](https://github.com/tock/tock/blob/master/doc/syscalls/00003_buttons.md, https://github.com/tock/tock/blob/master/doc/syscalls/00002_leds.md)

**Hands-on**:
Build/run Blink + Buttons https://book.tockos.org/tutorials/06_qemu_libtockrs
tockloader list, install, erase-apps, listen