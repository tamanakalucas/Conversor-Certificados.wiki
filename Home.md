# Central de Certificados

Ferramenta interna para **gerar CSR e chave privada**, **converter certificados** entre formatos e **inspecionar** o que você recebeu da Autoridade Certificadora — tudo dentro do navegador.

🔗 **Acesse:** https://tamanakalucas.github.io/Conversor-Certificados/

> **Nada sai da sua máquina.** Não há servidor nem banco de dados. Chaves, certificados e senhas são processados apenas na memória do navegador. Por isso os arquivos precisam ser baixados na hora — se a aba for fechada, o que estava na tela se perde.

---

## Por onde começar

| Sua situação | Vá para |
|---|---|
| Preciso de um certificado novo e ainda não tenho nada | [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado) |
| Já sei o que preciso e quero gerar o CSR agora | [Gerar CSR e chave](Gerar-CSR-e-chave) |
| A AC me devolveu o `.cer` e preciso montar o `.pfx` | [Converter certificados](Converter-certificados) |
| Recebi um arquivo e não sei o que é | [Inspecionar certificados](Inspecionar-certificados) |
| O certificado vence em breve | [Ciclo de vida do certificado § Renovação](Ciclo-de-vida-do-certificado#7-renovação) |
| Deu erro em alguma coisa | [Solução de problemas](Solucao-de-problemas) |

---

## O fluxo completo, em uma imagem

```mermaid
flowchart LR
    A["<b>1. Você</b><br/>Gera CSR + chave<br/><i>aba Gerar CSR</i>"] --> B["<b>2. Você</b><br/>Abre chamado<br/>anexando só o .csr"]
    B --> C["<b>3. Time de CA</b><br/>Valida e emite<br/><i>interna ou externa</i>"]
    C --> D["<b>4. Você</b><br/>Recebe .cer/.crt<br/>+ cadeia"]
    D --> E["<b>5. Você</b><br/>Confere o retorno<br/><i>aba Inspecionar</i>"]
    E --> F["<b>6. Você</b><br/>Monta o .pfx<br/><i>aba Converter</i>"]
    F --> G["<b>7. Você</b><br/>Instala no servidor<br/>e valida"]

    K["🔑 chave privada<br/>nunca sai da sua mão"] -.-> A
    K -.-> F
```

A parte que a ferramenta faz são as etapas **1**, **5** e **6**. As demais são processo — e é justamente sobre elas que a página [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado) fala.

---

## As três abas

### 🔄 Converter
Transforma um certificado entre formatos: PFX/P12 ↔ PEM, CRT, CER, KEY e JKS. É aqui que você junta o certificado emitido pela AC com a sua chave privada para gerar o `.pfx`.
→ [Converter certificados](Converter-certificados)

### 🔑 Gerar CSR
Cria o par chave privada + CSR (a solicitação que você envia para a AC). Aceita preenchimento manual ou importação de um arquivo `.cnf` do OpenSSL.
→ [Gerar CSR e chave](Gerar-CSR-e-chave) · [Arquivo de configuração .cnf](Arquivo-de-configuracao-cnf)

### 🔍 Inspecionar
Mostra subject, emissor, validade, SAN e fingerprint de um certificado, cadeia ou CSR — sem precisar decorar comandos do OpenSSL.
→ [Inspecionar certificados](Inspecionar-certificados)

---

## Referência rápida

- [Formatos de arquivo](Formatos-de-arquivo) — o que é `.pem`, `.crt`, `.cer`, `.key`, `.pfx`, `.p12`, `.p7b`, `.jks` e quando usar cada um
- [Instalar o certificado](Instalar-o-certificado) — IIS, Apache, Nginx, Java e appliances
- [Segurança e boas práticas](Seguranca-e-boas-praticas) — como tratar a chave privada
- [Solução de problemas](Solucao-de-problemas) — mensagens de erro e o que fazer
- [Perguntas frequentes](Perguntas-frequentes)

---

## Limitações conhecidas

- **Apenas chaves RSA.** ECDSA não é suportado pela biblioteca usada (node-forge) para assinar CSR ou montar PKCS#12.
- O `.JKS` gerado é um **truststore** (somente certificados públicos). Para um JKS com chave privada, use `keytool -importkeystore` a partir do `.pfx` — o comando aparece na própria tela.
- O `.pfx` é gerado com MAC SHA-1, padrão da biblioteca e aceito pela grande maioria dos servidores e pelo OpenSSL 3.x.

---

*Desenvolvido por Emmanuel Mendes e Lucas Tamanaka.*
