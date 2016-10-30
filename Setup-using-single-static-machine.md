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

# Troubleshooting
## Error : `No module named honssh` after installed the requirements using pip
Try adding the PYTHONPATH to the Linux vars:
````
export PYTHONPATH="$PYTHONPATH:/folder/to/honssh"
````
## The connection hangs and reply with no output
1. Copy the SSH banner using telnet (example: `SSH-2.0-OpenSSH_6.7p1 Debian-5+deb8u3`):
  * `telnet 127.0.0.1 22`
  * `exit`
2. Put it into the config file `honssh.cfg` at the var `ssh_banner =`.
## Error : `no matching key exchange method found. Their offer: diffie-hellman-group1-sha1`
Upgrade the requirements using pip:
````
pip install twisted cryptography --upgrade
````