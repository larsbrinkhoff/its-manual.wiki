# DDT debugging newbie guide

Notes where exec DDT differs from timesharing DDT.

| Command | Timesharing DDT | Exec DDT
| --- | --- | ---
| *file*<kbd>^K</kbd> | Start program without symbols loaded | N/A
| *file*<kbd>$^K</kbd> | Start program with symbols loaded | N/A
| <kbd>^Z</kbd> | Suspend program | N/A
| <kbd>$P</kbd> | Continue
| <kbd>$^K</kbd> | Load symbols | N/A
| *name*<kbd>$J</kbd> | Create job named *name* | N/A
| <kbd>$L</kbd>*file* | Load *file* into current job, including symbols | N/A
| <kbd>$^X.</kbd> | Kill current job | N/A
| <kbd>$G</kbd> | Run program from start
| <kbd>$0G</kbd> | Set PC to starting address; do not start | N/A
| *n*<kbd>$B</kbd> | Set breakpoint at *n*
| <kbd>$B</kbd> | Remove breakpoint at current location | Remove all breakpoints
| <kbd>$</kbd>*n*<kbd>B</kbd> | Address to breakpoint *n* information | Also removes breapoint *n*
| <kbd>.$B</kbd> | Set breakpoint at current location
| <kbd>.</kbd> | Current location
| <kbd>$.</kbd> | Current value of PC
| <kbd>$Q</kbd> | Last printed quantity
| *n*<kbd>/</kbd> | Open location *n* symbolically (show instructions and symbols)
| <kbd>/</kbd> | Open $Q
| <kbd>^J</kbd> | Open next location
| <kbd>^</kbd> | Open previous location
| *n*<kbd>[</kbd> | Open location *n* numerically
| <kbd>=</kbd> | Print $Q numerically
| <kbd>_</kbd> | Print $Q as a symbol
| <kbd>'</kbd> | Print $Q as six SIXBIT characters
| <kbd>"</kbd> | Print $Q as five ASCII characters
| <kbd>#</kbd> | Print $Q as one ASCII character | N/A
| <kbd>^N</kbd> | Single step | KS10 only
| <kbd>$^N</kbd> | Stop at next instruction (skip over calls) | Not on KS10
