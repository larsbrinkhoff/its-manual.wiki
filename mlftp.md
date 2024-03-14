`mlftp` is a new file transfer running on the host.  It's using the [[Chaos network|Chaosnet]], so the `cbridge` program must be running.  The program is found in the `tools/chaosnet-tools` subdirectory.

Usage:

`mlftp -r` \<_host_> \<_ITS file_> \<_host file_>  
Read the _ITS file_ and save it as _host file_.

`mlftp -w` \<_host_> \<_ITS file_> \<_host file_>  
Write the _ITS file_ with the contents of _host file_.

The _host_ argument is a Chaosnet host name, or an octal node number.

On the host side, the files are stored using the "ITS evacuate" format which is the normal way to store ITS files as 8-bit bytes.  Note that text file line endings are single newline characters.  If you want to have 1:1 mapping with CR LF line endings, use the `-Wascii` option.