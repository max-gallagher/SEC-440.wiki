[[Week 1]]

## Vyos 1 Config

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

## Vyos 2 Config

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

