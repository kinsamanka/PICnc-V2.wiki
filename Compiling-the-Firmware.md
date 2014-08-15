The PIC32 firmware is compiled using the compiler provided by MPIDE running on an x86 PC.

### Steps
- Download the latest version of the MPIDE compiler (select either 32 or 64 bits).

- Extract and move the compiler to /usr/local
   ```
   tar --wildcards -xvzf mpide-0023-linux*.tgz  'mpide-*/hardware/pic32/compiler/pic32-tools'
   sudo mv mpide-*/hardware/pic32/compiler/pic32-tools /usr/local
   rm  mpide-*/ -r
   ```
- Compile
   ```
   cd <firmware dir>

   make
   ```
   The resulting firmware is named `picnc.hex`