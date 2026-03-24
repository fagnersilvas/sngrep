# Módulo 01 - Fundamentos do Protocolo SIP

## O que é SIP?

**SIP (Session Initiation Protocol)** é um protocolo de sinalização definido na RFC 3261, usado para iniciar, modificar e encerrar sessões multimídia — principalmente chamadas de voz e vídeo sobre IP (VoIP).

SIP **não** transporta áudio/vídeo. Ele apenas estabelece a sessão. O transporte de mídia é feito pelo **RTP (Real-time Transport Protocol)**.

### Analogia

Pense no SIP como o "correio" que entrega convites para uma reunião. Ele combina onde, quando e como a reunião acontece. A reunião em si (o áudio) acontece por outro canal (RTP).

---

## Arquitetura SIP

### Componentes Principais

| Componente | Função |
|------------|--------|
| **UA (User Agent)** | Dispositivo do usuário (softphone, telefone IP) |
| **UAC (User Agent Client)** | Quem inicia a requisição SIP |
| **UAS (User Agent Server)** | Quem responde a requisição SIP |
| **Proxy Server** | Intermediário que roteia requisições SIP |
| **Registrar** | Servidor que aceita registros de localização |
| **Redirect Server** | Retorna endereço alternativo ao UAC |
| **B2BUA (Back-to-Back UA)** | Atua como UAS e UAC simultaneamente (ex: Asterisk, FreeSWITCH) |

### Diagrama Básico

```
  UAC (Alice)          Proxy SIP          UAS (Bob)
      |                   |                   |
      |--- INVITE ------->|                   |
      |                   |--- INVITE ------->|
      |                   |<-- 180 Ringing ---|
      |<-- 180 Ringing ---|                   |
      |                   |<-- 200 OK --------|
      |<-- 200 OK --------|                   |
      |--- ACK ---------->|                   |
      |                   |--- ACK ---------->|
      |                   |                   |
      |<============= RTP (Áudio) ==========>|
      |                   |                   |
      |--- BYE ---------->|                   |
      |                   |--- BYE ---------->|
      |                   |<-- 200 OK --------|
      |<-- 200 OK --------|                   |
```

---

## Métodos SIP (Requests)

| Método | Descrição | Quando Aparece no sngrep |
|--------|-----------|--------------------------|
| **INVITE** | Inicia uma sessão/chamada | Início de toda chamada |
| **ACK** | Confirma recebimento do 200 OK ao INVITE | Após 200 OK do INVITE |
| **BYE** | Encerra uma sessão estabelecida | Fim de chamada |
| **CANCEL** | Cancela um INVITE pendente | Chamada cancelada antes de atender |
| **REGISTER** | Registra localização no Registrar | Aparece periodicamente |
| **OPTIONS** | Verifica capacidades/keep-alive | Tráfego frequente |
| **SUBSCRIBE** | Solicita notificações de eventos | Presença, BLF |
| **NOTIFY** | Envia notificação de evento | Resposta a SUBSCRIBE |
| **REFER** | Solicita transferência de chamada | Transferência |
| **INFO** | Envia informações durante sessão | DTMF via SIP INFO |
| **MESSAGE** | Mensagem instantânea | Chat SIP |
| **UPDATE** | Modifica sessão sem re-INVITE | Atualização de mídia |
| **PUBLISH** | Publica estado de evento | Presença |
| **PRACK** | ACK provisório (resposta confiável) | Respostas 1xx confiáveis |

---

## Respostas SIP (Responses)

### Classes de Resposta

| Classe | Tipo | Exemplos |
|--------|------|----------|
| **1xx** | Provisórias (Informacional) | 100 Trying, 180 Ringing, 183 Session Progress |
| **2xx** | Sucesso | 200 OK, 202 Accepted |
| **3xx** | Redirecionamento | 301 Moved Permanently, 302 Moved Temporarily |
| **4xx** | Erro do Cliente | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 408 Request Timeout, 480 Temporarily Unavailable, 486 Busy Here, 487 Request Terminated, 488 Not Acceptable Here |
| **5xx** | Erro do Servidor | 500 Server Internal Error, 502 Bad Gateway, 503 Service Unavailable |
| **6xx** | Falha Global | 600 Busy Everywhere, 603 Decline |

### Respostas Mais Comuns no Dia a Dia

| Código | Significado | O que Investigar |
|--------|-------------|------------------|
| **100 Trying** | Proxy recebeu e está processando | Normal |
| **180 Ringing** | Destino está tocando | Normal |
| **183 Session Progress** | Early media (áudio antes de atender) | Normal, verificar SDP |
| **200 OK** | Sucesso | Normal |
| **401/407** | Autenticação necessária | Credenciais, realm |
| **403 Forbidden** | Acesso negado | ACL, permissões |
| **404 Not Found** | Usuário não encontrado | Rota, dialplan |
| **408 Timeout** | Tempo esgotado | Rede, destino indisponível |
| **480 Temporarily Unavailable** | Destino indisponível | Registro, endpoint offline |
| **486 Busy** | Ocupado | Normal, uma linha em uso |
| **487 Request Terminated** | INVITE cancelado | Normal após CANCEL |
| **488 Not Acceptable** | Codec incompatível | Verificar SDP/codecs |
| **503 Service Unavailable** | Servidor sobrecarregado | Capacidade, saúde do servidor |

---

## Estrutura de uma Mensagem SIP

### Request (INVITE)

```
INVITE sip:bob@example.com SIP/2.0
Via: SIP/2.0/UDP 192.168.1.10:5060;branch=z9hG4bK776
Max-Forwards: 70
From: "Alice" <sip:alice@example.com>;tag=1928301774
To: <sip:bob@example.com>
Call-ID: a84b4c76e66710@192.168.1.10
CSeq: 314159 INVITE
Contact: <sip:alice@192.168.1.10:5060>
Content-Type: application/sdp
Content-Length: 142

v=0
o=alice 2890844526 2890844526 IN IP4 192.168.1.10
s=-
c=IN IP4 192.168.1.10
t=0 0
m=audio 49170 RTP/AVP 0 8 101
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:101 telephone-event/8000
```

### Headers Essenciais

| Header | Função | Importância no Troubleshooting |
|--------|--------|-------------------------------|
| **Via** | Caminho percorrido pela mensagem | Rastrear rota, detectar NAT |
| **From** | Identificação do originador | Quem ligou |
| **To** | Identificação do destino | Para quem ligou |
| **Call-ID** | Identificador único da sessão | Correlacionar mensagens de um mesmo diálogo |
| **CSeq** | Número sequencial + método | Ordenar transações, detectar retransmissões |
| **Contact** | Endereço direto do UA | Problemas de NAT, roteamento |
| **Via: branch** | Identificador da transação | Distinguir transações |
| **Record-Route** | Forçar proxy no caminho de mídia | Topologia de rede |
| **Max-Forwards** | TTL para evitar loops | Detectar loops de roteamento |

---

## Conceitos Importantes

### Diálogo vs Transação

- **Transação**: Uma requisição + suas respostas (ex: INVITE → 100 → 180 → 200)
- **Diálogo**: Relação peer-to-peer entre dois UAs, identificado por Call-ID + From tag + To tag

### Fluxo de uma Chamada Completa

```
Estado no sngrep:

1. INVITE enviado              → Estado: CALL_SETUP
2. 100 Trying recebido         → Estado: CALL_SETUP
3. 180 Ringing recebido        → Estado: CALL_SETUP
4. 200 OK recebido             → Estado: CALL_SETUP
5. ACK enviado                 → Estado: IN_CALL
6. (conversa acontece via RTP)
7. BYE enviado                 → Estado: IN_CALL
8. 200 OK recebido             → Estado: COMPLETED
```

### Transportes SIP

| Transporte | Porta Padrão | Uso |
|------------|-------------|-----|
| **UDP** | 5060 | Mais comum, sem garantia de entrega |
| **TCP** | 5060 | Mensagens grandes, conexão persistente |
| **TLS** | 5061 | Criptografado, seguro |
| **WSS** | 443/8089 | WebSocket Secure (WebRTC) |

---

## Como o sngrep Usa Esses Conceitos

O sngrep captura pacotes de rede e:

1. **Identifica mensagens SIP** pelo conteúdo (métodos e respostas)
2. **Agrupa por Call-ID** para formar diálogos/chamadas
3. **Rastreia estado** da chamada (setup → in_call → completed)
4. **Exibe call flow** visual com setas mostrando a direção
5. **Permite filtrar** por qualquer header ou atributo SIP

Dominar esses fundamentos é essencial para interpretar corretamente o que o sngrep mostra.

---

## Próximo Módulo

→ [02 - Instalação e Compilação](02-instalacao-e-compilacao.md)
