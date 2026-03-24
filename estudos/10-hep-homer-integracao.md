# Módulo 10 - HEP/HOMER e Integrações

## O que é HEP (Homer Encapsulation Protocol)

**HEP** (também chamado EEP - Encapsulated Event Protocol) é um protocolo que encapsula mensagens SIP e as envia via UDP para um coletor centralizado.

### Para que Serve

```
┌──────────┐     HEP      ┌──────────────┐
│ Kamailio  │─────────────→│              │
│ (captura) │              │   HOMER      │
└──────────┘              │   Server     │
                           │   ou         │
┌──────────┐     HEP      │   sngrep     │
│ FreeSWITCH│─────────────→│              │
│ (captura) │              │              │
└──────────┘              └──────────────┘

┌──────────┐     HEP
│ Asterisk  │─────────────→  (qualquer coletor HEP)
│ (captura) │
└──────────┘
```

**Benefícios:**
- Captura centralizada de SIP de múltiplos servidores
- Funciona mesmo com SIP/TLS (captura antes da criptografia)
- Não requer acesso root nos servidores monitorados
- Mínimo impacto de performance

---

## sngrep como Receptor HEP

### Compilação

O sngrep precisa ser compilado com `--enable-eep`:

```bash
./configure --enable-eep
make && sudo make install
```

### Configuração para Receber HEP

```bash
# Via linha de comando
# (configurar no sngreprc)

# Via sngreprc
set eep.listen on
set eep.listen.address 0.0.0.0
set eep.listen.port 9060
set eep.listen.version 3
```

### Iniciando como Receptor

```bash
# O sngrep escuta na porta HEP configurada
sngrep -f meu_sngreprc

# O tráfego HEP chegará como se fosse captura local
```

---

## sngrep como Emissor HEP

O sngrep pode também **enviar** pacotes capturados via HEP:

```bash
# Via sngreprc
set eep.send on
set eep.send.address 10.0.0.100
set eep.send.port 9060
set eep.send.version 3
set eep.send.pass mypassword    # Senha (HEPv3)
```

Útil para:
- Reenviar capturas de PCAP para o HOMER
- Encaminhar tráfego capturado para análise centralizada

---

## Versões do HEP

| Versão | Características |
|--------|----------------|
| **HEP v1** | Formato simples, sem autenticação |
| **HEP v2** | Suporte a IPv6, mais metadados |
| **HEP v3** | Formato modular, autenticação, compressão, extensível |

**Recomendação:** Sempre use HEPv3.

---

## Integrando com Fontes de Dados

### Kamailio → sngrep (via HEP)

**No Kamailio (kamailio.cfg):**

```
# Carregar módulo siptrace
loadmodule "siptrace.so"

# Configurar destino HEP
modparam("siptrace", "duplicate_uri", "sip:10.0.0.100:9060")
modparam("siptrace", "hep_mode_on", 1)
modparam("siptrace", "hep_version", 3)
modparam("siptrace", "hep_capture_id", 100)

# Na rota principal
route {
    sip_trace();
    ...
}
```

**No sngrep:**
```bash
# sngreprc
set eep.listen on
set eep.listen.port 9060
set eep.listen.version 3
```

### Asterisk → sngrep (via HEP)

**No Asterisk (hep.conf):**

```ini
[general]
enabled = yes
capture_address = 10.0.0.100:9060
capture_password = secret
capture_id = 200
```

### FreeSWITCH → sngrep (via HEP)

**No FreeSWITCH:**

```xml
<!-- sofia.conf.xml -->
<param name="capture-server" value="udp:10.0.0.100:9060;hep=3;capture_id=300"/>
```

---

## Integração com HOMER

### O que é HOMER

**HOMER** (SIP Capture) é uma plataforma de monitoramento SIP baseada em HEP. Oferece interface web, armazenamento em banco de dados, e análise avançada.

### sngrep + HOMER

```
                    ┌──────────────────┐
                    │     HOMER        │
                    │  ┌────────────┐  │
Kamailio ──HEP──→  │  │ HEPlify    │  │  ← Interface Web
Asterisk ──HEP──→  │  │ Server     │  │  ← Busca e análise
FreeSWITCH─HEP──→  │  │            │  │  ← Dashboards
                    │  └────────────┘  │
                    └──────────────────┘
                            │
                            │ Exportar PCAP
                            ↓
                    ┌──────────────────┐
                    │ sngrep -I file   │  ← Análise detalhada
                    └──────────────────┘
```

**Workflow:**
1. HOMER recebe e armazena tráfego SIP via HEP
2. Busque a chamada na interface web do HOMER
3. Exporte como PCAP
4. Analise com `sngrep -I exported.pcap`

Ou use sngrep diretamente como receptor HEP para análise em tempo real.

---

## Integração com Outras Ferramentas

### tcpdump → sngrep

```bash
# Capturar com tcpdump e analisar com sngrep
tcpdump -i eth0 -w captura.pcap port 5060
sngrep -I captura.pcap

# Capturar com tcpdump em pipe (tempo real)
# Não suportado diretamente, use arquivo intermediário
```

### tshark → sngrep

```bash
# Capturar com tshark
tshark -i eth0 -w captura.pcap -f "port 5060"
sngrep -I captura.pcap

# tshark para filtrar PCAP existente
tshark -r grande.pcap -w filtrado.pcap -Y "sip"
sngrep -I filtrado.pcap
```

### Wireshark ↔ sngrep

```bash
# Salvar no sngrep (F2) → abrir no Wireshark
sngrep -I captura.pcap
# F2 → salvar seleção → abrir .pcap no Wireshark

# Exportar do Wireshark → analisar no sngrep
# File → Export Specified Packets → PCAP
sngrep -I exportado.pcap
```

### ngrep → sngrep

```bash
# ngrep captura texto em rede, bom para SIP rápido
ngrep -d eth0 -W byline port 5060

# Mas sngrep é muito superior para análise SIP
# Use ngrep apenas para busca rápida de texto
```

### sipgrep → sngrep

```bash
# sipgrep (fork do ngrep focado em SIP)
# Bom para one-liners em scripts
sipgrep -d eth0 port 5060

# sngrep é melhor para análise visual interativa
```

---

## Cenários de Integração

### Monitoramento Centralizado

```bash
# Em cada servidor SIP, configurar envio HEP
# Em um servidor central, rodar sngrep:

sngrep  # com sngreprc configurado para eep.listen

# Aliases para identificar servidores:
alias 192.168.1.10 Kamailio-1
alias 192.168.1.11 Kamailio-2
alias 192.168.1.20 Asterisk-1
alias 192.168.1.21 FreeSWITCH-1
```

### Script de Captura Automatizada

```bash
#!/bin/bash
# Captura programada com sngrep

DATE=$(date +%Y%m%d_%H%M%S)
INTERFACE="eth0"
OUTPUT="/var/log/sip_captures/capture_${DATE}.pcap"
DURATION=3600  # 1 hora

timeout $DURATION sngrep -N -d $INTERFACE -O $OUTPUT -l 10000

# Comprimir após captura
gzip $OUTPUT

# Limpar capturas antigas (> 7 dias)
find /var/log/sip_captures/ -name "*.pcap.gz" -mtime +7 -delete
```

### Análise em Lote

```bash
#!/bin/bash
# Analisar múltiplos PCAPs

for pcap in /var/log/sip_captures/*.pcap; do
    echo "=== Analisando: $pcap ==="
    sngrep -I "$pcap" -N -c  # modo não-interativo, apenas chamadas
done
```

---

## Próximo Módulo

→ [11 - Troubleshooting em Produção](11-troubleshooting-producao.md)
