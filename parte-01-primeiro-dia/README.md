# Parte 1: O primeiro dia da Contoso

> **Cenário fictício.** A Contoso é uma empresa imaginária usada em laboratórios. Nenhum endereço, nome ou configuração deste projeto vem de uma rede real.

## Contexto

A Contoso acabou de abrir: são dois sócios, dois computadores e um cabo. Eles precisam trocar arquivos, ainda sem switch, roteador ou internet.

## Objetivo

Montar a menor rede possível, com dois PCs ligados diretamente, e entender o que é necessário para eles se comunicarem:

- o **cabo certo** para ligar dois dispositivos do mesmo tipo (camada 1);
- um **endereço IP** e uma **máscara** em cada PC, na mesma rede (camada 3);
- o papel do **ARP**, que descobre o endereço físico (MAC) do vizinho antes do primeiro envio (camada 2).

## Topologia

![Topologia da Parte 1](prints/01-topologia.png)

| Dispositivo | Interface | Conectado a | Cabo |
|---|---|---|---|
| PC-01 | FastEthernet0 | PC-02 (FastEthernet0) | Copper Cross-Over |
| PC-02 | FastEthernet0 | PC-01 (FastEthernet0) | Copper Cross-Over |

O cabo cruzado é usado porque os dois equipamentos são do mesmo tipo: ele troca os pares de transmissão e recepção para que o que um PC envia chegue onde o outro escuta.

## Endereçamento

| Dispositivo | IP | Máscara | Gateway |
|---|---|---|---|
| PC-01 | 192.168.1.10 | 255.255.255.0 (/24) | nenhum |
| PC-02 | 192.168.1.20 | 255.255.255.0 (/24) | nenhum |

Os dois PCs estão na mesma rede (`192.168.1.0/24`), por isso conversam direto. O gateway fica em branco porque ainda não existe roteador nem outra rede.

## Como testar

1. Abra `01.1-dois-pcs.pkt` no **Cisco Packet Tracer 8.2.2** (ou mais novo).
2. Clique no **PC-01** → **Desktop** → **Command Prompt**.
3. Rode:
   ```
   ipconfig
   ping 192.168.1.20
   arp -a
   ```

**Resultado esperado:** 4 respostas com 0% de perda, sendo a primeira um pouco mais lenta, e o MAC do PC-02 aparecendo na tabela ARP como `dynamic`.

![ipconfig e ping do PC-01 para o PC-02](prints/02-ping-pc01-pc02.png)

## Quebrando de propósito

Dois defeitos foram provocados (e depois desfeitos) para observar o sintoma de cada um:

| Teste | O que mudou | Link | Ping | Camada do problema |
|---|---|---|---|---|
| A | PC-02 passou para `192.168.2.20` (outra rede) | verde | `Request timed out` | 3: o PC-01 vê que o destino está em outra rede e, sem gateway, nem envia o pacote |
| B | Cabo trocado por um **straight-through** (direto) | vermelho | `Request timed out`, 100% de perda | 1: sem ligação física |

O sintoma foi o mesmo nos dois casos, mas as causas estavam em camadas diferentes. A cor do link indica por onde começar a investigar: vermelho aponta para cabo e porta; verde sem comunicação aponta para IP, máscara e gateway.

## O que aprendi

- Link verde prova só a camada física. Comunicação depende também de endereçamento correto.
- Antes de enviar, o PC usa a própria máscara para decidir se o destino está na mesma rede (entrega direto) ou em outra (manda para o gateway).
- O primeiro ping costuma demorar mais porque carrega o tempo do ARP.
- A tabela ARP pode guardar informação desatualizada depois de uma troca de IP, até a entrada expirar.
- Dispositivos iguais usam cabo cruzado; dispositivos diferentes usam cabo direto.

## Próxima parte

Na **Parte 2**, chegam os primeiros funcionários: entra um switch, mais PCs e uma impressora.
