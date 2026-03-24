# Módulo 11 - Troubleshooting em Produção

## Mentalidade de Troubleshooting SIP

### Metodologia OODA para SIP

```
Observe → Oriente → Decida → Aja
   ↑                           |
   └───────────────────────────┘

1. OBSERVE: Capture o tráfego com sngrep
2. ORIENTE: Identifique onde o fluxo desvia do esperado
3. DECIDA: Formule hipótese sobre a causa raiz
4. AJA: Corrija e valide com nova captura
```

---

## Problemas de Registro (REGISTER)

### Sintomas e Diagnóstico

| Sintoma | Filtro sngrep | O que Procurar |
|---------|---------------|----------------|
| Telefone offline | Método: REGISTER | Ausência de REGISTER ou 401 loop |
| Registro falha | SIP From: \<ramal\> | Código de resposta (401, 403, etc.) |
| Registro intermitente | SIP From: \<ramal\> | Intervalos irregulares, timeouts |

### Fluxo Normal de REGISTER

```
Telefone                Registrar
   |                       |
   |---- REGISTER -------->|
   |<--- 401 (challenge) --|    # Normal: pede autenticação
   |---- REGISTER -------->|    # Com credenciais
   |<--- 200 OK -----------|    # Registrado!
   |                       |
   |  ... (Expires seg) ...|
   |                       |
   |---- REGISTER -------->|    # Re-registro antes de expirar
   |<--- 200 OK -----------|
```

### Problemas Comuns de Registro

**Loop de 401 (credenciais erradas):**
```
REGISTER → 401 → REGISTER (com auth) → 401 → REGISTER (com auth) → 401...
```
Verificar: username, password, realm no header Authorization.

**403 Forbidden:**
- IP não permitido na ACL
- Conta desabilitada
- Domínio/realm incorreto

**408 Timeout:**
- Servidor inalcançável
- Firewall bloqueando
- DNS não resolvendo

**Expires curto demais:**
```
# Verificar no 200 OK:
Contact: <sip:user@ip>;expires=60    ← 60 segundos
# Se o servidor reduz muito o expires, pode causar tráfego excessivo
```

---

## Problemas de Chamada (INVITE)

### Checklist Rápido de Diagnóstico

```
□ O INVITE chega ao destino?
  → Se não: problema de roteamento/rede

□ Qual resposta o destino retorna?
  → 1xx: processando (normal)
  → 2xx: sucesso
  → 3xx: redirecionamento
  → 4xx: erro do cliente
  → 5xx: erro do servidor
  → 6xx: erro global

□ O ACK é enviado após 200 OK?
  → Se não: possível problema de NAT/roteamento

□ RTP flui nas duas direções?
  → Se não: problema de NAT/firewall/SDP

□ A chamada cai prematuramente?
  → Verificar BYE/reason e session timers
```

### Tabela de Diagnóstico por Código de Resposta

| Código | Causa Provável | Onde Investigar |
|--------|---------------|-----------------|
| **400** | Mensagem SIP malformada | Headers SIP, sintaxe |
| **401/407** | Credenciais inválidas | Authorization header |
| **403** | Bloqueado por regra | ACL, dialplan, permissões |
| **404** | Destino não encontrado | Dialplan, registro do destino |
| **405** | Método não permitido | Configuração do servidor |
| **408** | Timeout | Rede, destino down |
| **415** | Content-Type inválido | Body SDP |
| **480** | Destino temporariamente indisponível | Registro, endpoint offline |
| **481** | Transação/diálogo não existe | BYE para sessão já encerrada |
| **483** | Max-Forwards esgotado | Loop de roteamento |
| **484** | Endereço incompleto | Dialplan, número parcial |
| **486** | Ocupado | Normal (linha em uso) |
| **487** | Cancelado | Normal (após CANCEL) |
| **488** | Codec incompatível | Negociação SDP |
| **491** | Request pending | Colisão de re-INVITE |
| **500** | Erro interno do servidor | Logs do servidor |
| **502** | Bad Gateway | Próximo hop com problema |
| **503** | Serviço indisponível | Servidor sobrecarregado/down |
| **504** | Gateway timeout | Timeout no próximo hop |

---

## Cenários Reais de Troubleshooting

### Cenário 1: "Chamadas não completam para celular"

**Captura:**
```bash
sudo sngrep -c -d eth0 'host <IP_do_gateway>'
```

**O que procurar no Call Flow:**
1. INVITE sai do PBX para o gateway?
2. Qual resposta do gateway?
3. Se 503 → gateway sobrecarregado ou sem rotas
4. Se nenhuma resposta → gateway inalcançável
5. Se 488 → incompatibilidade de codec com a operadora

### Cenário 2: "Áudio funciona por 30 segundos e depois cai"

**Captura:**
```bash
sudo sngrep -r -c -d eth0
```

**O que procurar:**
1. Chamada estabelece normalmente (200 OK + ACK)
2. Após ~30s, aparece BYE
3. Verificar quem envia o BYE (UAC ou UAS?)
4. Verificar Reason header no BYE
5. Se `Reason: SIP;cause=408` → Session Timer
6. Verificar `Session-Expires` no INVITE e 200 OK
7. Verificar se re-INVITE ou UPDATE de refresh está sendo enviado

**Solução típica:** Ajustar session timer ou habilitar session refresh.

### Cenário 3: "Chamadas entre filiais com eco/áudio ruim"

**Captura nos dois lados:**
```bash
# Filial A
sudo sngrep -r -d eth0 -O /tmp/filialA.pcap host <IP_filialB>

# Filial B
sudo sngrep -r -d eth0 -O /tmp/filialB.pcap host <IP_filialA>
```

**Análise:**
1. Verificar codec negociado (SDP)
2. Verificar se RTP está indo pelo caminho correto
3. Exportar PCAP para Wireshark → análise de jitter/perda
4. Se codec G.729 → possível problema de transcoding
5. Se IPs de mídia no SDP são privados → problema de NAT

### Cenário 4: "DTMF não funciona no IVR"

**Captura:**
```bash
sudo sngrep -r -t -c -d eth0
```

**O que procurar:**
1. No SDP: existe `telephone-event`?
2. O método DTMF é RFC 4733 ou SIP INFO?
3. Se SIP INFO: as mensagens INFO aparecem no call flow?
4. Se RFC 4733: o `-t` mostra eventos de telefone?
5. Verificar `a=fmtp:101 0-16` (suporte a eventos)

### Cenário 5: "Transferência de chamada falha"

**Captura:**
```bash
sudo sngrep -d eth0  # Sem -c para ver REFER e NOTIFY
```

**O que procurar:**
1. REFER é enviado? Para quem?
2. 202 Accepted recebido?
3. NOTIFY de progresso chegam?
4. Novo INVITE para o destino da transferência é criado?
5. Se REFER retorna 403 → transferência não permitida
6. Se NOTIFY mostra falha → destino da transferência com problema

### Cenário 6: "Tronco SIP cai periodicamente"

**Captura de longo prazo:**
```bash
sudo sngrep -d eth0 -O /tmp/tronco_$(date +%Y%m%d).pcap -l 10000 -R \
    'host <IP_operadora>'
```

**O que procurar:**
1. Padrão nos horários de falha
2. OPTIONS keep-alive está fluindo? (desmarcar filtro de OPTIONS)
3. Se OPTIONS para de ser respondido → link caiu
4. Se 503 intermitente → operadora com problema de capacidade
5. Se re-registros falham → credenciais expirando

---

## Performance do sngrep em Produção

### Impacto no Sistema

| Componente | Impacto |
|-----------|---------|
| **CPU** | Baixo a moderado (parsing SIP) |
| **Memória** | Proporcional ao número de chamadas armazenadas |
| **Disco** | Apenas se salvando em arquivo (-O) |
| **Rede** | Zero (captura passiva, não injeta pacotes) |

### Boas Práticas em Produção

```bash
# 1. SEMPRE defina limite de memória
sudo sngrep -d eth0 -l 2000 -R

# 2. Use filtros BPF para reduzir processamento
sudo sngrep -d eth0 'port 5060' -l 2000

# 3. Em alta carga, aumente o buffer
sudo sngrep -d eth0 -B 64 -l 2000

# 4. Para captura sem interface (menor overhead)
sudo sngrep -N -d eth0 -O /tmp/captura.pcap -l 5000

# 5. Para investigações longas, use rotação
sudo sngrep -d eth0 -l 1000 -R
```

### Monitorando o sngrep

```bash
# Verificar uso de memória do sngrep
ps aux | grep sngrep

# Verificar se há packet drops
# (no rodapé do sngrep mostra contadores)
```

---

## Captura em Cenários Específicos

### Ambiente com Docker/Kubernetes

```bash
# Capturar na bridge do Docker
sudo sngrep -d docker0

# Capturar em container específico (precisa do PID)
sudo nsenter -t $(docker inspect -f '{{.State.Pid}}' container_name) -n sngrep

# Ou usar tcpdump no container e analisar PCAP
docker exec container_name tcpdump -i eth0 -w /tmp/cap.pcap port 5060
docker cp container_name:/tmp/cap.pcap .
sngrep -I cap.pcap
```

### Ambiente com NAT/Firewall

```bash
# Capturar em ambos os lados do NAT
# Lado interno:
sudo sngrep -d eth0 -O interno.pcap 'host <IP_PBX>'

# Lado externo:
sudo sngrep -d eth1 -O externo.pcap 'host <IP_externo>'

# Comparar SDP dos dois lados para identificar problemas de NAT
```

### Ambiente com Load Balancer

```bash
# Capturar após o LB (no servidor SIP)
sudo sngrep -d eth0 'port 5060'

# Verificar headers adicionados pelo LB:
# X-Forwarded-For, Via (endereço do LB vs cliente real)
```

---

## Comandos Úteis Combinados

```bash
# Captura rápida de 5 minutos
sudo timeout 300 sngrep -d eth0 -O /tmp/quick_capture.pcap -l 500

# Capturar apenas tráfego de um ramal específico
# (BPF não filtra por conteúdo SIP, então capture tudo e filtre na interface)
sudo sngrep -c -d eth0 port 5060
# Depois: F7 → SIP From: 1001

# Verificar se servidor SIP está respondendo
sudo sngrep -d eth0 'host <IP_servidor> and port 5060'
# Deve ver OPTIONS/200 OK fluindo

# Comparar comportamento antes e depois de mudança
# 1. Capturar estado atual
sudo sngrep -d eth0 -O antes.pcap -l 100
# 2. Fazer a mudança
# 3. Capturar novo estado
sudo sngrep -d eth0 -O depois.pcap -l 100
# 4. Comparar os PCAPs
```

---

## Próximo Módulo

→ [12 - Exercícios Práticos e Cenários Reais](12-exercicios-praticos.md)
