---
hide:
  - navigation
  - toc
---
#<div class=""><div class="content-left">usbcore 2026.4

=== "Readme"
    
    Bank which detects the USB device connected to the CH376 and keeps the list of the devices.
    
    `bpm build` builds `build/usr/share/usbcore/<version>/usbcore.rom` (16 KB).
    
    The USB requests are done by [usblib](https://orix-software.github.io/usblib/) (`usb_device_open` and
    `usb_control`). Its variables are in the `BSS` segment, in the bank : `rambank = "True"` in `bpm.tml` asks bpm
    to link with `ram.cfg` instead of `rom.cfg`.
    
    ## Commands
    
    | Command | Action |
    |---|---|
    | `usbcore` | Displays `Usbcore loaded <version>`, detects the devices and displays them |
    | `lsusb` | Lists the devices of the last detection. The CH376 is not used |
    | `udevadm trigger [-v]` | Detects the devices again. Displays nothing, except with `-v` |
    | `loadkeys us\|fr` | Layout of the USB keyboard : QWERTY or AZERTY (default). Kept until the bank is loaded again |
    | `usbhub` | Test : can the CH376 read a USB key connected behind a hub ? See below |
    
        bash:/$ lsusb
        Device 01: ID 0483:1240 Mass storage
    
    The interrupt of the CH376 is not connected on the board : when a device is plugged or removed, the
    list does not change until `udevadm trigger` is launched. It resets the USB bus : do not use it
    while a file is open on a USB key.
    
    ## Services
    
    The other banks and the programs can use the USB port with the services of the kernel (see
    `docs/services.md` in the kernel). The functions, the struct and the errors are in
    `src/usb_service.inc`.
    
    | Service | Functions |
    |---|---|
    | `usb` | `USB_GET_COUNT`, `USB_GET_DEVICE`, `USB_ENUMERATE` |
    | `serial` | `SERIAL_OPEN`, `SERIAL_CLOSE`, `SERIAL_READ`, `SERIAL_WRITE` |
    | `keyboard` | `KEYBOARD_INIT`, `KEYBOARD_READ` : called by the kernel only |
    
    `serial` manages a USB / RS232 cable with a PL2303 chip (067b:2303), 8 bits, no parity, 1 stop bit. The
    command `at` of the bank `network` uses it.
    
    * `SERIAL_READ` does not wait : it returns 0 byte if nothing is received. There is no interrupt, so
      the caller must read often, or bytes are lost.
    * The CH376 also manages the files : after an access to a file, `SERIAL_OPEN` must be called again.
    * It has been tested with a simulated cable only, not on a real board.
    
    ## USB keyboard
    
    When `usbcore` (at boot) or `udevadm trigger` finds a HID keyboard, the kernel reads it in XRD0 and XRDW0 : the shell
    and the programs need no change. `The keyboard is now the USB keyboard` is displayed (with `-v` only for `udevadm`).
    The keyboard of the Oric still works.
    
    * It needs a kernel with `KERNEL_KEYBOARD_REGISTER` (see `docs/keyboard_service.md` in the kernel, with the limits), and
      the files on the SD card. With an older kernel, `USB keyboard: kernel too old` is displayed.
    * Managed : letters, digits, Shift, Ctrl, AltGr, Caps Lock (same state as Ctrl+T), arrows, keypad, key repeat. Not managed :
      function keys, leds, accented characters (the Oric does not have them).
    * The CH376 can't manage the SD card and the keyboard at the same time : after an access to a file, the kernel
      configures the keyboard again. If it is unplugged, launch `udevadm trigger` after plugging it again.
    * It can be connected to a hub, see below.
    * It has been tested with a simulated keyboard only, not on a real board.
    
    ## Hub
    
    The devices connected to a hub are detected and displayed by `lsusb` : the hub has the address 5, the device of its
    port N has the address 5 + N. The first keyboard found is used. After an access to a file, the hub and the keyboard are
    configured again : about 0.6 s in Oricutron.
    
    * **Only the full speed devices (12 Mbps) are managed behind a hub.** A low speed device (1.5 Mbps : many keyboards and
      mice) needs a special packet (PRE), and the documentation of the CH376 does not say how to send it.
      `USB hub: low speed device not supported` is displayed. Connected directly to the port, it works.
    * The devices of a hub connected to another hub are not detected.
    * A mouse is only detected : there is no service to read it.
    * The serial cable (`SERIAL_OPEN`) must be connected directly.
    * It has been tested with a simulated hub only, not on a real board.
    
    ## The bank must be in RAM
    
    The list of the devices is stored in the bank itself. Each command writes a byte in the bank and reads
    it again first : in a ROM bank, it displays `usbcore: must be in a RAM bank` and stops.
    
    ## Start at boot
    
    The kernel starts the bank before the shell, because its header contains "AS" in `$FFF1`-`$FFF2`. It
    also sets the bank busy, so it is never given to another program. It needs a kernel with the
    autostart of the RAM banks (see `docs/autostart.md` in the kernel).
    
    Any RAM bank can be used, except 33 and 35 (shortcuts of bash) and 52 (kernel). For example in
    Oricutron, for the RAM bank 64 :
    
        twilbankram32='roms/usbcore'
    
    The bank must already contain usbcore when Orix boots. On a real board, load it with orixcfg :
    
        orixcfg -b 64 -l usbcore.rom
    
    ## usbhub
    
    The file commands of the CH376 expect a key connected directly on the port. `usbhub` tries to use them
    with a key behind a hub : it gives the address 5 to the hub, resets the port of the key (which answers
    then at address 0) and sends `DISK_MOUNT` without a reset of the USB bus.
    
        Hub: ports 04
        Port 01: low speed, skipped
        Port 02: class 08
          Mount: 14 OK
          Files:
            USR
            BIN
          End of list: 42
          Hub after mount: OK
        Port 03: empty
    
    | Result | Meaning |
    |---|---|
    | `Mount: 14 OK` and the files | It works : the CH376 reads the key behind the hub |
    | `Mount: XX failed`, then `Mount:  error XX` | The hub is lost : `DISK_MOUNT` has probably reset the USB bus |
    | `Mount: XX failed` 3 times, then `Hub after mount: OK` | The hub still answers, but the CH376 refuses the key |
    | `Hub after mount: error XX` | The hub does not answer any more after the mount |
    
    `Mount` and `End of list` display the status of the CH376 (`01` : no answer). `error` displays an
    `USB_ERR_*` value of usblib (`usb.inc`).
    
    The command only reads the key. It has been tested with a simulated hub only, not on a real board.
    
    ## Limits
    
    * When the device gives no class, the class of its first interface is displayed. The other interfaces
      (keyboard with a mouse, for example) are not.
    
    ## Version
    
    The version displayed comes from the `VERSION` file : change it with `version` in `bpm.tml`.

=== "Versions"


=== "Dependencies"

    !!! abstract "[orixsdk 2023.3](../../orixsdk/2023.3 )"
    !!! abstract "[usblib 2026.4](../../usblib/2026.4 )"
    !!! abstract "[ch376lib 2025.4](../../ch376lib/2025.4 )"

=== "Dependents"
</div>
<div class="content-right"><h1>Metadata</h1><br><b>Version :</b> 2026.4<br><br><b>Install under Orix:</b><br><br>download tgz : <a href=http://repo.orix.oric.org/dists/2026.4/tgz/6502/usbcore.tgz class=md-typeset color=#4051b5>usbcore.tgz v2026.4</a><br><i><br><br><b>Install as library (for development purposes)</b><br><br>Use the following bpm command in your project directory:<br><p class="encadre">bpm add usbcore@2026.4</p><br><b>Documentation :</b> No documentation provided.<br><br><b>Repository : </b>No repository provided.<br><br><b>Readonly bank compatible:</b> <i class="fa-regular fa-xmark"></i><br><br><b>Authors:</b> nobody@nobody.fr, <br><br><b>Minimum kernel version required : </b> 2024.1<br>
</div>
</div>
