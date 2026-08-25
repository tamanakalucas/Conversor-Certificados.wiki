# Segurança e boas práticas

---

## Como a ferramenta trata os seus dados

O site é **estático**. Não existe backend, banco de dados nem endpoint de upload.

| | |
|---|---|
| Onde o processamento acontece | Na memória do navegador, via JavaScript |
| O que é enviado pela rede | **Nada.** Nem arquivos, nem senhas, nem chaves |
| O que fica armazenado | Apenas a preferência de tema claro/escuro (`localStorage`) |
| Biblioteca de criptografia | [node-forge](https://github.com/digitalbazaar/forge), servida junto com o site — sem CDN |
| Requisições externas | Somente as fontes do Google Fonts, com fallback para as fontes do sistema |

Consequência direta: **o que estiver na tela se perde ao fechar a aba.** Por isso a insistência em baixar a chave imediatamente.

### Como verificar você mesmo

Não é preciso confiar na palavra de ninguém:

1. Abra as **Ferramentas do Desenvolvedor** (F12) → aba **Rede**
2. Gere um CSR ou converta um certificado
3. Nenhuma requisição aparece — nem durante, nem depois

O código-fonte inteiro está neste repositório e o site funciona offline depois de carregado (com a página aberta, desligue a rede e teste).

---

## A chave privada

Tudo gira em torno dela. Quem tem a chave privada pode se passar pelo seu serviço.

### Onde guardar

Em ordem de preferência:

1. **Cofre de segredos corporativo** — Vault, CyberArk, Azure Key Vault, AWS Secrets Manager
2. **Gerenciador de senhas corporativo** com anexos — 1Password, Bitwarden, Keeper
3. Volume criptografado com acesso restrito, se nada acima existir

Guarde junto: **onde o certificado está instalado**, **quando vence** e **a senha do PFX** (em item separado da chave).

### Onde nunca guardar

- ❌ Repositório Git (mesmo privado — o histórico é permanente)
- ❌ Anexo de e-mail ou chamado
- ❌ Slack, Teams, WhatsApp
- ❌ Pasta de rede compartilhada sem controle de acesso
- ❌ Pasta Downloads do desktop, esquecida
- ❌ Wiki, Confluence, SharePoint

### Higiene depois de usar

Terminou de montar o `.pfx` e instalar? Apague os arquivos temporários da máquina local — `.key`, `.pfx` e `.crt` na pasta Downloads. A cópia oficial é a do cofre.

No Windows, apagar não basta se a máquina for compartilhada; considere `sdelete` ou o procedimento padrão da empresa.

---

## O que pode circular livremente

| Artefato | Sigiloso? | Pode ir por e-mail/chamado? |
|---|---|---|
| `.csr` | Não | ✅ Sim |
| Certificado emitido (`.crt`, `.cer`) | Não — é público por definição | ✅ Sim |
| Cadeia (`.p7b`, bundle) | Não | ✅ Sim |
| **`.key`** | **Sim** | ❌ **Nunca** |
| **`.pfx` / `.p12`** | **Sim** (contém a chave) | ❌ **Nunca** |
| Senha do PFX / da chave | Sim | ❌ Nunca junto com o arquivo |

> Se alguém — inclusive um time interno — pedir a chave privada, questione. A AC não precisa dela: o CSR já contém tudo o que ela precisa. Um pedido desses geralmente indica processo mal desenhado, e às vezes tentativa de engenharia social.

Quando for **inevitável** transferir um `.pfx` (migração entre servidores, por exemplo): transfira por canal criptografado, com senha forte, e envie a senha por **outro** canal. Depois troque a senha ou, melhor, gere uma chave nova no destino.

---

## Escolhas de configuração

| Decisão | Recomendação | Por quê |
|---|---|---|
| Tamanho da chave | **RSA 2048** | Adequado para uso geral. 3072/4096 só por exigência de política — custam mais em CPU no handshake |
| Algoritmo de assinatura | **SHA-256** | Padrão atual. SHA-1 é recusado por qualquer AC séria |
| Formato da chave | **PKCS#8** | Formato moderno. PKCS#1 só para sistemas antigos |
| Proteger a chave com senha | Depende | Essencial se a chave sair do cofre; pouco relevante se vai direto para ele. **Perdeu a senha, perdeu a chave** |
| Cifra do PFX | **3DES** para compatibilidade | AES-256 é mais forte, mas Windows/IIS e Java antigo podem recusar. A senha do PFX é o elo mais fraco de qualquer forma — use uma senha longa |
| Wildcard | Com moderação | Prático, mas concentra o risco: uma chave comprometida afeta todos os subdomínios |
| Reaproveitar chave na renovação | Não | Chave nova a cada renovação limita a janela de exposição |

### Sobre a senha do PFX

Ela protege a chave privada dentro do arquivo. Use uma senha **longa e aleatória**, gerada pelo cofre — ela não precisa ser digitada com frequência.

O PKCS#12 com 3DES usa derivação de chave relativamente fraca para os padrões atuais; uma senha curta é quebrável por força bruta se o arquivo vazar. Senha longa compensa isso.

---

## Ciclo de vida e monitoração

- Registre **todo** certificado emitido: serviço, CN, SANs, vencimento, onde está a chave, quem é o responsável.
- Monitore o vencimento **ativamente**. Descobrir pelo alerta do usuário é sinal de processo quebrado.
- Comece a renovação com 30–45 dias (AC interna) ou 45–60 dias (AC externa OV/EV) de antecedência.
- Com os prazos de validade encurtando, avalie **automação (ACME)** onde for possível — a renovação manual deixa de escalar conforme o intervalo diminui.

## Quando revogar

Peça revogação imediata ao time de CA se:

- A chave privada vazou, ou você suspeita que vazou
- A chave foi perdida (não dá para saber se vazou)
- Uma pessoa com acesso à chave saiu da empresa e a chave não foi rotacionada
- O certificado foi emitido com dados errados
- O serviço foi desativado

Informe **número de série** (visível na aba [Inspecionar](Inspecionar-certificados)), CN e motivo.

---

## Checklist de emissão

- [ ] SANs conferidos com quem opera o serviço — todos os nomes de acesso na lista
- [ ] CSR gerado; **chave baixada e guardada no cofre antes de fechar a aba**
- [ ] Apenas o `.csr` anexado ao chamado
- [ ] Retorno da AC conferido na aba Inspecionar (CN, SAN, validade, emissor)
- [ ] Cadeia incluída no `.pfx`
- [ ] Senha do PFX no cofre, em item separado
- [ ] Instalado e validado a partir de outra máquina
- [ ] Vencimento registrado na monitoração
- [ ] Arquivos temporários apagados da máquina local

---

### Páginas relacionadas

[Ciclo de vida do certificado](Ciclo-de-vida-do-certificado) · [Perguntas frequentes](Perguntas-frequentes) · [Solução de problemas](Solucao-de-problemas)
