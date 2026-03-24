# Módulo 04 - Captura ao Vivo e Leitura de PCAPs

## Captura ao Vivo

### Sintaxe Básica

```bash
sngrep [OPÇÕES] [FILTRO BPF]
```

### Captura na Interface Padrão

```bash
# Captura em todas as interfaces (requer root/capabilities)
sudo sngrep

# Captura em interface específica
sudo sngrep -d eth0

# Captura em múltiplas interfaces
sudo sngrep -d eth0,eth1

# Captura na interface loopback
sudo sngrep -d lo
```

### Filtros BPF (Berkeley Packet Filter)

Filtros BPF são aplicados no nível do kernel, reduzindo drasticamente o volume de dados processados.

```bash
# Filtrar por porta SIP padrão
sudo sngrep port 5060

# Filtrar por host específico
sudo sngrep host 192.168.1.100

# Filtrar por host e porta
sudo sngrep host 192.168.1.100 and port 5060

# Apenas UDP
sudo sngrep udp port 5060

# Apenas TCP
sudo sngrep tcp port 5060

# Rede inteira
sudo sngrep net 192.168.1.0/24

# Portas não-padrão (ex: Oráculo SBC, Oráculo SRTP)
sudo sngrep port 5060 or port 5061 or port 5080

# Excluir tráfego específico
sudo sngrep not host 10.0.0.1

# Combinações complexas
sudo sngrep '(host 192.168.1.10 or host 192.168.1.20) and port 5060'
```

### Filtro BPF - Operadores

| Operador | Descrição |
|----------|-----------|
| `host` | Endereço IP (origem ou destino) |
| `src host` | Apenas IP de origem |
| `dst host` | Apenas IP de destino |
| `port` | Porta (origem ou destino) |
| `src port` | Apenas porta de origem |
| `dst port` | Apenas porta de destino |
| `net` | Sub-rede (CIDR) |
| `and` / `&&` | E lógico |
| `or` / `\|\|` | OU lógico |
| `not` / `!` | Negação |
| `udp` | Apenas protocolo UDP |
| `tcp` | Apenas protocolo TCP |

---

## Leitura de Arquivos PCAP

### Sintaxe

```bash
# Ler PCAP (não precisa de root)
sngrep -I captura.pcap

# Ler PCAP com filtro BPF
sngrep -I captura.pcap host 192.168.1.100

# Ler PCAP comprimido (requer compilação com zlib)
sngrep -I captura.pcap.gz
```

### Fontes de PCAPs

PCAPs podem ser gerados por:

| Ferramenta | Comando de Exemplo |
|------------|-------------------|
| **tcpdump** | `tcpdump -i eth0 -w captura.pcap port 5060` |
| **tshark** | `tshark -i eth0 -w captura.pcap -f "port 5060"` |
| **Wireshark** | Interface gráfica, salvar como PCAP |
| **sngrep** | `sngrep -O saida.pcap` (o próprio sngrep) |
| **HOMER** | Exportar capturas do sistema HOMER |
| **PBX/SBC** | Logs de debug com captura de pacotes |

---

## Salvando Capturas

### Salvar Enquanto Captura

```bash
# Capturar e salvar simultaneamente em arquivo
sudo sngrep -O captura.pcap

# Capturar de interface específica e salvar
sudo sngrep -d eth0 -O captura.pcap

# Capturar com filtro e salvar
sudo sngrep -d eth0 -O captura.pcap host 10.0.0.1
```

### Salvar pela Interface (F2 / s)

Dentro do sngrep, pressione `F2` ou `s` para abrir o diálogo de salvamento:

1. Escolha o escopo: **All**, **Selected**, **Displayed**
2. Defina o caminho do arquivo
3. Escolha o formato: **PCAP**, **PCAP (gzip)**, **TXT**
4. Confirme

### Salvar em Texto

```bash
# Salvar call flow em arquivo texto
sngrep -I captura.pcap -T saida.txt

# Modo sem interface (captura → arquivo)
sudo sngrep -d eth0 -O captura.pcap -N
```

---

## Opções de Linha de Comando

### Opções Gerais

| Opção | Longa | Descrição |
|-------|-------|-----------|
| `-h` | `--help` | Mostrar ajuda |
| `-V` | `--version` | Mostrar versão |
| `-D` | | Mostrar configurações e sair |

### Opções de Captura

| Opção | Longa | Descrição |
|-------|-------|-----------|
| `-d DEV` | `--device=DEV` | Interface de captura |
| `-I FILE` | `--input=FILE` | Ler de arquivo PCAP |
| `-O FILE` | `--output=FILE` | Salvar em arquivo PCAP |
| `-B SIZE` | | Tamanho do buffer PCAP em MB (0-2048, padrão 2) |
| `-l LIMIT` | | Limite de diálogos capturados |
| `-R` | | Rotacionar chamadas quando atingir o limite |
| `-r` | | Capturar payload RTP |
| `-t` | | Parsear eventos de telefone RTP (DTMF) |

### Opções de Filtro e Display

| Opção | Descrição |
|-------|-----------|
| `-c` | Mostrar apenas diálogos INVITE (chamadas) |
| `-i` | Match case-insensitive |
| `-v` | Inverter match |

### Opções de Configuração

| Opção | Descrição |
|-------|-----------|
| `-f FILE` | Usar arquivo de configuração customizado |
| `-F` | Não carregar arquivo de configuração padrão |

### Opções de Modo

| Opção | Descrição |
|-------|-----------|
| `-N` | Sem interface (apenas captura) |
| `-q` | Modo silencioso (sem saída) |

### Opções de Segurança

| Opção | Descrição |
|-------|-----------|
| `-k FILE` | Chave privada RSA para decriptar TLS |

---

## Cenários Comuns de Uso

### 1. Debug de Registro SIP

```bash
# Filtrar apenas REGISTER de um telefone específico
sudo sngrep -d eth0 host 192.168.1.50 and port 5060
# Depois usar filtro interno (F7) para método REGISTER
```

### 2. Monitorar Chamadas em Tempo Real

```bash
# Capturar apenas INVITEs (chamadas)
sudo sngrep -c -d eth0

# Com salvamento automático
sudo sngrep -c -d eth0 -O /tmp/chamadas_$(date +%Y%m%d).pcap
```

### 3. Analisar Captura Existente

```bash
# Abrir PCAP do tcpdump
sngrep -I /tmp/captura.pcap

# Abrir PCAP com filtro
sngrep -I /tmp/captura.pcap host 10.0.0.5
```

### 4. Captura Sem Interface (Background)

```bash
# Capturar em background sem interface
sudo sngrep -N -d eth0 -O /tmp/captura.pcap -l 1000 &

# Com limite de tempo (usando timeout)
sudo timeout 3600 sngrep -N -d eth0 -O /tmp/captura.pcap
```

### 5. Captura em Servidor de Produção

```bash
# Buffer grande para alto volume de tráfego
sudo sngrep -d eth0 -B 64 -l 5000

# Capturar tráfego entre dois servidores
sudo sngrep -d eth0 'host 10.0.0.1 and host 10.0.0.2'
```

### 6. Captura com RTP

```bash
# Capturar sinalização SIP + streams RTP
sudo sngrep -r -d eth0 port 5060

# Com detecção de DTMF
sudo sngrep -r -t -d eth0
```

---

## Buffer e Performance

### Tamanho do Buffer (-B)

O buffer PCAP determina quanto espaço o kernel reserva para pacotes:

```bash
# Buffer padrão (2 MB) - suficiente para tráfego baixo
sudo sngrep -d eth0

# Buffer grande (64 MB) - para alto volume
sudo sngrep -d eth0 -B 64

# Buffer muito grande (512 MB) - para capturas intensivas
sudo sngrep -d eth0 -B 512
```

**Sintomas de buffer pequeno:**
- Pacotes perdidos (drops)
- Mensagens SIP faltando no call flow
- Chamadas com estado incorreto

### Limite de Diálogos (-l)

```bash
# Limitar a 500 chamadas em memória
sudo sngrep -d eth0 -l 500

# Com rotação (substitui chamadas antigas)
sudo sngrep -d eth0 -l 500 -R
```

---

## Dicas de Captura

1. **Use filtros BPF** sempre que possível - são aplicados no kernel, muito mais eficientes
2. **Defina um limite (-l)** em produção para evitar consumo excessivo de memória
3. **Use -R** (rotação) para capturas de longo prazo
4. **Salve em PCAP** para poder reanalisar depois com sngrep ou Wireshark
5. **Em alta carga**, aumente o buffer (-B) para evitar packet drops
6. **Capture na interface correta** - use `ip addr` ou `ifconfig` para verificar
7. **Loopback** (`-d lo`) para debug de aplicações locais (ex: Asterisk ↔ Kamailio no mesmo host)

---

## Próximo Módulo

→ [05 - Filtros, Busca e Expressões Regulares](05-filtros-e-busca.md)
