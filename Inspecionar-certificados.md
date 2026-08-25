# Inspecionar certificados

Aba **🔍 Inspecionar**. Decodifica um certificado, uma cadeia, um CSR ou uma chave e mostra o conteúdo em texto legível — o equivalente a `openssl x509 -noout -text`, sem terminal.

---

## Como usar

Arraste o arquivo na área indicada **ou** cole o conteúdo PEM no campo de texto, e clique em **Inspecionar**.

Aceita:

| Tipo | Extensões típicas |
|---|---|
| Certificado | `.crt`, `.cer`, `.pem`, `.der` |
| Cadeia com vários certificados | `.pem`, `.crt`, `ca-bundle` |
| Pacote PKCS#7 | `.p7b` |
| Solicitação | `.csr`, `.req` |
| Chave privada | `.key`, `.pem` |
| Base64 puro | qualquer, sem cabeçalho `-----BEGIN-----` |

Se o arquivo contiver vários certificados, cada um vira um bloco separado ("Certificado 1 de 3").

---

## O que cada campo significa

### Certificado

| Campo | Leitura |
|---|---|
| **subject** | Quem é o dono. `CN=` é o nome principal |
| **issuer** | Quem emitiu. Se `issuer` == `subject`, é um certificado **autoassinado** (raiz, ou de teste) |
| **válido de / até** | Período de validade, com selo de dias restantes ou de expirado |
| **SAN** | **Os nomes que os clientes realmente validam.** Se o nome acessado não estiver aqui, o navegador acusa erro |
| **chave pública** | Algoritmo e tamanho — `RSA 2048 bits` |
| **serial** | Número de série, único por AC. É o que se informa em pedido de revogação |
| **assinatura** | Algoritmo usado pela AC. `sha256WithRSAEncryption` é o esperado hoje |
| **SHA-256** | Fingerprint. Serve para comparar dois arquivos ou confirmar com a AC que é o mesmo certificado |

### CSR

| Campo | Leitura |
|---|---|
| **subject** e **SAN** | O que foi solicitado |
| **chave pública** | O tamanho da chave gerada |
| **auto-assinatura** | `válida` confirma que o CSR é consistente — a chave privada correspondente existe e assinou o pedido |

### Chave privada

Mostra apenas tipo (PKCS#1 ou PKCS#8), se está protegida por senha e o tamanho — quando não está criptografada. **Nenhum material sensível é exibido nem sai do navegador.**

---

## Para que usar na prática

**Conferir o retorno da AC.** Antes de instalar qualquer coisa, jogue o arquivo recebido aqui e confirme CN, SAN, validade e emissor. Erro de SAN descoberto agora custa um chamado; descoberto em produção custa uma indisponibilidade.

**Descobrir o que é um arquivo.** Extensões não são confiáveis: um `.cer` pode ser texto ou binário, um `.crt` pode conter a cadeia inteira. A aba lê todos e mostra o que realmente tem dentro.

**Verificar se a cadeia veio completa.** Carregue o bundle e confira se, para cada certificado, o `issuer` de um corresponde ao `subject` do seguinte — até chegar a um autoassinado (a raiz).

```
Certificado 1:  subject CN=portal.empresa.com.br   issuer CN=AC Intermediária
Certificado 2:  subject CN=AC Intermediária        issuer CN=AC Raiz        ← encadeia ✅
Certificado 3:  subject CN=AC Raiz                 issuer CN=AC Raiz        ← raiz (autoassinada)
```

**Investigar um vencimento.** Descobrir rapidamente quando um certificado expira, sem instalar nada.

**Comparar dois arquivos.** Se o fingerprint SHA-256 é igual, é o mesmo certificado — mesmo que os arquivos estejam em formatos diferentes.

---

## Equivalentes em linha de comando

Para quem quiser fazer o mesmo no terminal:

```bash
# certificado
openssl x509 -in certificado.crt -noout -text

# só o essencial
openssl x509 -in certificado.crt -noout -subject -issuer -dates -ext subjectAltName

# fingerprint
openssl x509 -in certificado.crt -noout -fingerprint -sha256

# CSR
openssl req -in solicitacao.csr -noout -text -verify

# arquivo em DER
openssl x509 -inform DER -in certificado.cer -noout -text

# pacote PKCS#7
openssl pkcs7 -in cadeia.p7b -print_certs -noout

# certificado de um site no ar
echo | openssl s_client -connect portal.empresa.com.br:443 -servername portal.empresa.com.br 2>/dev/null | openssl x509 -noout -text
```

---

### Páginas relacionadas

[Formatos de arquivo](Formatos-de-arquivo) · [Converter certificados](Converter-certificados) · [Solução de problemas](Solucao-de-problemas)
