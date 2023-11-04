Many activities in ITS involve editing text files.  Traditionally, the primary editor was TECO.  TECO added more and more features during the mid-1970s.  Eventually it was powerful enough to build EMACS on top, and that quickly became most people's favorite editor.  If you already know GNU Emacs or one of its clones, you're in luck: the ITS version is quite close.  If not, you have a choice between learning EMACS or go the traditional route with TECO.  There are also a few less popular editors not covered here; in partular Rmode was popular in the Dynamic Modeling group and brought along to Infocom!

### CREATE

The easiest way to make a new text file, is to use the DDT <kbd>:CREATE</kbd> command with a file name on the command line.  You can then enter text verbatim, ending the file with a <kbd>^C</kbd>.

### TECO

TECO is based on a page-at-a-time model.  This stems from its early days as a paper tape editor: the user would load ("yank") one page of text from the paper tape reader, make necessary edits, and write the finished page on the paper tape punch.  True to its roots, there is no way to back up a page.  For the same reason, TECO has a separate idea about where the input is from, and where the output is going; the user has to explicitly specify both.

TECO commands are entered into a separate buffer and are only executed when double altmode is typed.  Accomplished users can build up a long string of commands to be executed together.

A typical session will look like this:
1. Start TECO: <kbd>TECO^K</kbd> or <kbd>:TECO</kbd>
2. Specify input and output.
   - <kbd>ER</kbd>*file*<kbd>$</kbd> opens *file* for input.
   - <kbd>EW</kbd> prepares for writing output to a temporary file called `_TECO_ OUTPUT`.
3. Load the first page with <kbd>Y</kbd> or the entire file with <kbd>@Y</kbd>.
4. Edit the page, and advance to the next page with <kbd>P</kbd>.
5. Go back to step 4 as long as more pages need editing.
6. Close the output file with <kbd>EE</kbd>*file*<kbd>$</kbd> and exit TECO.

Basic editing commands:

| Command | Function
| --- | ---
| *n* <kbd>R</kbd> | Move cursor left.
| *n*<kbd>C</kbd> | Move cursor right.
| <kbd>0L</kbd> | Beginning of line.
| <kbd>:L</kbd> | End of line.
| *n*<kbd>L</kbd> | Beginning of *n*th line from the current position.
| <kbd>I</kbd>*text*<kbd>$</kbd> | Insert *text*.
| *n* <kbd>D</kbd> | Delete *n* characters to the right.
| -*n* <kbd>D</kbd> | Delete *n* characters to the left.
| <kbd>K</kbd> | Delete to end of line.
| <kbd>S</kbd>*text*<kbd>$</kbd> | Search for *text*.

### ^R Mode

If you type <kbd>^R</kbd> to TECO, you enter the real-time editing mode.  This is an in-between traditional TECO and EMACS.  Normal characters will be inserted and displayed immediately.  The cursor movements are the same as in EMACS: <kbd>^F</kbd>, <kbd>^B</kbd>, <kbd>^N</kbd>, and <kbd>^P</kbd> move forward, back, previous, and next; <kbd>^A</kbd> and <kbd>^E</kbd> goes to the start and end of line.  And deleting with <kbd>^D</kbd>, <kbd>Delete</kbd>, and <kbd>^K</kbd> do familiar things.  You need to exit ^R Mode with <kbd>Altmode</kbd> to do things other than plain editing.

### EMACS

| Command | Function
| --- | ---
| <kbd>^X</kbd><kbd>^F</kbd> *file* <kbd>CR</kbd> | Load file
| <kbd>^X</kbd><kbd>^S</kbd> *file* <kbd>CR</kbd> | Save file
| <kbd>^X</kbd><kbd>^C</kbd> | Exit (but don't kill emacs)
| <kbd>^F</kbd> | Move cursor right (forward)
| <kbd>^B</kbd> | Move cursor left (backward)
| <kbd>^A</kbd> | Beginning of line
| <kbd>^E</kbd> | End of line
| <kbd>^N</kbd> | Go to next line
| <kbd>^P</kbd> | Go to previous line
| <kbd>^D</kbd> | Delete character to the right
| <kbd>DEL</kbd> | Delete character to the left
| <kbd>^K</kbd> | Delete to end of line

### IMEDIT

IMEDIT is an editor using the [[Imlac computers]].  It loads the text file, one page at a time, into the Imlac memory for editing there.  See [[IMEDIT basics]].