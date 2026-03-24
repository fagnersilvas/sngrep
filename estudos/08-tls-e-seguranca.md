# Módulo 08 - TLS, Criptografia e Decriptação

## SIP sobre TLS

### Por que TLS?

SIP em texto claro (UDP/TCP porta 5060) expõe:
- Credenciais de autenticação (digest pode ser atacado)
- Números de telefone e identidade das partes
- Metadados de chamada
- Conteúdo SDP (IPs e portas de mídia)

**SIP/TLS** (porta 5061 por padrão) criptografa toda a sinalização.

### Pilha de Criptografia VoIP

```
┌─────────────┐
│   SRTP      │ ← Mídia criptografada (áudio/vídeo)
├─────────────┤
│   SIP/TLS   │ ← Sinalização criptografada
├─────────────┤
│   TCP       │ ← Transporte confiável (TLS requer TCP)
├─────────────┤
│   IP        │
└─────────────┘
```

---

## Decriptando TLS no sngrep

### Pré-requisitos

1. sngrep compilado com `--with-openssl` ou `--with-gnutls`
2. Acesso à **chave privada RSA** do servidor
3. A conexão TLS **não** pode usar DHE/ECDHE (Perfect Forward Secrecy)

### Limitações Importantes

| Cenário | Decriptável? | Motivo |
|---------|-------------|--------|
| RSA key exchange | Sim | Chave privada suficiente |
| DHE (Diffie-Hellman Ephemeral) | **Não** | Chave de sessão temporária |
| ECDHE | **Não** | Chave de sessão temporária |
| TLS 1.3 | **Não** | Sempre usa PFS |
| Mutual TLS (mTLS) | Parcial | Depende do key exchange |

**Na prática:** Muitos servidores SIP modernos usam ECDHE, tornando a decriptação com chave privada impossível. Neste caso, a captura precisa ser feita no próprio endpoint (antes/depois da criptografia).

### Usando a Chave Privada

```bash
# Via linha de comando
sudo sngrep -d eth0 -k /path/to/server.key

# Via configuração (~/.sngreprc)
set capture.tlsserver 10.0.0.5:5061
set capture.keyfile /path/to/server.key

# Ler PCAP com TLS
sngrep -I captura_tls.pcap -k /path/to/server.key
```

### Formato da Chave

A chave deve estar em formato PEM:

```
-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA...
...
-----END RSA PRIVATE KEY-----
```

Se a chave estiver em outro formato:

```bash
# Converter PKCS#12 para PEM
openssl pkcs12 -in cert.p12 -out server.key -nodes -nocerts

# Converter DER para PEM
openssl rsa -inform DER -in server.key.der -out server.key
```

---

## Configuração TLS no sngreprc

```bash
# Servidor TLS a decriptar
set capture.tlsserver 10.0.0.5:5061

# Arquivo de chave privada
set capture.keyfile /etc/ssl/private/sip-server.key

# Múltiplos servidores (configurar via múltiplas instâncias ou proxy)
```

---

## SRTP - Mídia Criptografada

### O que é SRTP

SRTP (Secure RTP) criptografa o áudio/vídeo. É independente do SIP/TLS.

### Como Identificar no SDP

```
# RTP normal (não criptografado):
m=audio 20000 RTP/AVP 0

# SRTP (criptografado):
m=audio 20000 RTP/SAVP 0
a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:base64key...

# SRTP via DTLS (WebRTC):
m=audio 20000 UDP/TLS/RTP/SAVPF 111
a=fingerprint:sha-256 AB:CD:EF:...
```

### sngrep e SRTP

O sngrep **não** decripta SRTP. Ele pode:
- Ver a sinalização SIP (se em texto claro ou TLS decriptado)
- Identificar que SRTP está em uso pelo SDP
- Capturar pacotes SRTP (mas sem decodificar conteúdo)

Para análise de SRTP, use Wireshark com as chaves de sessão.

---

## Alternativas Quando TLS Não é Decriptável

### 1. Capturar Antes/Depois do TLS

Se você controla o servidor SIP:

```bash
# Muitos PBX/SBCs podem exportar SIP via HEP antes da criptografia
# Exemplo: Kamailio com módulo sipcapture
# O sngrep recebe via EEP (ver módulo 10)
```

### 2. Usar SIP Debug do PBX

```bash
# Asterisk
asterisk -rx 'sip set debug on'
asterisk -rx 'pjsip set logger on'

# FreeSWITCH
fs_cli -x 'sofia global siptrace on'

# Kamailio
# Usar módulo siptrace
```

### 3. Captura no Loopback

Se o PBX decripta TLS e repassa internamente em texto claro:

```bash
# Capturar na interface loopback
sudo sngrep -d lo port 5060
```

### 4. Proxy de Captura

Configurar um proxy SIP (como Oráculo SBC ou Kamailio) que:
1. Recebe TLS do mundo externo
2. Repassa em texto claro internamente
3. O sngrep captura o trecho em texto claro

---

## Boas Práticas de Segurança

### Ao Usar sngrep em Produção

1. **Proteja as chaves privadas** - nunca copie para máquinas inseguras
2. **Apague PCAPs após análise** - contêm dados sensíveis
3. **Limite acesso** - use capabilities ao invés de root
4. **Cuidado com credenciais** - digest auth é visível em texto claro
5. **Não capture em redes de terceiros** sem autorização

### Protegendo Capturas

```bash
# Criptografar PCAP após salvar
gpg -c captura.pcap

# Definir permissões restritivas
chmod 600 captura.pcap

# Apagar com segurança após uso
shred -u captura.pcap
```

---

## Verificando Suporte TLS

```bash
# Verificar se sngrep foi compilado com suporte TLS
sngrep -D

# Procurar por:
# GnuTLS: yes/no
# OpenSSL: yes/no
```

Se ambos mostram "no", recompile com `--with-openssl` ou `--with-gnutls`.

---

## Próximo Módulo

→ [09 - Configuração Avançada (sngreprc)](09-configuracao-avancada.md)
