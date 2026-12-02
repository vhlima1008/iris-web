# Implantação no Dokploy com Traefik

Este guia descreve a implantação do DFIR-IRIS `v3.0.0-beta.1` pelo projeto Compose `vhstudio-dfiriris-fa0ww1`, usando o Traefik já mantido pelo Dokploy e o domínio `iris.vhstudio.com.br`.

## Arquitetura

O navegador conecta ao Traefik pelas portas públicas 80 e 443. O Traefik redireciona HTTP para HTTPS e usa o resolver `letsencrypt` no acesso público. Na rede Docker `dokploy-network`, o Traefik encaminha o tráfego HTTPS para o Nginx do IRIS na porta 443. O Traefik valida o certificado interno do Nginx usando o `ServersTransport` `dfir-iris-transport@file`.

O Nginx mantém sua conexão com o frontend e o backend na rede privada `iris_frontend`. PostgreSQL, RabbitMQ, worker, backend e frontend permanecem apenas nas redes originais. Nenhuma porta do IRIS é publicada diretamente no host.

## Pré-requisitos

- O DNS de `iris.vhstudio.com.br` aponta para o endereço público do servidor Dokploy.
- O Traefik existente está conectado à rede Docker externa `dokploy-network`, do tipo overlay e attachable.
- O Traefik tem os entrypoints `web` e `websecure`, o resolver `letsencrypt` e o middleware `redirect-to-https@file` carregados.
- O diretório `/opt/dfir-iris/certificates/` existe no host que executará o serviço Nginx e contém o certificado e a chave interna com os nomes configurados em `CERT_FILENAME` e `KEY_FILENAME`.
- O certificado usado pelo Nginx tem `iris.vhstudio.com.br` no SAN e sua cadeia pode ser validada pelo Traefik.
- O arquivo dinâmico do `ServersTransport` está instalado no Traefik, conforme a seção abaixo.

O certificado público usado pelo Traefik para os navegadores (Let's Encrypt) é distinto da confiança TLS entre Traefik e Nginx. O segundo salto também usa TLS e sua verificação permanece habilitada.

## Redes e exposição

O serviço `nginx` conecta-se às redes `iris_frontend` e `dokploy-network`. A rede externa deve existir antes da implantação; o Compose a referencia, mas não a cria. Somente o Nginx recebe a rede do Traefik. A porta configurada por `INTERFACE_HTTPS_PORT` é exposta ao Docker, sem mapeamento para uma porta do host.

O roteamento é definido pelos rótulos Compose do Nginx. O serviço Traefik é explicitamente associado à rede `dokploy-network` e ao upstream HTTPS `dfir-iris` na porta 443. Mantenha `INTERFACE_HTTPS_PORT=443` para corresponder ao rótulo `loadbalancer.server.port=443`.

## Certificados

O Compose monta `/opt/dfir-iris/certificates` em `/www/certs/` como somente leitura. Defina `CERT_FILENAME` e `KEY_FILENAME` com os nomes dos arquivos existentes nesse diretório. A chave privada deve ficar apenas no host e ser legível pelo processo Nginx com permissões restritas; não a adicione ao repositório, à imagem ou ao arquivo de configuração versionado.

O certificado de servidor apresentado pelo Nginx deve incluir `DNS:iris.vhstudio.com.br` no SAN. Se ele for renovado ou substituído, atualize também a cópia confiável pelo Traefik e confirme que o provider dinâmico recarregou a configuração. O volume do Nginx é somente leitura e persiste fora do repositório.

O script `scripts/gen-dev-cert.sh` do repositório gera um certificado de desenvolvimento para `localhost`/`iris.local` dentro de `certificates/web_certificates/`; ele não atende este domínio nem o caminho externo `/opt/dfir-iris/certificates/` sem provisionamento separado. Use o certificado de domínio já preparado para esta implantação.

## ServersTransport no Traefik

O `ServersTransport` já deve estar provisionado no host do Traefik. Ele não é criado por este Compose e não requer container adicional. O arquivo dinâmico é `/etc/dokploy/traefik/dynamic/dfir-iris-transport.yml`:

```yaml
http:
  serversTransports:
    dfir-iris-transport:
      serverName: iris.vhstudio.com.br
      insecureSkipVerify: false
      rootCAs:
        - /etc/dokploy/traefik/dynamic/dfir-iris-certs/iris_dev_cert.pem
```

O caminho em `rootCAs` precisa ser acessível dentro do container Traefik e conter a autoridade/certificado que valida o certificado interno do Nginx. `serverName` define o nome enviado no SNI e verificado no certificado. O rótulo Compose referencia o objeto pelo nome e provider: `dfir-iris-transport@file`.

## Variáveis de ambiente do domínio

Configure as variáveis no ambiente do projeto Dokploy ou no `.env` usado pelo Compose. O `.env.example` é um modelo e vem com `IRIS_HOSTNAME=localhost`; não use esse valor em produção.

Há notas legadas em `docs/upgrade-to-3.0.0.md` que descrevem `ORIGIN` como derivado do hostname e `INTERFACE_HTTPS_PORT` como porta do host. Nesta revisão do Compose, `ORIGIN` fica intencionalmente sem definição e `INTERFACE_HTTPS_PORT` controla a porta HTTPS interna exposta pelo Nginx; para Dokploy, mantenha-a em 443 para corresponder ao rótulo do upstream.

```dotenv
IRIS_HOSTNAME=iris.vhstudio.com.br
SERVER_NAME=iris.vhstudio.com.br
IRIS_ALLOW_ORIGIN=https://iris.vhstudio.com.br
INTERFACE_HTTPS_PORT=443
CERT_FILENAME=iris_dev_cert.pem
KEY_FILENAME=iris_dev_key.pem
```

`SERVER_NAME` pode ficar vazio para herdar `IRIS_HOSTNAME`. `PUBLIC_EXTERNAL_API_URL` também pode ficar sem definição: o Compose o deriva como `https://${IRIS_HOSTNAME}`; se for definido explicitamente, use `https://iris.vhstudio.com.br`. Para uma instalação em um único domínio, `IRIS_ALLOW_ORIGIN` limita a origem aceita pelo backend e pelo frontend ao domínio público. Se houver outros domínios legítimos, inclua cada origem HTTPS nessa variável, conforme o formato documentado em `.env.example`.

No Compose v3 utilizado aqui, o frontend lê `x-forwarded-proto` e `x-forwarded-host` por requisição e `ORIGIN` fica intencionalmente sem definição para não fixar a origem do navegador. O Traefik encaminha esses cabeçalhos. O domínio configurado em `IRIS_HOSTNAME` também é usado como fallback para `SERVER_NAME` do Nginx e para a URL externa do frontend.

Não altere variáveis nem credenciais do PostgreSQL para habilitar o proxy. Não grave valores secretos neste documento nem no Git.

## Implantação pelo Dokploy

1. Confirme DNS, entrypoints, resolver, middleware, rede externa, certificados e `ServersTransport`.
2. Configure as variáveis de ambiente do domínio no projeto `vhstudio-dfiriris-fa0ww1`, preservando os segredos existentes fora do repositório.
3. No Dokploy, use a implantação Docker Compose do repositório e aplique a revisão que contém as alterações em `docker-compose.yml`.
4. Não crie outra rota para esse domínio na aba **Domains** do Dokploy. Os rótulos Compose já criam os routers do Traefik; mantenha apenas esse mecanismo de roteamento para evitar routers duplicados ou conflitantes.
5. Faça o deploy pelo Dokploy e confirme que os seis serviços iniciaram e que o domínio responde por HTTPS.

Este procedimento não altera imagens, dependências, healthchecks, volumes persistentes ou serviços da aplicação.

## Validação

No checkout e no ambiente que contém as variáveis usadas pelo projeto, valide o Compose:

```bash
docker compose config --quiet
docker compose config
```

Na configuração renderizada, confirme que `dokploy-network` é externa, somente `nginx` está conectado a ela, Nginx expõe a porta 443 sem `ports`, os rótulos usam `scheme=https` e `serverstransport=dfir-iris-transport@file`, e os volumes e dependências originais continuam presentes.

Depois do deploy, verifique no Dokploy os logs do Traefik e do Nginx. Uma requisição HTTP para o domínio deve ser redirecionada para HTTPS; uma requisição HTTPS deve chegar à interface do IRIS sem erro de validação TLS no upstream. Confirme também a emissão/renovação do certificado público pelo resolver `letsencrypt`.

## Rollback

1. Se necessário, selecione no Dokploy a revisão anterior conhecida ou restaure a definição Compose anterior e redeploy.
2. Verifique o caminho de acesso esperado após o rollback: uma revisão sem os rótulos Traefik deixa de publicar a rota no domínio.
3. Não remova volumes Docker nem os diretórios de certificados durante o rollback. Não use `docker compose down -v`.
4. Para reverter apenas esta integração, restaure os rótulos do Nginx e a referência à rede externa conforme a revisão anterior; mantenha os dados persistentes intactos.

## Restrição de acesso externo

- Permita externamente apenas 80/443 no Traefik; não publique portas de PostgreSQL, RabbitMQ, backend, worker, frontend ou Nginx no host.
- Restrinja o painel administrativo do Dokploy e o acesso SSH por controles de rede próprios.
- Se o IRIS deve ser acessível apenas pela equipe, aplique VPN, allowlist de IP ou autenticação de acesso no proxy/edge já existente e mantenha a autenticação do próprio IRIS habilitada.
- Mantenha a chave TLS privada fora do Git, com permissões restritas, e revise periodicamente acesso, validade e renovação dos certificados.
