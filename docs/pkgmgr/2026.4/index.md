---
hide:
  - navigation
  - toc
---
#<div class=""><div class="content-left">pkgmgr 2026.4
ROM with apt and dpkg : search, download, install and remove packages
=== "Readme"
    
    ROM for Orix (Oric Atmos + Twilighte board) with two commands : `apt` and `dpkg`.
    
    ```
    apt update              download the list of the packages
    apt search [word]       search in the names and the descriptions
    apt install name        download and install the newest version
    apt reinstall name      the same, even if this version is already installed (to repair its files)
    apt remove name         remove a package, like dpkg -r (no network needed)
    
    dpkg -i file.orx        install a file (-v : prints each step, -p1 to -p6 : progress bar)
    dpkg -r name            remove a package
    dpkg -l                 list the installed packages, one line for each (-v : with the descriptions)
    ```
    
    The network must be started (`netchk`) before `apt update`, `apt install` and `apt reinstall`.
    
    `apt install` displays a progress bar (pbarlib) during the download of the package :
    
    ```
    Get http://apt.orix.oric.org/2027.1/6502/hello/2026.4/hello.orx
    [##########.......................]30%
    ```
    
    The bar needs the size of the package (`Content-Length` of the HTTP answer) : without it, or with an HTTP
    error, there is no bar and the download is the same. The lists (`apt update`) have no bar.
    
    ## Configuration
    
    `/etc/apt/apt.cnf`, created by the first start of `apt` :
    
    ```
    url=http://apt.orix.oric.org/{kernel}/{cpu}/Packages.zx2
    cpu=6502
    ```
    
    `{cpu}` is replaced by `cpu`. Only the packages for this cpu (or `all`) are used.
    
    `{kernel}` is the minimal version of the kernel (`orix_minimal_kernel_version` of `bpm.tml`). `apt update`
    first reads the file `Kernels.<cpu>`, in the place of `{kernel}` (`http://apt.orix.oric.org/Kernels.6502`) :
    one version per line.
    Then it downloads the list of each version which is not newer than the kernel of the computer. The lists
    are in `/var/lib/apt/<version>`, and `apt install` takes the newest package of all the lists.
    Without `{kernel}` in the url, there is only one list (`/var/lib/apt/packages`).
    
    If `{cpu}` is before `{kernel}` in the url, there is one folder per cpu, and the file of the versions is
    `Kernels` in this folder (`http://apt.orix.oric.org/{cpu}/{kernel}/Packages.zx2` reads
    `http://apt.orix.oric.org/6502/Kernels`, then `6502/<version>/Packages.zx2`). It is the layout of the API
    before 2026-12-20.
    
    An `apt.cnf` created by an older version keeps its url : delete it, `apt` creates the new one.
    
    ## Repository
    
    `Packages.zx2` is a Debian `Packages` file, compressed with `zx02 -m 255` :
    
    ```
    Package: hello
    Version: 2026.4
    Architecture: 6502
    Filename: hello/2026.4/hello.orx
    Description: Say hello
    ```
    
    `Filename` is a path from the folder of the list, a path from the root of the server (`/...`) or a
    complete url. `bpm publish` uses `<name>/<version>/<name>.orx`, with a file name of 8 chars max : the file
    can be copied on a sdcard, and installed by `dpkg -i`. A `.orx` file is a tar archive compressed with `zx02 -m 255`.
    `bpm publish` builds the `.orx`, sends it and updates `Packages.zx2` and `Kernels.<cpu>`.
    
    ## Limits
    
    - The dependencies (`Depends`) are printed, not installed.
    - The SHA256 of the list is not checked, and only http is supported : use a repository you trust.
    - Max length : name 31 chars (19 in the database of dpkg), version 15 (11 in the database).
    - See also the limits of dpkglib.
    - Big packages need a kernel with ch395lib 2026.4 in the bank 8 (`kernel8.rom`) : the older ones lose
      bytes when the network chip receives a multiple of 256 bytes, and the package is corrupted.
    
    ## Build and tests
    
    ```bash
    ./build.sh                                     # build/usr/share/pkgmgr/<version>/pkgmgr.rom
    tests/run_oricutron.sh <copy of oricutron>     # deletes /var/lib/dpkg and /etc/apt of its sdcard
    ```
    
    `build.sh` uses the libraries built in the folders next to this one (dpkglib, zx02lib, tarlib, curllib : 2026.4
    with `CURLOPT_XFERINFOFUNCTION`, for the bar),
    prints the free space of the bank, and fails if the code or the zero page is too big.

=== "Versions"


=== "Dependencies"

    !!! abstract "[dpkglib 2026.4](../../dpkglib/2026.4 )"
    !!! abstract "[zx02lib 2027.1](../../zx02lib/2027.1 )"
    !!! abstract "[tarlib 2027.1](../../tarlib/2027.1 )"
    !!! abstract "[pbarlib 2026.6](../../pbarlib/2026.6 )"
    !!! abstract "[curllib 2026.4](../../curllib/2026.4 )"
    !!! abstract "[socketlib 2027.1](../../socketlib/2027.1 )"
    !!! abstract "[netdblib 2027.2](../../netdblib/2027.2 )"
    !!! abstract "[inetlib 2025.1](../../inetlib/2025.1 )"
    !!! abstract "[ch395lib 2026.4](../../ch395lib/2026.4 )"

=== "Dependents"
</div>
<div class="content-right"><h1>Metadata</h1><br><b>Version :</b> 2026.4<br><br><b>Install under Orix:</b><br><br>download tgz : <a href=http://repo.orix.oric.org/dists/2026.4/tgz/6502/pkgmgr.tgz class=md-typeset color=#4051b5>pkgmgr.tgz v2026.4</a><br><i><br><br><b>Install as library (for development purposes)</b><br><br>Use the following bpm command in your project directory:<br><p class="encadre">bpm add pkgmgr@2026.4</p><br><b>Documentation :</b> No documentation provided.<br><br><b>Repository : </b><a href=https://github.com/orix-software/pkgmgr class=md-typeset color=#4051b5>https://github.com/orix-software/pkgmgr</a><br><br><b>Readonly bank compatible:</b> <i class="fa-regular fa-xmark"></i><br><br><b>Authors:</b> Jede, <br><br><b>Minimum kernel version required : </b> 2027.1<br>
</div>
</div>
