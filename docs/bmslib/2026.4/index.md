---
hide:
  - navigation
  - toc
---
#<div class=""><div class="content-left">bmslib 2026.4
banking management https://orix-software.github.io/bmslib/api/
=== "Readme"
    
    [Documentation](https://orix-software.github.io/bms/)
    
    Lib for bank uses
    
    manage only 1 bank
    
    16000 bytes max can be stored
    
    Since v2026.2, bmslib can be called from a ROM (bank) : banks are never switched by the lib code itself,
    a small stub copied in main RAM (after the bms struct) does it. Data buffers given to `bms_read_write`
    must be in main RAM ($0000-$BFFF). A ROM using bmslib must link the BSS segment in RAM (1 byte).
    bmslib uses zero page `libzp` to `libzp+11` ($D0-$DB).
    
    ## Provide
    
    ### C
    
    * void *bms_create(size_t length, unsigned char flags);
    * unsigned char bms_free(bms *bms);
    * unsigned int bms_seek(bms *bms, unsigned int offset, unsigned char whence);
    * unsigned int bms_read_write(bms *bms, unsigned int length, void *data, unsigned char mode);
    * unsigned char bms_error();
    * unsigned char bms_version();
    * void bms_set_name(bms *bms, const char *name);
    * bms *bms_open(char *name);
    * void bms_execute(bms *bms, unsigned int offset);
    
    ### Usage in assembly language
    
    * bms_create
    * bms_free
    * bms_seek
    * bms_read_write
    * bms_error
    * bms_version
    * bms_set_name
    * bms_open
    * bms_execute
    
    ## Extras
    
    use [bpm](https://github.com/orix-software/bpm) to build

=== "Versions"

    !!! abstract "[bmslib : 2025.4](../2025.4)"

=== "Dependencies"


=== "Dependents"
</div>
<div class="content-right"><h1>Metadata</h1><br><b>Version :</b> 2026.4<br><br><b>Install under Orix:</b><br><br>download tgz : <a href=http://repo.orix.oric.org/dists/2026.4/tgz/6502/bmslib.tgz class=md-typeset color=#4051b5>bmslib.tgz v2026.4</a><br><i><br><br><b>Install as library (for development purposes)</b><br><br>Use the following bpm command in your project directory:<br><p class="encadre">bpm add bmslib@2026.4</p><br><b>Documentation :</b> <a href=https://orix-software.github.io/bmslib/ class=md-typeset color=#4051b5>https://orix-software.github.io/bmslib/</a><br><br><b>Repository : </b><a href=https://github.com/orix-software/bmslib class=md-typeset color=#4051b5>https://github.com/orix-software/bmslib</a><br><br><b>Readonly bank compatible:</b> <i class="fa-regular fa-xmark"></i><br><br><b>Authors:</b> jede, <br><br><b>Minimum kernel version required : </b> 2024.1<br>
</div>
</div>
