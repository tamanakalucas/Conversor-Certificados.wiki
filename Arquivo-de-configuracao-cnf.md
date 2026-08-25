# Arquivo de configuração `.cnf`

Em vez de digitar campo a campo, é possível carregar um arquivo de configuração do OpenSSL na aba **Gerar CSR** → segmento **Carregar arquivo .cnf**.

Útil quando o time já mantém arquivos padronizados por ambiente ou por aplicação, ou quando o mesmo certificado é reemitido periodicamente com os mesmos dados.

---

## Como usar

1. Aba **Gerar CSR** → **Carregar arquivo .cnf**
2. Arraste o arquivo na área indicada — ou cole o conteúdo no campo de texto
3. Clique em **Carregar dados**
4. A tela volta para **Preencher manualmente** com os campos já preenchidos e os chips de SAN criados
5. Revise, ajuste o que precisar e clique em **Gerar CSR e chave**

O botão **Ver um exemplo** preenche o campo com um arquivo completo, se você quiser conferir o formato esperado.

> Os dados carregados são só um ponto de partida: tudo continua editável antes de gerar.

---

## Formato completo (o mais comum)

```ini
[ req ]
default_bits       = 2048
default_md         = sha256
prompt             = no
distinguished_name = req_distinguished_name
req_extensions     = v3_req

[ req_distinguished_name ]
C  = BR
ST = SP
L  = São Paulo
O  = Minha Empresa LTDA
OU = Tecnologia da Informação
CN = portal.empresa.com.br

[ v3_req ]
keyUsage       = keyEncipherment, dataEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = portal.empresa.com.br
DNS.2 = www.portal.empresa.com.br
DNS.3 = portal-hml.empresa.com.br
IP.1  = 10.20.30.40
```

Esse é o formato que se usa com:

```bash
openssl req -new -config portal.cnf -newkey rsa:2048 -nodes \
  -keyout portal.key -out portal.csr
```

---

## Todos os formatos aceitos

A leitura é tolerante — não precisa ser exatamente o arquivo acima.

### 1. `prompt = no` (valores literais)

Os valores das chaves são usados diretamente, como no exemplo acima.

### 2. Modo prompt (valores em `*_default`)

Quando o arquivo é feito para uso interativo, as chaves trazem o rótulo da pergunta e o valor fica em `_default`:

```ini
[ req ]
default_bits       = 2048
distinguished_name = req_distinguished_name
prompt             = yes

[ req_distinguished_name ]
countryName                 = Country Name (2 letter code)
countryName_default         = BR
countryName_min             = 2
countryName_max             = 2
stateOrProvinceName         = State or Province Name
stateOrProvinceName_default = SP
0.organizationName          = Organization Name
0.organizationName_default  = Minha Empresa LTDA
commonName                  = Common Name (e.g. server FQDN)
commonName_default          = portal.empresa.com.br
```

Nesse caso o valor usado é o do `_default` — o rótulo ("Country Name (2 letter code)") é ignorado, e as chaves `_min`/`_max` também. Se uma chave estiver em modo prompt **sem** `_default`, ela é ignorada e um aviso aparece na mensagem de retorno.

### 3. SAN por seção (`@alt_names`)

```ini
[ v3_req ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1  = portal.empresa.com.br
DNS.2  = www.portal.empresa.com.br
IP.1   = 10.20.30.40
email.1 = ti@empresa.com.br
```

### 4. SAN inline

```ini
[ v3_req ]
subjectAltName = DNS:portal.empresa.com.br, DNS:www.portal.empresa.com.br, IP:10.20.30.40
```

Os prefixos `DNS:`, `IP:`, `email:` e `URI:` são removidos — o tipo é redetectado pela ferramenta ao criar cada chip.

### 5. Linha de subject no formato do `-subj`

```
/C=BR/ST=SP/L=São Paulo/O=Minha Empresa LTDA/OU=TI/CN=portal.empresa.com.br
```

Basta colar essa linha sozinha no campo de texto.

### 6. Pares soltos, sem seções

```ini
CN = portal.empresa.com.br
O  = Minha Empresa LTDA
OU = Tecnologia da Informação
C  = BR
```

---

## Nomes de campo reconhecidos

Abreviados, por extenso e numerados funcionam igualmente:

| Campo | Aceita |
|---|---|
| País | `C`, `countryName` |
| Estado | `ST`, `stateOrProvinceName`, `stateOrProvince` |
| Cidade | `L`, `localityName`, `locality` |
| Organização | `O`, `organizationName`, `organization`, `0.organizationName` |
| Unidade | `OU`, `organizationalUnitName`, `organizationalUnit` |
| Nome comum | `CN`, `commonName` |
| E-mail | `E`, `email`, `emailAddress` |

O prefixo numérico do OpenSSL (`0.organizationName`, `1.organizationName`) é aceito — ele existe no OpenSSL apenas para permitir chaves repetidas no mesmo arquivo.

Comentários iniciados por `#` são ignorados, assim como aspas em volta dos valores.

---

## `default_bits` e `default_md`

Também são lidos e aplicados aos campos da etapa 2:

| Chave | Valores aplicados | Fora da lista |
|---|---|---|
| `default_bits` | `2048`, `3072`, `4096` | Mantém o valor da tela e exibe aviso |
| `default_md` | `sha256`, `sha384`, `sha512` | Mantém SHA-256 e exibe aviso |

Um arquivo antigo com `default_bits = 1024` e `default_md = sha1`, por exemplo, gera dois avisos — e é bom sinal de que o arquivo precisa ser atualizado.

---

## O que **não** é lido

Diretivas que não afetam o conteúdo do CSR gerado por esta ferramenta:

- `keyUsage`, `extendedKeyUsage`, `basicConstraints` — quem define os usos do certificado é a AC, a partir do template/perfil escolhido. Requisições de uso enviadas no CSR são normalmente sobrescritas
- `default_keyfile`, `encrypt_key`, `output_password`
- `[ ca ]`, `[ policy_* ]` e demais seções relativas à operação de uma AC

Se o seu processo depende de alguma dessas diretivas, informe o time de CA no chamado — é lá que elas são aplicadas.

---

## Mensagens possíveis

| Mensagem | Significado |
|---|---|
| `Dados carregados: CN, O, OU, L, ST, C` | Sucesso — esses campos foram preenchidos |
| `3 SAN: ...` | Chips de SAN criados |
| `Opções: RSA 4096 · SHA512` | `default_bits`/`default_md` aplicados |
| `Avisos: ...` | Carregou, mas algo foi ignorado — leia o detalhe |
| `Nenhum dado de subject encontrado.` | O arquivo não tem nenhuma chave reconhecível. Confira se há uma seção `[ req_distinguished_name ]` |

---

### Páginas relacionadas

[Gerar CSR e chave](Gerar-CSR-e-chave) · [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado)
