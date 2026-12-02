# php-server-config

Servidor de sites PHP (WordPress / Laravel) **sem painel**, para Debian 13.

| Componente | Detalhe |
|---|---|
| Nginx | um vhost por site, HTTP→HTTPS, IP real da Cloudflare, hosts desconhecidos recusados |
| PHP-FPM | 8.4 (padrão) via packages.sury.org; um pool por site, rodando com usuário Linux próprio |
| MariaDB 11.8 | compatível com MySQL; aceita dumps do MySQL 8 (`utf8mb4_0900_ai_ci`) |
| Ferramentas | Composer, WP-CLI, Git |
| Segurança | UFW (22/80/443), fail2ban, atualizações automáticas, root só por chave |
| SFTP | usuários presos à pasta do site (chroot), senha e/ou chave |
| Backup | local, diário às 03:30, mantém 7 (`/var/backups/sites`) |

## Instalação (servidor zerado)

```bash
# da sua máquina
scp -r php-server-config root@IP:/root/
ssh root@IP 'bash /root/php-server-config/setup.sh'
```

Pré-requisito: sua chave SSH já em `/root/.ssh/authorized_keys` (o login por senha do root é desativado).
Pode rodar de novo quantas vezes quiser. Variáveis opcionais: `PHP_VERSIONS="8.4 8.3"`, `DEFAULT_PHP`, `TIMEZONE`, `SWAP_SIZE`, `LE_EMAIL`, `UPLOAD_MAX` (MB, padrão 1024).

## Uso do dia a dia

```bash
site create exemplo.com.br --wordpress --alias www.exemplo.com.br   # WordPress pronto (pt_BR)
site create app.exemplo.com.br --laravel                            # estrutura vazia p/ Laravel
site create lp.exemplo.com.br --static                              # HTML/CSS/JS puro: sem PHP, sem banco
site create app.exemplo.com.br --laravel --git git@github.com:org/app.git
site list
site info exemplo.com.br            # credenciais do banco / WP
site sftp-add exemplo.com.br joao   # acesso FileZilla (gera senha; --key "ssh-ed25519 ..." p/ chave)
site ssl exemplo.com.br --cert origin.pem --key origin.key
site wp exemplo.com.br plugin list
site run app.exemplo.com.br -- php artisan migrate --force
site deploy-key app.exemplo.com.br --key "ssh-ed25519 ..."   # deploy por SSH (CI) como usuário do site
site help
```

## Estrutura de um site

```
/srv/www/<dominio>/        (root, raiz do chroot SFTP)
├── htdocs/                arquivos do site (Laravel: web root = htdocs/public)
├── logs/                  access.log, error.log, php-error.log
└── tmp/                   uploads temporários / sessões
```

- Credenciais: `/etc/site/sites/<dominio>.env` (só root)
- Personalizar nginx de um site: `/etc/nginx/sites-custom/<dominio>/*.conf` (sobrevive a regerações)
- Pool PHP: `/etc/php/<versão>/fpm/pool.d/<dominio>.conf`

## SSL com Cloudflare (Origin Certificate)

1. Cloudflare → SSL/TLS → **Origin Server** → *Create Certificate* (RSA, hostnames `exemplo.com.br, *.exemplo.com.br`, 15 anos).
2. Salve o certificado e a chave no servidor e rode `site ssl <dominio> --cert ... --key ...`.
3. SSL/TLS em **Full (strict)**: o modo global vale para a zona inteira. Para afetar só um host, use
   *Rules → Configuration Rules* (hostname igual a … → SSL: Full (strict)).
4. O registro DNS precisa estar **proxied** (nuvem laranja): o Origin Certificate só é aceito pela Cloudflare.

## Migrar um site do CloudPanel

```bash
# 1) na VM antiga
mysqldump --single-transaction --routines --triggers BANCO | gzip > site.sql.gz
tar -C /home/USUARIO/htdocs/DOMINIO -czf site-files.tar.gz .

# 2) na VM nova
site create dominio.com.br --php          # ou --laravel (não use --wordpress, que instala um WP novo)
tar -C /srv/www/dominio.com.br/htdocs -xzf site-files.tar.gz
site fix-perms dominio.com.br
site db-import dominio.com.br site.sql.gz
site info dominio.com.br                  # atualize wp-config.php / .env com o novo banco/usuário/senha
```

Para Laravel com web root em `public/`, crie com `--laravel`.

## Regras de segurança (valem para todos os sites)

- **Cron:** só o root usa `crontab`. Tarefas de um site vão em `/etc/cron.d/<usuario_do_site>`, ex.:
  `* * * * * <usuario> cd /srv/www/<dominio>/htdocs && php artisan schedule:run >/dev/null 2>&1`
- **Usuário do site não tem login SSH.** Para deploy automatizado (GitHub Actions etc.), use `site deploy-key`;
  só a chave cadastrada ali funciona (chaves em `~/.ssh/authorized_keys` são ignoradas).
- **WordPress não executa comandos do sistema** (`exec`, `shell_exec`, `proc_open`… desativados no PHP-FPM do site).
- **Laravel:** o nginx só executa `public/index.php`; outros `.php` em `public/` retornam 404.
- **Origem só pela Cloudflare (`CF_ONLY=1`, padrão):** o firewall aceita 80/443 apenas dos IPs da Cloudflare
  (atualizados toda semana por `update-cloudflare-ips`). **Todo registro DNS do servidor precisa estar "proxied"
  (nuvem laranja)** — com nuvem cinza o site fica inacessível. O SSH/SFTP (porta 22) não é afetado.
  Para desligar: `CF_ONLY=0` em `/etc/site/site.conf` e rodar `update-cloudflare-ips` (ou `CF_ONLY=0 bash setup.sh`).

Para aplicar as regras em sites criados antes delas: `site regen --all`.

## Antimalware e integridade

`site-guard` roda toda noite (04:20): varredura ClamAV + Linux Malware Detect em `/srv/www` e verificação de integridade de cada site
(checksums do WordPress, administradores novos, alterações no Git do Laravel, hash dos arquivos de sites estáticos).
Log: `/var/log/site-guard.log`. Para receber alertas no celular, crie `/etc/site/alert.conf` (root, 600):

```
PUSHOVER_TOKEN="<token da aplicação>"
PUSHOVER_USER="<chave do usuário>"
```

`site-guard --test-alert` testa o envio; `site-guard --rebaseline <dominio>` aceita o estado atual de um site
(use depois de atualizar um site estático ou de uma mudança legítima).

## Upload de arquivos grandes (ex: All-in-One WP Migration)

O servidor aceita uploads de até **1 GB** (`upload_max_filesize`, `post_max_size` e `client_max_body_size`; altere com `UPLOAD_MAX` e rode o setup de novo).

**Atenção: a Cloudflare (planos Free/Pro) recusa requisições acima de 100 MB** (erro 413), independentemente do servidor.
Com `CF_ONLY=1` (padrão) não dá para contornar a Cloudflare pelo navegador. Para arquivos maiores:

- **SFTP** (recomendado): envie para `wp-content/ai1wm-backups/` e restaure pelo painel do plugin
  (ou, como root, `site wp exemplo.com.br ai1wm restore arquivo.wpress`).
- ou, temporariamente, `CF_ONLY=0` + arquivo `hosts` (`IP_DO_SERVIDOR  exemplo.com.br`) ou nuvem cinza;
  ao terminar, volte `CF_ONLY=1` e rode `update-cloudflare-ips`.

## Envio de e-mail

O servidor não envia e-mail diretamente (a maioria dos provedores bloqueia ou marca como spam).
Use SMTP autenticado: plugin *WP Mail SMTP* no WordPress, `MAIL_*` no `.env` do Laravel.
