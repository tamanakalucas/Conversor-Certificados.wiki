# Instalar o certificado

O que fazer depois de gerar o `.pfx` (ou o par `.crt` + `.key`) na aba [Converter](Converter-certificados). Esta página é um guia de referência — a documentação oficial de cada plataforma sempre manda mais.

> **Regra que vale para todas as plataformas:** inclua a cadeia. A falha mais comum não é o certificado errado, é a **cadeia incompleta** — que funciona no seu navegador e quebra em clientes Java, mobile e integrações.

---

## IIS / Windows

**Formato:** `.pfx`

1. **Gerenciador do IIS** → selecione o servidor → **Certificados de Servidor**
2. **Importar…** → escolha o `.pfx` → informe a senha
3. Marque *Permitir que este certificado seja exportado* se precisar reutilizá-lo depois
4. Vá até o site → **Associações (Bindings)** → edite ou crie o binding `https` na porta 443
5. Selecione o certificado pelo **nome amigável** (o alias que você definiu ao gerar o PFX)
6. Se o servidor hospeda vários sites HTTPS no mesmo IP, marque **Exigir Indicação de Nome do Servidor (SNI)**

Via PowerShell:

```powershell
$senha = Read-Host -AsSecureString
Import-PfxCertificate -FilePath .\portal.pfx -CertStoreLocation Cert:\LocalMachine\My -Password $senha
```

Se o PFX for recusado com erro de algoritmo, gere-o novamente escolhendo **3DES** na aba Converter.

---

## Apache HTTP Server

**Formato:** `.crt` + `.key` separados

```apache
<VirtualHost *:443>
    ServerName portal.empresa.com.br
    SSLEngine on
    SSLCertificateFile      /etc/ssl/certs/portal.crt
    SSLCertificateKeyFile   /etc/ssl/private/portal.key
    SSLCertificateChainFile /etc/ssl/certs/cadeia.crt
</VirtualHost>
```

No Apache 2.4.8+, `SSLCertificateChainFile` está obsoleto: basta concatenar a cadeia no próprio `SSLCertificateFile` (leaf primeiro).

```bash
chmod 600 /etc/ssl/private/portal.key
chown root:root /etc/ssl/private/portal.key
apachectl configtest && systemctl reload apache2
```

---

## Nginx

**Formato:** `.crt` com a cadeia concatenada + `.key`

Na aba Converter, escolha **.PEM** com *Incluir a chave privada* **desligado** — o arquivo já sai na ordem certa (leaf → intermediária → raiz).

```nginx
server {
    listen 443 ssl;
    server_name portal.empresa.com.br;

    ssl_certificate     /etc/nginx/ssl/portal-fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/portal.key;

    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
}
```

```bash
chmod 600 /etc/nginx/ssl/portal.key
nginx -t && systemctl reload nginx
```

> O Nginx **não** envia a cadeia se ela não estiver no mesmo arquivo do certificado. Esse é o motivo número um de "funciona no Chrome, falha no app".

---

## Tomcat / Java

**Formato:** `.p12` (recomendado) ou `.jks`

Desde o Java 9 o PKCS#12 é o formato padrão de keystore — na maioria dos casos o `.pfx` gerado aqui funciona direto.

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="150" SSLEnabled="true">
    <SSLHostConfig>
        <Certificate certificateKeystoreFile="conf/portal.pfx"
                     certificateKeystorePassword="SENHA"
                     certificateKeystoreType="PKCS12" />
    </SSLHostConfig>
</Connector>
```

Se precisar mesmo de JKS:

```bash
keytool -importkeystore \
  -srckeystore portal.pfx -srcstoretype PKCS12 \
  -destkeystore portal.jks -deststoretype JKS
```

Conferir o conteúdo:

```bash
keytool -list -v -keystore portal.pfx -storetype PKCS12
```

### Confiar em uma AC interna no Java

Aqui entra o `.JKS` gerado pela ferramenta (truststore):

```bash
keytool -importcert -alias ac-interna -file ac-raiz.crt \
        -keystore $JAVA_HOME/lib/security/cacerts -storepass changeit
```

---

## Kubernetes / Ingress

**Formato:** certificado + chave em PEM

```bash
kubectl create secret tls portal-tls \
  --cert=portal-fullchain.pem \
  --key=portal.key \
  -n meu-namespace
```

```yaml
spec:
  tls:
    - hosts:
        - portal.empresa.com.br
      secretName: portal-tls
```

---

## Azure

**App Service:** *Certificados TLS/SSL* → *Carregar certificado privado* → o `.pfx` + senha → depois *Associações TLS/SSL* para vincular ao domínio.

**Key Vault:** `Certificados` → `Gerar/Importar` → Importar → `.pfx` + senha.

```bash
az webapp config ssl upload --certificate-file portal.pfx \
  --certificate-password 'SENHA' --name meu-app --resource-group meu-rg
```

---

## AWS

**ACM (importação):** a console pede **três campos de texto separados** — cole o conteúdo PEM de cada um:

| Campo | O que colar |
|---|---|
| Certificate body | Só o leaf (aba Converter → `.CRT`) |
| Certificate private key | A chave (aba Converter → `.KEY`, **sem senha**) |
| Certificate chain | As intermediárias |

O ACM **não aceita chave protegida por senha** — gere o `.KEY` deixando o campo de senha em branco.

---

## F5, Citrix e appliances

Variam bastante, mas em geral aceitam:

- Upload de `.pfx` com senha (mais simples), ou
- Upload separado de certificado, chave e cadeia em PEM

Alguns equipamentos mais antigos só aceitam PFX cifrado com **3DES** e chave em **PKCS#1** — as duas opções estão disponíveis na aba Converter.

---

## Depois de instalar: validar

Sempre a partir de **outra máquina**, nunca do próprio servidor:

```bash
# handshake completo, com a cadeia
openssl s_client -connect portal.empresa.com.br:443 -servername portal.empresa.com.br

# só as datas
echo | openssl s_client -connect portal.empresa.com.br:443 2>/dev/null \
  | openssl x509 -noout -dates -subject -issuer
```

Na saída do `s_client`, procure:

- `Certificate chain` listando 2 ou 3 níveis (não só o `0`)
- `Verify return code: 0 (ok)`

Checklist:

- [ ] Cadeado sem aviso em navegador de outra máquina
- [ ] Cadeia completa no `s_client`
- [ ] Todos os nomes do SAN respondem
- [ ] Clientes não-navegador funcionam (Java, .NET, `curl`, integrações)
- [ ] Serviço público: teste externo não aponta cadeia incompleta
- [ ] Data de vencimento registrada na monitoração

---

### Páginas relacionadas

[Converter certificados](Converter-certificados) · [Formatos de arquivo](Formatos-de-arquivo) · [Solução de problemas](Solucao-de-problemas) · [Ciclo de vida do certificado](Ciclo-de-vida-do-certificado)
