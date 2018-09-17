Welcome to the unix-and-shell-programming-16CS33 wiki!
COMMAND NAME :mt-gnu
DESCRIPTION :mt performs specified tape operation on a tape drive.This document describes the GNU version of mt ,which is common on many versions of Linux.
        The default tape device to operate on is taken from the file /usr/include/sys/mtio.h when mt is compiled.It can be overridden by giving a device filename in the environment variable TAPE or by  a command line option,which also overrides the environment variable.
        the device must be either a character special file or a remote tape drive.To use tape drive as the archive use a file name that starts with HOSTNAME.
mt syntax : 
mt [-v]  [-f device] [--file=device] [--rsh-command=command] [--version] operation[count]
OPTION:
    -f,--f=device
DESCRIPTION : 
      use device as file name of tape drive to operate on .To use a tape drive on another machine ,use a file name that starts with hostname.The hostname can be preceded by a user name and an @ to access remote tape drive as that user.
OPTION: 
     --rsh-command=command 
DESCRIPTION: 
        notifies mt that it should use command to communicate with remote device instead of /usr/bin/ssh or /usr/bin/rsh      

![](https://github.com/poojamkurugod/unix-and-shell-programming-16CS33/blob/master/Screenshot%20from%202018-09-17%2018-49-19.png)