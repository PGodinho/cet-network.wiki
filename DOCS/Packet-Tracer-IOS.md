# [CISCO IOS](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/configuration/15mt/fundamentals-15-mt-book/cf-cli-basics.html)

### [VSC Cisco IOS Syntax](https://marketplace.visualstudio.com/items?itemName=jamiewoodio.cisco)

## [Meraki](https://documentation.meraki.com/)

## [Router Network](https://router-network.com/)

```shell
Router>enable
```

## ADMIN Accesss

Acesso administrativo

```shell
reload (startup-config)
```

```shell
Router#configure terminal
```

```shell
Router(config)#
```

### NAME

Nome

```shell
Router(config)#hostname nameDoHost
```

### [Banner](https://networklessons.com/cisco/ccie-routing-switching/how-to-configure-cisco-ios-banners)

#### Mensagem

```shell
Router(config)#banner motd #mensagem# [ex: Acesso reservado a utilizadores autorizados]
```

```shell
Router(config)#interface FastEthernet0/1
```

```shell
Router(config-if)#description #####
```

```shell
Router#show interfaces
```

### Segurança

#### Administrador

```shell
Router(config)#enable secret Passw0rd.
```

```shell
Router(config)#exit
```

#### Consola

```shell
Router#configure terminal
```

```shell
Router(config)#
```

```shell
Router(config)#line console 0
```

```shell
Router(config-line)#password password (consola)
```

```shell
Router(config-line)#logging synchronous
```

```shell
Router(config-line)#history size 0
```

```shell
Router(config-line)#exit
```

```shell
Router(config)#
```

```shell
Router(config)#service password-encryption
```

---

## PORT/IF/CONFIG

```shell
Configurar portas
```

```shell
Router#configure terminal
```

```shell
Router(config)#
```

```shell
Router(config)#interface g0/0
```

Router(config-if)#

Router(config-if)#ip address _192.168.1.254 255.255.255.0_ 	#-->Depende da arquitetura de rede

Router(config-if)#no shutdown

Router(config-if)# exit

--

Router(config)#interface _g0/1_

Router(config-it)#

Router(config-it)#ip address _10.10.10.254 255.255.255.0_ 	#-->Depende da arquitetura de rede

Router(config-it)#no shutdown

---

## [RIP](https://en.wikipedia.org/wiki/Routing_Information_Protocol) ( *Routing Information Protocol* )

projetado para redes com tamanho moderado, que utilizam uma tecnologia razoavelmente homogénea

RIP2, é uma evolução do RIP, e destina-se a expandir a quantidade de informação útil carregada nos pacotes e também adicionar uma medida de segurança

---

Router(config)#router rip

Router(config)#version 2

Router(config)#network 192.168.1.0 #rede 1 // no network --> erase

Router(config)#network 145.23.23.0 #rede 2

---

## Telnet Config

Router->enable

Router->configure terminal

Router(config)#line vty 0 15 #abre 16 ligações

Router(config)#line vty

Router(config-line)#password _telnet_

Router(config-line)#logging synchronous

Router(config-line)#history size 15

Router(config-line)#exec-timeout 120 #segundos

Router(config-line)#exit

---

## SSH Config

Router>

Router>enable

Router#configure terminal

Router(config)#hostname RT-FSociety

Router(config)#ip domain-name fsociety.net

Router(config)#crypto key generate rsa

Router(config)#ip ssh time-out 60 (segundos)

Router(config)#ip ssh authentication-retries 2

Router(config)#username *admi*n privilege 15 secret _cisco_

Router(config)#line vty 0 15

Router(config-line)#login local

Router(config-line)#transport input ssh

Router(config-line)#exit

Router(config)#exit

Router#copy running-config startup-config

Router#show running-config

Router#exit

---

## Save Settings

Router#

Router#show running-config

Router#show startup-config

Router#copy running-config startup-config

## [VLAN](https://pt.wikipedia.org/wiki/Virtual_LAN)

### [Cofigurar VLAN&#39;s](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/sw/5_x/nx-os/layer2/configuration/guide/Cisco_Nexus_7000_Series_NX-OS_Layer_2_Switching_Configuration_Guide_Release_5-x_chapter4.html)

Switch>enable

Switch>configure terminal

Switch(config)#interface vlan 1

Switch(config)#ip address 192.168.1.100 255.255.255.0

Switch(config)#no shutdown

Switch(config)#ip default-gateway ##.##.##.##

Switch(config)#show vlan

Switch#configure terminal

Switch(config)#interface f0/1

Switch(config-if)#switchport mode access

Switch(config-if)#switchport access vlan 10

Switch(config-if)#exit

Switch(config)#interface range f0/11-14

Switch(config-if-range)#switchport mode access

Switch(config-if-range)#switchport access vlan 20

Switch(config-if)#switchport mode trunk allow vlan 10

Switch(config-if)#switchport mode trunk allow vlan add 20

## [VOIP](https://pt.wikipedia.org/wiki/Voz_sobre_IP)

### [Packet Tracer 8.1.1 tutorial - IP telephony basic configuration](https://www.packettracernetwork.com/tutorials/voipconfiguration.html)

Router

Router>

Router>enable

Router#configure terminal

Router(config)#ip dhcp pool VOICE

Router(dhcp-config)#option 150 ip 10.10.10.254 #atribuir som/voz

Router(dhcp-config)#exit

Router(config)#

Router(config)#telephony-service

Router(config-telephony)#max-dn 3 #n.º de telefones

Router(config-telephony)#max-ephones 3 #Qtd de telefones fisicos

Router(config-telephony)#ip source-address 10.10.10.254 port 2000

Router(config-telephony)#auto assign 1 to 3

Router(dhcp-telephony)#exit

--

ephone-dn 1

number 1002

Switch

int range f0/1-3

switchport voice vlan 1

---

# [Debug](https://study-ccna.com/debug-command/)

Router#debug ip rip [debug ip icmp] [debug all]

Router#no debug ip rip

---

# [TCP/IP](https://pt.wikipedia.org/wiki/Endere%C3%A7o_IP)

## [Transmission Control Protocol](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)

## [Internet Protocol](https://en.wikipedia.org/wiki/Internet_Protocol)

---

# [DHCP](https://pt.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol)

## [Dynamic Host Configuration Protocol](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol)

Router>enable

Router(config)#configure terminal

Router(config)#ip dhcp pool DHCPSERVER

Router(dhcp-config)#network 10.10.10.0 255.255.255.0

Router(dhcp-config)#default-router 10.10.10.254

Router(dhcp-config)#dns-server 30.30.30.30

Router(dhcp-config)#exit

Router(config)#exit

# NTP

Router>enable

Router(config)#configure terminal

Router(config)#ntp server xx.xx.xx.xx

Router(config)#exit

Router#copy running-config startup-config

Destination filename [startup-config]?

Router#write

SHOW Options:

Router#show ntp status

Router#show ntp associations

Router#show clock

Router#show detail

# [Set Clock Rate on Router&#39;s Serial Interface](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book/ir-c2.html)

## DTE (Data Terminating Equipment)

DTE devices are computers, routers and bridges. Slaves

## DCE (Data Circuit Terminating Equipment)

Equipment or devices which provide clocking to other devices. Master

---

Router>enable

Router#(config-if)# clock rate 64000

---

# NAT

## [Network address translation](https://en.wikipedia.org/wiki/Network_address_translation)

# ARP

## [Address Resolution Protocol](https://en.wikipedia.org/wiki/Address_Resolution_Protocol)

# [FireWall - Router](https://www.cisco.com/c/en/us/td/docs/routers/access/1800/1801/software/configuration/guide/scg/firewall.html)

ACL Rules STD - Reverse Mask

0.0.0.0 Host

0.0.0.255 NETWORK

---

RT(config)#access-list 1 deny 192.168.1.0  0.0.0.255

RT(config)#access-list 2 permit 192.168.7.0  0.0.0.255

RT(config)#access-list 2 permit any

RT(config)#int fa 0/0  		(192.168.1.0)

RT(config)#int fa 1/0 		(10.0.0.0)

RT(config-if)#ip access-group 2  out

---

RT# show access-list

---
