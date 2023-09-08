HACTRN is the first program the user interacts with when having logged in.  It's another name for the debugger DDT, which is used to start and control programs, and to manipulate the file system.  It's similar to, but much more powerful than the non-timesharing DDT which is used to start and debug ITS itself.

Many HACTRN commands come in two versions: a colon command and a DDT command.  Colon commands start with a colon, followed by a name.  DDT commands are control characters, or have an [[Altmode|Terminal handling]] prefix, or both.  Colon commands may be easier to learn and remember in the beginning, but DDT commands have stronger fluidity in use and have the same user experience as TECO and EMACS.  Beginners are encouraged to use the DDT commands from the start.

A running programs is called a *job*.  DDT can manage up to eight jobs.  Each job may in turn have subjobs.  You can usually suspend the current job by typing <kbd>^Z</kbd>, but it will remain waiting in the background.

HACTRN remembers the last file name you typed to it; this is called file name defaults.  When you type a file name, missing components will be filled in from the defaults, and then defaults are updated.

Some important HACTRN commands are:

| DDT command | Colon command | Meaning
| --- | --- | ---
| *foo*<kbd>$U</kbd> | <kbd>:LOGIN</kbd> *foo* | Log in as user *foo*.
| <kbd>$$U</kbd> | <kbd>:LOGOUT</kbd> | Log out.
| | <kbd>:HELP</kbd> | Brief help.
| | <kbd>:?</kbd> | List all colon commands.
| <kbd>^F</kbd> | <kbd>:LISTF</kbd> | List files in current directory.
| *foo*<kbd>^F</kbd> | <kbd>:LISTF</kbd> *foo* | List files in *foo*, which may be a device or directory.
| *foo*<kbd>$$^S</kbd> | <kbd>:CWD</kbd> *foo* | Change current directory to *foo*.
| <kbd>^R<kbd>*foo* | <kbd>:TYPE</kbd> *foo* | Print the file *foo* on the display.
| *foo*<kbd>^K</kbd> | <kbd>:</kbd>*foo* | Start program named *foo*.
| <kbd>^Z</kbd> | | Suspend current job.
| <kbd>$$V</kbd> | <kbd>:LISTJ</kbd> | List jobs.
| <kbd>$J</kbd> | <kbd>:JOB</kbd> | Switch to the next job in the list.
| *foo*<kbd>$J</kbd> | <kbd>:JOB</kbd> *foo* | Switch to the job named *foo*.
| <kbd>$^X.</kbd> | <kbd>:KILL</kbd> | Kill current job.
| *foo*<kbd>$^X</kbd> | | Kill job named *foo*.
| <kbd>$P</kbd> | <kbd>:CONTINUE</kbd> | Resume current job.
| <kbd>^P</kbd> | <kbd>:PROCED</kbd> | Run current job in the background.