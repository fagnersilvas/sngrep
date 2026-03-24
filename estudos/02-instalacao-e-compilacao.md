# Módulo 02 - Instalação e Compilação do sngrep

## Instalação via Gerenciador de Pacotes

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install sngrep
```

### CentOS / RHEL / Rocky Linux

```bash
# EPEL pode ser necessário
sudo yum install epel-release
sudo yum install sngrep
```

### Fedora

```bash
sudo dnf install sngrep
```

### Arch Linux

```bash
sudo pacman -S sngrep
# ou via AUR
yay -S sngrep
```

### macOS (Homebrew)

```bash
brew install sngrep
```

### Alpine Linux

```bash
apk add sngrep
```

---

## Compilação a Partir do Código Fonte

### Por que Compilar?

- Versão mais recente com correções/recursos
- Habilitar features opcionais (TLS, PCRE2, EEP, IPv6)
- Customizar para ambientes específicos
- Estudar e modificar o código

### Dependências de Compilação

#### Debian/Ubuntu

```bash
sudo apt install build-essential autoconf automake
sudo apt install libpcap-dev libncursesw5-dev

# Opcionais
sudo apt install libssl-dev       # OpenSSL (TLS)
sudo apt install libgnutls28-dev  # GnuTLS (TLS alternativo)
sudo apt install libpcre3-dev     # PCRE (regex)
sudo apt install libpcre2-dev     # PCRE2 (regex v2)
sudo apt install zlib1g-dev       # Suporte a gzip em PCAPs
```

#### CentOS/RHEL

```bash
sudo yum groupinstall "Development Tools"
sudo yum install libpcap-devel ncurses-devel

# Opcionais
sudo yum install openssl-devel
sudo yum install gnutls-devel
sudo yum install pcre-devel
sudo yum install zlib-devel
```

#### macOS

```bash
brew install autoconf automake libpcap ncurses openssl pcre2
```

### Compilação com Autotools (Método Principal)

```bash
# 1. Clonar o repositório
git clone https://github.com/irontec/sngrep.git
cd sngrep

# 2. Inicializar o sistema de build
./bootstrap.sh

# 3. Configurar (ver opções abaixo)
./configure

# 4. Compilar
make

# 5. Instalar
sudo make install
```

### Compilação com CMake (Alternativa)

```bash
git clone https://github.com/irontec/sngrep.git
cd sngrep

cmake .
make
sudo make install
```

---

## Opções de Configuração (./configure)

### Flags de Features

| Flag | Descrição |
|------|-----------|
| `--with-openssl` | Habilita decriptação TLS via OpenSSL |
| `--with-gnutls` | Habilita decriptação TLS via GnuTLS |
| `--with-pcre` | Habilita regex Perl-compatible (PCRE) |
| `--with-pcre2` | Habilita PCRE versão 2 |
| `--with-zlib` | Suporte a PCAPs comprimidos com gzip |
| `--enable-ipv6` | Habilita suporte a IPv6 |
| `--enable-unicode` | Habilita caracteres Unicode (wide chars) |
| `--enable-eep` | Habilita protocolo EEP (HEP/HOMER) |
| `--enable-debug` | Compila com símbolos de debug |

### Incompatibilidades

- `--with-openssl` e `--with-gnutls` são **mutuamente exclusivos**
- `--with-pcre` e `--with-pcre2` são **mutuamente exclusivos**

### Exemplo: Compilação Completa

```bash
./configure \
    --with-openssl \
    --with-pcre2 \
    --with-zlib \
    --enable-ipv6 \
    --enable-unicode \
    --enable-eep

make -j$(nproc)
sudo make install
```

### Exemplo: Compilação Mínima

```bash
./configure
make
sudo make install
```

---

## Verificando a Instalação

```bash
# Verificar versão
sngrep -V

# Verificar localização do binário
which sngrep

# Verificar man page
man sngrep

# Teste rápido (requer permissão de captura)
sudo sngrep -d lo
```

### Verificar Features Compiladas

```bash
# Mostrar configurações compiladas
sngrep -D
```

A saída mostra quais features foram habilitadas na compilação.

---

## Permissões de Captura

### O Problema

O sngrep precisa de acesso privilegiado para capturar pacotes de rede (usa libpcap).

### Soluções

#### Opção 1: Executar como root (mais simples)

```bash
sudo sngrep
```

#### Opção 2: Capabilities do Linux (recomendado para produção)

```bash
# Dar permissão de captura de rede ao binário
sudo setcap cap_net_raw,cap_net_admin=eip $(which sngrep)

# Verificar
getcap $(which sngrep)

# Agora funciona sem sudo
sngrep
```

#### Opção 3: Grupo de acesso

```bash
# Adicionar usuário ao grupo que tem acesso ao device de captura
sudo usermod -aG wireshark $USER
# (requer logout/login)
```

### Lendo PCAPs (não precisa de root)

```bash
# Ler arquivo PCAP não requer privilégio de captura
sngrep -I captura.pcap
```

---

## Estrutura Após Instalação

| Arquivo | Localização Padrão |
|---------|-------------------|
| Binário | `/usr/local/bin/sngrep` ou `/usr/bin/sngrep` |
| Config global | `/etc/sngreprc` ou `/usr/local/etc/sngreprc` |
| Config usuário | `~/.sngreprc` |
| Man page | `/usr/local/share/man/man1/sngrep.1` |

---

## Dicas

- Sempre compile com `--with-openssl` ou `--with-gnutls` se trabalha com SIP sobre TLS
- `--with-pcre2` melhora significativamente a performance de filtros com regex
- `--enable-eep` é essencial se usa HOMER/HEP para monitoramento centralizado
- `--enable-unicode` melhora a renderização de caracteres especiais na interface
- Use `make -j$(nproc)` para compilar usando todos os cores disponíveis

---

## Próximo Módulo

→ [03 - Interface e Navegação](03-interface-e-navegacao.md)
