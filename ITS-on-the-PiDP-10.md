# ITS on the PiDP-10

The PDP-10 is a large computer.  It was usually shared between many users, with lots of peripherals attached.  Thus, understanding and operating a complete system can be daunting; more so than a typical minicomputer.

When you boot ITS, you will interact with the *system console* which would typically be a hardcopy teletype.  This teletype has a special status, being the way to control the system before ITS starts, when ITS has stopped, and for debugging the system.  There are many other displays and CRT terminals available: the Type 340 vector display, Datapoint 3300 terminals, Imlac vector terminals, VT52, and the native ITS raster display called the Knight TV.

The PDP-10 is also surrounded by many more or less autonomous computers.  The PDP-6 shares memory with the PDP-10 and can run standalone programs out of timesharing.  The TV-11 is a small minicomputers that drives the Knight TV system.  The GT40 is a vector graphics terminal that can be used as a terminal emulator for logging into ITS, or run programs on its own.

### Booting ITS

To start ITS, the computer is bootstrapped from a paper tape which starts the DSKDMP program.  This program knows how to transfer programs between memory and files in the ITS file system.  The default directory is called `.` which is where ITS stores all important files related to booting the system.  DSKDMP and many other programs in ITS uses commands involving typing the Escape key, which echoes as `$`.  For example, to list files, type `F$`.

ITS files have two names.  If you only enter one name, DSKDMP will use it as the *second* file name and default the first file name to `@`.  Thus many boot files have `@` as their first file name.  ITS itself is the file `@ ITS`.  To load and start a program just type its name and finish with Enter.  Thus, to start ITS, just type `ITS`.  Another way would be to type `L$ITS` to load the program, and then `G$` to start it.

When ITS has started, nothing happens at first.  This is because ITS includes a debugger, the non-timesharing DDT, and this is where ITS goes first.  You can exit immediately back to DSKDMP by typing 