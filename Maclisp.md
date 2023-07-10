The ITS Lisp is called Maclisp, or PDP-10 Maclisp if necessary to disambiguate it from Multics Maclisp.  Its direct ancestor is [[PDP-6 LISP]]. It was developed at MIT's Project MAC, which became the MIT Laboratory for Computer Science (LCS). 

MacLisp was descended from the LISP 1.5 dialect. MacLisp differs from Lisp 1.5 in that it includes a _value cell_ to store the dynamic value of variables, whereas Lisp 1.5 use an association list. MacLisp adds support for _reader_ macros, such as ' and # to make cumbersome list structure more easy to read and write. It also added an _autoload_ feature, so that the interpreter could dynamically load functions from the file system.  

The biggest difference from Multics Maclisp is the PDP-10 version does not have a "real" string data type; the PDP-10 Maclisp string is just a symbol with a special property.  The good news is the ''format'' pretty printer function is still available to build strings with complex contents.

Interlisp, Lisp Machine Lisp, NIL, Franz Lisp, Common Lisp, and other lisp dialects were born from MacLisp.  MacLisp isn't in use today, except on emulated systems, having been replaced primarily by Common Lisp.
