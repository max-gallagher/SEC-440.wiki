# Web and Proxy Redundancy 

![](https://cdn.discordapp.com/attachments/494954275265576972/1154238507947143178/image.png)

## Deliverable 1: Project Plan

- Set up configs networking on HA01 and HA02

- Set up configs and networking on Web02

- Set up OPT configs in Vyos

- Figure out and set up HAproxy and keepalived


## HA01 and HA02


### Netplan


HA01: 

![Screenshot 2023-09-20 221443](https://github.com/max-gallagher/SEC-440/assets/70865313/4b8d52ed-4292-4450-b5d9-ec432dc59b74)

![Screenshot 2023-09-20 221349](https://github.com/max-gallagher/SEC-440/assets/70865313/6d8b1432-ea14-4799-9186-e069810b62ea)


HA02:

![Screenshot 2023-09-20 221851](https://github.com/max-gallagher/SEC-440/assets/70865313/34b6fa7c-3cd6-469b-a4ed-49da8ff1bca9)

![Screenshot 2023-09-20 221859](https://github.com/max-gallagher/SEC-440/assets/70865313/ca1e9f8f-bde9-425d-9ea0-405062df66ea)

## Web02 Config


![Screenshot 2023-09-20 223814](https://github.com/max-gallagher/SEC-440/assets/70865313/96b42687-c79a-49be-8094-372132c627a5)


## OPT Configs in Vyos 

### Vyos1:

set nat source rule 20 description 'NAT-OPT-to-WAN

set nat source rule 20 outbound-interface eth0

set nat source rule 20 source address 10.0.6.0/24

set nat source rule 20 translation address masquerade

set service dns forwarding allow-from 10.0.6.0/24

set service dns forwarding listen-address 10.0.6.1

### Vyos2:

set nat source rule 20 description 'NAT-OPT-to-WAN'

set nat source rule 20 outbound-interface eth0

set nat source rule 20 source address 10.0.6.0/24

set nat source rule 20 translation address masquerade

set service dns forwarding allow-from 10.0.6.0/24

set service dns forwarding listen-address 10.0.6.1

## HAProxy: (as name entails this is on HA01 and HA02)

Install HAProxy: `apt install haproxy`

HAProxy Config: (/etc/haproxy/haproxy.cfg)

Frontend Config: (Just add to the end of the config file)

![Screenshot 2023-09-20 225256](https://github.com/max-gallagher/SEC-440/assets/70865313/857e4581-859a-4c52-b093-2db458eed741)

Backend Config: (Just add to the end of the config file)

![Screenshot 2023-09-20 230233](https://github.com/max-gallagher/SEC-440/assets/70865313/136a0a22-ebeb-4bf8-ad12-c240e66c4286)

## Keepalived (do on both HA01 and HA02)

Install Keepalived: apt-get install keepalive

Keepalived config: /etc/keepalived/keepalived.conf

HA01: 

![Screenshot 2023-09-20 231458](https://github.com/max-gallagher/SEC-440/assets/70865313/29054e02-ce60-438d-980b-959f917585ee)

HA02:

![Screenshot 2023-09-20 231701](https://github.com/max-gallagher/SEC-440/assets/70865313/78dcad5e-7cf5-415f-830c-3c4e86874f4d)


## Final Vyos Configs

set nat destination rule 40 destination address 10.0.17.105

set nat destination rule 40 destination port 80

set nat destination rule 40 inbound-interface eth0

set nat destination rule 40 protocol tcp

set nat destination rule 40 translation address 10.0.6.10

set nat destination rule 40 translation port 80

set nat destination rule 40 description HTTP-to-HA
