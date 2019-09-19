# SUID binaries

SUID binaries are given special permission, they execute with those permissions instead of the user which executed it.

Ex. If `/bin/xyz` is given special permission to run as root then a non root user may simply execute it and `xyz` will still run as root.

# Sudo -l

Run `sudo -l` command, this will list any binary which current user may run without password.

**Note :** while executing such a binary, fully qualified path should be given.

Ex. `sudo -u <other user> /bin/xyz/abc`.