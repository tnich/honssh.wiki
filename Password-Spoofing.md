### Description
As HonSSH is sat between the attacker and the honeypot, HonSSH has the ability to modify SSH packets in transit.

The idea behind password spoofing is to change the wrong password that an attacker gave, into the correct password and allow them to log in.

Password spoofing in HonSSH can now support multiple users and two different password mechanisms - fixed and random.
  * Fixed - you supply a list of passwords that you wish to be allowed.
  * Random - you supply a percentage value and HonSSH will randomly allow certain passwords though.

### Configuration
To enable password spoofing:
  1. In honssh.cfg find the section called PASSWORD SPOOFING and set enabled to true
  1. Make sure users_conf is pointing to your users.cfg file

#### Users.cfg
A user can be defined in users.cfg by creating a section with the username:

    [root]

Each section must contain the actual password for the account:

    [root]
    real_password = toor

To provide a list of fake passwords that you wish to spoof:

    [root]
    real_password = toor
    fake_passwords = fakePass1, fakePass2, fakePass3

This will allow anyone to log in as root using the passwords fakePass1, fakePass2 and fakePass3.

Or to have the attackers log in with a random chance use:

    [root]
    real_password = toor
    random_chance = 25

This will allow anyone to log in as root using any password 25% of the time. 

### Output
When someone logs in using a spoof password, the details are stored in logs/spoof.log by default.
If someone else comes along and logs in with that same password we can correlate this IP address with previous IP addresses that have used that password. HonSSH logs this as a potential link between IP addresses in the text logs. 