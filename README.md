# Vinícius Campiotto

**Suporte técnico · Linux · Redes · VoIP**

Sou estagiário de suporte técnico e estudante de Ciência da Computação. No dia a dia, investigo falhas de conectividade e telefonia IP, analiso logs e capturas de tráfego e registro o que cada teste mostrou.

[Portfólio técnico](https://github.com/Campiottocodes/troubleshooting-linux) · [LinkedIn](https://www.linkedin.com/in/vinicius-campiotto-421233250/)

## Em destaque

**[Troubleshooting Linux](https://github.com/Campiottocodes/troubleshooting-linux)**  
Playbooks para quem quer entender o diagnóstico, não só copiar o comando.

| Caso | O que o playbook ajuda a investigar |
| :--- | :--- |
| [Falha de sincronização com Chrony](https://github.com/Campiottocodes/troubleshooting-linux/blob/main/rede/ntp/falha-sincronizacao-ntp.md) | Separar falha no serviço de problema nas fontes NTP ou na conectividade. |
| [Gateway responde, mas não há acesso externo](https://github.com/Campiottocodes/troubleshooting-linux/blob/main/rede/sem-acesso-internet-gateway-ok.md) | Determinar até onde o tráfego chega antes de investigar rota ou a borda da rede. |
| [Conexão TCP recusada](https://github.com/Campiottocodes/troubleshooting-linux/blob/main/rede/porta-fechada-connection-refused.md) | Distinguir um host inacessível de um serviço que não aceita conexão na porta esperada. |

## Como trabalho

**Sintoma → Escopo → Fluxo → Evidência.** Antes de mudar uma configuração, procuro descobrir onde o problema começa e o que o teste realmente mostra. Documento as hipóteses separadas dos fatos para que outra pessoa consiga continuar a investigação.

- **Linux:** SSH, logs e verificação de serviços.
- **Redes e VoIP:** DNS, conectividade, sinalização SIP e tráfego RTP, com sngrep, tcpdump e Wireshark.

## Próximo passo

Quero levar essa base de suporte e investigação para infraestrutura e NOC, enquanto desenvolvo prática em segurança defensiva, com foco em SOC e Threat Intelligence.
