A list of known working devices does not improve the software you obtained for free. We need to know what doesn't work. List it here along with any other information you may have like version number, vendor id, and product id. We're looking for trends, not specific devices. Many problems can only be fixed by someone who has a specific device and knows about USB drivers. More common problems, like remapping out-of-place gamepad buttons, is easy for anyone to fix in [pad.c](https://github.com/picocomputer/rp6502/blob/main/src/ria/hid/pad.c).

## Known Offenders

* Non-modern-style gamepads targeting emulation of old game consoles often have strange button mappings. You'll find these in your drawer of buyers remorse and wishful thinking.

* All USB XInput devices will not work. I wrote a driver, but TinyUSB is hot garbage on the Pi Pico so it's disabled. Check your manual, many devices can be put in DInput mode instead.

* [Nintendo Switch Pro Controller](https://www.nintendo.com/my/support/switch/controller/nintendoswitchpro.html) - These are supposed to be plain HID but mine doesn't even work on Windows.

* Some USB hubs crash the USB stack but I can't tell you which ones because over a dozen assholes asked for free support and didn't bother to tell us which hub didn't work after they bought a new hub which fixed the problem.