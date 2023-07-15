### Booting ITS

To start ITS, the computer is bootstrapped from a paper tape which starts the DSKDMP program.  This program knows how to transfer programs between memory and files in the ITS file system.  The default directory is called `.` which is where ITS stores all important files related to booting the system.  DSKDMP and many other programs in ITS uses commands involving typing the Escape key (called *Altmode*), which echoes as `$` or `◊`.  For example, to list files, type <kbd>F$</kbd>.

ITS files have two names.  If you only enter one name, DSKDMP will use it as the *second* file name and default the first file name to `@`.  Thus many boot files have `@` as their first file name.  ITS itself is the file `@ ITS`.  To load and start a program just type its name and finish with <kbd>Enter</kbd>.  Thus, to start ITS, just type `ITS`.  Another way would be to type <kbd>L$ITS</kbd> to load the program, and then <kbd>G$</kbd> to start it.

When ITS has started, nothing happens at first.  This is because ITS includes a debugger, the non-timesharing DDT, and this is where ITS goes first.  You can exit immediately back to DSKDMP by typing <kbd>$U</kbd>, or you can examine the program, set breakpoints, etc.  But most likely you just want to start ITS, so type <kbd>$G</kbd>.

What happens next is that ITS first runs SALV, the salvager, to check the file system integrity.  When finished, ITS will type `KA ITS 1651 IN OPERATION` and some other text.  Now ITS is ready to accept users logging in and use the system.

### Logging in and out of ITS

First, if you have just booted up the system you will still sit at the system console.  This teletype will also act as the system log, so it's not recommended to use it to log in.  Please select another terminal, for example a Knight TV.

To get ITS' attention on a free terminal, type <kbd>^Z</kbd> (Control + Z) on a regular terminal, or <kbd>CALL</kbd> (mapped to F1) on a Knight TV keyboard.  ITS will respond by typing some version information, print a welcome message, and start HACTRN.  HACTRN is the top-level user interaction program, and is another version of the DDT debugger.  You can start using the system immediately...

...but you should really tell the system who you are with the login command.  Type a short name and then <kbd>$U</kbd> to log in.  If you haven't previously registered a user name, ITS will complain about a missing directory, but you can still use the system.

To create a directory for yourself, type <kbd>^R</kbd>, your name followed by <kbd>; ..NEW. (UDIR)</kbd> and then <kbd>Enter</kbd>.  This is the DDT command for reading a file with a magic name which is how you create a new directory.

When you are done, type <kbd>$$U</kbd> to log out.

### Shutting down ITS

It's best to shut down ITS properly to let it do house keeping like writing out pending data to the file system.  This is done with a program called LOCK.  Type <kbd>LOCK^K</kbd> to start it and get a `_` prompt.  Type <kbd>5DOWN</kbd> to have it shut down ITS in five minutes.  Do **not** type Enter right away.  LOCK will now ask for confirmation, so answer <kbd>Y</kbd>.  Now you will be asked for a message to announce the shutdown.  Type something, or nothing, and then <kbd>^C</kbd>.

Now you will be back at the LOCK `_` prompt from which you can exit by typing <kbd>Q</kbd>.  Log out (<kbd>$$U</kbd>), and wait for the message `SHUTDOWN COMPLETE`.  You should now be talking to non-timesharing DDT.  Now you can power down the PDP-10, or go back to DSKDMP with <kbd>$U</kbd>.