# Ciclo de vida do certificado

Esta é a página do **processo**, não da ferramenta. Ela cobre o caminho inteiro: da decisão de que você precisa de um certificado até a renovação — incluindo o que acontece fora da plataforma, com o time que controla a Autoridade Certificadora.

---

## Antes de tudo: o princípio que sustenta o processo

O par de chaves tem duas metades:

| | Fica onde | Vai para a AC? |
|---|---|---|
| **Chave privada** (`.key`) | Só com você | ❌ **Nunca** |
| **Chave pública** | Dentro do CSR | ✅ Sim, é o objetivo do CSR |

O **CSR** (Certificate Signing Request) é um arquivo que contém a chave **pública**, os dados de identificação (CN, SAN, organização) e uma assinatura feita com a chave privada — assinatura que prova que você tem a metade privada, sem revelá-la.

Consequência prática: **se alguém pedir sua chave privada por e-mail ou chat, algo está errado no processo.** A AC não precisa dela e não deve recebê-la. Veja [Segurança e boas práticas](Seguranca-e-boas-praticas).

---

## 1. Levantamento

Antes de gerar qualquer coisa, junte estas informações. Elas determinam tudo o que vem depois:

| Informação | Por que importa |
|---|---|
| **Nome principal (CN)** | O domínio que os clientes vão acessar. Ex.: `portal.empresa.com.br` |
| **Nomes alternativos (SAN)** | Todos os outros nomes pelos quais o mesmo serviço responde: `www.`, aliases, IPs internos. Navegadores modernos ignoram o CN e validam **só o SAN** — se um nome não estiver ali, dará erro |
| **AC interna ou externa** | Interna serve só dentro da rede corporativa; externa é confiável na internet pública. Veja a comparação [abaixo](#3-envio-para-a-autoridade-certificadora) |
| **Onde será instalado** | IIS e Windows pedem `.pfx`; Apache e Nginx pedem `.crt` + `.key`; Java pede `.jks` ou `.p12` |
| **Validade desejada** | ACs públicas têm teto regulatório (veja [abaixo](#validade-máxima)); ACs internas seguem a política da empresa |
| **Responsável técnico** | Quem recebe os avisos de vencimento e guarda a chave |

> ⚠️ **Nomes internos em AC pública não são emitidos.** ACs públicas não podem emitir para `.local`, `.internal`, nomes de host sem domínio (`servidor01`) ou IPs privados. Se o serviço é interno, o caminho é a AC interna.

### Sobre o SAN

Regra prática: **liste no SAN todos os nomes, incluindo o próprio CN.** A ferramenta já faz isso automaticamente — o CN aparece como um chip fixo na lista.

```
CN:   portal.empresa.com.br
SAN:  portal.empresa.com.br      ← o mesmo do CN, obrigatório
      www.portal.empresa.com.br
      portal-hml.empresa.com.br
      10.20.30.40                ← só faz sentido em AC interna
```

Curinga (`*.empresa.com.br`) cobre **um** nível de subdomínio: vale para `app.empresa.com.br`, não vale para `app.rh.empresa.com.br` nem para `empresa.com.br` puro (esse precisa entrar no SAN separadamente).

---

## 2. Geração do CSR e da chave

Na aba **Gerar CSR** do site. O passo a passo detalhado está em [Gerar CSR e chave](Gerar-CSR-e-chave).

Resumo:

1. Preencha CN, organização e demais campos — ou carregue um [arquivo `.cnf`](Arquivo-de-configuracao-cnf) se o time já tiver um padrão.
2. Adicione os SANs.
3. Mantenha RSA 2048 e SHA-256, salvo exigência diferente da AC.
4. Clique em **Gerar CSR e chave**.
5. **Baixe os dois arquivos.** Eles não ficam salvos em lugar nenhum.

Ao final você tem:

```
portal.empresa.com.br.csr   → vai para a AC
portal.empresa.com.br.key   → fica com você, guardado em cofre
```

### Guarde a chave imediatamente

Antes de fechar a aba:

- Suba o `.key` para o cofre de segredos da empresa (Vault, CyberArk, Azure Key Vault, Secrets Manager, 1Password/Bitwarden corporativo — o que for o padrão).
- Se optar por proteger a chave com senha na geração, guarde **a senha no mesmo cofre**, em um item separado. Chave protegida com senha perdida é chave perdida.
- Registre no chamado/CMDB onde a chave foi guardada.

Perder a chave privada depois que o certificado foi emitido significa **refazer tudo**: o certificado emitido não serve para nada sem ela.

---

## 3. Envio para a Autoridade Certificadora

Aqui o processo sai da ferramenta. O que você envia é **apenas o arquivo `.csr`** — ele é texto puro, pode ir por anexo de chamado, e-mail ou colado no corpo. Não é sigiloso.

### AC interna vs. AC externa

| | **AC interna** (AD CS, EJBCA, PKI corporativa) | **AC externa/pública** (DigiCert, Sectigo, GlobalSign, Let's Encrypt…) |
|---|---|---|
| Confiança | Só em máquinas que têm a raiz corporativa instalada | Qualquer navegador/SO do mundo |
| Uso típico | Serviços internos, integrações entre sistemas, ambientes de homologação | Sites e APIs expostos na internet |
| Quem aciona | Time de PKI/Segurança, via chamado interno | Time responsável pelo contrato com a AC (ou automação ACME) |
| Prazo típico | Horas a poucos dias | DV: minutos a horas · OV: 1–5 dias úteis · EV: 1–2 semanas |
| Validação exigida | Aprovação interna, template correto | Prova de controle do domínio (e da empresa, em OV/EV) |
| Custo | Interno | Contratado |
| Emite para nome interno? | Sim | **Não** |

### O que o time de CA precisa receber

Anexe o `.csr` e informe, no chamado:

```
Solicitação de emissão de certificado

CN (nome principal) : portal.empresa.com.br
SANs                : portal.empresa.com.br
                      www.portal.empresa.com.br
Tipo de AC          : interna   (ou: externa/pública)
Finalidade          : TLS de servidor (Server Authentication)
Ambiente            : produção  (ou: homologação/desenvolvimento)
Servidor/serviço    : SRV-PORTAL-01 / IIS 10
Validade desejada   : 1 ano (ou conforme política)
Responsável técnico : Nome — e-mail — time
Centro de custo     : (se AC externa/paga)
Chamado relacionado : (mudança/projeto, se houver)

Anexo: portal.empresa.com.br.csr
```

Se a AC interna trabalha com **templates** (é o caso do Microsoft AD CS), pergunte qual usar — normalmente `WebServer` ou um template customizado da empresa. O template define validade, tamanho de chave aceito e usos permitidos; pedir o errado costuma resultar em recusa ou em um certificado que não serve.

### Validações da AC pública (DCV)

Para AC externa, além do CSR a AC exige provar que você controla o domínio. Os três métodos usuais:

| Método | Como funciona | Quem executa |
|---|---|---|
| **DNS** | Criar um registro `TXT` (ou `CNAME`) com um valor fornecido pela AC | Time de DNS/infra |
| **HTTP** | Publicar um arquivo em `http://dominio/.well-known/pki-validation/<arquivo>.txt` | Quem administra o site |
| **E-mail** | A AC envia um link para `admin@`, `administrator@`, `webmaster@`, `hostmaster@` ou `postmaster@` do domínio, ou para o contato do WHOIS | Quem tem a caixa |

Combine isso com antecedência — é o que mais atrasa emissão externa. Para OV/EV há ainda validação da empresa (documentos, telefone listado publicamente).

### Validade máxima

O prazo máximo de certificados públicos vem sendo reduzido pelo CA/Browser Forum. O calendário aprovado prevê reduções escalonadas ao longo dos próximos anos, chegando a poucas semanas no fim da década. **Confirme o teto vigente com a sua AC no momento da emissão** — e planeje a renovação como processo recorrente, não como evento anual. Automação (ACME) deixa de ser conveniência e passa a ser necessidade conforme o prazo encurta.

ACs internas não têm esse teto, mas seguem a política da empresa.

---

## 4. Retorno da AC

A AC devolve o certificado emitido. O formato varia bastante — e essa é a maior fonte de confusão:

| O que costuma vir | Observação |
|---|---|
| `certificado.cer` ou `.crt` | O certificado do seu servidor (o "leaf"). Pode estar em texto (PEM) ou binário (DER) |
| `cadeia.p7b`, `bundle.crt`, `ca-bundle.pem`, `intermediate.crt` | A cadeia: AC intermediária (+ raiz). **Essencial** — sem ela, clientes acusam certificado não confiável |
| Um único `.p7b` ou `fullchain.pem` | Já contém o leaf **e** a cadeia juntos |
| Um `.pfx` pronto | Só acontece quando a AC gerou a chave — o que **não** é o caso aqui, já que você mandou um CSR |

> 💡 A extensão não diz nada sobre o conteúdo. Um `.cer` pode ser texto ou binário; um `.crt` pode conter um ou vários certificados. Use a aba **Inspecionar** para descobrir o que você tem em mãos — ela aceita todos esses formatos.

### Confira antes de instalar

Na aba **[Inspecionar](Inspecionar-certificados)**, jogue o arquivo recebido e verifique:

- ✅ **Subject** — o CN é o que você pediu?
- ✅ **SAN** — todos os nomes solicitados estão lá? *(este é o campo que os navegadores validam)*
- ✅ **Válido de/até** — o período faz sentido?
- ✅ **Emissor** — é a AC esperada?
- ✅ **Chave pública** — RSA 2048 (ou o que você gerou)?

Se algo estiver errado, volte para a AC **antes** de instalar. Corrigir depois costuma exigir reemissão.

---

## 5. Montagem do PFX

Agora as duas metades se reencontram: o certificado que a AC emitiu + a chave privada que ficou com você.

Na aba **Converter** → segmento **PEM / CRT + chave**:

1. **Certificado**: o `.cer`/`.crt` que a AC devolveu.
2. **Chave privada**: o `.key` que você guardou (informe a senha, se tiver).
3. **Cadeia**: o `.p7b`/bundle da AC — pode enviar vários arquivos de uma vez.
4. Clique em **Ler certificado**.
5. Confira o painel **Conteúdo detectado**. A mensagem esperada é:

   > ✔ A chave privada corresponde ao certificado leaf (RSA 2048 bits).

   Se aparecer que **não corresponde**, você está usando a chave errada — veja [Solução de problemas](Solucao-de-problemas#a-chave-privada-não-corresponde-ao-certificado).

6. Escolha o formato **.PFX / .P12**, defina uma senha forte e clique em **Converter e baixar**.

Detalhes e opções em [Converter certificados](Converter-certificados).

**Guarde a senha do PFX no cofre**, junto com a chave. Ela será pedida na instalação — e em toda reinstalação futura.

---

## 6. Instalação e validação

Instruções por plataforma em [Instalar o certificado](Instalar-o-certificado).

Depois de instalar, valide de fora:

```bash
# a cadeia está completa? o nome bate?
openssl s_client -connect portal.empresa.com.br:443 -servername portal.empresa.com.br

# só as datas
echo | openssl s_client -connect portal.empresa.com.br:443 2>/dev/null | openssl x509 -noout -dates
```

Checklist de validação:

- [ ] O navegador mostra o cadeado sem aviso, em uma máquina **que não seja o servidor**
- [ ] A cadeia aparece completa (leaf → intermediária → raiz)
- [ ] Todos os nomes de acesso funcionam (com e sem `www`, aliases)
- [ ] Clientes não-navegador funcionam: Java, .NET, `curl`, integrações
- [ ] Para serviços públicos, um teste externo (ex.: SSL Labs) não aponta cadeia incompleta

> A falha mais comum em produção **não** é o certificado errado — é a **cadeia incompleta**. O navegador do seu desktop pode até funcionar (ele guarda intermediárias em cache de acessos anteriores), enquanto um cliente Java ou um celular falha. Sempre inclua a cadeia no PFX.

---

## 7. Renovação

Certificado não se renova sozinho: é o mesmo processo, de novo.

**Quando começar:** 30 a 45 dias antes do vencimento em AC interna; para AC externa com validação OV/EV, 45 a 60 dias. Com os prazos de validade encurtando, o intervalo entre renovações tende a diminuir — trate isso como rotina de calendário, não como exceção.

**Gerar chave nova ou reaproveitar?**

| | Recomendado | Quando reaproveitar |
|---|---|---|
| **Chave nova a cada renovação** | ✅ Sim, é a boa prática | — |
| Reutilizar a chave/CSR anterior | ⚠️ Só se houver motivo | Key pinning configurado, ou appliance que não permite trocar a chave |

Gerar chave nova limita a janela de exposição caso a chave antiga tenha vazado sem que ninguém soubesse.

**Passos:**

1. Gere **novo CSR + nova chave** (aba Gerar CSR) com os mesmos dados — confira se algum SAN mudou desde a última vez.
2. Abra o chamado com o novo `.csr`, mencionando que é renovação do certificado que vence em `<data>`.
3. Receba, confira, monte o novo `.pfx`.
4. Instale **antes** do vencimento e valide.
5. Só então descarte a chave antiga do cofre — nunca antes de confirmar que o novo está funcionando.

**Registre em algum lugar central** (planilha, CMDB, ferramenta de monitoração) o par *nome do serviço → data de vencimento*. Monitoração ativa de expiração evita a maior parte dos incidentes de TLS.

---

## Quem faz o quê

| Etapa | Você / time da aplicação | Time de CA / PKI | Time de DNS | Segurança |
|---|---|---|---|---|
| Levantar CN e SANs | **Responsável** | Consultado | — | — |
| Gerar CSR e chave | **Responsável** | — | — | — |
| Guardar a chave no cofre | **Responsável** | — | — | Define o padrão |
| Abrir o chamado | **Responsável** | Informado | — | — |
| Aprovar e emitir | Informado | **Responsável** | — | Consultado |
| Validação de domínio (AC pública) | Consultado | **Responsável** | Executa | — |
| Conferir o retorno | **Responsável** | Consultado | — | — |
| Montar o PFX | **Responsável** | — | — | — |
| Instalar e validar | **Responsável** | — | — | — |
| Monitorar vencimento | **Responsável** | Consultado | — | Consultado |

---

## Erros que custam caro

| Erro | Consequência |
|---|---|
| Enviar a chave privada junto com o CSR | Chave comprometida — precisa revogar e refazer tudo |
| Esquecer um nome no SAN | Erro de certificado para parte dos usuários; exige reemissão |
| Não baixar a chave antes de fechar a aba | O certificado emitido fica inutilizável |
| Instalar sem a cadeia | Funciona no seu navegador, falha em Java, mobile e integrações |
| Perder a senha do PFX ou da chave | Precisa gerar tudo de novo |
| Pedir nome interno para AC pública | Solicitação recusada, tempo perdido |
| Descobrir o vencimento pelo alerta do usuário | Indisponibilidade |

---

### Páginas relacionadas

[Gerar CSR e chave](Gerar-CSR-e-chave) · [Converter certificados](Converter-certificados) · [Inspecionar certificados](Inspecionar-certificados) · [Instalar o certificado](Instalar-o-certificado) · [Segurança e boas práticas](Seguranca-e-boas-praticas)
