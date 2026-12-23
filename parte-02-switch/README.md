# Parte 2: Chegam os funcionários

> **Cenário fictício.** A Contoso é uma empresa imaginária usada em laboratórios. Nenhum endereço, nome ou configuração deste projeto vem de uma rede real.

## Contexto

A Contoso contratou dois funcionários e comprou uma impressora. O cabo direto entre dois PCs da [Parte 1](../parte-01-primeiro-dia/) já não dá conta: agora são quatro PCs e uma impressora, e entra o primeiro **switch** da empresa.

## Objetivo

Entender o que o switch faz e por que ele é o "carteiro da rua":

- como ele aprende em qual porta está cada equipamento (**tabela MAC**);
- o que ele faz com um **broadcast** e com um quadro de destino conhecido;
- por que a porta demora alguns segundos para liberar o tráfego (**STP**);
- os primeiros comandos do **IOS** (o sistema dos equipamentos Cisco);
- o que acontece quando dois equipamentos usam o **mesmo IP**, e como encontrar o culpado.

## Topologia

![Topologia da Parte 2](prints/01-topologia.png)

| Dispositivo | Interface | Porta do SW-01 | Cabo |
|---|---|---|---|
| PC-01 | FastEthernet0 | Fa0/1 | Copper Straight-Through |
| PC-02 | FastEthernet0 | Fa0/2 | Copper Straight-Through |
| PC-03 | FastEthernet0 | Fa0/3 | Copper Straight-Through |
| PC-04 | FastEthernet0 | Fa0/4 | Copper Straight-Through |
| IMP-01 (impressora) | FastEthernet0 | Fa0/5 | Copper Straight-Through |

O cabo agora é **direto**, porque liga dispositivos diferentes (PC e switch). O switch é um **Cisco 2960**, um switch de acesso com 24 portas FastEthernet e 2 GigabitEthernet de uplink.

## Endereçamento

| Dispositivo | IP | Máscara | Gateway |
|---|---|---|---|
| PC-01 | 192.168.1.10 | 255.255.255.0 (/24) | nenhum |
| PC-02 | 192.168.1.20 | 255.255.255.0 (/24) | nenhum |
| PC-03 | 192.168.1.30 | 255.255.255.0 (/24) | nenhum |
| PC-04 | 192.168.1.40 | 255.255.255.0 (/24) | nenhum |
| IMP-01 | 192.168.1.50 | 255.255.255.0 (/24) | nenhum |

Os PCs da Parte 1 continuaram com os mesmos IPs, e a comunicação funcionou sem mudar nada neles: o switch trabalha na **camada 2** e não precisa de IP para entregar os quadros.

## Configuração do switch

A única mudança foi o nome do equipamento, gravado para sobreviver a um reinício:

```
enable
configure terminal
hostname SW-01
end
copy running-config startup-config
```

O resto está com a configuração de fábrica. A configuração completa está em [`configs/SW-01.txt`](configs/SW-01.txt).

## Como testar

1. Abra `02.1-switch-e-pcs.pkt` no **Cisco Packet Tracer 8.2.2** (ou mais novo).
2. No **PC-01** (Desktop → Command Prompt), pingue os outros equipamentos:
   ```
   ping 192.168.1.20
   ping 192.168.1.30
   ping 192.168.1.40
   ping 192.168.1.50
   ```
3. No **SW-01** (aba CLI):
   ```
   enable
   show mac address-table
   ```

**Resultado esperado:** todos os pings respondem, e a tabela MAC mostra os 5 equipamentos, cada um na sua porta.

![Tabela MAC com os 5 equipamentos](prints/02-tabela-mac.png)

## O que observei

- **STP:** ao ligar um cabo, o lado do PC fica verde na hora, mas o lado do switch fica laranja por cerca de 30 segundos. Nesse tempo o switch verifica se o novo cabo não criou um loop (etapas de escuta e aprendizado do Spanning Tree) antes de liberar a porta.
- **O switch só aprende quem fala.** Com os PCs ligados mas sem tráfego, a tabela MAC ficou vazia. Ela é preenchida pelo MAC de **origem** de cada quadro que chega, e cada entrada expira depois de 5 minutos sem tráfego. A tabela mostra quem falou recentemente, não quem está conectado.
- **Flooding × encaminhamento** (modo Simulação, filtros ARP e ICMP): a pergunta do ARP ("quem tem o 192.168.1.40?") é um broadcast, e o switch a enviou para **todas as portas menos a de origem**; os PCs que não eram o destino descartaram. A resposta e o ping seguinte foram **só para a porta certa**, porque o switch já tinha aprendido onde cada um estava.

## Quebrando de propósito: IP duplicado

**1. A proteção na hora de configurar.** Ao dar ao PC-04 o IP da impressora (`192.168.1.50`), o Packet Tracer avisou que o endereço já estava em uso, e o PC-04 ficou sem IP (`0.0.0.0`). Antes de assumir um endereço, o equipamento pergunta à rede se alguém já o usa.

**2. O ponto cego.** Essa proteção só funciona se o dono do IP estiver na rede naquele momento. Com o cabo da impressora desligado, o PC-04 assumiu o `192.168.1.50` sem aviso. Quando a impressora voltou, ela retomou o mesmo IP: **dois equipamentos com o mesmo endereço**, com os cabos verdes.

**3. O ping engana.** O PC-02 pingou o `192.168.1.50` com 0% de perda, mas o `arp -a` mostrou que quem respondia era o **MAC do PC-04**, não o da impressora. Na prática, o usuário mandaria imprimir e nada sairia, mesmo com o ping funcionando.

![Ping funcionando, mas com o MAC do PC-04 respondendo pelo IP da impressora](prints/03-ip-duplicado-arp.png)

**4. Diagnóstico:** IP → MAC → porta → equipamento.

| Passo | Ferramenta | O que mostrou |
|---|---|---|
| 1 | `ping 192.168.1.50` | responde, mas não diz quem respondeu |
| 2 | `arp -a` (no PC-02) | o MAC que responde pelo `.50` (`0002.4ae1.5763`) |
| 3 | `show mac address-table` (no SW-01) | esse MAC está na porta `Fa0/4` |
| 4 | seguir o cabo da `Fa0/4` | o PC-04 é o equipamento com o IP errado |

**5. Corrigi, e continuou falhando.** Com o PC-04 de volta em `192.168.1.40`, o ping do PC-02 para o `.50` passou a dar *Request timed out*. O `arp -a` mostrava o `.40` e o `.50` com o mesmo MAC: o PC-02 ainda guardava a informação velha e mandava os pacotes da impressora para o PC-04, que os descartava. Depois de limpar o cache com `arp -d`, o ping voltou e o `.50` passou a mostrar o MAC da impressora. O mesmo cache velho apareceu no PC-01, que também precisou de `arp -d`.

![Cache ARP velho: o .40 e o .50 com o mesmo MAC depois da correção](prints/04-cache-arp-velho.png)

## O que aprendi

- O switch aprende o mapa da rede enquanto o tráfego passa, pelo MAC de origem, e esquece quem fica em silêncio.
- Broadcast vai para todos; destino conhecido vai só para uma porta. Numa rede grande e plana, todo broadcast chega em todo mundo.
- Toda mudança no IOS vale na hora, mas só sobrevive a um reinício depois de `copy running-config startup-config`.
- Ping com 0% de perda não prova que o pacote chegou no equipamento certo.
- Num conflito de IP, o caminho IP → MAC → porta do switch leva até o equipamento responsável. Um mapa de IPs documentado evitaria o problema.
- Depois de corrigir um IP, outros equipamentos podem continuar com a informação antiga até o cache expirar ou ser limpo.

## Próxima parte

Na **Parte 3**, chega a internet: entram um roteador, o gateway e o DHCP.
