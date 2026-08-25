# Gerar CSR e chave

Aba **🔑 Gerar CSR**. Cria o par chave privada + CSR que você envia para a Autoridade Certificadora.

> Para entender onde esta etapa se encaixa no processo maior, veja [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado).

---

## Etapa 1 — Dados do certificado

Dois caminhos: preencher manualmente ou carregar um arquivo `.cnf` do OpenSSL. O botão fica logo abaixo do título.

### Preencher manualmente

| Campo | Obrigatório | O que colocar |
|---|---|---|
| **Common Name (CN)** | ✅ | O nome principal do serviço: `portal.empresa.com.br`. Para wildcard: `*.empresa.com.br` |
| **Organização (O)** | Depende da AC | Razão social exata, como consta no registro da empresa. ACs OV/EV conferem isso |
| **Unidade (OU)** | Não | Departamento: `Tecnologia da Informação` |
| **Cidade (L)** | Depende da AC | Nome por extenso: `São Paulo` |
| **Estado (ST)** | Depende da AC | Sigla ou nome: `SP` |
| **País (C)** | Depende da AC | **Exatamente 2 letras**: `BR` |
| **E-mail** | Não | Contato técnico. Muitas ACs públicas ignoram este campo |

> ACs públicas modernas costumam usar apenas o CN e o SAN, preenchendo O/L/ST/C a partir do cadastro validado da empresa. ACs internas variam. Na dúvida, preencha tudo.

### Subject Alternative Names (SAN)

O campo de SAN funciona por **chips**: digite o nome e pressione `Enter`.

- O tipo é detectado automaticamente e mostrado no chip: `DNS`, `IP`, `email` ou `URI`.
- O **CN aparece como um chip fixo** (sem o `×`) — ele entra no CSR de qualquer forma, e é mostrado ali só para deixar isso explícito.
- Para adicionar vários de uma vez, **cole uma lista** separada por vírgula ou quebra de linha.
- `Backspace` com o campo vazio remove o último chip.

```
exemplo de lista colada:
portal.empresa.com.br, www.portal.empresa.com.br, portal-hml.empresa.com.br
```

**Por que o SAN importa tanto:** navegadores e clientes modernos validam o nome acessado contra o **SAN**, não contra o CN. Um nome que não estiver no SAN produz erro de certificado, mesmo que esteja no CN.

### Carregar arquivo `.cnf`

Se o time já mantém arquivos de configuração do OpenSSL, use o segmento **Carregar arquivo .cnf**: arraste o arquivo (ou cole o conteúdo) e clique em **Carregar dados**. Os campos e os chips de SAN são preenchidos e ficam editáveis.

Página dedicada, com todos os formatos aceitos: **[Arquivo de configuração .cnf](Arquivo-de-configuracao-cnf)**.

---

## Etapa 2 — Chave privada e assinatura

| Opção | Padrão | Quando mudar |
|---|---|---|
| **Tamanho da chave RSA** | 2048 bits | 3072/4096 se houver exigência de política. Chaves maiores demoram mais para gerar e deixam o handshake TLS mais pesado — 2048 continua adequado para uso geral |
| **Algoritmo de assinatura** | SHA-256 | Só se a AC pedir SHA-384/512. SHA-1 não é oferecido (obsoleto e recusado por qualquer AC séria) |
| **Formato da chave** | PKCS#8 (`BEGIN PRIVATE KEY`) | PKCS#1 (`BEGIN RSA PRIVATE KEY`) para equipamentos e softwares antigos que só aceitam o formato legado |
| **Proteger a chave com senha** | Desligado | Ligue se a chave for trafegar ou repousar fora de um cofre. Veja a observação abaixo |
| **Nome base dos arquivos** | (usa o CN) | Se quiser outro nome de arquivo. `*.` vira `wildcard.` |

### Sobre proteger a chave com senha

Ligar o switch criptografa o arquivo `.key` com AES-256. Consequências:

- ✅ O arquivo sozinho não serve para nada sem a senha.
- ⚠️ **Perdeu a senha, perdeu a chave** — não há recuperação.
- ⚠️ Alguns servidores pedem a senha a cada inicialização, o que atrapalha reinício automático. Nginx e Apache podem ser configurados para isso, mas exige cuidado.
- Se o `.key` vai direto para um cofre corporativo, a senha adiciona pouco. Se vai circular por e-mail ou pen drive — o que não deveria acontecer — ela é essencial.

Guarde a senha **no cofre, em item separado da chave**.

---

## Etapa 3 — Resultado

Depois de clicar em **Gerar CSR e chave**, a geração leva de menos de um segundo (2048 bits) a alguns segundos (4096 bits) — uma barra de progresso mostra o andamento.

> ⚠️ **Baixe os dois arquivos antes de fechar a aba.** Nada fica salvo: nem no navegador, nem em servidor. Fechou sem baixar, perdeu.

Três botões:

| Botão | O que faz |
|---|---|
| **Baixar .key** | A chave privada. Guarde no cofre. **Nunca envie para a AC** |
| **Baixar .csr** | A solicitação. É este arquivo que vai para o time de CA |
| **Usar esta chave no conversor** | Leva a chave para a aba Converter sem passar por disco — útil quando você já tem o certificado emitido em mãos |

Abaixo aparecem os dois conteúdos em texto (com botão de copiar), o **CSR decodificado** — confira ali se subject e SAN saíram como esperado — e o **comando OpenSSL equivalente**, útil para documentar o que foi feito ou reproduzir em automação.

### Conferindo o CSR gerado

O bloco "Certificate Signing Request" mostra:

```
subject            CN=portal.empresa.com.br, O=Minha Empresa LTDA, OU=TI, L=São Paulo, ST=SP, C=BR
SAN                DNS:portal.empresa.com.br, DNS:www.portal.empresa.com.br
chave pública      RSA 2048 bits
assinatura         sha256WithRSAEncryption
auto-assinatura    válida
```

`auto-assinatura: válida` confirma que o CSR está internamente consistente — a chave privada gerada realmente corresponde à pública embutida.

---

## O que fazer com o CSR

Abra o chamado para o time de CA anexando **apenas o `.csr`**. O modelo de solicitação e a diferença entre AC interna e externa estão em [Ciclo de vida do certificado § Envio para a Autoridade Certificadora](Ciclo-de-vida-do-certificado#3-envio-para-a-autoridade-certificadora).

---

## Perguntas comuns desta tela

**O CSR é sigiloso?**
Não. Ele contém apenas dados públicos e a chave pública. Pode ir por e-mail, chamado ou colado no corpo da mensagem.

**Posso gerar um CSR para um domínio que ainda não existe no DNS?**
Sim, tecnicamente. Mas a AC pública vai exigir prova de controle do domínio para emitir — sem DNS, não há como validar.

**Gerei o CSR e perdi a chave. Consigo recuperar?**
Não. Gere um novo par e reenvie o CSR para a AC.

**Preciso de um certificado para vários domínios diferentes (não subdomínios). Dá?**
Sim — basta listar todos no SAN. É o chamado certificado multi-domínio (SAN/UCC). Confirme com a AC se o produto contratado permite.

**Wildcard ou vários SANs?**
Wildcard (`*.empresa.com.br`) é prático quando os subdomínios mudam com frequência, mas concentra o risco: uma chave comprometida afeta tudo. SANs explícitos dão controle mais fino. Muitas empresas restringem wildcard por política — confirme.

---

### Páginas relacionadas

[Arquivo de configuração .cnf](Arquivo-de-configuracao-cnf) · [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado) · [Converter certificados](Converter-certificados) · [Segurança e boas práticas](Seguranca-e-boas-praticas)
