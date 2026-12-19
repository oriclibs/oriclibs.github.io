---
hide:
  - navigation
  - toc
---
#<div class=""><div class="content-left">pbarlib 2026.6
Progress bar library for Orix
=== "Readme"
    
    ![](img/pbar_execute.png)
    
    example folder contains :
    
    * pbar.c : a minimal example
    * pbardemo.c : a demo of all types of progress bar (start it with `bpm run`)
    
    ## Types of progress bar
    
    | Constant | Value | Display |
    | --- | --- | --- |
    | `PBAR_TYPE_SLIDE_EQUAL` | 1 | `\|=====>42%` |
    | `PBAR_TYPE_SLIDE_HASH` | 2 | `\|######42%` |
    | `PBAR_TYPE_SLIDE_BLOCK` | 3 | same as `SLIDE_HASH`, with solid blocks (inverse video) |
    | `PBAR_TYPE_FRAME` | 4 | `[######.......]42%` |
    | `PBAR_TYPE_SPINNER` | 5 | `/ 42%` (rotating char) |
    | `PBAR_TYPE_SPEED` | 6 | `[########............]42%    12kb/sec` |
    
    An unknown type is displayed as `PBAR_TYPE_SLIDE_EQUAL`. `pbarInit` returns NULL if there is no memory left.
    
    ### Speed (PBAR_TYPE_SPEED)
    
    The program computes its speed and gives it with `void pbarSetSpeed(unsigned int speed, struct pbar *ptr)`. It can be called at any time between `pbarInit` and `pbarEnd`, the last value stays displayed at the end. It does nothing for the other types.
    
    ```c
    progressbar = pbarInit(PBAR_TYPE_SPEED);
    // For each block received :
    pbarRun(3, progressbar);
    pbarSetSpeed(120, progressbar); // Displays 120kb/sec
    ```
    
    In assembly, the speed is in RESB (16 bits), and the ptr of the pbar struct in A and X.
    
    ## informations for C
    
    This returns a pbar ptr struct (a malloc to the Orix kernel), arg is the type of the pbar (see the types above)
    
     * struct pbar *pbarInit(unsigned char pbartype);
    
    pbarRun display the next percentage and the next char for the progressbar. Each type the pbarRun is called, the bar add "3%" to the current percentage.
    Step arg is not used yet. pbarRun must be called 34 times to have almost the complete bar. pbarEnd will displays 100%  and will free pbar struct.
    
    * void pbarRun(unsigned char step, struct pbar *ptr);
    
    pbarEnd finishes the bar and free the pbar ptr
    
    * void pbarEnd(struct pbar *ptr);*
    
    ## information in ASM
    
    A contains the type of the progressbar (PBAR_TYPE_*)
    
    ```ca65
    lda         #PBAR_TYPE_SLIDE_EQUAL
    jsr         pbarInit
    ```
    
    ; A and X contains the ptr of the pbar struct
    
    start progressBar
    
    ```ca65
    ldy         #3 ; Step not used yet, but for future, let's keep 3
    lda         #<ptr_struct_progressbar ; (from pbarInit )
    ldx         #>ptr_struct_progressbar ; (from pbarInit )
    
    jsr         pbarRun
    ```
    
    Displays 100% and free progressbar
    
    ```ca65
    lda         #<ptr_struct_progressbar ; (from pbarInit )
    ldx         #>ptr_struct_progressbar ; (from pbarInit )
    
    jsr         pbarEnd
    ```

=== "Versions"


=== "Dependencies"


=== "Dependents"
</div>
<div class="content-right"><h1>Metadata</h1><br><b>Version :</b> 2026.6<br><br><b>Install under Orix:</b><br><br>download tgz : <a href=http://repo.orix.oric.org/dists/2026.6/tgz/6502/pbarlib.tgz class=md-typeset color=#4051b5>pbarlib.tgz v2026.6</a><br><i><br><br><b>Install as library (for development purposes)</b><br><br>Use the following bpm command in your project directory:<br><p class="encadre">bpm add pbarlib@2026.6</p><br><b>Documentation :</b> <a href=https://orix-software.github.io/pbar-lib/ class=md-typeset color=#4051b5>https://orix-software.github.io/pbar-lib/</a><br><br><b>Repository : </b><a href=https://github.com/orix-software/pbar-lib class=md-typeset color=#4051b5>https://github.com/orix-software/pbar-lib</a><br><br><b>Readonly bank compatible:</b> <i class="fa-regular fa-xmark"></i><br><br><b>Authors:</b> jede, <br><br><b>Minimum kernel version required : </b> 2024.1<br>
</div>
</div>
