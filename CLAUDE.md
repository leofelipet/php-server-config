# CLAUDE.md

Servidor PHP **sem painel** (substitui uma VM com CloudPanel). Dois artefatos:

- `setup.sh` — provisiona um Debian 13 zerado. **Deve continuar idempotente** (rodar de novo = só atualiza).
- `bin/site` — CLI de gestão (instalada em `/usr/local/sbin/site`). Toda lógica por-site vive aqui.

Contexto: alguns sites (mistura WordPress/Laravel, todos MySQL) atrás da Cloudflare. Na migração só vêm arquivos + banco; nenhuma configuração do servidor antigo. Usuário escreve em pt-BR — mensagens dos scripts e docs em pt-BR.

## Fluxo de mudança

1. Editar `bin/site` / `setup.sh` localmente; `bash -n` em ambos.
2. Testar no **servidor de laboratório**: copiar e rodar
   `scp -r . root@LAB:/root/php-server-config/ && ssh root@LAB 'bash /root/php-server-config/setup.sh'`
   **Antes**, confirmar que a máquina está zerada (`ss -ltnp`, `docker ps`, `systemctl list-units --type=service --state=running`); se não estiver, parar e perguntar.
   Sem laboratório disponível, o responsável pode autorizar aplicar direto em produção: backup das configs, um item por vez, testar e reverter na hora.
3. Se mudou template de vhost/pool: `site regen --all`.
4. Validar de verdade (curl com `--resolve`, login SFTP, `wp core verify-checksums`), não só "rodou sem erro".
5. Atualizar `README.md` (uso) e este arquivo (decisões) quando algo mudar.

Dados do laboratório atual (IP, domínio de teste): ver `CLAUDE.local.md` (fora do Git).

## Arquitetura e decisões (com o porquê)

**Layout de um site**
```
/srv/www/<dominio>/     root:root 755   ← raiz do chroot SFTP (OpenSSH exige root e não gravável)
├── htdocs/             <user>:<user> 2770   (Laravel: web root = htdocs/public)
├── logs/               root:<user>   2770   (nginx access/error + php-error.log)
└── tmp/                <user>:<user> 2770   (upload_tmp_dir, sessões)
```
- Estado de cada site: `/etc/site/sites/<dominio>.env` (root 600) — inclui senhas de banco/WP. Fonte da verdade para a CLI.
- Usuário Linux por site (derivado do domínio, ex. `exemplo.com.br` → `exemplo`), home em `/home/<user>` (não no chroot, para git/composer terem `$HOME` gravável).

**Isolamento / permissões**
- Um pool PHP-FPM por site rodando como o usuário do site; socket `/run/php/site-<user>.sock` (independe da versão PHP → trocar versão não mexe no vhost).
- `www-data` (nginx) é adicionado ao grupo de cada site; nada é world-readable (`o=`).
- Usuário do site **sem login** (`/usr/sbin/nologin`) e no grupo `siteusers`; comandos rodam via `site run/shell/wp` (runuser). Exceção: com `site deploy-key` (CI/CD) ganha `/bin/bash`, só com chave em `/etc/ssh/authorized_keys/<user>` (`restrict`). `98-site-users.conf` (Match Group siteusers) ignora `~/.ssh/authorized_keys` e proíbe túneis. `site regen` aplica isso a sites antigos.
  Por quê: na invasão do servidor CloudPanel (2026-11) o webshell virou root via sudo e o backdoor (gsocket) persistia no crontab/.bashrc do usuário do site.
- **`/etc/cron.allow` = root**: usuários de site não usam `crontab`; tarefas de site em `/etc/cron.d/<usuario>`.
- **WordPress: `disable_functions` (exec, system, shell_exec, passthru, proc_open, popen, pcntl_exec) no pool**. Laravel/PHP genérico não (apps próprios podem usar exec — ex. pdftotext; `poppler-utils` instalado pelo setup).
- **Sites estáticos (`site create --static`)**: HTML/CSS/JS, sem pool PHP e sem banco; qualquer `.php` dá 404. É o tipo preferido quando não há necessidade de CMS/backend (menor superfície de ataque). Redirects puros (sem pasta/banco) ficam em vhost manual em `sites-available`, fora do `site`.
- **Spam indexado por invasores**: o Google continua pedindo URLs de spam criadas na invasão (ex.: `/pin/<código>`), e cada 404 de WordPress custa ~3 s de PHP — saturou o pool. Solução: `/etc/nginx/sites-custom/<dominio>/spam-410.conf` com `location ^~ /prefixo/ { access_log off; return 410; }` (410 sem PHP; também acelera a remoção do índice). Antes de bloquear, conferir que nenhum slug real usa o prefixo.
- **Antimalware + integridade (`site-guard`, cron 04:20)**: ClamAV (sem daemon residente — ~1 GB de RAM) + Linux Malware Detect (versão e sha256 fixos no `setup.sh`, sem autoatualização do programa; só assinaturas) em `/srv/www`, **sem quarentena automática** (falso positivo em plugin não pode derrubar site). Além disso, por tipo: WordPress (`verify-checksums` do core/plugins, **administradores novos**, `.php` em uploads), Laravel (`git status`, `.php` extra em `public/`), estático (sha256 de todos os arquivos vs. linha de base), e ELF em qualquer site. Alerta (Pushover, `/etc/site/alert.conf`) só para itens NOVOS (a 1ª execução cria a linha de base e a reporta); sinal de vida semanal (segunda). Após mudança legítima: `site-guard --rebaseline <dominio>`. Detecção por checksum/baseline pega mais que antivírus; o AV é segunda linha.
- **Laravel: nginx só executa `/index.php`**; qualquer outro `.php` em `public/` → 404 (no CloudPanel havia ~15 webshells em `public/`).
- **umask 0007 em todo lugar** (systemd override do php-fpm, `internal-sftp -u 0007`, `as_site`): arquivos criados por PHP e por SFTP ficam editáveis pelo grupo. Bug já ocorrido: `umask 077` vazou de uma função e deixou tudo ilegível para o nginx — nunca usar `umask` global fora de subshell.

**SFTP**
- Usuários SFTP: grupo `sftponly`, home = `/srv/www/<dominio>`, grupo primário = grupo do site, shell `nologin`.
- `Match Group sftponly` com `ChrootDirectory %h` + `ForceCommand internal-sftp` em `/etc/ssh/sshd_config.d/99-sftp-sites.conf` (arquivo separado, último). Senha permitida só para esse grupo; root só por chave.
- Chaves em `/etc/ssh/authorized_keys/<usuario>` (vários usuários compartilham o mesmo home/chroot).
- Acesso é sempre de 1 site inteiro. Limite por subpasta **não implementado** (ideia: ChrootDirectory continua no site, mas home/permissões apontando para subpasta, ou bind mount).

**SSL**
- Let's Encrypt via `certbot certonly --webroot -w /var/www/acme` (webroot compartilhado, servido em 80 e 443 para `/.well-known/acme-challenge/`). Funciona atrás da Cloudflare proxied porque a CF repassa HTTP. Escolhido no lugar do Cloudflare Origin Certificate porque o usuário achou o processo da CF trabalhoso.
- `/etc/ssl/sites/<dominio>.crt` e `private/<dominio>.key` são symlinks para `/etc/letsencrypt/live/...` (ou arquivos reais se `--cert/--key`). Vhost sempre aponta para esses caminhos.
- Antes de chamar o certbot, `acme_reachable` testa cada nome via HTTP público; nomes que não chegam são ignorados (evita rate limit de falhas do LE). Sem DNS → mantém certificado autoassinado e avisa.
- Renovação: `certbot.timer` + deploy hook que recarrega o nginx.

**WordPress**
- Baixado do `.zip` oficial via API `api.wordpress.org/core/version-check/1.7/?locale=pt_BR` — **não usar `wp core download`**: ele extrai `.tar.gz` e trunca caminhos > 100 caracteres, quebrando o core (detectado por `verify-checksums`).
- Após instalar sempre roda `wp core verify-checksums`. `FS_METHOD=direct` (updates/plugins pelo painel funcionam).

**Banco**
- MariaDB 11.8 (Debian) no lugar de MySQL: aceita dumps do MySQL 8 (`utf8mb4_0900_ai_ci`). `site db-import` remove `DEFINER=` (CloudPanel usa usuários que não existem aqui).
- Root do MariaDB via unix_socket; usuário do site criado em `localhost` e `127.0.0.1` (Laravel usa TCP).

**Nginx**
- `setup.sh` escreve o `nginx.conf` inteiro (o do Debian já define gzip/ssl/server_tokens e causava diretivas duplicadas). Original salvo em `nginx.conf.dist`.
- Default server devolve 444 / `ssl_reject_handshake` para hosts desconhecidos.
- IP real da Cloudflare: `/usr/local/sbin/update-cloudflare-ips` (cron semanal). Com `CF_ONLY=1` (padrão, em `site.conf`) o mesmo script mantém o UFW: 80/443 só das faixas da Cloudflare (regras com comentário `cloudflare`), removendo o `allow 80/443` geral **depois** de liberar as faixas; se o download da lista falhar, não mexe em nada. Let's Encrypt HTTP-01 continua funcionando (validação passa pela CF). Consequência: nuvem cinza = site fora do ar; teste pré-virada é feito de dentro do servidor (`curl --resolve dominio:443:127.0.0.1`).
- Personalização por site sem perder em `regen`: `/etc/nginx/sites-custom/<dominio>/*.conf`.

**Uploads**
- Limite único `UPLOAD_MAX` (MB, padrão 1024) aplicado a PHP (`upload_max_filesize`/`post_max_size`) e nginx (`client_max_body_size`). Pedido do usuário: 1 GB para All-in-One WP Migration.
- A Cloudflare Free/Pro corta em 100 MB; para uploads maiores, contornar a CF (arquivo hosts, nuvem cinza ou SFTP). Documentado no README.

**PHP**
- Repositório packages.sury.org para várias versões lado a lado (`site php-install X`, `site php <dominio> X`). Padrão 8.4.
- Configuração comum de PHP fica em `cmd_php_install` (o `setup.sh` chama `site php-install`, sem duplicar código).

## Fora de escopo / pendências conhecidas
- Envio de e-mail: servidor não envia direto; usar SMTP autenticado (WP Mail SMTP / `MAIL_*` do Laravel).
- Backup é só local (`/var/backups/sites`, 7 dias). **Pendente:** backup externo (restic → bucket em outro projeto/provedor).
- Sem monitoramento de disponibilidade (Uptime Kuma etc.) e sem fila/worker gerenciado para Laravel (`crontab -u <user>` manual).
- Plano original de referência: documento interno (fora do Git; ver `CLAUDE.local.md`).
