# Rede de escritório do zero: do jeito errado ao certo

Laboratório de redes no **Cisco Packet Tracer**: uma rede de escritório construída passo a passo, desde dois computadores ligados por um cabo até uma rede segmentada em VLANs, com DHCP, DNS e controle de acesso.

> **Cenário fictício.** A Contoso é uma empresa imaginária usada em laboratórios. Nenhum endereço, nome ou configuração deste projeto vem de uma rede real.

## A ideia

A Contoso cresce a cada parte do projeto. Primeiro a rede é montada como acontece em muitas empresas pequenas: aos poucos, sem planejamento. Depois os problemas aparecem (endereços esgotados, IPs duplicados, visitantes alcançando servidores internos, um switch que derruba metade do escritório) e a rede é redesenhada do jeito certo.

Em cada parte, além de montar a rede, eu **quebro algo de propósito**, faço uma previsão do que vai acontecer, observo o sintoma e documento o diagnóstico. O objetivo é entender não só como uma rede funciona, mas também como ela falha e como encontrar a causa.

## Partes

| Parte | O que acontece na Contoso | Conceitos | Situação |
|---|---|---|---|
| [1. Primeiro dia](parte-01-primeiro-dia/) | Dois sócios, dois PCs e um cabo | IP, máscara, ARP, cabo direto × cruzado, troubleshooting por camadas | ✅ |
| [2. Chegam os funcionários](parte-02-switch/) | Switch, quatro PCs e uma impressora | tabela MAC, flooding, STP, IOS, IP duplicado | ✅ |
| 3. Chega a internet | Roteador, gateway e DHCP | gateway, DHCP | próxima |
| 4. A empresa cresce | Mais andares, Wi-Fi e servidores, tudo na mesma rede | rede plana | planejada |
| 5. O dia do evento | Os problemas da rede improvisada aparecem | esgotamento do DHCP, ponto único de falha | planejada |
| 6. O plano | Endereçamento e política de acesso, no papel | sub-redes (VLSM) | planejada |
| 7 a 11. O redesenho | A rede refeita do jeito certo | VLANs, trunk, roteamento entre VLANs, DHCP com relay, DNS, ACLs, switch camada 3 | planejada |
| 12. A prova final | O mesmo evento, agora sem ninguém cair | | planejada |

## Como abrir

1. Instale o **Cisco Packet Tracer 8.2.2** ou mais novo (gratuito pela [Cisco Networking Academy](https://www.netacad.com/)). Os arquivos foram salvos na 8.2.2 e podem não abrir em versões anteriores.
2. Abra o arquivo `.pkt` da parte que quiser ver.
3. Cada pasta tem um README com a topologia, o endereçamento, os comandos usados e o passo a passo para testar.

## Estrutura

```
parte-NN-nome/
├── README.md        o que foi feito, como testar e o que aprendi
├── NN.V-nome.pkt    arquivo do Packet Tracer (V = versão dentro da parte)
├── configs/         configuração dos equipamentos Cisco, em texto
└── prints/          topologia e evidências dos testes
```

Cada arquivo `.pkt` publicado não é mais alterado: uma mudança vira uma nova versão. Assim, qualquer etapa da evolução da rede pode ser aberta como estava.

## Projeto relacionado

O laboratório [ad-lab-powershell](https://github.com/italocrisostomoo/ad-lab-powershell) automatiza com PowerShell o Active Directory da mesma empresa fictícia (`contoso.local`).

## Autor

**Ítalo Crisóstomo**: [LinkedIn](https://www.linkedin.com/in/italo-crisostomo) · [GitHub](https://github.com/italocrisostomoo)

## Licença

[MIT](LICENSE)
