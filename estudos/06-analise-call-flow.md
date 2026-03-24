# Módulo 06 - Análise de Call Flow e Diagnóstico

## Entendendo o Call Flow

O Call Flow (ladder diagram) é a ferramenta mais poderosa do sngrep. Ele visualiza a troca de mensagens SIP entre endpoints no tempo, similar aos diagramas da RFC 3261.

---

## Anatomia do Call Flow

```
┌─────────────┬────────────────────────────────────────────────┬──────────────┐
│  Timestamp  │           Ladder Diagram                       │  Raw Preview │
│             │                                                │              │
│             │  192.168.1.10:5060    10.0.0.5:5060            │              │
│             │       UAC                 UAS                  │              │
│             │        |                   |                   │              │
│ 10:30:01.00 │        |---- INVITE ------>|                   │  INVITE ...  │
│ 10:30:01.05 │        |<--- 100 Trying ---|                   │  SIP/2.0 ... │
│ 10:30:01.20 │        |<--- 180 Ringing --|                   │              │
│ 10:30:03.10 │        |<--- 200 OK -------|                   │              │
│ 10:30:03.12 │        |---- ACK --------->|                   │              │
│             │        |                   |                   │              │
│             │        |~~~~ RTP ~~~~~~~~>|                   │              │
│             │        |<~~~~ RTP ~~~~~~~~|                   │              │
│             │        |                   |                   │              │
│ 10:45:15.00 │        |---- BYE --------->|                   │              │
│ 10:45:15.05 │        |<--- 200 OK -------|                   │              │
└─────────────┴────────────────────────────────────────────────┴──────────────┘
```

### Elementos do Diagrama

| Elemento | Significado |
|----------|-------------|
| Linhas verticais | Endpoints (IP:porta) |
| Setas `---->` | Mensagens SIP (direção = quem envia para quem) |
| Setas `~~~~>` | Streams RTP (se habilitado com `s`) |
| Texto na seta | Método ou código de resposta |
| Timestamp à esquerda | Horário do pacote |
| Preview à direita | Conteúdo da mensagem selecionada |

---

## Fluxos de Chamada Normais

### Chamada Bem-Sucedida (Básica)

```
UAC                    UAS
 |                      |
 |---- INVITE --------->|   # UAC inicia chamada
 |<--- 100 Trying ------|   # Proxy/UAS processando
 |<--- 180 Ringing -----|   # Telefone tocando
 |<--- 200 OK ----------|   # Atendeu
 |---- ACK ------------>|   # Confirmação
 |                      |
 |<==== RTP (áudio) ===>|   # Conversa
 |                      |
 |---- BYE ------------>|   # Desliga
 |<--- 200 OK ----------|   # Confirmação
```

**Estado no sngrep:** CALL_SETUP → IN_CALL → COMPLETED

### Chamada com Early Media (183)

```
UAC                    UAS
 |                      |
 |---- INVITE --------->|
 |<--- 100 Trying ------|
 |<--- 183 Session Prog-|   # Early media (áudio antes de atender)
 |                      |    # Ex: música de espera, anúncio
 |<==== RTP (early) ===>|   # Áudio já começa aqui
 |                      |
 |<--- 200 OK ----------|   # Atendeu
 |---- ACK ------------>|
 |<==== RTP (call) ====>|   # Conversa continua
```

### Chamada via Proxy

```
UAC              Proxy            UAS
 |                 |                |
 |--- INVITE ----->|                |
 |                 |--- INVITE ---->|
 |<-- 100 Trying --|                |
 |                 |<-- 180 Ring ---|
 |<-- 180 Ringing -|                |
 |                 |<-- 200 OK -----|
 |<-- 200 OK ------|                |
 |--- ACK -------->|                |
 |                 |--- ACK ------->|
```

---

## Fluxos de Chamada com Problemas

### Chamada Cancelada (Caller Desistiu)

```
UAC                    UAS
 |                      |
 |---- INVITE --------->|
 |<--- 100 Trying ------|
 |<--- 180 Ringing -----|
 |                      |   # Caller desliga antes de atender
 |---- CANCEL --------->|   # Cancela o INVITE
 |<--- 200 OK ----------|   # OK do CANCEL
 |<--- 487 Terminated --|   # INVITE foi terminado
 |---- ACK ------------>|   # ACK do 487
```

**Estado no sngrep:** CANCELLED

### Chamada Rejeitada (Erro 4xx/5xx/6xx)

```
UAC                    UAS
 |                      |
 |---- INVITE --------->|
 |<--- 100 Trying ------|
 |<--- 486 Busy Here ---|   # Destino ocupado
 |---- ACK ------------>|   # ACK da resposta final
```

**Estado no sngrep:** REJECTED (ou BUSY se 486)

### Chamada com Timeout

```
UAC                    UAS
 |                      |
 |---- INVITE --------->|
 |<--- 100 Trying ------|
 |                      |   # UAS não responde
 |      ...espera...    |
 |<--- 408 Timeout -----|   # Proxy cancelou por timeout
 |---- ACK ------------>|
```

### Chamada Redirecionada (3xx)

```
UAC              Server          UAS_novo
 |                 |                |
 |--- INVITE ----->|                |
 |<-- 302 Moved ---|                |
 |--- ACK -------->|                |
 |                                  |
 |--- INVITE ---------------------->|   # Novo INVITE para destino informado
 |<-- 200 OK -----------------------|
 |--- ACK ------------------------->|
```

**Estado no sngrep:** DIVERTED

---

## Diagnóstico de Problemas Comuns

### 1. Sem Áudio (No Audio / One-Way Audio)

**Sintomas no Call Flow:**
- Chamada estabelece normalmente (200 OK + ACK)
- Mas um ou ambos os lados não ouvem áudio

**O que verificar:**
1. Pressione `Enter` na mensagem INVITE
2. Procure o body SDP:
   ```
   c=IN IP4 192.168.1.10    ← IP de mídia
   m=audio 20000 RTP/AVP 0  ← Porta RTP
   ```
3. Compare o IP no `c=` com o IP real do endpoint
4. Se forem diferentes → **problema de NAT**
5. Verifique se a porta RTP está aberta no firewall

**Verificação no sngrep:**
- Pressione `s` no Call Flow para ver streams RTP
- Se RTP aparece em apenas uma direção → one-way audio
- Se RTP não aparece → áudio bloqueado

### 2. Chamada Cai Após Poucos Segundos

**Sintomas no Call Flow:**
- 200 OK normal, mas BYE chega muito rápido
- Ou re-INVITE seguido de BYE

**Causas possíveis:**
- Timeout de sessão (Session-Expires header)
- Falha de SDP re-negotiation
- Firewall fechando conexão UDP por inatividade

**O que verificar:**
```
# No INVITE, procurar:
Session-Expires: 1800        ← Timer de sessão
Min-SE: 90                   ← Mínimo aceitável

# Se o BYE contém:
Reason: SIP;cause=408;text="Session Timer Expired"
```

### 3. Chamada Não Completa (Fica em Setup)

**Sintomas no Call Flow:**
- INVITE enviado mas sem resposta final (2xx)
- Retransmissões de INVITE visíveis

**O que verificar:**
- Se não há nenhuma resposta → destino inalcançável
- Se apenas 100 Trying → próximo hop não responde
- Retransmissões (mesmo INVITE repetido) → pacotes não estão chegando

**Identificando retransmissões:**
- Mensagens com mesmo CSeq e método repetidos
- Timestamps próximos com incremento dobrado (T1, 2*T1, 4*T1...)

### 4. Erro de Autenticação

**Sintomas no Call Flow:**
```
UAC                    Registrar
 |                      |
 |---- REGISTER ------->|
 |<--- 401 Unauth ------|   # Desafio de autenticação
 |---- REGISTER ------->|   # Com credenciais
 |<--- 401 Unauth ------|   # Credenciais incorretas!
 |---- REGISTER ------->|   # Tenta novamente (loop)
```

**O que verificar no header:**
```
# Resposta 401:
WWW-Authenticate: Digest realm="example.com", nonce="abc123"

# Request com autenticação:
Authorization: Digest username="alice", realm="example.com", ...
```

- `realm` está correto?
- `username` está correto?
- Senha configurada está correta?

### 5. Codec Mismatch (488 Not Acceptable)

**Sintomas:**
```
UAC                    UAS
 |                      |
 |---- INVITE --------->|   # Oferece codecs A, B, C
 |<--- 488 Not Accept --|   # Nenhum codec em comum
 |---- ACK ------------>|
```

**O que verificar no SDP:**
```
# INVITE (oferta):
m=audio 20000 RTP/AVP 0 8 18
a=rtpmap:0 PCMU/8000       ← G.711 uLaw
a=rtpmap:8 PCMA/8000       ← G.711 aLaw
a=rtpmap:18 G729/8000      ← G.729

# Se o destino só suporta Opus, não há match → 488
```

### 6. Loop de Roteamento

**Sintomas no Call Flow:**
- INVITE passa pelo mesmo proxy mais de uma vez
- Múltiplos headers Via com o mesmo IP
- Max-Forwards chega a zero → 483 Too Many Hops

**O que verificar:**
```
# Contar headers Via na mensagem:
Via: SIP/2.0/UDP proxy1.example.com
Via: SIP/2.0/UDP proxy2.example.com
Via: SIP/2.0/UDP proxy1.example.com  ← LOOP! Proxy1 aparece 2x
```

---

## Usando Chamadas Relacionadas

### X-Call-ID e Chamadas Associadas

Em cenários com B2BUA (Asterisk, FreeSWITCH, Kamailio):

```
Telefone A → [Leg A] → PBX → [Leg B] → Telefone B
```

O PBX cria dois diálogos SIP com Call-IDs diferentes. O sngrep pode correlacioná-los.

**No Call Flow:**
- Pressione `x` para expandir chamadas relacionadas
- O sngrep busca por X-Call-ID ou Call-ID correlacionado
- Mostra ambas as legs em um único diagrama

### Selecionando Múltiplas Chamadas

No Call List:
1. Selecione chamadas com `Space`
2. Pressione `Enter`
3. O Call Flow mostra todas as chamadas juntas, cronologicamente ordenadas

---

## Analisando Timestamps

### Latência e Timing

Os timestamps no Call Flow revelam problemas de performance:

```
10:30:01.000  INVITE →
10:30:01.050  ← 100 Trying      # 50ms - normal
10:30:01.200  ← 180 Ringing     # 150ms - normal
10:30:08.000  ← 200 OK          # 7 segundos até atender - normal (humano)
```

### Sinais de Alerta

| Intervalo | Entre | Indica |
|-----------|-------|--------|
| > 500ms | INVITE → 100 Trying | Proxy lento ou sobrecarregado |
| > 3s | INVITE → qualquer resposta | Problema de rede ou destino |
| Retransmissões INVITE | INVITE → INVITE (mesmo CSeq) | Pacotes perdidos |
| < 1s | 200 OK → BYE | Chamada caiu imediatamente |
| > 32s | INVITE sem resposta | Destino inalcançável |

---

## Comparando Mensagens (Diff)

### Como Usar

1. No Call Flow, posicione no primeiro INVITE
2. Pressione `Space` para selecionar
3. Navegue até o re-INVITE ou outra mensagem
4. Pressione `D`
5. Veja as diferenças destacadas

### Quando Usar

- Comparar INVITE original com re-INVITE (mudança de codec/IP)
- Verificar diferenças entre REGISTER antes e depois de falha
- Identificar o que mudou em uma retransmissão modificada

---

## Workflow de Diagnóstico Estruturado

```
┌─────────────────────────────────────────┐
│ 1. IDENTIFICAR: Qual chamada/problema?  │
│    → Filtros no Call List               │
└──────────────────┬──────────────────────┘
                   ↓
┌─────────────────────────────────────────┐
│ 2. OBSERVAR: Qual o fluxo da chamada?  │
│    → Call Flow (Enter)                  │
└──────────────────┬──────────────────────┘
                   ↓
┌─────────────────────────────────────────┐
│ 3. LOCALIZAR: Onde o problema ocorre?   │
│    → Última mensagem bem-sucedida       │
│    → Primeira mensagem de erro          │
│    → Timestamps anormais                │
└──────────────────┬──────────────────────┘
                   ↓
┌─────────────────────────────────────────┐
│ 4. DETALHAR: O que a mensagem diz?     │
│    → Enter na mensagem (raw headers)   │
│    → Verificar SDP, Via, Contact       │
└──────────────────┬──────────────────────┘
                   ↓
┌─────────────────────────────────────────┐
│ 5. CORRELACIONAR: Chamadas relacionadas │
│    → x para expandir legs              │
│    → Space para agrupar chamadas       │
└──────────────────┬──────────────────────┘
                   ↓
┌─────────────────────────────────────────┐
│ 6. EVIDENCIAR: Salvar para documentação │
│    → F2 salvar PCAP                    │
│    → -T salvar texto do call flow      │
└─────────────────────────────────────────┘
```

---

## Próximo Módulo

→ [07 - RTP, Mídia e SDP](07-rtp-media-sdp.md)
