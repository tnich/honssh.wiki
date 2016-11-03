# Setup

## Requirements
 * An Operating System (currently only tested on Ubuntu, Debian and OpenBSD)
 * Python 2.7
 * Twisted (python-twisted)
 * Cryptography (python-cryptography)
 * Docker
 * Docker python (docker-py)
 * GeoIP python (python-geoip)
 * service_identity python

# Running
1. Edit honssh.cfg to your liking
2. Add the ssh banner from your docker image: `ssh_banner = ...`
3. Disable `HONEYPOT STATIC`: `enabled = false`
4. Enable `HONEYPOT DOCKER`: `enabled = true`
5. Enable both `pre-auth` and `post-auth`
6. Set `image = ` to a Docker image that has sshd installed and running like [rastasheep/ubuntu-sshd:14.04](https://hub.docker.com/r/rastasheep/ubuntu-sshd/) (Dont forget to pull the image using `docker pull <image>`)
Tips: If you are using the example docker image, don't forget to change `launch_cmd` to another command because sshd is already running inside the container.
7. Set `honey_port` to the port that the Openssh of the docker image is listening to.
8. Start honssh using:
````
./honsshctrl.sh START
````
> honsshctrl.sh is a shell script (provided by Black September) that runs HonSSH in the background using twistd. Use 'honsshctrl.sh HELP' for more options.

You can also run it manually with more configuration options. For example, to run in the foreground use:

    twistd -y honssh.tac -p honssh.pid -n

# Troubleshooting
## Error: `TypeError: generate_private_key() got an unexpected keyword argument 'backed'`
Twisted developers made a typo from the 16.0.0 version, you have to replace the word `backed` to `backend` at the line 121 of the file `/usr/local/lib/python2.7/dist-packages/twisted/conch/scripts/ckeygen.py`.

Related issue: https://github.com/tnich/honssh/issues/85
## Error : `No module named honssh` after installed the requirements using pip
Try adding the PYTHONPATH to the Linux vars:
````
export PYTHONPATH="$PYTHONPATH:/folder/to/honssh"
````
Related comment: https://github.com/tnich/honssh/issues/73#issuecomment-257159325
## The connection hangs and reply with no output
1. Copy the SSH banner using telnet (example: `SSH-2.0-OpenSSH_6.7p1 Debian-5+deb8u3`):
  * `telnet 127.0.0.1 22`
  * `exit`
2. Put it into the config file `honssh.cfg` at the var `ssh_banner =`.
Related comment: https://github.com/tnich/honssh/issues/81#issuecomment-257154859
## Error : `no matching key exchange method found. Their offer: diffie-hellman-group1-sha1`
Upgrade the requirements using pip:
````
pip install twisted cryptography --upgrade
````
Related comment: https://github.com/tnich/honssh/issues/73#issuecomment-257158700