# Setup

## Requirements
 * An Operating System (currently only tested on Ubuntu, Debian and OpenBSD)
 * Python
 * Twisted (python-twisted)

# Running
Edit honssh.cfg to your liking and start  by running:

    ./honsshctrl.sh START

honsshctrl.sh is a shell script (provided by Black September) that runs HonSSH in the background using twistd. Use 'honsshctrl.sh HELP' for more options.

You can also run it manually with more configuration options. For example, to run in the foreground use:

    twistd -y honssh.tac -p honssh.pid -n
