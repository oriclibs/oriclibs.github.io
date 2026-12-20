---
hide:
  - navigation
  - toc
---
#<div class=""><div class="content-left">ch395lib 2026.4
ch395 low hardware routines. Use socket lib for socket management under Orix
=== "Readme"
    
    ## Documentation
    
    https://orix-software.github.io/ch395lib/api/
    
    ## Repository
    
    ## Dependencies
    
    ca65 syntax
    
    If you set a mac address maybe will refuse to attribute a mac address
    
    ## Informations complémentaires sur le chip
    
    * Même quand le cable est déconnecté, il est possible de lire le buffer quand on a déjà récupéré de la data.
    * Quand le cable est débranché, l'ip est persistante dans la stack. En revanche, les serveurs DNS fournis par le dhcp smeblent être eux resettés quand le cable est débranché.
    * Quand on teste le cable, il est toujours déconnecté après l'initialisation de la stack. Il faut faire une boucle avec des compteurs sur le get_phy_status pour vraiment détecter si oui on non le cable est débranché
    * Il ne faut pas fermer une socket quand la connexion TCP est toujours en established. Il faut attendre le disconnect TCP (et bien tcp, et non pas le statut de la socket en SUCCESS) avant d'envoyer l'ordre de stop de la socket
    * Si le cable est branché, mais le ch395 n'est pas initialisé, jamais le cable apparaitra branché sur le ch395
    
    ## Version History
    
    - **2026.4** (Current)
      - `ch395_write_send_buf_sn` : RES + 1 is incremented after each block of 256 bytes (the same 256 bytes were sent again). With a length of 0, or a multiple of 256, the last loop does not send 256 extra bytes
      - `ch395_read_recv_buf_sn` : same fixes (256 extra bytes were read and written after the buffer when the length was 0 or a multiple of 256)
      - C wrappers `ch395_write_send_buf_sn` and `ch395_read_recv_buf_sn` work now : they pop the buffer and the length from the C stack (fastcall : the socket id is in A) and call the asm routines. before, `ch395_write_send_buf_sn` did not call the routine (and had no rts), `ch395_read_recv_buf_sn` popped only the length and called the routine with wrong registers (socket = low byte of the length, buffer not set)
    - **2024.4** - Initial release

=== "Versions"

    !!! abstract "[ch395lib : 2024.4](../2024.4)"

=== "Dependencies"


=== "Dependents"
</div>
<div class="content-right"><h1>Metadata</h1><br><b>Version :</b> 2026.4<br><br><b>Install under Orix:</b><br><br>download tgz : <a href=http://repo.orix.oric.org/dists/2026.4/tgz/6502/ch395lib.tgz class=md-typeset color=#4051b5>ch395lib.tgz v2026.4</a><br><i><br><br><b>Install as library (for development purposes)</b><br><br>Use the following bpm command in your project directory:<br><p class="encadre">bpm add ch395lib@2026.4</p><br><b>Documentation :</b> No documentation provided.<br><br><b>Repository : </b><br><br><b>Readonly bank compatible:</b> <i class="fa-regular fa-xmark"></i><br><br><b>Authors:</b> nobody@nobody.fr, <br><br><b>Minimum kernel version required : </b> No minimal kernel version provided.<br>
</div>
</div>
