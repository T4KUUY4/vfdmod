# About
Vfdmod is a LinuxCNC user space component designed to control any VFD that supports standard MODBUS RTU protocol.

# Features
- Setting command speed with MODBUS function codes 0x06 (write holding register) and 0x10 (write multiple holding registers).
- Setting control word with MODBUS function codes 0x06, 0x10, 0x05 (write coil) and 0x0F (write multiple coils).
- Reading any count of user defined parameters with MODBUS function codes 0x01 and 0x03.
- Optional ramp time register, set at runtime from a HAL pin (e.g. from G-code via M68).
- Four types of user defined parameters are supported: bit, float, s32 and u32.
- Built-in PyVcp generator.
- RS485 connection state monitoring including total error count and last error code.
- Auto reconnection attempts when USB-to-RS485 adapter was physically re-plugged.
- *Huanyang VFDs are not supported because they use non-standard MODBUS function codes.*

# Screenshots

![](https://raw.githubusercontent.com/aekhv/vfdmod/master/images/hc1-cplus-axis.png) ![](https://raw.githubusercontent.com/aekhv/vfdmod/master/images/hc1-cplus-hal.png)

# Documentation
See vfdmod wiki: [https://github.com/aekhv/vfdmod/wiki](https://github.com/aekhv/vfdmod/wiki)

# Downloads
Latest DEB-packages: [https://github.com/aekhv/vfdmod/releases](https://github.com/aekhv/vfdmod/releases)

# Support
English support forum: [https://forum.linuxcnc.org/](https://forum.linuxcnc.org/24-hal-components/38733-vfdmod-an-easy-vfd-control-over-modbus-rtu)

Russian support forum: [http://www.cnc-club.ru/](http://www.cnc-club.ru/forum/viewtopic.php?p=557679)

# History
Vfdmod 0.3.4:
- [RampTime]: a ramp time write the VFD rejects is no longer fatal.
  - 0.3.3 aborted the whole write cycle, so speed and run command were never sent
    and `is-connected` / `at-speed` stayed FALSE (spindle did not start).
  - Now the error is counted (`error-count`, `last-error`), pin `ramp.error` goes TRUE,
    a message is printed once, and speed / run command are written as usual.
  - A rejected value is not retried every loop, only when `ramp.time` changes or after
    a communication error.
  - Invertek E3: register 4 is only used with P-12 = 4.

Vfdmod 0.3.3:
- Optional [RampTime] group: writes a ramp time register from HAL pin `ramp.time` (seconds).
  - Value <= 0 uses `DefaultSeconds`, clamped to `MinSeconds`..`MaxSeconds`.
  - Written only on change and again after a communication error.
  - Pin `ramp.time-applied` shows the last value written.

Vfdmod 0.3.2:
- User defined HAL pins may be boolean (bit type):
  - Function code 0x01 (read coils) supported.
  - Function code 0x03 (read holding registers, used by default) may be used to get any single bit within returned 16-bit data.

Vfdmod 0.3.1:
- Function codes 0x05 (write single coil) and 0x0F (write multiple coils) are supported.
- PyVcp generator: fault reset button fixed.
- Blank config file now includes all parameters and short description of each.

Vfdmod 0.3.0:
- Reconnection feature added, it's useful when serial device has been re-attached.
- Fault reset added.
- Function codes 0x06 (write single register) and 0x10 (write multiple registers) are supported.

Vfdmod 0.2.0:
- PyVcp generator added.

Vfdmod 0.1.0:
- First release.
