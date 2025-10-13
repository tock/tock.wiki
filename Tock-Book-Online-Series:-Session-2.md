Session 2 — Multiple Apps on QEMU and tockloader Essentials (Blink + Buttons)
Outcome: Run multiple apps; manage them with tockloader; observe interaction with capsules.

**Presentation**: Processes, memory limits, and basic capsules (LEDs, Buttons).
1. Program flow
    1. Example: toggling LEDs 
        * [User code to toggle the LEDs](https://github.com/tock/libtock-rs/blob/master/examples/leds.rs)
        * [Libtock-rs API translate toggle to syscalls](https://github.com/tock/libtock-rs/blob/master/apis/leds/src/lib.rs)
        * [Tock LED Capsule takes syscalls and interacts with the hardware](https://github.com/tock/tock/blob/master/capsules/src/led.rs)
        * [Tock Hardware Interface Layer maps LED call to GPIO](https://github.com/tock/libtock-rs/blob/master/kernel/src/hil/led.rs)
        * [Tock Hardware Interface Layer maps GPIO to physical signals](https://github.com/tock/libtock-rs/blob/master/kernel/src/hil/gpio.rs)
    1. Relation to Tock processes
1. [Tock processes](https://book.tockos.org/doc/processes.html)
1. Capsules on [buttons](https://github.com/tock/tock/blob/master/doc/syscalls/00003_buttons.md) and [LEDs](https://github.com/tock/tock/blob/master/doc/syscalls/00002_leds.md)

**Hands-on**:
Build/run Blink + Buttons https://book.tockos.org/tutorials/06_qemu_libtockrs
tockloader list, install, erase-apps, listen