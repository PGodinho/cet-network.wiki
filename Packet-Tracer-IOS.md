# [Router Network](https://router-network.com/)

# [CISCO IOS](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/configuration/15mt/fundamentals-15-mt-book/cf-cli-basics.html)

Router>enable

## Acesso administrativo

Router#configure terminal

Router(config)#

### Nome

Router(config)#hostname _nameDoHost_

### [Banner](https://networklessons.com/cisco/ccie-routing-switching/how-to-configure-cisco-ios-banners)

#### Mensagem

Router(config)#banner motd #mensagem# [ex: Acesso reservado a utilizadores autorizados]

### Segurança

#### Administrador

Router(config)#enable secret _passw0rd_

Router(config)#exit

#### Consola

Router#configure terminal

Router(config)#

Router(config)#line console 0

Router(config-line)#password password (consola)

Router(config-line)#logging synchronous

Router(config-line)#history size 0

Router(config-line)#exit

Router(config)#

Router(config)#service password-encryption

---

## Configurar portas

Router#configure terminal

Router(config)#

Router(config)#interface _g0/0_

Router(config-if)#

Router(config-if)#ip address _192.168.1.254 255.255.255.0_ -->Depende da arquitetura de rede

Router(config-if)#no shutdown

Router(config-if)# exit

--

Router(config)#interface _g0/1_

Router(config-it)#

Router(config-it)#ip address _10.10.10.254 255.255.255.0_ -->Depende da arquitetura de rede

Router(config-it)#no shutdown

---

## RIP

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

# NAT

## [Network address translation](https://en.wikipedia.org/wiki/Network_address_translation)

# ARP

## [Address Resolution Protocol](https://en.wikipedia.org/wiki/Address_Resolution_Protocol)

TESTE IOS code

```ios
!version 15.1no service timestamps log datetime msecno service timestamps debug datetime msecservice password-encryption!hostname RT-VodaXone!!!enable secret 5 11mERr$M.zlMe3WU04pcsWmJfsTB0!!!!!!ip cefno ipv6 cef!!!!license udi pid CISCO1941/K9 sn FTX1524PGFW-!!!!!!!!!!!spanning-tree mode pvst!!!!!!interfaceGigabitEthernet0/0 ip address192.168.1.254255.255.255.0 duplexauto speedauto!interfaceGigabitEthernet0/1 ip address1.1.1.254255.255.255.0 duplexauto speedauto!interface Vlan1 no ip address shutdown!router rip version 2 network1.0.0.0 network192.168.1.0!ip classless!ip flow-export version 9!!!no cdp run!banner motd #----RT-VodaXone----ACESSO RESTRITO----#!!!!line con 0 history size 0 password 7 082243401A160916 logging synchronous!line aux 0!line vty 0 4 exec-timeout 120 0 password 7 08354942071C11 logging synchronous login history size 3line vty 5 15 exec-timeout 120 0 password 7 08354942071C11 logging synchronous login history size 3!!!end
```
