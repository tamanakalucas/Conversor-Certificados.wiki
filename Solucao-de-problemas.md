# Solução de problemas

Mensagens da ferramenta e problemas do processo, com o que fazer em cada caso.

---

## Mensagens da ferramenta

### "A chave privada NÃO corresponde ao certificado"

A ferramenta compara o módulo RSA da chave com o do certificado. Se não batem, o `.pfx` gerado não funcionaria em servidor nenhum — por isso a geração é bloqueada.

Causas, em ordem de frequência:

1. **Chave de outra emissão.** É comum acumular vários `.key` com nomes parecidos. Confira a data e o nome do arquivo.
2. **Chave de outro ambiente.** A de homologação foi usada com o certificado de produção.
3. **Certificado errado.** O arquivo enviado é a AC intermediária, não o certificado do servidor — nesse caso use **definir como leaf** no cartão correto.
4. **Um novo CSR foi gerado depois de enviar o primeiro.** A AC assinou o CSR antigo; a chave que ficou salva é a nova.

Como confirmar por fora — os dois comandos precisam devolver **o mesmo hash**:

```bash
openssl x509 -noout -modulus -in certificado.crt | openssl md5
openssl rsa  -noout -modulus -in chave.key       | openssl md5
```

Se não achar a chave correta: **não há como recuperar**. Gere um novo CSR e peça reemissão à AC.

---

### "A chave está protegida por senha. Preencha o campo Senha da chave"

O `.key` foi gerado com criptografia (`BEGIN ENCRYPTED PRIVATE KEY` ou `Proc-Type: 4,ENCRYPTED`). Preencha o campo **Senha da chave** na etapa 1 e leia o certificado de novo.

### "Senha da chave incorreta"

A senha não abre a chave. Verifique no cofre — a senha da chave e a senha do PFX costumam ser confundidas, são coisas diferentes. Não há recuperação possível.

### "Erro ao ler o PFX/P12 — verifique a senha ou o arquivo"

Senha errada, ou o arquivo não é um PKCS#12 válido. Se a senha está certa e mesmo assim falha, confirme na aba [Inspecionar](Inspecionar-certificados) que o arquivo é realmente um `.pfx` — não um `.cer` renomeado.

### "Este arquivo contém uma chave privada, não um certificado"

Os campos foram trocados: o `.key` foi colocado no campo do certificado. Troque de lugar.

### "Este arquivo é um CSR, não um certificado emitido"

Foi enviado o `.csr` em vez do certificado que a AC devolveu. O CSR é a solicitação; o que instala é o retorno da AC.

### "Apenas chaves RSA são suportadas — chaves EC/DSA não podem ser processadas aqui"

A biblioteca usada (node-forge) não trabalha com curvas elípticas para CSR e PKCS#12. Para chaves ECDSA, use o OpenSSL:

```bash
openssl pkcs12 -export -inkey chave-ec.key -in cert.crt -certfile cadeia.crt -out cert.pfx
```

### "Formato não reconhecido (não é PEM nem DER válido)"

O arquivo está corrompido, truncado, ou não é um certificado. Causas frequentes: cópia incompleta do texto PEM (faltou a linha `-----END-----`), ou arquivo transferido em modo texto entre sistemas diferentes.

### "Nenhum dado de subject encontrado" (ao carregar `.cnf`)

O arquivo não tem nenhuma chave reconhecível. Confira se existe uma seção `[ req_distinguished_name ]` com `CN`, `O`, `OU`, `L`, `ST` ou `C`. Formatos aceitos em [Arquivo de configuração .cnf](Arquivo-de-configuracao-cnf).

### "Nenhum certificado selecionado na etapa 2"

Todas as caixas de seleção foram desmarcadas no painel *Conteúdo detectado*. Marque pelo menos o leaf.

---

## Problemas depois de instalar

### Navegador acusa certificado não confiável, mas o arquivo está correto

Quase sempre é **cadeia incompleta**. O navegador do seu desktop pode até funcionar (ele guarda intermediárias de acessos anteriores), enquanto um cliente Java, um celular ou uma integração falha.

```bash
openssl s_client -connect portal.empresa.com.br:443 -servername portal.empresa.com.br
```

Se `Certificate chain` mostra só o nível `0`, a cadeia não está sendo enviada. Refaça o `.pfx` incluindo o arquivo de cadeia no campo **Cadeia / CA intermediária**, ou concatene as intermediárias no `.crt` (Nginx/Apache).

Em AC interna há uma segunda causa: a **raiz corporativa não está instalada** na máquina cliente. Nesse caso o problema não é o certificado, e sim a distribuição da raiz (normalmente via GPO).

### "O nome do certificado não confere" / `NET::ERR_CERT_COMMON_NAME_INVALID`

O nome acessado não está no **SAN**. Verifique na aba Inspecionar quais nomes o certificado cobre. Não adianta o nome estar no CN: os clientes modernos validam apenas o SAN.

Se faltou um nome, é reemissão: gere um novo CSR com a lista completa e peça um novo certificado.

### Funciona no navegador mas falha em Java

Duas causas mais comuns:

1. Cadeia incompleta (veja acima) — o Java é mais rigoroso que os navegadores.
2. A AC interna não está no `cacerts` do JRE. Importe a raiz:

```bash
keytool -importcert -alias ac-interna -file ac-raiz.crt \
        -keystore $JAVA_HOME/lib/security/cacerts -storepass changeit
```

### O IIS não mostra o certificado na lista de bindings

Normalmente o PFX foi importado sem a chave privada, ou para o repositório errado. Reimporte para **Computador Local → Pessoal** e confirme que o certificado aparece com o ícone de chave.

### Appliance ou sistema antigo recusa o PFX

Gere novamente escolhendo **3DES** no *Algoritmo de cifra* (aba Converter). Se o problema for a chave, exporte em **PKCS#1** em vez de PKCS#8.

### AWS ACM recusa a chave

O ACM não aceita chave protegida por senha. Gere o `.KEY` deixando o campo de senha em branco.

---

## Problemas do processo

### A AC devolveu um arquivo e não sei o que é

Jogue na aba [Inspecionar](Inspecionar-certificados). Ela identifica certificado, cadeia, CSR ou chave, em PEM, DER, base64 puro ou `.p7b`.

### A AC pública recusou o pedido para um nome interno

ACs públicas não emitem para `.local`, `.internal`, nomes de host sem domínio ou IPs privados. Para serviços internos o caminho é a AC interna.

### Perdi a chave privada depois da emissão

O certificado emitido fica inutilizável. Gere um novo par (CSR + chave) e peça reemissão. Peça também a **revogação** do certificado anterior — se a chave se perdeu, você não sabe se ela vazou.

### Preciso revogar um certificado

Abra chamado para o time de CA informando o **número de série** (visível na aba Inspecionar), o CN e o motivo (chave comprometida, serviço desativado, dados incorretos). Em AC pública a revogação passa pelo portal do fornecedor.

### O certificado vence amanhã

Não há atalho para AC pública com validação OV/EV. Caminhos possíveis:

1. Verificar se a AC tem processo de emergência.
2. Em AC interna, escalar com o time de PKI — costuma ser questão de horas.
3. Para ganhar tempo em serviço público, um certificado DV (validação só de domínio) sai em minutos e pode servir de ponte.

Depois, coloque o vencimento na monitoração — veja [Ciclo de vida do certificado § Renovação](Ciclo-de-vida-do-certificado#7-renovação).

---

## A página não funciona

### Fechei a aba antes de baixar a chave

Não há recuperação. Nada é salvo — nem no navegador, nem em servidor. Gere um novo CSR.

### A geração da chave está demorando muito

4096 bits leva alguns segundos, o que é normal. Se travar de vez, é possível que o navegador tenha bloqueado o Web Worker — a página tem um caminho alternativo que só é mais lento. Recarregue e tente 2048 bits.

### Abri o `index.html` direto do disco e ficou lento

Em `file://` o Web Worker não carrega e a geração cai no modo alternativo. Use a URL publicada, ou sirva a pasta por HTTP:

```bash
npx http-server . -p 4173
```

### As fontes não carregaram

A página busca Roboto e IBM Plex Mono no Google Fonts. Sem internet, o navegador usa as fontes do sistema — o layout muda um pouco, mas **todas as funções continuam operando**, porque a biblioteca de criptografia é servida junto com o site.

---

### Páginas relacionadas

[Perguntas frequentes](Perguntas-frequentes) · [Inspecionar certificados](Inspecionar-certificados) · [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado) · [Segurança e boas práticas](Seguranca-e-boas-praticas)
