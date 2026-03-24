# Módulo 09 - Configuração Avançada (sngreprc)

## Arquivos de Configuração

### Ordem de Carregamento (prioridade crescente)

| # | Localização | Escopo |
|---|-------------|--------|
| 1 | `/etc/sngreprc` | Sistema (todos os usuários) |
| 2 | `~/.sngreprc` | Usuário |
| 3 | `$SNGREPRC` (variável de ambiente) | Customizado |
| 4 | `-f arquivo` (linha de comando) | Sessão específica |

Configurações de maior prioridade sobrescrevem as anteriores.

### Ignorar Configuração Padrão

```bash
# Iniciar sem carregar nenhum arquivo de configuração
sngrep -F

# Iniciar com configuração customizada apenas
sngrep -F -f /path/to/custom.sngreprc
```

---

## Diretivas de Configuração

### set - Definir Valores

```bash
set <chave> <valor>
```

### alias - Mapear IPs para Nomes

```bash
alias <IP> <Nome>
```

### Keybinding (bind/unbind)

```bash
# Não é "bind", é diretiva "key" em versões recentes
# Consultar wiki para sintaxe exata da versão
```

---

## Configurações de Captura

```bash
## Interface de captura padrão
set capture.device eth0

## Arquivo de saída PCAP
set capture.outfile /tmp/sngrep_capture.pcap

## Tamanho do buffer PCAP em MB
set capture.buffer 2

## Limite de diálogos capturados (0 = ilimitado)
set capture.limit 5000

## Rotacionar quando atingir o limite
set capture.rotate on

## Capturar payload RTP
set capture.rtp on

## Parsear eventos DTMF (telephone-event)
set capture.rtp.timeout on

## Capturar mensagens SIP incompletas/malformadas
set sip.noincomplete on

## Agrupar chamadas por Call-ID (ignorar tags)
set sip.calls off
```

---

## Configurações de Display

```bash
## Cor de fundo (default, black, white)
set background.dark on

## Modo de cor (mono, 16, 256)
set syntax on

## Highlight de sintaxe nas mensagens SIP
set syntax.tag on

## Exibir hostname ao invés de IP (DNS reverso)
set capture.lookup on

## Cor para diferentes tipos de seta
set syntax.branch on
```

---

## Configurações do Call List

```bash
## Colunas visíveis e largura
set cl.column0 index
set cl.column0.width 4
set cl.column1 method
set cl.column1.width 10
set cl.column2 sipfrom
set cl.column2.width 30
set cl.column3 sipto
set cl.column3.width 30
set cl.column4 src
set cl.column4.width 22
set cl.column5 dst
set cl.column5.width 22
set cl.column6 state
set cl.column6.width 14
set cl.column7 msgcnt
set cl.column7.width 5

## Coluna de ordenação padrão (0 = primeira coluna)
set cl.default.sort 0

## Direção de ordenação (asc/desc)
set cl.default.sortorder asc

## Autoscroll (seguir novas chamadas)
set cl.autoscroll on

## Scrollbar visível
set cl.scrollbar on

## Filtrar apenas INVITEs por padrão
set cl.deffilter.invite on
set cl.deffilter.register off
set cl.deffilter.subscribe off
set cl.deffilter.notify off
set cl.deffilter.options off
set cl.deffilter.publish off
set cl.deffilter.message off
set cl.deffilter.info off
set cl.deffilter.refer off
set cl.deffilter.update off
```

### Colunas Disponíveis

| ID da Coluna | Conteúdo |
|-------------|----------|
| `index` | Número sequencial |
| `method` | Método SIP |
| `sipfrom` | Header From |
| `sipto` | Header To |
| `sipfromuser` | Apenas usuário do From |
| `siptouser` | Apenas usuário do To |
| `src` | IP:porta de origem |
| `dst` | IP:porta de destino |
| `state` | Estado da chamada |
| `msgcnt` | Contagem de mensagens |
| `date` | Data da primeira mensagem |
| `time` | Hora da primeira mensagem |
| `transport` | Transporte (UDP/TCP/TLS) |
| `convdur` | Duração da conversa |
| `totaldur` | Duração total |
| `reason` | Reason header |
| `warning` | Warning header |

---

## Configurações do Call Flow

```bash
## Exibir informação SDP
set cf.sdpinfo off

## Exibir mídia/RTP
set cf.media on

## Exibir setas de RTP
set cf.forceraw on

## Highlight de sintaxe no preview
set cf.highlight on

## Largura do campo de timestamp
set cf.timestampfmt %H:%M:%S.%f

## Exibir delta time ao invés de timestamp absoluto
set cf.deltatime off

## Scroll horizontal do raw preview
set cf.scrollstep 4

## Localização do raw preview (right, bottom)
set cf.rawpreview right
```

---

## Configurações de TLS

```bash
## Servidor TLS (IP:porta)
set capture.tlsserver 10.0.0.5:5061

## Chave privada RSA
set capture.keyfile /etc/ssl/private/sip.key
```

---

## Configurações de EEP/HEP

```bash
## Habilitar recebimento HEP
set eep.listen on

## Porta de escuta HEP
set eep.listen.port 9060

## Endereço de escuta
set eep.listen.address 0.0.0.0

## Versão HEP (2 ou 3)
set eep.listen.version 3

## Enviar pacotes via HEP
set eep.send on
set eep.send.address 10.0.0.100
set eep.send.port 9060
set eep.send.version 3

## Senha HEP
set eep.send.pass secret123
```

---

## Aliases (Apelidos para IPs)

Aliases substituem endereços IP por nomes legíveis no Call Flow:

```bash
## Syntax: alias <IP> <Nome>
alias 192.168.1.10 PBX-Principal
alias 192.168.1.11 PBX-Backup
alias 10.0.0.1 SBC-Externo
alias 10.0.0.5 Gateway-PSTN
alias 172.16.0.100 Oráculo-SBC
alias 192.168.1.50 Telefone-Recepção
alias 192.168.1.51 Telefone-Diretoria
```

### Resultado no Call Flow

Sem alias:
```
192.168.1.10:5060    10.0.0.5:5060
       |--- INVITE --->|
```

Com alias:
```
PBX-Principal        Gateway-PSTN
       |--- INVITE --->|
```

Muito mais legível em ambientes com muitos servidores.

---

## Exemplo Completo de sngreprc

```bash
##
## sngreprc - Configuração do sngrep
## Copiar para ~/.sngreprc
##

## ─── Captura ───────────────────────────────
set capture.device eth0
set capture.limit 2000
set capture.rotate on
set capture.rtp on
set capture.buffer 8

## ─── Display ───────────────────────────────
set background.dark on
set syntax on
set syntax.tag on

## ─── Call List ─────────────────────────────
# Colunas
set cl.column0 index
set cl.column0.width 5
set cl.column1 method
set cl.column1.width 8
set cl.column2 sipfromuser
set cl.column2.width 20
set cl.column3 siptouser
set cl.column3.width 20
set cl.column4 src
set cl.column4.width 22
set cl.column5 dst
set cl.column5.width 22
set cl.column6 state
set cl.column6.width 12
set cl.column7 msgcnt
set cl.column7.width 4
set cl.column8 totaldur
set cl.column8.width 10

# Ordenação
set cl.default.sort 0
set cl.default.sortorder desc

# Autoscroll para seguir novas chamadas
set cl.autoscroll on
set cl.scrollbar on

# Filtros padrão: mostrar apenas chamadas
set cl.deffilter.invite on
set cl.deffilter.register off
set cl.deffilter.subscribe off
set cl.deffilter.notify off
set cl.deffilter.options off
set cl.deffilter.publish off
set cl.deffilter.message off
set cl.deffilter.info off
set cl.deffilter.refer on
set cl.deffilter.update off

## ─── Call Flow ─────────────────────────────
set cf.highlight on
set cf.sdpinfo off
set cf.media on

## ─── TLS ───────────────────────────────────
# set capture.tlsserver 10.0.0.5:5061
# set capture.keyfile /etc/ssl/private/sip.key

## ─── HEP/HOMER ─────────────────────────────
# set eep.listen on
# set eep.listen.port 9060
# set eep.listen.version 3

## ─── Aliases ───────────────────────────────
alias 192.168.1.10 PBX-A
alias 192.168.1.11 PBX-B
alias 10.0.0.1 SBC
alias 10.0.0.5 Gateway
```

---

## Dicas

1. **Comece simples** - adicione configurações conforme necessidade
2. **Desabilite OPTIONS e REGISTER** nos filtros padrão se foca em chamadas
3. **Use aliases** - melhora drasticamente a legibilidade
4. **Configure colunas** para mostrar o que é mais relevante ao seu ambiente
5. **Mantenha versões** do sngreprc para ambientes diferentes
6. **Teste com -D** para verificar configurações antes de usar:
   ```bash
   sngrep -D
   ```

---

## Próximo Módulo

→ [10 - HEP/HOMER e Integrações](10-hep-homer-integracao.md)
