# Módulo 03 - Interface, Painéis e Navegação

## Visão Geral da Interface

O sngrep usa **ncurses** para criar uma interface de terminal com múltiplos painéis interativos. A navegação é feita inteiramente pelo teclado.

---

## Painéis Disponíveis

| Painel | Descrição | Como Acessar |
|--------|-----------|-------------|
| **Call List** | Lista principal de chamadas capturadas | Tela inicial |
| **Call Flow** | Diagrama de fluxo (ladder diagram) | Enter na chamada |
| **Call Raw** | Mensagem SIP bruta/completa | `R` no Call Flow |
| **Filter** | Diálogo de filtros | `F7` ou `/` |
| **Column Select** | Selecionar colunas visíveis | `t` |
| **Save** | Salvar captura em arquivo | `F2` ou `s` |
| **Settings** | Configurações da aplicação | `F8` |
| **Stats** | Estatísticas de captura | Pelo menu |
| **Message Diff** | Comparar duas mensagens | Selecionar 2 mensagens, `D` |

---

## Painel: Call List (Lista de Chamadas)

Este é o painel principal. Mostra todas as chamadas capturadas em formato de tabela.

### Colunas Padrão

| Coluna | Significado |
|--------|-------------|
| **Index** | Número sequencial da chamada |
| **Method** | Método SIP inicial (INVITE, REGISTER, etc.) |
| **From** | Header From (quem originou) |
| **To** | Header To (destino) |
| **Src** | IP:porta de origem |
| **Dst** | IP:porta de destino |
| **State** | Estado atual da chamada |
| **Msgs** | Quantidade de mensagens SIP no diálogo |

### Colunas Adicionais Disponíveis

| Coluna | Significado |
|--------|-------------|
| **Date** | Data da primeira mensagem |
| **Time** | Hora da primeira mensagem |
| **MsgSrc** | IP:porta da última mensagem |
| **MsgDst** | IP:porta da última mensagem |
| **Reason** | Motivo de desconexão |
| **Warning** | Código de warning SIP |
| **Transport** | UDP/TCP/TLS/WS |
| **Convdur** | Duração da conversa |
| **Totaldur** | Duração total (sinalização + conversa) |

### Teclas no Call List

| Tecla | Ação |
|-------|------|
| `↑` / `↓` | Navegar entre chamadas |
| `Enter` | Abrir Call Flow da chamada selecionada |
| `Space` | Selecionar/desselecionar chamada (para agrupar) |
| `F2` / `s` | Salvar chamadas em PCAP |
| `F3` / `/` | Busca/filtro rápido |
| `F4` | Busca estendida |
| `F7` | Abrir painel de filtros |
| `F8` | Configurações |
| `t` | Selecionar colunas visíveis |
| `o` | Alterar ordenação |
| `A` | Toggle autoscroll |
| `c` | Filtrar apenas INVITEs (chamadas) |
| `l` | Mudar limite de chamadas exibidas |
| `F1` / `h` | Ajuda |
| `F10` / `q` / `Esc` | Sair |

### Estados das Chamadas

| Estado | Cor | Significado |
|--------|-----|-------------|
| **CALL_SETUP** | Amarelo | Chamada sendo estabelecida |
| **IN_CALL** | Verde | Chamada em andamento (falando) |
| **COMPLETED** | Ciano | Chamada encerrada normalmente |
| **CANCELLED** | Vermelho | Chamada cancelada (CANCEL enviado) |
| **REJECTED** | Vermelho | Chamada rejeitada (4xx/5xx/6xx) |
| **BUSY** | Vermelho | Destino ocupado (486) |
| **DIVERTED** | Ciano | Chamada redirecionada (3xx) |
| **INCALL** | Verde | Em conversação |

---

## Painel: Call Flow (Diagrama de Fluxo)

O painel mais poderoso para análise. Mostra o fluxo de mensagens SIP no estilo "ladder diagram" (diagrama escada).

### Layout

```
┌─ Timestamps ─┬──── Ladder Diagram ────────────┬── Raw Preview ──┐
│               │                                │                 │
│ 10:30:01.001  │  192.168.1.10    10.0.0.5     │ INVITE sip:...  │
│               │      |--- INVITE -->|          │ Via: SIP/2.0... │
│ 10:30:01.050  │      |<-- 100 ------|          │ From: "Alice".. │
│ 10:30:01.200  │      |<-- 180 ------|          │                 │
│ 10:30:02.100  │      |<-- 200 ------|          │                 │
│ 10:30:02.110  │      |--- ACK ----->|          │                 │
│               │      |              |          │                 │
│ 10:30:45.000  │      |--- BYE ----->|          │                 │
│ 10:30:45.050  │      |<-- 200 ------|          │                 │
│               │                                │                 │
└───────────────┴────────────────────────────────┴─────────────────┘
```

### Elementos Visuais

| Símbolo | Significado |
|---------|-------------|
| `-->` / `--->` | Mensagem da esquerda para direita |
| `<--` / `<---` | Mensagem da direita para esquerda |
| `~>` / `<~` | Fluxo RTP |
| Linhas verticais `|` | Endpoints/agentes SIP |
| Texto na seta | Método SIP ou código de resposta |

### Teclas no Call Flow

| Tecla | Ação |
|-------|------|
| `↑` / `↓` | Navegar entre mensagens |
| `Enter` | Ver mensagem SIP completa (raw) |
| `R` | Modo raw (todas as mensagens) |
| `r` | Toggle painel de preview raw |
| `s` | Toggle exibição de streams RTP |
| `d` | Toggle informação SDP |
| `t` | Toggle timestamps |
| `D` | Comparar duas mensagens (diff) |
| `x` | Expandir chamadas relacionadas (X-Call-ID) |
| `0-9` | Selecionar colunas/endpoints |
| `Space` | Selecionar mensagem para comparação |
| `Esc` / `q` | Voltar ao Call List |

### Interpretando o Call Flow

**Chamada Normal:**
```
INVITE → 100 Trying → 180 Ringing → 200 OK → ACK → [RTP] → BYE → 200 OK
```

**Chamada com Falha:**
```
INVITE → 100 Trying → 503 Service Unavailable → ACK
```

**Chamada Cancelada:**
```
INVITE → 100 Trying → 180 Ringing → CANCEL → 200 OK (do CANCEL) → 487 Request Terminated → ACK
```

---

## Painel: Call Raw (Mensagem Bruta)

Exibe o conteúdo completo da mensagem SIP selecionada, incluindo todos os headers e body (SDP).

### Teclas no Call Raw

| Tecla | Ação |
|-------|------|
| `↑` / `↓` | Scroll do conteúdo |
| `←` / `→` | Mensagem anterior / próxima |
| `Esc` / `q` | Voltar |

---

## Painel: Filter (Filtros)

Permite definir filtros para restringir quais chamadas são exibidas.

### Campos de Filtro

| Campo | Filtra por |
|-------|-----------|
| **SIP From** | Header From |
| **SIP To** | Header To |
| **Source** | IP de origem |
| **Destination** | IP de destino |
| **Payload** | Conteúdo completo da mensagem |

### Filtros por Método

Checkboxes para habilitar/desabilitar métodos:
- INVITE, REGISTER, SUBSCRIBE, NOTIFY, OPTIONS, PUBLISH, MESSAGE, INFO, REFER, UPDATE

### Teclas no Filter

| Tecla | Ação |
|-------|------|
| `Tab` | Próximo campo |
| `Enter` | Aplicar filtros |
| `Esc` | Cancelar |

---

## Painel: Save (Salvar)

### Opções de Salvamento

| Opção | Descrição |
|-------|-----------|
| **All** | Salvar todas as chamadas capturadas |
| **Selected** | Salvar apenas chamadas selecionadas |
| **Displayed** | Salvar apenas chamadas visíveis (pós-filtro) |

### Formatos

| Formato | Descrição |
|---------|-----------|
| **PCAP** | Arquivo de captura padrão (abrível no Wireshark) |
| **PCAP (gzip)** | PCAP comprimido (se compilado com zlib) |
| **TXT** | Texto legível com o call flow |

---

## Painel: Message Diff (Comparação)

Compara duas mensagens SIP lado a lado, destacando diferenças. Útil para:

- Comparar INVITE original com re-INVITE
- Verificar mudanças em headers entre requisição e resposta
- Identificar diferenças em retransmissões

### Como Usar

1. No Call Flow, selecione a primeira mensagem com `Space`
2. Navegue até a segunda mensagem
3. Pressione `D` para ver o diff

---

## Atalhos Globais

| Tecla | Ação |
|-------|------|
| `F1` / `h` | Ajuda |
| `F2` / `s` | Salvar |
| `F7` | Filtros |
| `F8` | Configurações |
| `F10` / `q` | Sair / Voltar |
| `Esc` | Voltar ao painel anterior |

---

## Esquema de Cores

O sngrep usa cores para facilitar a identificação:

| Cor | Uso |
|-----|-----|
| **Verde** | Chamadas em andamento (IN_CALL) |
| **Amarelo** | Chamadas em setup |
| **Vermelho** | Erros, chamadas rejeitadas/canceladas |
| **Ciano** | Chamadas completadas |
| **Azul** | Headers SIP no modo raw |
| **Magenta** | Métodos SIP no call flow |

---

## Dica: Workflow Típico de Análise

```
1. Abrir sngrep (captura ou PCAP)
     ↓
2. Call List: Localizar a chamada de interesse
     ↓  (usar filtros se necessário: F7)
     ↓
3. Enter: Abrir Call Flow
     ↓
4. Analisar o fluxo de mensagens
     ↓  (identificar onde o problema ocorre)
     ↓
5. Enter em mensagem específica: Ver headers completos
     ↓
6. Voltar e verificar RTP se necessário (s)
     ↓
7. Salvar evidência (F2) em PCAP para compartilhar
```

---

## Próximo Módulo

→ [04 - Captura e Leitura de PCAPs](04-captura-e-leitura.md)
