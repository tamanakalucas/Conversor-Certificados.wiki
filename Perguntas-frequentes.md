# Perguntas frequentes

---

## Sobre a ferramenta

**Meus arquivos são enviados para algum servidor?**
Não. A página é estática e todo o processamento acontece no navegador. Dá para confirmar abrindo as Ferramentas do Desenvolvedor (F12) na aba Rede: nenhuma requisição sai durante a geração ou a conversão. Detalhes em [Segurança e boas práticas](Seguranca-e-boas-praticas).

**Funciona offline?**
Sim, depois que a página carrega. A biblioteca de criptografia é servida junto com o site. Só as fontes vêm do Google Fonts, e sem elas o navegador usa as do sistema — muda a aparência, não o funcionamento.

**Onde ficam salvos os arquivos que eu gerei?**
Em lugar nenhum. Por isso é preciso baixar na hora. Fechou a aba sem baixar, perdeu.

**Posso usar em ECDSA?**
Não. A biblioteca (node-forge) não assina CSR nem monta PKCS#12 com curvas elípticas. Para ECDSA, use o OpenSSL diretamente.

**Preciso instalar alguma coisa?**
Não. Basta o navegador.

**Posso hospedar internamente, sem acesso à internet?**
Sim — é uma pasta com HTML, CSS, JS e a biblioteca. Copie para qualquer servidor web interno. Sem internet, só as fontes deixam de carregar.

---

## Sobre CSR e chave

**O CSR é sigiloso?**
Não. Ele contém a chave **pública** e os dados de identificação. Pode ir por e-mail ou chamado sem problema.

**Preciso enviar a chave privada para a AC?**
**Nunca.** Se pedirem, questione o processo. O CSR já tem tudo o que a AC precisa.

**Qual a diferença entre CN e SAN?**
O CN é o nome principal, herdado de um modelo antigo. O SAN é a lista de todos os nomes que o certificado cobre. **Navegadores e clientes modernos validam apenas o SAN** — um nome fora dele produz erro, mesmo estando no CN. Por isso a ferramenta inclui o CN no SAN automaticamente.

**Posso usar o mesmo CSR para pedir dois certificados?**
Tecnicamente sim, e a mesma chave serviria para os dois. Mas não é recomendado: um certificado por par de chaves limita o estrago em caso de comprometimento.

**Gerei o CSR e perdi a chave. E agora?**
Gere um novo par e peça reemissão. O certificado emitido a partir do CSR antigo não serve para nada sem a chave correspondente.

**Devo proteger a chave com senha?**
Se ela vai direto para um cofre corporativo, a senha adiciona pouco. Se vai circular ou repousar fora dele, sim. Lembre: **perdeu a senha, perdeu a chave**, e alguns servidores pedem a senha a cada inicialização.

**2048 ou 4096 bits?**
2048 é adequado para uso geral e é o que a maioria das ACs emite por padrão. 4096 só por exigência de política — custa mais CPU no handshake e demora mais para gerar.

**Wildcard ou vários SANs?**
Wildcard (`*.empresa.com.br`) cobre um nível de subdomínio e é prático quando eles mudam com frequência, mas concentra o risco. SANs explícitos dão controle mais fino. Muitas empresas restringem wildcard por política.

**O wildcard cobre o domínio raiz?**
Não. `*.empresa.com.br` não cobre `empresa.com.br` — este precisa entrar no SAN separadamente.

---

## Sobre o processo com a AC

**Quanto tempo demora a emissão?**
AC interna: horas a poucos dias. AC pública DV: minutos a horas. OV: 1 a 5 dias úteis. EV: 1 a 2 semanas. O que mais atrasa emissão pública é a validação de domínio, que envolve o time de DNS — combine com antecedência.

**Qual a diferença entre AC interna e externa?**
A interna só é confiável em máquinas que têm a raiz corporativa instalada; serve para serviços internos. A externa é confiável em qualquer navegador do mundo; é obrigatória para serviços expostos na internet. Comparação completa em [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado#3-envio-para-a-autoridade-certificadora).

**Posso pedir um certificado público para `servidor01.local`?**
Não. ACs públicas não emitem para nomes internos, IPs privados ou hosts sem domínio. Use a AC interna.

**A AC me mandou vários arquivos. Qual é qual?**
Use a aba [Inspecionar](Inspecionar-certificados) — ela mostra o subject e o issuer de cada um. O **leaf** é aquele cujo subject tem o seu domínio; os demais são a cadeia.

**Preciso mesmo instalar a cadeia?**
Sim. Sem ela, o certificado funciona no seu navegador (que guarda intermediárias em cache) e falha em Java, mobile e integrações. É o erro mais comum em produção.

**Preciso incluir a raiz no PFX?**
Normalmente não — o cliente já a tem no repositório de confiança do sistema. Incluir não atrapalha. Em AC interna, o que importa é que a raiz esteja distribuída nas máquinas clientes (via GPO, em geral).

**Quando devo começar a renovação?**
30 a 45 dias antes em AC interna; 45 a 60 dias em AC externa com validação OV/EV.

**Na renovação, gero chave nova?**
Sim, é a boa prática. Reaproveitar só faz sentido com key pinning configurado ou em appliance que não permite trocar a chave.

**A validade máxima está mesmo diminuindo?**
Sim — o CA/Browser Forum aprovou um calendário de reduções progressivas para certificados públicos. Confirme o teto vigente com a sua AC no momento da emissão e trate renovação como rotina, não como evento anual. Onde possível, avalie automação (ACME).

---

## Sobre formatos e instalação

**Qual a diferença entre `.crt`, `.cer` e `.pem`?**
São convenções de nome, não formatos. Qualquer um deles pode conter texto (PEM) ou binário (DER), e um ou vários certificados. Tabela completa em [Formatos de arquivo](Formatos-de-arquivo).

**Quando uso `.pfx` e quando uso `.crt` + `.key`?**
`.pfx` para IIS/Windows, Azure e a maioria dos appliances. `.crt` + `.key` separados para Apache e Nginx. Java aceita `.p12` (que é o mesmo que `.pfx`) desde o Java 9.

**`.pfx` e `.p12` são a mesma coisa?**
Sim. Duas extensões para o mesmo formato, PKCS#12.

**Como extraio a chave de um `.pfx`?**
Aba Converter → origem **PFX / P12** → leia com a senha → formato **.KEY**. Receita completa em [Converter certificados](Converter-certificados#extrair-a-chave-e-o-certificado-de-um-pfx-para-nginxapache).

**Meu appliance recusou o PFX.**
Gere de novo escolhendo **3DES** no algoritmo de cifra. Se o problema for a chave, exporte em PKCS#1.

**Por que o JKS gerado não tem a chave privada?**
Porque o formato JKS com chave privada usa um algoritmo proprietário da Oracle que não foi reimplementado aqui. Gere o `.pfx` e converta com `keytool -importkeystore` — o comando aparece na própria tela. Vale lembrar que, desde o Java 9, o `.pfx` costuma servir diretamente.

**Posso mesmo instalar o mesmo certificado em vários servidores?**
Sim, tecnicamente — basta copiar o `.pfx`. Mas isso multiplica os lugares onde a chave existe. Balanceadores e clusters costumam justificar; servidores independentes, nem tanto.

---

## Não achei minha dúvida

- Erro específico: [Solução de problemas](Solucao-de-problemas)
- Processo com a AC: [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado)
- Formato de arquivo: [Formatos de arquivo](Formatos-de-arquivo)
- Abra uma [issue](https://github.com/tamanakalucas/Conversor-Certificados/issues) no repositório
