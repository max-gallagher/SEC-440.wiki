

## Instance Config:

Security Group: launch-wizard-2

VPC: vpc-0cd2b8697427b7edb

Subnet subnet-09989e9a211256f90

IpV4: ec2-54-85-72-64.compute-1.amazonaws.com

Keypair: AWS-WireGuard

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/dfb8b5dc-93ee-4bc5-887e-d8d587861f0a)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/82c2cd8b-f8bc-4a48-91a6-7afd6071005d)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/af1ae919-66aa-440e-8783-1f7dfb9fad5c)

## SSH into Instance for xubuntu-LAN

Download Keyfile from Google Drive or FTP it to the box (I used google drive)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/b9c1753c-00c3-411b-b044-b5611faf778b)

Before being able to ssh in you will be told that there is not enough security on the key so run the command `chmod 400 "name of key".pem`

SSH into the box

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/23b2a9d8-0ced-442f-9d52-59e20e074661)


## Wireguard Setup AWS

### Install Wireguard

sudo apt-get update 

sudo apt-get install wireguard 

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/a71579e3-63e4-497d-a571-f3b878058cb6)

### Setup Keypair

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/c8a417ab-0f44-4c15-b0c1-259e5b5aa4ef)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/b9148505-951f-4ed8-8af3-b90958b15931)

### Config Interface

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/1675a404-4fd8-442f-9fa0-a03c25480565)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/159c7eb1-ceff-4ce0-afed-d1f0a13f20e1)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/0e8e8988-c946-4cce-a2fd-7589169adbe4)

## Save config

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/a6f8b4da-a85f-4379-a654-3cd9a618714a)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/3e266abe-e5d4-4c7a-ba2c-7b6d67fbe386)

## Wireguard Setup xubuntu-LAN

### Install Wireguard

sudo apt-get update 

sudo apt-get install wireguard 

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/32d510d7-6ab3-4319-8367-5dcf20427b9f)

### Setup Keypair

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/7c4100b0-cff0-4746-b261-eb944dd12bd9)

### Config Interface

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/641204c4-1d7b-43e7-a69f-7facf5ca8996)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/e38c739a-4531-4a97-91b4-e542517f157d)

## Save config

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/11618cb7-47ba-4fa5-b098-9693c0c15654)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/205155f4-8484-49df-925e-ad21f37239f5)

## Update Security Group

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/0ea1babc-dfa3-4858-888f-14f7f3401e35)

## Starting Wireguard

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/1cdfca5c-2d3c-48c6-92b0-670d8d389f6e)

### Connectivity Test 1: SSH

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/4f5ec0b8-84f9-403e-930e-074a9cee1b14)

### Apache

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/cc030f53-09f6-45ab-bc91-5a35f451e96b)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/16c2676d-693d-42f8-b505-ddd4aa3ea69d)

## Connectivity Test #2: Connecting to Apache 

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/5deba0a5-c94d-4560-bbf5-e72081d4e5ec)

## IP table/accessing 10.0.6.0/24 

AWS wg0.conf

- Add 10.0.6.0/24 to list of allowed ips

- Add PostUp and PostDown configs

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/8e7747c4-8b22-4214-8b73-6958e64b373b)

XubuntuLAN wg0.conf

- Add PostUp and PostDown configs

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/5dfc455a-5806-4c05-b264-c5a59da0f47a)

## Connectivity Test #3: Connection to 10.0.6.10

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/24ab3426-07fb-4744-9ce2-d1d51e2660ec)


