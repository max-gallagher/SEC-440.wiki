
# **Vyos 1 Config**

### High Availability VRRP

set high-availability vrrp group WAN interface eth0

set high-availability vrrp group WAN address 10.0.17.105/24

set high-availability vrrp group WAN priority 200

set high-availability vrrp group WAN vrid 155

set high-availability vrrp group LAN address 10.0.5.1/24

set high-availability vrrp group LAN interface eth1

set high-availability vrrp group LAN priority 200

set high-availability vrrp group LAN vrid 10

set high-availability vrrp group OPT address 10.0.6.1/24

set high-availability vrrp group OPT interface eth2

set high-availability vrrp group OPT priority 200

set high-availability vrrp group OPT 20

## Interfaces

set interfaces ethernet eth0 address 10.0.17.15/24

set interfaces ethernet eth0 description WAN

set interfaces ethernet eth1 address 10.0.5.2/24

set interfaces ethernet eth1 description LAN

set interfaces ethernet eth2 address 10.0.6.2/24

set interfaces ethernet eth2 description OPT

## NAT Rules

set nat source rule 10 description 'NAT-LAN-to-WAN'

set nat source rule 10 outbound-interface eth0

set nat source rule 10 source address 10.0.5.0/24

set nat source rule 10 translation address masquerade

set nat destination rule 20 description HTTP-to-WEB01

set nat destination rule 20 destination port 80

set nat destination rule 20 inbound-interface eth0

set nat destination rule 20 protocol TCP

set nat destination rule 20 translation address 10.0.5.100

set nat destination rule 20 translation port 80

set nat destination rule 30 description SSH-to-WEB01

set nat destination rule 30 destination port 22

set nat destination rule 30 inbound-interface eth0

set nat destination rule 30 protocol tcp

set nat destination rule 30 translation address 10.0.5.100

set nat destination rule 30 translation port 22

## DNS and SSH

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set service dns forwarding allow-from 10.0.5.0/24

set service dns forwarding listen-address 10.0.5.1

set service dns forwarding system

set service ssh listen-address 0.0.0.0

set system host-name 'max-vyos1'

set system name-server 10.0.17.2


# **Vyos 2 Config**

### High Availability VRRP

set high-availability vrrp group WAN interface eth0

set high-availability vrrp group WAN address 10.0.17.105/24

set high-availability vrrp group WAN priority 100

set high-availability vrrp group WAN vrid 155

set high-availability vrrp group LAN address 10.0.5.1/24

set high-availability vrrp group LAN interface eth1

set high-availability vrrp group LAN priority 100

set high-availability vrrp group LAN vrid 10

set high-availability vrrp group OPT address 10.0.6.1/24

set high-availability vrrp group OPT interface eth2

set high-availability vrrp group OPT priority 100

set high-availability vrrp group OPT 20

## Interfaces

set interfaces ethernet eth0 address 10.0.17.75/24

set interfaces ethernet eth0 description WAN

set interfaces ethernet eth1 address 10.0.5.3/24

set interfaces ethernet eth1 description LAN

set interfaces ethernet eth2 address 10.0.6.3/24

set interfaces ethernet eth2 description OPT

## NAT Rules

et nat source rule 10 description 'NAT-LAN-to-WAN'

set nat source rule 10 outbound-interface eth0

set nat source rule 10 source address 10.0.5.0/24

set nat source rule 10 translation address masquerade

set nat destination rule 20 description HTTP-to-WEB01

set nat destination rule 20 destination port 80

set nat destination rule 20 inbound-interface eth0

set nat destination rule 20 protocol TCP

set nat destination rule 20 translation address 10.0.5.100

set nat destination rule 20 translation port 80

set nat destination rule 30 description SSH-to-WEB01

set nat destination rule 30 destination port 22

set nat destination rule 30 inbound-interface eth0

set nat destination rule 30 protocol tcp

set nat destination rule 30 translation address 10.0.5.100

set nat destination rule 30 translation port 22

## DNS and SSH

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set service dns forwarding allow-from 10.0.5.0/24

set service dns forwarding listen-address 10.0.5.1

set service dns forwarding system

set service ssh listen-address 0.0.0.0

set system host-name 'max-vyos2'

set system name-server 10.0.17.2



# 2FA Set-Up

Link with instructions:  https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-8

### Commands/Guide:

sudo yum search epel

sudo yum install epel-release

sudo yum install google-authenticator qrencode-libs

yum install google-authenticator

google-authenticator

**Take out your phone and open the google authenticator app, from here add a authenticator by entering the code shown below the QR code**

**After this you will be asked some configuration questions you can say yes to all of these, only one to really b e careful with is the one asking if you want the last 3 tokens to stay usable as this weakens security**

sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak

sudo nano /etc/pam.d/sshd

**Add this to the bottom of the file** "auth       required     pam_google_authenticator.so"

sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

sudo nano /etc/ssh/sshd_config

**Change the "ChallengeResponseAuthentication from no to yes**

**2FA should be set up properly now, to test try to ssh into the box from one of the xubuntu boxes**


# Reflection

This was a very interesting lab for me as it really forced me to get back into things which made me feel like this was perfect for a first assignment. The main struggle I had was that for some reason my vyos2 box would occasionally delete configurations at what seems like random so there were multiple times that stuff would just randomly stop working and I would have no clue why


# Video

https://drive.google.com/file/d/1RTSrLA_u1O8nUQWTjwdgq_9F44Xhi-Xy/view?usp=sharing