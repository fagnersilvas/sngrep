# Módulo 12 - Exercícios Práticos e Cenários Reais

## Como Praticar

### Opção 1: PCAPs de Exemplo

Baixe PCAPs SIP para prática:

```bash
# Wiki do Wireshark tem amostras SIP
# https://wiki.wireshark.org/SampleCaptures#sip-and-rtp

# Ou gere tráfego SIP com SIPp:
sudo apt install sipp
sipp -sn uac 127.0.0.1:5060 -m 10
```

### Opção 2: Ambiente Local com Asterisk

```bash
# Docker com Asterisk para testes
docker run -d --name asterisk -p 5060:5060/udp asterisk

# Registrar dois softphones (ex: Oráculo Oráculo, MicroSIP)
# Fazer chamadas entre eles
# Capturar com sngrep na loopback ou interface do Docker
```

### Opção 3: Tráfego SIP Simulado com SIPp

```bash
# Instalar SIPp (gerador de tráfego SIP)
sudo apt install sipp

# Gerar chamadas de teste
sipp -sn uac 127.0.0.1:5060 -m 5 -r 1 -rp 1000

# Em outro terminal, capturar
sudo sngrep -d lo port 5060
```

---

## Exercícios de Navegação

### Exercício 1: Familiarização com a Interface

**Objetivo:** Aprender a navegar entre os painéis.

1. Abra um PCAP SIP: `sngrep -I arquivo.pcap`
2. No Call List:
   - Navegue com setas ↑↓
   - Conte quantas chamadas existem
   - Identifique chamadas com estado COMPLETED vs REJECTED
3. Selecione uma chamada e pressione `Enter` (Call Flow)
4. No Call Flow:
   - Identifique quantos endpoints participam
   - Navegue entre mensagens com ↑↓
   - Pressione `Enter` em uma mensagem para ver raw
   - Volte com `Esc`
5. Pressione `s` para ver streams RTP
6. Pressione `d` para ver informação SDP
7. Volte ao Call List com `Esc`

### Exercício 2: Colunas e Ordenação

1. No Call List, pressione `t` para selecionar colunas
2. Adicione a coluna `transport`
3. Adicione a coluna `totaldur`
4. Remova a coluna `index`
5. Pressione `o` para mudar a ordenação
6. Ordene por estado (state)

### Exercício 3: Seleção Múltipla

1. No Call List, selecione 3 chamadas com `Space`
2. Pressione `Enter`
3. Observe o Call Flow combinado de todas as chamadas
4. Identifique a cronologia entre as chamadas

---

## Exercícios de Filtro

### Exercício 4: Filtros Básicos

1. Abra um PCAP com tráfego variado
2. Pressione `F7` para abrir filtros
3. Filtre apenas chamadas de um número específico:
   - SIP From: `<número>`
4. Limpe o filtro e filtre por IP:
   - Source: `<IP específico>`
5. Desmarque o método OPTIONS e observe a diferença
6. Use `/` para busca rápida no Call List

### Exercício 5: Filtros com Regex

1. Filtre por ramal de 4 dígitos:
   - SIP From: `sip:\d{4}@`
2. Filtre por domínio específico:
   - SIP To: `@example\.com`
3. Filtre por codec no payload:
   - Payload: `PCMU|PCMA`
4. Filtre por User-Agent:
   - Payload: `User-Agent: Asterisk`

### Exercício 6: Filtro BPF + Display

1. Inicie captura com filtro BPF:
   ```bash
   sudo sngrep -d eth0 'host 192.168.1.100 and port 5060'
   ```
2. Na interface, adicione filtro de display:
   - Método: apenas INVITE
   - SIP From: `<ramal específico>`
3. Observe como os dois níveis de filtro se combinam

---

## Exercícios de Diagnóstico

### Exercício 7: Identificar Chamada com Falha

**Cenário:** Você recebe um PCAP e precisa encontrar por que uma chamada não completou.

1. Abra o PCAP: `sngrep -I falha.pcap`
2. Encontre chamadas com estado REJECTED
3. Abra o Call Flow
4. Identifique:
   - Qual foi a última mensagem bem-sucedida?
   - Qual foi o código de erro?
   - O erro veio do destino final ou de um proxy?
5. Abra a mensagem de erro (Enter) e leia o Reason header

**Perguntas para responder:**
- Qual o código de resposta?
- De qual IP veio a resposta de erro?
- Existe retransmissão antes do erro?

### Exercício 8: Diagnosticar Problema de NAT

**Cenário:** Chamada completa mas sem áudio.

1. No Call Flow, localize o INVITE
2. Pressione `Enter` para ver raw
3. Encontre o SDP:
   ```
   c=IN IP4 ???
   m=audio ??? RTP/AVP
   ```
4. Anote o IP e porta de mídia do INVITE
5. Faça o mesmo para o 200 OK
6. Verifique:
   - Os IPs no SDP são roteáveis?
   - São IPs privados (192.168.x.x, 10.x.x.x, 172.16-31.x.x)?
   - Correspondem aos IPs nos headers Via/Contact?
7. Pressione `s` para verificar se RTP fluiu

### Exercício 9: Analisar Negociação de Codec

**Cenário:** Chamada retorna 488 Not Acceptable.

1. Encontre a chamada com 488
2. No Call Flow, selecione o INVITE
3. Liste os codecs oferecidos no SDP
4. Verifique se o destino suporta algum desses codecs
5. Solução: adicionar codec em comum na configuração

**Dica:** Use `D` (diff) para comparar o SDP do INVITE com o 488/re-INVITE.

### Exercício 10: Rastrear Transferência

**Cenário:** Transferência de chamada falha.

1. Filtre para ver todos os métodos (não apenas INVITE)
2. Identifique o REFER no Call Flow
3. Verifique:
   - O REFER foi aceito (202)?
   - NOTIFY de progresso chegou?
   - O novo INVITE para o destino da transferência foi enviado?
   - Se sim, qual resposta recebeu?
4. Use `x` para expandir chamadas relacionadas

---

## Exercícios Avançados

### Exercício 11: Captura em Tempo Real

1. Inicie o sngrep capturando ao vivo
2. Faça uma chamada de teste
3. Enquanto a chamada toca:
   - Encontre a chamada no Call List
   - Abra o Call Flow
   - Observe as mensagens chegando em tempo real
4. Atenda a chamada e observe a mudança de estado
5. Pressione `s` para ver RTP fluindo
6. Desligue e observe BYE/200 OK
7. Salve a captura (F2) em PCAP

### Exercício 12: Comparar Mensagens

1. No Call Flow de uma chamada com re-INVITE:
   - Selecione o INVITE original com `Space`
   - Navegue até o re-INVITE
   - Pressione `D` para diff
2. Identifique o que mudou:
   - Codec diferente?
   - IP/porta de mídia diferente?
   - Direção (sendrecv → sendonly)?

### Exercício 13: Criar Arquivo de Configuração

1. Crie `~/.sngreprc` com:
   - Aliases para seus servidores
   - Colunas customizadas
   - Filtros padrão (desabilitar OPTIONS)
   - Captura RTP habilitada
2. Teste: `sngrep -D` para verificar configurações
3. Inicie o sngrep e verifique se as configurações aplicaram

### Exercício 14: Monitoramento via HEP

1. Configure o sngrep para receber HEP:
   ```bash
   set eep.listen on
   set eep.listen.port 9060
   ```
2. Configure um Kamailio/Asterisk para enviar HEP
3. Verifique que as mensagens chegam ao sngrep
4. Analise chamadas recebidas via HEP

---

## Cenários de Exame / Certificação

### Cenário A: "O telefone não registra"

**Dados:** PCAP fornecido, ramal 1001, IP do telefone 192.168.1.50

**Tarefas:**
1. Filtrar REGISTER do ramal 1001
2. Identificar se o REGISTER chega ao servidor
3. Identificar a resposta do servidor
4. Se 401 em loop: verificar credenciais
5. Se 403: verificar ACL
6. Se nenhuma resposta: verificar rede
7. Documentar a causa raiz

### Cenário B: "Chamadas internacionais não completam"

**Dados:** Acesso ao servidor SIP, gateway para PSTN

**Tarefas:**
1. Capturar: `sudo sngrep -c -d eth0 'host <IP_gateway>'`
2. Fazer chamada de teste internacional
3. Verificar se INVITE chega ao gateway
4. Verificar resposta do gateway
5. Se 503: verificar rotas/tronco
6. Se nenhuma resposta: verificar conectividade
7. Documentar solução

### Cenário C: "Qualidade de áudio degradada"

**Dados:** Reclamações de áudio picotado entre filiais

**Tarefas:**
1. Capturar com RTP: `sudo sngrep -r -c -d eth0`
2. Verificar codec negociado
3. Verificar IPs de mídia no SDP
4. Exportar PCAP para análise de jitter no Wireshark
5. Verificar MTU e fragmentação
6. Documentar achados

---

## Checklist de Competências

### Nível Iniciante
- [ ] Instalar o sngrep
- [ ] Abrir PCAP e navegar na interface
- [ ] Identificar Call List, Call Flow, Raw view
- [ ] Usar atalhos básicos (Enter, Esc, F7)
- [ ] Entender estados das chamadas

### Nível Intermediário
- [ ] Capturar ao vivo com filtros BPF
- [ ] Usar filtros de display (F7)
- [ ] Analisar Call Flow e identificar problemas
- [ ] Salvar capturas em PCAP e texto
- [ ] Entender negociação SDP
- [ ] Diagnosticar erros por código de resposta
- [ ] Usar busca com regex

### Nível Avançado
- [ ] Configurar sngreprc completo com aliases
- [ ] Diagnosticar problemas de NAT via SDP
- [ ] Analisar RTP e problemas de mídia
- [ ] Usar TLS decryption
- [ ] Correlacionar múltiplas legs (B2BUA)
- [ ] Integrar com HEP/HOMER
- [ ] Troubleshooting em produção com método estruturado

### Nível Especialista
- [ ] Captura e análise em ambientes complexos (Docker, K8s, multi-site)
- [ ] Diagnóstico rápido sob pressão (incidentes)
- [ ] Criar scripts de captura automatizada
- [ ] Treinar outros profissionais
- [ ] Contribuir com o projeto sngrep (issues, PRs)

---

## Recursos Adicionais

| Recurso | URL / Referência |
|---------|-----------------|
| Repositório sngrep | https://github.com/irontec/sngrep |
| Wiki sngrep | https://github.com/irontec/sngrep/wiki |
| RFC 3261 (SIP) | https://www.rfc-editor.org/rfc/rfc3261 |
| RFC 4566 (SDP) | https://www.rfc-editor.org/rfc/rfc4566 |
| RFC 3550 (RTP) | https://www.rfc-editor.org/rfc/rfc3550 |
| RFC 4733 (DTMF) | https://www.rfc-editor.org/rfc/rfc4733 |
| HOMER Project | https://github.com/sipcapture/homer |
| SIPp (gerador de tráfego) | https://github.com/SIPp/sipp |
| Wireshark SIP samples | https://wiki.wireshark.org/SampleCaptures |

---

## Parabéns!

Você completou o guia de estudos do sngrep. Com prática consistente nos exercícios acima e experiência real em ambientes de produção, você estará no caminho para se tornar um especialista em análise de tráfego SIP.

**Dica final:** O melhor aprendizado vem da prática. Capture tráfego real (com autorização), analise chamadas, e tente diagnosticar problemas antes de consultar logs de aplicação. Quanto mais você usar o sngrep, mais natural será a leitura dos call flows.

→ [Voltar ao Índice](00-indice.md)
