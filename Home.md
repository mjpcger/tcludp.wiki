# Welcome to the tcludp wiki!
This version of tcludp has been created to allow users of JavaPOS-SPF to work with driver samples included in JavaPOS-SPF which use UDP communication, are written in Tck/Tk and therefore need a UDP extension. Since the UDP extension that can be downloaded from Sourceforge does neither work with current 64-bit versions nor with 32-bit version 9.0.0 or above, I started this project to provide binary working version for Windows (Intel / AMD, 32 and 64 bit).

Unfortunately, I did not find the Tcl UDP extension master on Github. Therefore, this is a by-hand copy of the files stored in [https://core.tcl-lang.org/tcludp](https://core.tcl-lang.org/tcludp). In addition, creating a fork was impossible. In fact, this project provides a snapshot of the tcludp project, created around feb. 2025, with some fixes in folder **_generic_**, and an additional folder, _**MSys**_, that can be used to generate binary versions of the UDP Tcl extension with VSCodium / MSys.

