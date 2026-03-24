# Módulo 05 - Filtros, Busca e Expressões Regulares

## Sistema de Filtros do sngrep

O sngrep possui **dois níveis** de filtragem:

| Nível | Quando Aplica | Impacto |
|-------|--------------|---------|
| **Filtro BPF** | Na captura (kernel) | Pacotes não capturados nem armazenados |
| **Filtro de Display** | Pós-captura (aplicação) | Pacotes capturados mas ocultos na interface |

---

## Filtros BPF (Captura)

Aplicados na linha de comando, processados pelo kernel:

```bash
# Exemplos práticos
sudo sngrep port 5060
sudo sngrep host 192.168.1.100 and port 5060
sudo sngrep 'src host 10.0.0.1 and dst port 5060'
sudo sngrep 'not host 10.0.0.254'
sudo sngrep 'net 172.16.0.0/16 and udp'
```

**Vantagem:** Extremamente eficiente, reduz carga no sngrep.
**Limitação:** Não filtra por conteúdo SIP (From, To, método, etc.).

---

## Filtros de Display (Interface)

### Acessando o Painel de Filtros

- Pressione `F7` no Call List
- Ou pressione `/` para busca rápida

### Campos de Filtro Disponíveis

| Campo | O que Filtra | Exemplo |
|-------|-------------|---------|
| **SIP From** | Header From da mensagem | `alice`, `sip:alice@example.com` |
| **SIP To** | Header To da mensagem | `bob`, `1234` |
| **Source** | IP de origem do pacote | `192.168.1.10` |
| **Destination** | IP de destino do pacote | `10.0.0.5` |
| **Payload** | Conteúdo completo da mensagem SIP | `audio`, `PCMU` |

### Filtros por Método (Checkboxes)

No painel de filtros, marque/desmarque os métodos SIP:

```
[x] INVITE    [x] REGISTER   [x] SUBSCRIBE
[x] NOTIFY    [ ] OPTIONS    [x] PUBLISH
[x] MESSAGE   [x] INFO       [x] REFER
[x] UPDATE
```

Desmarcar `OPTIONS` é muito útil - remove tráfego de keep-alive que polui a visualização.

---

## Expressões Regulares nos Filtros

Se o sngrep foi compilado com `--with-pcre` ou `--with-pcre2`, os filtros aceitam regex:

### Exemplos Básicos

| Regex | Match |
|-------|-------|
| `alice` | Qualquer lugar que contenha "alice" |
| `^INVITE` | Linhas começando com INVITE |
| `alice\|bob` | "alice" ou "bob" |
| `192\.168\.1\.\d+` | IPs na rede 192.168.1.x |
| `sip:.*@example\.com` | Qualquer usuário @example.com |
| `CSeq: \d+ INVITE` | CSeq de INVITEs |

### Exemplos Avançados

```
# Filtrar por ramal de 4 dígitos
SIP From: sip:\d{4}@

# Filtrar por código de área
SIP To: sip:55\d{2}

# Filtrar User-Agent específico
Payload: User-Agent: Oráculo

# Filtrar chamadas com codec G.711
Payload: PCMU|PCMA

# Filtrar por domínio
SIP From: @example\.com

# Filtrar chamadas com vídeo
Payload: m=video
```

### Referência Rápida de Regex

| Padrão | Significado |
|--------|-------------|
| `.` | Qualquer caractere |
| `*` | Zero ou mais do anterior |
| `+` | Um ou mais do anterior |
| `?` | Zero ou um do anterior |
| `\d` | Dígito (0-9) |
| `\w` | Letra, dígito ou underscore |
| `\s` | Espaço em branco |
| `^` | Início da linha |
| `$` | Fim da linha |
| `[abc]` | Qualquer caractere entre colchetes |
| `[^abc]` | Qualquer caractere exceto os listados |
| `(a\|b)` | "a" ou "b" |
| `{n}` | Exatamente n repetições |
| `{n,m}` | Entre n e m repetições |
| `\.` | Ponto literal (escapado) |

---

## Busca Rápida no Call List

### F3 ou `/` - Busca por Texto

Filtra a lista de chamadas em tempo real conforme você digita:

1. Pressione `/` ou `F3`
2. Digite o texto de busca
3. A lista é filtrada instantaneamente
4. `Enter` para confirmar, `Esc` para cancelar

A busca é feita nas colunas visíveis do Call List.

### Flag -i (Case Insensitive)

```bash
# Busca case-insensitive via linha de comando
sudo sngrep -i -d eth0
```

### Flag -v (Inverter Match)

```bash
# Mostrar tudo EXCETO o que combina com o filtro
sudo sngrep -v -d eth0
```

---

## Filtrando na Linha de Comando

### Flag -c (Apenas Chamadas)

```bash
# Mostrar apenas diálogos INVITE (ignora REGISTER, OPTIONS, etc.)
sudo sngrep -c -d eth0
```

Equivalente a desmarcar todos os métodos exceto INVITE no painel de filtros.

---

## Combinando Filtros

### Estratégia em Camadas

```
Camada 1 (BPF): Filtro bruto no kernel
    └── sudo sngrep -d eth0 'host 10.0.0.1 and port 5060'

Camada 2 (Método): Apenas INVITEs
    └── -c  ou  desmarcar outros métodos no F7

Camada 3 (Display): Filtro por conteúdo
    └── F7 → SIP From: "alice"

Camada 4 (Busca): Busca rápida no resultado
    └── / → texto de busca
```

### Exemplo Prático Completo

**Cenário:** Encontrar chamadas do ramal 1001 para números externos que falharam.

```bash
# Passo 1: Capturar com filtro BPF
sudo sngrep -c -d eth0 port 5060

# Passo 2: Na interface, F7 para filtros
#   SIP From: 1001
#   Desmarcar tudo exceto INVITE

# Passo 3: Ordenar por estado (tecla 'o')
#   Procurar chamadas com estado REJECTED ou CANCELLED

# Passo 4: Enter na chamada para ver o Call Flow
#   Identificar o código de resposta (4xx/5xx)
```

---

## Filtros Úteis para Cenários Comuns

### Problemas de Registro

```
Método: apenas REGISTER marcado
SIP From: <ramal ou IP do telefone>
```

### Chamadas sem Áudio (One-way audio)

```
Método: apenas INVITE
Payload: m=audio
# Depois analisar SDP no Call Flow para verificar IPs de mídia
```

### Autenticação Falhando

```
Payload: 401\|407
# ou
Payload: Unauthorized\|Proxy Authentication Required
```

### Chamadas de/para Número Específico

```
SIP From: 5511999999999
# ou
SIP To: 5511999999999
```

### Tráfego de um IP Específico

```
Source: 192.168.1.100
# ou
Destination: 10.0.0.5
```

### Filtrar por User-Agent

```
Payload: User-Agent: Oráculo\|Oráculo
# Útil para identificar dispositivos específicos
```

### Chamadas com Codec Específico

```
Payload: a=rtpmap:.*opus
# ou
Payload: PCMU\|PCMA\|G729
```

---

## Ordenação

### No Call List

Pressione `o` para alterar a ordenação:

- Por **índice** (ordem de captura) - padrão
- Por **From**
- Por **To**
- Por **Source**
- Por **Destination**
- Por **State**
- Por **Method**

A ordenação ajuda a agrupar chamadas similares para análise em lote.

---

## Dicas de Performance com Filtros

1. **Sempre use BPF** como primeiro nível - processa no kernel
2. **Desmarque OPTIONS** - são keep-alive e poluem a lista
3. **Use -c** quando interessa apenas chamadas (INVITE)
4. **Regex complexas** consomem CPU - use com moderação em produção
5. **Limite o escopo** - filtro mais específico = menos dados processados
6. **Filtro de método** é mais eficiente que regex no payload
7. **PCRE2** é mais rápido que PCRE - prefira na compilação

---

## Próximo Módulo

→ [06 - Análise de Call Flow e Diagnóstico](06-analise-call-flow.md)
