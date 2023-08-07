Moonlander is a game for the [[GT40]] written by Jack Burness to demonstrate the capabilities of the display.  It's based on the earlier text-only game Lunar Lander.  The program can be found in the `GT40` directory.  It can be loaded with `GTLOAD`, or run directly on a PDP-11 emulator with support for the GT40 hardware.

To play the game, a PDP-11 emulator configured as a GT40 is necessary.  One can be started along with ITS with the command `./start gt40`.  A separate window should display `Connected to the KA-10 simulator DPK device`.  When ITS has booted, it should say `KA ITS 1651 IN OPERATION`.  In that window, type <kbd>^Z</kbd> and log in as the user `GT40`.  Type <kbd>GTLOAD^K</kbd>, which should display a `*` prompt.  Enter the game file name as <kbd>GTLEM BIN</kbd> and <kbd>Enter</kbd>.  The game takes a long time to load &mdash; several minutes &mdash; so be patient!

```
KA ITS.1651. DDT.1548.
TTY 34
...

gt40$u

gtload^K
*
gtlem bin
```

![Moonlander](https://github.com/larsbrinkhoff/its-manual/assets/775050/5891a27a-eba6-4726-8c8b-7bddb0627714)