# Rede empresarial · sede e duas filiais

Projeto em GNS3 2.2 de uma rede com uma sede e duas filiais. Tem quatro routers (sede, filial A, filial B e um ISP simulado), quatro switches, um router Cisco IOS só para fazer de servidor DHCP e sete PCs em VPCS. Não está ligado à Internet real, o "lado de fora" é o ISP simulado.

As três ligações WAN passam todas pelo mesmo switch, mas cada uma vai numa VLAN 802.1Q diferente até ao router da sede e tem a sua própria /30.

O relatório completo está em [Relatorio_Rede_Empresarial_GNS3.pdf](Relatorio_Rede_Empresarial_GNS3.pdf).

## Topologia

```mermaid
flowchart LR
  A["Filial A · VLAN 110/120"] --- R1["Router A"]
  B["Filial B · VLAN 210/220"] --- R2["Router B"]
  R1 --- WAN["Switch WAN · VLAN 101/102/901"]
  R2 --- WAN
  WAN --- HQ["R-SEDE · OSPF e PAT"]
  WAN --- ISP["R-ISP · DHCP externo"]
  ISP --- EXT["PC externo simulado"]
  HQ --- LAN["Switch sede · VLAN 10/20/30"]
  LAN --- DHCP["Servidor DHCP central"]
  LAN --- PCS["PCs da sede"]
```

## Como abrir

1. Faz **Code → Download ZIP** e descompacta. A pasta `project-files` tem de ficar ao lado do ficheiro `.gns3`, senão o GNS3 não encontra as configurações.
2. Abre o [Rede-Empresarial.gns3](Rede-Empresarial.gns3) no GNS3 2.2. Os routers correm em Dynamips com a imagem `c3725-advipservicesk9-mz.124-21.image`, que não vem no repositório; tens de ter a tua própria cópia (legítima) instalada no GNS3.
3. Liga todos os nós e espera mais ou menos um minuto. Os PCs têm um `sleep` no arranque e depois pedem IP por DHCP sozinhos, não é preciso escrever nada nas consolas. Os comandos todos de cada equipamento estão em [Comandos_GNS3.md](Comandos_GNS3.md).

## Endereços

| VLAN | Segmento | Rede | Gateway |
|---:|---|---|---|
| 10 | SEDE-ADM | 10.10.10.0/24 | 10.10.10.1 |
| 20 | SEDE-OPS | 10.10.20.0/24 | 10.10.20.1 |
| 30 | SEDE-SERVICOS | 10.10.30.0/24 | 10.10.30.1 |
| 110 | A-ADM | 10.20.10.0/24 | 10.20.10.1 |
| 120 | A-OPS | 10.20.20.0/24 | 10.20.20.1 |
| 210 | B-ADM | 10.30.10.0/24 | 10.30.10.1 |
| 220 | B-OPS | 10.30.20.0/24 | 10.30.20.1 |
| 101 (WAN) | Sede ↔ A | 10.255.0.0/30 | Sede .1; A .2 |
| 102 (WAN) | Sede ↔ B | 10.255.0.4/30 | Sede .5; B .6 |
| 901 (WAN) | Sede ↔ ISP | 198.51.100.0/30 | ISP .1; sede .2 |
| — | Rede externa simulada | 203.0.113.0/24 | 203.0.113.1 |

Algumas notas sobre a tabela:

- O servidor DHCP está em `10.10.30.10`. Em cada pool deixei o .1 a .19 de fora, por isso os PCs recebem a partir do .20.
- Como os PCs estão noutras sub-redes, os gateways das seis VLANs de utilizadores têm um `ip helper-address` a apontar para o servidor.
- O PC externo não usa este servidor: é o R-ISP que lhe dá IP na 203.0.113.0/24, e essa rede não entra no OSPF.
- O OSPF está todo na área 0, com as VLANs locais como passivas. A sede manda a rota predefinida para as filiais e só faz PAT na saída para o ISP.

## Testar

Usei o PC-A-ADM como ponto de partida para quase tudo:

1. `show ip` depois de arrancar. Deve aparecer um IP entre 10.20.10.20 e .254, com gateway 10.20.10.1.
2. `ping 10.10.30.10` para ver se chega ao servidor na sede. Depois vê o IP do PC-B-ADM com `show ip` (nessa consola) e faz ping para ele, para testar filial ↔ filial.
3. `ping 203.0.113.10` para o PC externo. Logo a seguir, no R-SEDE, corre `show ip nat translations` para ver se a tradução aparece (as entradas expiram, não demores muito).
4. No R-SEDE, `show ip ospf neighbor` deve mostrar duas adjacências FULL. No SRV-DHCP, `show ip dhcp binding` mostra quem recebeu o quê.
5. Se quiseres partir alguma coisa de propósito: no SW-FILIAL-A, apontas como está a Ethernet1, mudas essa porta da VLAN 110 para a 999, testas outra vez e depois voltas a pôr na 110.

Atenção: isto é um laboratório para mostrar segmentação e encaminhamento. As VLANs não impedem que Administração e Operações falem uma com a outra (o router encaminha entre elas) e não é suposto ser uma rede pronta para produção.

## Validação no GNS3 2.2.56.1

O que consegui confirmar no GNS3 2.2.56.1:

- Os sete PCs ficaram com IP por DHCP sem eu mexer nas consolas.
- O PC-A-ADM (`10.20.10.20`) chegou ao PC-B-ADM (`10.30.10.20`): 3 respostas em 3.
- O PC-A-ADM chegou ao PC-EXTERNO (`203.0.113.10`): 4 respostas em 5 no primeiro teste, e a sede registou a tradução PAT para `198.51.100.2`.
