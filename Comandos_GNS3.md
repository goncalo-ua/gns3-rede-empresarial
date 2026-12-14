# GNS3 | Rede empresarial: comandos por equipamento

Configurações de arranque do laboratório. Os blocos IOS mostram a configuração gravada; se a estiveres a reconstruir pela consola de um router limpo, entra com `enable` e `configure terminal`, aplica o bloco e guarda com `copy running-config startup-config`.

O servidor da sede entrega endereços aos seis PCs internos e os routers encaminham os pedidos com `ip helper-address`. O R-ISP serve apenas o PC da rede externa simulada. Os gateways e o servidor têm endereços fixos. Os testes de conflito DHCP por ping foram desativados neste laboratório isolado para evitar que os VPCS esgotem a espera; não é uma recomendação para produção.

## R-SEDE

```text
!
!
!
!
!
hostname R-SEDE
no ip domain lookup
ip cef
!
interface FastEthernet0/0
 description TRUNK LAN
 no ip address
 no shutdown
!
interface FastEthernet0/0.10
 description SEDE-ADM
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0
 ip helper-address 10.10.30.10
 ip nat inside
 no shutdown
!
interface FastEthernet0/0.20
 description SEDE-OPS
 encapsulation dot1Q 20
 ip address 10.10.20.1 255.255.255.0
 ip helper-address 10.10.30.10
 ip nat inside
 no shutdown
!
interface FastEthernet0/0.30
 description SEDE-SERVICOS
 encapsulation dot1Q 30
 ip address 10.10.30.1 255.255.255.0
 ip nat inside
 no shutdown
!
interface FastEthernet0/1
 description TRUNK WAN
 no ip address
 no shutdown
!
interface FastEthernet0/1.101
 description WAN FILIAL A
 encapsulation dot1Q 101
 ip address 10.255.0.1 255.255.255.252
 ip nat inside
 ip ospf network point-to-point
 no shutdown
!
interface FastEthernet0/1.102
 description WAN FILIAL B
 encapsulation dot1Q 102
 ip address 10.255.0.5 255.255.255.252
 ip nat inside
 ip ospf network point-to-point
 no shutdown
!
interface FastEthernet0/1.901
 description WAN ISP SIMULADO
 encapsulation dot1Q 901
 ip address 198.51.100.2 255.255.255.252
 ip nat outside
 no shutdown
!
router ospf 10
 router-id 1.1.1.1
 passive-interface default
 no passive-interface FastEthernet0/1.101
 no passive-interface FastEthernet0/1.102
 network 10.10.10.0 0.0.0.255 area 0
 network 10.10.20.0 0.0.0.255 area 0
 network 10.10.30.0 0.0.0.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.4 0.0.0.3 area 0
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 198.51.100.1
access-list 10 permit 10.10.0.0 0.0.255.255
access-list 10 permit 10.20.0.0 0.0.255.255
access-list 10 permit 10.30.0.0 0.0.255.255
ip nat inside source list 10 interface FastEthernet0/1.901 overload
!
line con 0
 logging synchronous
!
end
```

## R-FILIAL-A

```text
!
!
!
!
!
hostname R-FILIAL-A
no ip domain lookup
ip cef
!
interface FastEthernet0/0
 description TRUNK LAN
 no ip address
 no shutdown
!
interface FastEthernet0/0.110
 description A-ADM
 encapsulation dot1Q 110
 ip address 10.20.10.1 255.255.255.0
 ip helper-address 10.10.30.10
 no shutdown
!
interface FastEthernet0/0.120
 description A-OPS
 encapsulation dot1Q 120
 ip address 10.20.20.1 255.255.255.0
 ip helper-address 10.10.30.10
 no shutdown
!
interface FastEthernet0/1
 description WAN SEDE
 ip address 10.255.0.2 255.255.255.252
 ip ospf network point-to-point
 no shutdown
!
router ospf 10
 router-id 2.2.2.2
 passive-interface default
 no passive-interface FastEthernet0/1
 network 10.20.10.0 0.0.0.255 area 0
 network 10.20.20.0 0.0.0.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
!
line con 0
 logging synchronous
!
end
```

## R-FILIAL-B

```text
!
!
!
!
!
hostname R-FILIAL-B
no ip domain lookup
ip cef
!
interface FastEthernet0/0
 description TRUNK LAN
 no ip address
 no shutdown
!
interface FastEthernet0/0.210
 description B-ADM
 encapsulation dot1Q 210
 ip address 10.30.10.1 255.255.255.0
 ip helper-address 10.10.30.10
 no shutdown
!
interface FastEthernet0/0.220
 description B-OPS
 encapsulation dot1Q 220
 ip address 10.30.20.1 255.255.255.0
 ip helper-address 10.10.30.10
 no shutdown
!
interface FastEthernet0/1
 description WAN SEDE
 ip address 10.255.0.6 255.255.255.252
 ip ospf network point-to-point
 no shutdown
!
router ospf 10
 router-id 3.3.3.3
 passive-interface default
 no passive-interface FastEthernet0/1
 network 10.30.10.0 0.0.0.255 area 0
 network 10.30.20.0 0.0.0.255 area 0
 network 10.255.0.4 0.0.0.3 area 0
!
line con 0
 logging synchronous
!
end
```

## R-ISP

```text
!
!
!
!
!
hostname R-ISP
no ip domain lookup
ip cef
!
interface FastEthernet0/0
 description WAN CLIENTE
 ip address 198.51.100.1 255.255.255.252
 no shutdown
!
interface FastEthernet0/1
 description REDE EXTERNA SIMULADA
 ip address 203.0.113.1 255.255.255.0
 no shutdown
!
!
service dhcp
ip dhcp ping packets 0
ip dhcp excluded-address 203.0.113.1 203.0.113.9
ip dhcp pool REDE-EXTERNA
 network 203.0.113.0 255.255.255.0
 default-router 203.0.113.1
 lease 1
!
line con 0
 logging synchronous
!
end
```

## SRV-DHCP

```text
!
!
!
!
!
hostname SRV-DHCP
no ip domain lookup
ip cef
!
interface FastEthernet0/0
 description VLAN 30 - SERVICOS
 ip address 10.10.30.10 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.10.30.1
service dhcp
ip dhcp ping packets 0
ip dhcp excluded-address 10.10.10.1 10.10.10.19
ip dhcp excluded-address 10.10.20.1 10.10.20.19
ip dhcp excluded-address 10.20.10.1 10.20.10.19
ip dhcp excluded-address 10.20.20.1 10.20.20.19
ip dhcp excluded-address 10.30.10.1 10.30.10.19
ip dhcp excluded-address 10.30.20.1 10.30.20.19
!
ip dhcp pool SEDE-ADM
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
 lease 1
!
ip dhcp pool SEDE-OPS
 network 10.10.20.0 255.255.255.0
 default-router 10.10.20.1
 lease 1
!
ip dhcp pool A-ADM
 network 10.20.10.0 255.255.255.0
 default-router 10.20.10.1
 lease 1
!
ip dhcp pool A-OPS
 network 10.20.20.0 255.255.255.0
 default-router 10.20.20.1
 lease 1
!
ip dhcp pool B-ADM
 network 10.30.10.0 255.255.255.0
 default-router 10.30.10.1
 lease 1
!
ip dhcp pool B-OPS
 network 10.30.20.0 255.255.255.0
 default-router 10.30.20.1
 lease 1
!
line con 0
 logging synchronous
!
end
```

## Switches integrados do GNS3

Não têm consola IOS. Clica com o botão direito → **Configure** → **Ports**. **Access** leva uma só VLAN ao dispositivo ligado; **Dot1Q** transporta várias VLANs no mesmo cabo. VLAN 1 é a nativa nos trunks e não transporta tráfego de utilizadores neste laboratório.

| Switch | Ethernet0 | Ethernet1 | Ethernet2 | Ethernet3 | Ethernet4–7 |
|---|---|---|---|---|---|
| SW-SEDE | Dot1Q, nativa 1 | Access 10 | Access 20 | Access 30 | Access 999 |
| SW-WAN | Dot1Q, nativa 1 | Access 101 | Access 102 | Access 901 | Access 999 |
| SW-FILIAL-A | Dot1Q, nativa 1 | Access 110 | Access 120 | Access 999 | Access 999 |
| SW-FILIAL-B | Dot1Q, nativa 1 | Access 210 | Access 220 | Access 999 | Access 999 |

As portas em VLAN 999 estão sem ligação.

## PCs (VPCS)

O ficheiro `startup.vpc` de cada PC executa estes comandos. O `sleep` dá tempo ao IOS para arrancar e ao OSPF para subir.

### PC-EXTERNO

```text
set pcname PC-EXTERNO
sleep 32
ip dhcp
```

### PC-A-ADM

```text
set pcname PC-A-ADM
sleep 35
ip dhcp
```

### PC-B-ADM

```text
set pcname PC-B-ADM
sleep 38
ip dhcp
```

### PC-SEDE-ADM

```text
set pcname PC-SEDE-ADM
sleep 41
ip dhcp
```

### PC-A-OPS

```text
set pcname PC-A-OPS
sleep 44
ip dhcp
```

### PC-B-OPS

```text
set pcname PC-B-OPS
sleep 47
ip dhcp
```

### PC-SEDE-OPS

```text
set pcname PC-SEDE-OPS
sleep 50
ip dhcp
```

## Comandos de diagnóstico

- No PC: `show ip`, `ip dhcp` (repete o pedido), `ping 10.10.30.10 -c 3` (servidor central a partir de um PC interno).
- Na sede e filiais: `show ip interface brief`, `show ip ospf neighbor` e `show ip route`.
- No servidor DHCP e no ISP: `show ip dhcp binding`.
- Na sede, depois de um ping interno para o IP do PC externo: `show ip nat translations`.
