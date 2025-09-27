Microsoft Windows 1.0 May Beta
Released May, 1985 by Microsoft
For DOS 2.x and 3.x

Windows May 1985 Beta setup:

This beta does NOT support PS/2 mice. - You must run in an
environment with Microsoft Serial Mouse support, OR replace the
"MOUSE.EXE" located on the Utilities disk with the PS/2 driver for
the Windows 1.0 Beta/Premiere Edition. Downloadable here:
https://winworldpc.com/download/c2bacb86-c28d-c390-e280-a1c39411c3a4
(Note, that this is a Windows driver, not a DOS driver)

To run the Windows May 1985 Beta:
    Run under MS/PC-DOS 2.x or 3.X
    Or under DOS 5.x/6.x run SETVER "WIN100.EXE" "3.30"
    Or under DOSBOX, run "ver set 3 30"

Before running setup, you must MANUALLY create the directory you wish
to install Windows in. For example, type "MKDIR C:\WINDOWS". Then run
setup.

For high resolution color EGA mode, select "Enhanced Graphics Adapter
with Enhanced Monitor"

Important: This is pre-release software. It can, and will exhibit
bugs during use. Different bugs may occur based on your specific
configuration. Bugs are more likely to occur on emulators, faster
computers, and versions of DOS that did not exist when this software
was released.

Paint may freeze when run depending on hardware/software configuration.

We recommend the PCE, PCEM, QEMU, and DOSBox emulators.

We do not recommend using VMWare or VirtualBox.

If using DOS 5 or later, don't forget to load SETVER.EXE and add an
entry for "WIN100.EXE" (not BIN!) to report version "3.30". 

Note: the replacement PS/2 Mouse driver will not work under DOS 2.x. 

This archive includes three 5.25" 360k floppy disk images.

A patch for VGA was posted here: 
https://forum.winworldpc.com/discussion/11500/offer-windows-1-0-beta-release-vga-display-and-ps2-mouse-driver
