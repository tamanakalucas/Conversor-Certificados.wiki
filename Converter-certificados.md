# Converter certificados

Aba **🔄 Converter**. Fluxo de três etapas: carregar a origem → conferir o que foi detectado → escolher o formato de saída.

O uso mais frequente é o do final do processo: **juntar o certificado que a AC emitiu com a sua chave privada para gerar um `.pfx`**.

---

## Etapa 1 — Carregar certificado de origem

Dois pontos de partida, no segmento no topo do painel.

### Origem: PFX / P12

Para quando você **já tem** um `.pfx` e quer extrair partes dele (o `.crt`, a `.key`, a cadeia) ou reempacotá-lo.

| Campo | Observação |
|---|---|
| Arquivo `.pfx` / `.p12` | Arraste ou clique |
| Senha do arquivo | A senha usada quando o PFX foi criado |

Clique em **Ler certificado**. Todos os certificados e a chave privada de dentro do PFX são carregados.

### Origem: PEM / CRT + chave

Para quando você tem os arquivos separados — é o caso depois de receber o retorno da AC.

| Campo | Obrigatório | O que enviar |
|---|---|---|
| **Certificado** | ✅ | O `.cer`/`.crt`/`.pem`/`.der` que a AC emitiu. Se o arquivo já contiver a cadeia inteira, ela é detectada automaticamente |
| **Chave privada** | Para gerar PFX ou KEY | O `.key` gerado junto com o CSR |
| **Cadeia / CA intermediária** | Recomendado | O `.p7b`, bundle ou intermediárias. **Aceita vários arquivos de uma vez** |
| **Senha da chave** | Só se a chave for protegida | |

Formatos aceitos nos campos de certificado e cadeia:

- PEM (texto, `-----BEGIN CERTIFICATE-----`), com um ou vários certificados no mesmo arquivo
- DER (binário)
- Base64 puro, sem as linhas de cabeçalho
- PKCS#7 (`.p7b`), em PEM ou DER

A chave aceita PKCS#1 e PKCS#8, em texto ou DER, com ou sem senha.

> 💡 Se você acabou de gerar a chave na aba **Gerar CSR**, o botão *"Usar esta chave no conversor"* traz ela para cá sem passar por disco. Um switch aparece confirmando qual chave será usada.

---

## Etapa 2 — Conteúdo detectado

Cada certificado carregado vira um cartão com subject, emissor, validade, serial e SAN.

### Selos

| Selo | Significado |
|---|---|
| **leaf** | É o certificado do servidor — o que fica na ponta da cadeia |
| **chave privada** | Este certificado corresponde à chave carregada |
| **válido · N dia(s)** | Dias restantes até o vencimento |
| **expirado** | Já venceu |
| **ainda não válido** | A data de início é futura |

### Controles

- **Caixa de seleção** — marca se o certificado entra no arquivo exportado. Desmarque a raiz se quiser um PFX sem ela (a raiz costuma ser dispensável: o cliente já a tem).
- **definir como leaf** — troca qual é o certificado principal. A ferramenta detecta sozinha (o leaf é aquele que não é emissor de nenhum outro da lista), mas você pode corrigir.

### A validação chave ↔ certificado

Abaixo da lista aparece uma das três mensagens:

| Mensagem | O que fazer |
|---|---|
| ✅ *A chave privada corresponde ao certificado leaf* | Seguir |
| ⚠️ *A chave corresponde a outro certificado da lista, não ao leaf selecionado* | Clicar em **definir como leaf** no cartão certo |
| ❌ *A chave privada NÃO corresponde a nenhum certificado carregado* | Chave errada — veja [Solução de problemas](Solucao-de-problemas#a-chave-privada-não-corresponde-ao-certificado) |

A comparação é feita entre o módulo RSA da chave e o do certificado — o mesmo que `openssl rsa -noout -modulus | openssl md5` faz. **A geração do PFX é bloqueada se não baterem**, porque o arquivo resultante não funcionaria em servidor nenhum.

---

## Etapa 3 — Formato de saída

| Formato | Contém | Quando usar |
|---|---|---|
| **.PEM** | Cadeia inteira + chave (opcional), em texto | Apache, Nginx, HAProxy, muitos appliances |
| **.CRT** | Só o leaf, texto Base64 | Apache/Nginx (junto com a `.key` separada) |
| **.CRT (DER)** | Só o leaf, binário | Sistemas que exigem DER |
| **.CER** | Igual ao .CRT — só muda a extensão | Ambientes Windows costumam usar `.cer` |
| **.CER (DER)** | Igual ao .CRT (DER) | |
| **.PFX / .P12** | Cadeia + chave privada, protegido por senha | **IIS, Windows, Azure, F5, muitos appliances** |
| **.JKS** | Só certificados (truststore) | Java, quando o objetivo é confiar em ACs |
| **.KEY** | Só a chave privada | Extrair a chave de um PFX |

Os arquivos saem nomeados pelo CN do certificado leaf.

### Opções do .PEM

- **Incluir a chave privada no arquivo** — liga/desliga. Um PEM com cadeia + chave é o que muitos appliances esperam em um upload único; Nginx e Apache preferem arquivos separados.
- **Formato da chave** — PKCS#8 (`BEGIN PRIVATE KEY`) ou PKCS#1 (`BEGIN RSA PRIVATE KEY`).

Ordem do arquivo gerado: leaf → intermediária → raiz → chave.

### Opções do .PFX / .P12

| Opção | Observação |
|---|---|
| **Senha do novo PFX** | Obrigatória. Será pedida na instalação — guarde no cofre |
| **Nome amigável (alias)** | Como o certificado aparece na lista do Windows/IIS. Use algo reconhecível: `portal.empresa.com.br` |
| **Algoritmo de cifra** | **3DES** (padrão) para máxima compatibilidade — Windows, IIS e Java antigo. **AES-256** é mais moderno, use quando souber que o destino aceita |

A cadeia é montada automaticamente na ordem correta (leaf → intermediária → raiz), seguindo o emissor de cada certificado.

O bloco **Comando OpenSSL equivalente** mostra a linha de comando correspondente às opções escolhidas — útil para documentar ou automatizar depois.

### Opções do .JKS

Gera um **truststore**: só certificados públicos, sem chave privada.

Para um keystore Java **com** a chave privada, gere primeiro o `.pfx` e converta:

```bash
keytool -importkeystore \
  -srckeystore certificado.pfx -srcstoretype PKCS12 \
  -destkeystore certificado.jks -deststoretype JKS
```

O formato JKS com chave privada usa um algoritmo proprietário da Oracle que não foi reimplementado aqui. Vale notar que, desde o Java 9, **PKCS#12 é o formato padrão de keystore** — na maioria dos casos você pode usar o `.pfx` diretamente, sem converter.

### Opções do .KEY

- **Formato**: PKCS#8 ou PKCS#1
- **Senha de criptografia**: em branco gera a chave sem senha. Com senha, sai como PKCS#8 criptografado (AES-256), independentemente do formato escolhido acima

---

## Receitas

### Montar o PFX a partir do retorno da AC

1. Segmento **PEM / CRT + chave**
2. Certificado: o `.cer`/`.crt` da AC
3. Chave privada: o `.key` do CSR + senha, se houver
4. Cadeia: o `.p7b`/bundle da AC
5. **Ler certificado** → confirmar a mensagem verde de correspondência
6. Formato **.PFX / .P12** → senha + alias → **Converter e baixar**

### Extrair a chave e o certificado de um PFX (para Nginx/Apache)

1. Segmento **PFX / P12** → arquivo + senha → **Ler certificado**
2. Formato **.PEM**, com *Incluir a chave privada* **desligado** → baixe a cadeia
3. Formato **.KEY**, sem senha → baixe a chave

Resultado: um `.pem` com a cadeia (para `ssl_certificate`) e um `.key` (para `ssl_certificate_key`).

### Trocar a senha de um PFX

1. Leia o PFX com a senha antiga
2. Formato **.PFX / .P12** com a senha nova
3. Baixe

### Converter um PFX moderno para 3DES (compatibilidade)

Mesmo caminho acima, escolhendo **3DES** no algoritmo de cifra. Resolve casos de appliance ou Java antigo que recusa PFX gerado com AES.

### Recomeçar

O botão **Recomeçar**, ao lado de *Converter e baixar*, limpa arquivos, senhas e seleções de uma vez.

---

### Páginas relacionadas

[Formatos de arquivo](Formatos-de-arquivo) · [Instalar o certificado](Instalar-o-certificado) · [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado) · [Solução de problemas](Solucao-de-problemas)
