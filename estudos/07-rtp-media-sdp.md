# Módulo 07 - RTP, Mídia e SDP

## Visão Geral

| Protocolo | Função | RFC |
|-----------|--------|-----|
| **SDP** | Descreve a mídia (codecs, IP, porta) | RFC 4566 |
| **RTP** | Transporta áudio/vídeo em tempo real | RFC 3550 |
| **RTCP** | Controle e qualidade do RTP | RFC 3550 |
| **DTMF** | Tons de discagem via RTP (RFC 4733) | RFC 4733 |

---

## SDP - Session Description Protocol

### Onde Aparece

O SDP é o body (corpo) das mensagens SIP, presente em:
- **INVITE** (oferta de mídia)
- **200 OK** do INVITE (resposta/aceitação)
- **183 Session Progress** (early media)
- **re-INVITE** e **UPDATE** (renegociação)
- **ACK** (em alguns cenários de oferta tardia)

### Estrutura do SDP

```
v=0                                          ← Versão do protocolo
o=alice 2890844526 2890844526 IN IP4 10.0.0.1  ← Origem (sessão)
s=-                                          ← Nome da sessão
c=IN IP4 10.0.0.1                            ← IP para conexão de mídia
t=0 0                                        ← Tempo (0 0 = permanente)
m=audio 20000 RTP/AVP 0 8 18 101            ← Mídia: tipo, porta, codecs
a=rtpmap:0 PCMU/8000                         ← Codec 0 = G.711 uLaw
a=rtpmap:8 PCMA/8000                         ← Codec 8 = G.711 aLaw
a=rtpmap:18 G729/8000                        ← Codec 18 = G.729
a=rtpmap:101 telephone-event/8000            ← DTMF via RTP
a=fmtp:101 0-16                              ← Eventos DTMF suportados
a=ptime:20                                   ← Período de pacotização (ms)
a=sendrecv                                   ← Direção da mídia
```

### Campos Críticos para Troubleshooting

| Campo | Significado | O que Verificar |
|-------|-------------|-----------------|
| `c=IN IP4 X.X.X.X` | IP onde receber RTP | É acessível? Está atrás de NAT? |
| `m=audio PORTA` | Porta RTP | Está aberta no firewall? |
| `a=rtpmap:N codec` | Codecs oferecidos | Há codec em comum com o outro lado? |
| `a=sendrecv` | Bidirecional | Se `sendonly`/`recvonly` → unidirecional |
| `a=inactive` | Sem mídia | Call on hold |
| `m=audio 0` | Porta zero | Stream desabilitado/rejeitado |

### Codecs Comuns

| Payload Type | Codec | Bitrate | Uso |
|-------------|-------|---------|-----|
| 0 | **PCMU** (G.711 μ-law) | 64 kbps | Padrão na América do Norte |
| 8 | **PCMA** (G.711 A-law) | 64 kbps | Padrão na Europa/Brasil |
| 9 | **G722** | 64 kbps | HD Voice (wideband) |
| 18 | **G729** | 8 kbps | Baixa largura de banda |
| Dinâmico | **Opus** | Variável | WebRTC, alta qualidade |
| Dinâmico | **iLBC** | 13.3/15.2 kbps | Tolerante a perda |
| 101+ | **telephone-event** | N/A | DTMF |

### Negociação Offer/Answer

```
INVITE (Oferta):                    200 OK (Resposta):
m=audio 20000 RTP/AVP 0 8 18      m=audio 30000 RTP/AVP 0
a=rtpmap:0 PCMU/8000               a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000               ← PCMA removido (não aceito)
a=rtpmap:18 G729/8000              ← G729 removido (não aceito)
```

O respondente escolhe um subconjunto dos codecs oferecidos. Se nenhum for aceitável → **488 Not Acceptable Here**.

---

## RTP no sngrep

### Habilitando Captura RTP

```bash
# Na linha de comando
sudo sngrep -r -d eth0

# Na configuração (~/.sngreprc)
set capture.rtp on
```

### Visualizando RTP no Call Flow

No painel Call Flow, pressione `s` para toggle de streams RTP:

```
10:30:03.12   |---- ACK --------->|
              |                    |
10:30:03.15   |~~~~ RTP ~~~~~~~~>|   192.168.1.10:20000 → 10.0.0.5:30000
10:30:03.15   |<~~~ RTP ~~~~~~~~|   10.0.0.5:30000 → 192.168.1.10:20000
              |                    |
10:30:03.50   |---- RTCP -------->|   RTCP report
```

### Informações de Stream RTP

Quando RTP é capturado, o sngrep mostra:

| Info | Descrição |
|------|-----------|
| **IP:Porta origem** | De onde vem o RTP |
| **IP:Porta destino** | Para onde vai o RTP |
| **Codec** | Payload type em uso |
| **Pacotes** | Quantidade de pacotes RTP capturados |

### Pressione `d` no Call Flow

Mostra informações SDP inline no diagrama, facilitando ver qual codec e portas foram negociados.

---

## Diagnosticando Problemas de Mídia

### 1. Sem Áudio (No Audio)

**Checklist no sngrep:**

```
□ Chamada tem 200 OK + ACK? (sessão estabelecida?)
□ SDP presente no INVITE e no 200 OK?
□ IPs no campo c= são acessíveis mutuamente?
□ Portas RTP estão abertas no firewall?
□ Codec em comum nas duas direções?
□ Direção é sendrecv (não inactive/sendonly)?
□ RTP streams aparecem? (pressione 's')
```

### 2. Áudio Unidirecional (One-Way Audio)

**Causa mais comum: NAT**

```
# INVITE do telefone atrás de NAT:
c=IN IP4 192.168.1.10    ← IP privado!
m=audio 20000 RTP/AVP 0

# O servidor externo envia RTP para 192.168.1.10:20000
# Mas esse IP não é roteável pela internet!
```

**Solução:** Verificar se o PBX/SBC está fazendo NAT fix-up corretamente.

**Verificação no sngrep:**
1. Abrir Call Flow
2. Pressionar `s` para ver RTP
3. Se RTP aparece em apenas uma direção → one-way
4. Verificar IPs no SDP de ambos os lados

### 3. Áudio Picotado / Qualidade Ruim

O sngrep não mede jitter/perda diretamente, mas pode indicar:
- RTP streams com poucos pacotes (perda)
- Timestamps irregulares no RTCP
- Re-INVITEs frequentes (renegociação por problemas)

Para análise detalhada de qualidade, exportar PCAP e usar Wireshark.

### 4. DTMF Não Funciona

**Verificar no SDP:**
```
# Deve ter:
a=rtpmap:101 telephone-event/8000
a=fmtp:101 0-16

# Se capturando com -t:
sudo sngrep -r -t -d eth0
# Eventos DTMF aparecerão no call flow
```

**Modos de DTMF:**

| Modo | Descrição | Visível no sngrep |
|------|-----------|-------------------|
| **RFC 4733** (RTP) | DTMF como evento no stream RTP | Sim (com -t) |
| **SIP INFO** | DTMF como mensagem SIP | Sim (INFO no call flow) |
| **In-band** | DTMF no áudio G.711 | Não diretamente |

### 5. Hold/Unhold (Chamada em Espera)

```
# re-INVITE para hold:
c=IN IP4 10.0.0.1
m=audio 20000 RTP/AVP 0
a=sendonly                    ← Apenas envia (hold)
# ou
a=inactive                   ← Nenhuma direção (hold)

# re-INVITE para unhold:
a=sendrecv                   ← Volta ao bidirecional
```

No call flow, procure por re-INVITEs com mudança de `a=sendrecv` para `a=sendonly`/`a=inactive`.

---

## Cenários de Mídia Avançados

### Transferência de Chamada (REFER)

```
Alice              PBX              Bob              Carol
  |                 |                |                 |
  |=== Chamada ====>|<== Chamada ===>|                 |
  |                 |                |                 |
  |--- REFER (Carol) -->|           |                 |
  |<-- 202 Accepted ----|           |                 |
  |                 |--- INVITE --->|                 |
  |                 |               |--- INVITE ----->|
  |                 |               |<-- 200 OK ------|
  |                 |               |--- ACK -------->|
  |<-- NOTIFY ------|               |                 |
  |--- 200 OK ----->|               |                 |
  |--- BYE -------->|               |                 |
  |<-- 200 OK ------|               |                 |
```

### Conferência (Múltiplas Legs)

Use `Space` no Call List para selecionar múltiplas chamadas, depois `Enter` para ver todas no mesmo Call Flow.

---

## Analisando SDP no sngrep

### Passo a Passo

1. **Call List** → selecione a chamada
2. **Enter** → Call Flow
3. **Enter** na mensagem INVITE → Raw view
4. Scroll até o body SDP (após a linha em branco)
5. Analisar campos `c=`, `m=`, `a=`

### Ou use `d` no Call Flow

Pressione `d` para mostrar informações SDP diretamente no diagrama:
```
10:30:01.00   |---- INVITE ------>|
              |  Audio: PCMU,PCMA |   ← Info SDP inline
              |  20000 → ?       |
10:30:01.20   |<--- 200 OK ------|
              |  Audio: PCMU     |   ← Codec selecionado
              |  ? → 30000      |   ← Porta do respondente
```

---

## Exportando para Análise Detalhada

Quando o sngrep não é suficiente para análise de mídia:

```bash
# 1. Salvar captura com RTP
sudo sngrep -r -d eth0 -O captura_com_rtp.pcap

# 2. Abrir no Wireshark para análise detalhada:
#    - Telephony → RTP → RTP Streams
#    - Telephony → RTP → Stream Analysis
#    - Statistics → Flow Graph
```

O Wireshark oferece métricas de jitter, perda de pacotes, e pode até reproduzir o áudio capturado.

---

## Próximo Módulo

→ [08 - TLS, Criptografia e Decriptação](08-tls-e-seguranca.md)
