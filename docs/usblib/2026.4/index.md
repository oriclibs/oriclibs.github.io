---
hide:
  - navigation
  - toc
---
#<div class=""><div class="content-left">usblib 2026.4
USB library for Orix (libusb API, HID mouse and keyboard)
=== "Readme"
    
    ## Use it in a project
    
    ```bash
    bpm add usblib@2026.4
    bpm install
    ```
    
    ## Build
    
    Dependencies (ch376lib) are listed in `bpm.tml`.
    
    ```bash
    bpm install    # get the dependencies in orixlibs/
    bpm build      # usblib.lib, and the test binaries build/bin/mouse, build/bin/usbkbd and build/bin/pl2303
    bpm package    # build the package
    bpm run        # run the test binaries in Oricutron
    ```
    
    ## HID keyboard
    
    ```c
    #include <libusb.h>
    
    struct hid_keyboard_report report;
    
    if (hid_keyboard_init() == HID_OK)
        while (1)
            if (get_hid_keyboard_state(&report) == HID_KBD_REPORT)
                printf("%02x %02x\n", report.modifiers, report.keys[0]);
    ```
    
    Link with `usblib.lib` and `ch376lib.lib`. In assembly : `hid_keyboard_init`, `get_hid_keyboard_state`,
    `hid_keyboard_set_leds` and `hid.inc`.
    
    - Boot protocol : the report gives the modifiers and up to 6 pressed keys, as HID usage codes (not ASCII).
    - The keyboard must be plugged directly on the usb port : hubs are not handled.
    - `hid_keyboard_init` resets the usb bus. Call it again after each file access (`fopen`...) :
      the kernel switches the ch376 to the storage device.
    - Keyboard and mouse can not be used at the same time.
    
    ## Low level USB
    
    To drive a device which is not handled by the lib. In assembly : same names, and `usb.inc`.
    
    | Function | Role |
    | --- | --- |
    | `usb_device_open()` | Resets the bus and gives an address to the device |
    | `usb_control(&setup, data)` | Control transfer (descriptors, class and vendor requests), 255 bytes max |
    | `usb_set_config(config)` | Selects the configuration, before using the other endpoints |
    | `usb_bulk_in(endpoint, buffer, size)` | Reads one packet, without waiting |
    | `usb_bulk_out(endpoint, data, length)` | Sends one packet, 64 bytes max |
    | `usb_clear_halt(endpoint)` | Restarts an endpoint after `USB_ERR_STALL` |
    
    Example : `test/pl2303.c` drives an usb / rs232 cable (Prolific PL2303 HX, TA or TB).

=== "Versions"


=== "Dependencies"

    !!! abstract "[ch376lib 2025.4](../../ch376lib/2025.4 )"

=== "Dependents"
</div>
<div class="content-right"><h1>Metadata</h1><br><b>Version :</b> 2026.4<br><br><b>Install under Orix:</b><br><br>download tgz : <a href=http://repo.orix.oric.org/dists/2026.4/tgz/6502/usblib.tgz class=md-typeset color=#4051b5>usblib.tgz v2026.4</a><br><i><br><br><b>Install as library (for development purposes)</b><br><br>Use the following bpm command in your project directory:<br><p class="encadre">bpm add usblib@2026.4</p><br><b>Documentation :</b> <a href=https://orix-software.github.io/usblib/ class=md-typeset color=#4051b5>https://orix-software.github.io/usblib/</a><br><br><b>Repository : </b><a href=https://github.com/orix-software/usblib class=md-typeset color=#4051b5>https://github.com/orix-software/usblib</a><br><br><b>Readonly bank compatible:</b> <i class="fa-regular fa-xmark"></i><br><br><b>Authors:</b> jede, <br><br><b>Minimum kernel version required : </b> 2024.1<br>
</div>
</div>
