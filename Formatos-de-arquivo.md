# Formatos de arquivo

A maior fonte de confusão com certificados é que **a extensão do arquivo não diz o que tem dentro**. Um `.cer` pode ser texto ou binário; um `.crt` pode ter um certificado ou uma cadeia inteira. Esta página desfaz o nó.

> Na dúvida sobre um arquivo específico, use a aba [Inspecionar](Inspecionar-certificados) — ela lê todos os formatos abaixo.

---

## Duas dimensões independentes

Todo arquivo de certificado combina **uma codificação** com **um conteúdo**:

| Codificação | Como reconhecer |
|---|---|
| **PEM** | Texto. Abre no bloco de notas e começa com `-----BEGIN ...-----` |
| **DER** | Binário. Abre como caracteres ilegíveis |

| Conteúdo | O que é |
|---|---|
| Certificado | A parte pública, assinada pela AC |
| Chave privada | O segredo |
| Cadeia | Vários certificados |
| Pacote (PKCS#12 / PKCS#7) | Contêiner com várias coisas juntas |

`.cer`, `.crt` e `.pem` são apenas **convenções de nome** — qualquer um deles pode estar em PEM ou DER.

---

## O que você encontra por aí

| Extensão | Normalmente é | Codificação | Contém chave privada? |
|---|---|---|---|
| `.pem` | Certificado, cadeia e/ou chave | PEM | Às vezes |
| `.crt` | Certificado (ou cadeia) | PEM ou DER | ❌ Não |
| `.cer` | Certificado | PEM ou DER | ❌ Não |
| `.der` | Certificado | DER | ❌ Não |
| `.key` | Chave privada | PEM ou DER | ✅ **Sim** |
| `.csr` / `.req` | Solicitação de certificado | PEM | ❌ Não (só a pública) |
| `.pfx` / `.p12` | Certificado + cadeia + chave | DER (PKCS#12) | ✅ **Sim** |
| `.p7b` / `.p7c` | Cadeia de certificados | PEM ou DER (PKCS#7) | ❌ Não |
| `.jks` | Keystore Java | Binário proprietário | Depende |
| `ca-bundle`, `fullchain.pem` | Cadeia concatenada | PEM | ❌ Não |

**Regra de ouro:** os formatos que contêm chave privada são `.key`, `.pfx`/`.p12` e keystores. Esses **nunca** devem ser enviados por e-mail, anexados em chamado ou versionados em Git.

---

## Os cabeçalhos PEM

Abrindo um arquivo PEM no editor de texto, a primeira linha diz tudo:

| Cabeçalho | Conteúdo |
|---|---|
| `-----BEGIN CERTIFICATE-----` | Certificado |
| `-----BEGIN CERTIFICATE REQUEST-----` | CSR |
| `-----BEGIN PRIVATE KEY-----` | Chave privada **PKCS#8**, sem senha |
| `-----BEGIN RSA PRIVATE KEY-----` | Chave privada **PKCS#1** (formato antigo), sem senha |
| `-----BEGIN ENCRYPTED PRIVATE KEY-----` | Chave privada PKCS#8 **protegida por senha** |
| `-----BEGIN PKCS7-----` | Pacote com uma cadeia |

Um arquivo pode ter vários blocos em sequência — é assim que uma cadeia é montada em PEM.

### PKCS#1 vs PKCS#8

Duas formas de embalar a mesma chave RSA:

- **PKCS#1** (`BEGIN RSA PRIVATE KEY`) — formato antigo, específico para RSA
- **PKCS#8** (`BEGIN PRIVATE KEY`) — formato moderno, genérico, **recomendado**

Softwares modernos aceitam os dois. Equipamentos e versões antigas às vezes só aceitam PKCS#1. A ferramenta converte entre eles na aba **Converter** → formato **.KEY**.

---

## O que cada plataforma espera

| Plataforma | Formato |
|---|---|
| **IIS / Windows** | `.pfx` (certificado + chave + cadeia, com senha) |
| **Apache** | `.crt` + `.key` separados, cadeia em arquivo próprio (`SSLCertificateChainFile`) ou concatenada no `.crt` |
| **Nginx** | `.crt` com a cadeia concatenada (leaf primeiro) + `.key` |
| **Tomcat / Java** | `.p12` (padrão desde o Java 9) ou `.jks` |
| **F5, Citrix, appliances** | Geralmente `.pfx`, às vezes `.pem` com cadeia + chave |
| **Azure App Service / Key Vault** | `.pfx` |
| **AWS ACM (importação)** | Certificado, chave e cadeia como **três textos PEM separados** |

Ordem em arquivos concatenados: **sempre leaf primeiro**, depois intermediárias, raiz por último (a raiz é opcional).

---

## Convertendo entre eles

Tudo o que segue está disponível na aba [Converter](Converter-certificados). Os equivalentes em linha de comando:

```bash
# PEM → DER
openssl x509 -in cert.crt -outform DER -out cert.der

# DER → PEM
openssl x509 -inform DER -in cert.der -out cert.crt

# PFX → certificado + chave
openssl pkcs12 -in cert.pfx -clcerts -nokeys -out cert.crt
openssl pkcs12 -in cert.pfx -nocerts -nodes -out cert.key

# certificado + chave + cadeia → PFX
openssl pkcs12 -export -in cert.crt -inkey cert.key -certfile cadeia.crt -out cert.pfx

# P7B → PEM
openssl pkcs7 -in cadeia.p7b -print_certs -out cadeia.pem

# PKCS#1 → PKCS#8
openssl pkcs8 -topk8 -nocrypt -in cert-pkcs1.key -out cert-pkcs8.key

# PFX → JKS
keytool -importkeystore -srckeystore cert.pfx -srcstoretype PKCS12 \
        -destkeystore cert.jks -deststoretype JKS
```

---

## Glossário

| Termo | Significado |
|---|---|
| **CSR** | Certificate Signing Request — a solicitação que contém a chave pública e os dados de identificação |
| **CA / AC** | Certificate Authority / Autoridade Certificadora — quem emite e assina certificados |
| **leaf** | O certificado final, do seu servidor. Na ponta da cadeia |
| **intermediária** | AC subordinada que assinou o seu certificado |
| **raiz** | AC no topo, autoassinada. Já vem instalada nos sistemas operacionais e navegadores |
| **cadeia / chain** | A sequência leaf → intermediária(s) → raiz |
| **CN** | Common Name — o nome principal do subject |
| **SAN** | Subject Alternative Name — a lista de nomes que o certificado cobre. **É o que os clientes validam** |
| **DN** | Distinguished Name — o conjunto de campos do subject (CN, O, OU, L, ST, C) |
| **fingerprint** | Hash do certificado, usado para identificá-lo com precisão |
| **truststore** | Repositório de certificados em que se confia (não tem chave privada) |
| **keystore** | Repositório com certificado **e** chave privada |
| **DV / OV / EV** | Níveis de validação de AC pública: domínio / organização / estendida |
| **DCV** | Domain Control Validation — a prova de que você controla o domínio |
| **ACME** | Protocolo de emissão automatizada (usado pelo Let's Encrypt, entre outros) |

---

### Páginas relacionadas

[Inspecionar certificados](Inspecionar-certificados) · [Converter certificados](Converter-certificados) · [Instalar o certificado](Instalar-o-certificado)
