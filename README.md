> **Arquivado em 2026-12-07.** Este projeto continua em [leogaraph/mtg-coach](https://github.com/leogaraph/mtg-coach) (repo privado), que junta mtga-coach, mtga-tracker e mtg-collection-manager com o histórico. Este repo fica só leitura.

# MTG Collection Manager

Gerenciador pessoal de coleção e decks de Magic: The Gathering (Arena), com
banco de dados próprio, sincronização de dados via Scryfall, scanner de
cartas físicas por imagem e histórico de partidas do Arena.

Stack: **MySQL 8** + **API Express (Node)** + **UI React (Vite)**, tudo
orquestrado via Docker Compose — 3 containers.

> **Disclaimer**: este projeto é construído em colaboração entre um humano
> e IAs — Claude (Anthropic) e modelos rodando localmente (Gemma e
> GPT-OSS-20B). Grande parte do código, scripts e documentação foi gerada
> ou revisada por IA sob direção humana. Use, audite e adapte com esse
> contexto em mente.

## Quickstart para agentes de IA (Claude Code, OpenCode, Cursor, etc)

Esta seção é auto-contida e mecânica — siga os passos na ordem, execute os
comandos exatamente como estão, e use os comandos de verificação para
confirmar sucesso antes de seguir para o próximo passo. Não pule etapas.

**Pré-requisitos** (verificar antes de começar; se algum faltar, instale-o
primeiro — não assuma que está presente):

```bash
docker --version          # Docker Engine + Compose v2
docker compose version
```

**Passo 1 — clonar e entrar no diretório**

```bash
git clone <URL_DO_REPOSITORIO> mtg-collection-manager
cd mtg-collection-manager
```

**Passo 2 — rodar o instalador automático**

```bash
bash setup.sh
```

(No Windows sem Git Bash no PATH: `.\setup.ps1` no PowerShell — ele só
localiza um `bash` instalado e delega para `setup.sh`.)

Isso faz tudo: cria o `.env` com senhas aleatórias na primeira execução,
sobe os 3 containers, e **se uma porta padrão (3306/3001/5173) já estiver
ocupada por outro programa, incrementa automaticamente e tenta de novo**
— sem precisar editar o `docker-compose.yml` à mão. Ao final imprime as
URLs reais (que podem não ser as portas padrão, se houve conflito).

Se preferir rodar os passos manualmente (ou se `setup.sh` falhar e você
quiser diagnosticar), o que ele faz por baixo dos panos é:

```bash
cp .env.example .env       # cria com placeholders; setup.sh gera senhas aleatórias aqui
docker compose up -d --build
```

Isso builda `api` e `ui`, baixa a imagem `mysql:8.0`, e aplica
`db/schema.sql` automaticamente na primeira inicialização do volume.

**Passo 4 — verificar que os 3 containers estão saudáveis**

```bash
docker compose ps
```

Saída esperada: 3 serviços (`db`, `api`, `ui`) com status `running` (e `db`
eventualmente `healthy` — o healthcheck pode levar até ~30s na primeira
subida, já que o MySQL precisa inicializar o diretório de dados do zero).
Se `db` não ficar `healthy` em 60s, rode `docker compose logs db` e
verifique o erro antes de prosseguir — não tente contornar reiniciando
repetidamente sem diagnosticar.

**Passo 5 — verificar que a API responde**

Toda rota da API exige autenticação (versão multi-usuário). Sem token, o
esperado é `401` — o que já confirma que a API está de pé:

```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3001/api/cards/arena-map
# -> 401 (API no ar, exigindo auth como esperado)
```

Para testar autenticado, registre uma conta (`POST /api/auth/register`,
ver seção "Autenticação") e mande o token no header `Authorization`.

**Passo 6 — verificar que a UI está servindo**

```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:5173
```

Esperado: `200`.

Se os passos 4-6 passarem, a instalação está completa e funcional. O banco
começa vazio — populá-lo com uma coleção real é opcional e está descrito em
"Popular a coleção" abaixo; não é necessário para considerar a instalação
bem-sucedida.

**Erros comuns e causa raiz** (não aplique workarounds sem diagnosticar):

| Sintoma | Causa provável | Ação |
|---|---|---|
| `db` nunca fica `healthy`, log mostra `Cannot create redo log files` ou `Unable to lock ./#ib_16384_0.dblwr` | Volume com dados corrompidos de uma subida anterior interrompida (comum em bind mounts no Windows — por isso o projeto usa named volume por padrão) | `docker compose down -v` (remove o volume) e subir de novo; se tiver backup, restaure com `db/restore.sh` depois |
| `api` reinicia em loop | `db` ainda não está healthy quando `api` tenta conectar | Confirmar `depends_on: condition: service_healthy` no compose (já configurado); aguardar `db` ficar healthy primeiro |
| Porta já em uso (`3306`/`3001`/`5173`) | Outro processo/container ocupando a porta | Se usou `setup.sh`, ele já tentou portas alternativas automaticamente — confira a URL impressa no final. Manualmente: defina `DB_PORT`/`API_PORT`/`UI_PORT` no `.env` |
| Rodando uma 2ª instância do projeto na mesma máquina | Nomes de container colidem com uma instância já rodando | Defina `CONTAINER_PREFIX` (ex: `mtg2`) no `.env` dessa segunda instância — **diferente** do valor usado por qualquer outro clone deste repo na mesma máquina |
| Coleção zerou depois de instalar/testar um 2º clone do projeto | **Risco real, já aconteceu**: dois clones com `CONTAINER_PREFIX` igual (ou ambos no padrão) geram volumes Docker com o mesmo nome — um `docker compose down -v` em qualquer um dos dois apaga os dados dos dois. Cada clone precisa de um `CONTAINER_PREFIX` único. | Restaure com `db/restore.sh` a partir do backup mais recente em `db/backups/`. Depois, garanta que cada clone tenha um `CONTAINER_PREFIX` exclusivo no `.env` |

## Funcionalidades

- Coleção digital (Arena/MTGO) e física, com quantidades reais
- Importação de decks no formato Arena/Moxfield (colar e pronto)
- Tags pessoais por carta (`#ramp`, `#draw`, `#sacrifice`...) e tags automáticas (staple/meta via EDHRec)
- Sincronização de dados de carta (preço, imagem, cores, legalidades) via [Scryfall API](https://scryfall.com/docs/api)
- Scanner de cartas físicas por foto (pHash de imagem)
- Histórico de partidas do Arena (via [mtga-tracker](../mtga-tracker), lendo `Player.log`)
- Curva de mana, distribuição de cores e "Deck Doctor" (sugestões de melhoria) por deck

## Arquitetura

```
db    (mysql:8.0)        — schema em db/schema.sql, dados em named volume (mysql_data); só na rede interna
api   (Node/Express)     — api/index.js, porta 3001; acessada pela UI via /api
ui    (React/Vite/nginx) — ui/, porta 5173; serve a SPA e faz proxy de /api → api:3001
```

A UI fala com a API por **caminho relativo** (`/api`), e o nginx faz proxy
disso para a API na rede interna do Docker. Resultado: mesma origem (sem
CORS), e para expor na internet basta tunelar **só a UI** — a API e o MySQL
nunca ficam acessíveis de fora. Ver "Expondo na internet" abaixo.

> Por que named volume e não bind mount: MySQL 8 não trava corretamente
> os arquivos do datadir em bind mounts no Windows (erro `Unable to lock
> ./#ib_16384_0.dblwr error: 11`). Persistência real é garantida via
> backup/restore (`db/backup.sh`), não acessando os arquivos do volume
> diretamente — ver seção "Backup" abaixo.

Imagens de cartas baixadas pela API são salvas em `ui/public/cards/` e
servidas tanto pela API quanto pela UI via volume compartilhado.

## Como rodar

### 1. Configurar variáveis de ambiente

```bash
cp .env.example .env
# edite .env e defina suas próprias senhas
```

As portas (`DB_PORT`, `API_PORT`, `UI_PORT`) e o prefixo de nome dos
containers (`CONTAINER_PREFIX`) também vêm do `.env` — ajuste se já tiver
algo rodando nas portas padrão (3306/3001/5173) ou se quiser rodar uma
segunda instância do projeto na mesma máquina.

### 2. Subir os containers

```bash
docker compose up -d --build
```

- UI: http://localhost:5173 (ou o valor de `UI_PORT` no `.env`)
- API: http://localhost:3001 (ou `API_PORT`) — também acessível em `http://localhost:5173/api` via proxy
- MySQL: **não publicado no host** (fica só na rede interna; use `db/backup.sh`/`docker exec` para administração)

Para desenvolvimento da UI com hot-reload (Vite dev server em vez do build nginx):

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d ui
```

### 3. Popular a coleção (opcional)

Se você tem um export de coleção do Arena, importe pela UI (ver seção
abaixo) ou via script (passo 3 da seção "Importando sua coleção").

### 4. Sincronizar dados de carta (imagens, preços, etc)

Pela UI: botão **"Sincronizar"** na aba Coleção. Ou via script (precisa
de um token de API — ver seção "Autenticação" abaixo):

```bash
pip install mysql-connector-python requests
API_TOKEN=<seu-token> python sync_scryfall.py --all
```

## Autenticação

Versão multi-usuário: cada conta só vê a própria coleção/decks/partidas.
Cartas (catálogo Scryfall) e definições de tag são globais, compartilhadas.

**Pela UI**: tela de login/registro na primeira visita. Sessão fica em
`localStorage` (token JWT, expira em 30 dias).

**Para scripts/integrações** (sync_scryfall.py, mtga-tracker) que não
fazem login interativo: gere um token de API de longa duração (~10 anos),
exigindo a senha de novo mesmo já logado:

```bash
# 1. login normal, pega um token de sessão
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"voce@exemplo.com","password":"sua_senha"}'
# -> {"token": "...", "user": {...}}

# 2. com esse token, gera o token de API (de novo com a senha)
curl -X POST http://localhost:3001/api/auth/api-token \
  -H "Authorization: Bearer <token_do_passo_1>" \
  -H "Content-Type: application/json" \
  -d '{"password":"sua_senha"}'
# -> {"token": "..."}  <- esse e' o token de API, use no API_TOKEN
```

`GET /api/cards/arena-map` e `POST /api/sync-log` continuam públicos
(sem auth) — catálogo global / log de texto sem dado sensível,
necessários para o mtga-tracker funcionar mesmo sem token configurado
(só o registro de partidas exige token).

## Importando sua coleção do MTG Arena

O Arena **não tem exportação nativa de coleção** — não existe um botão
"exportar" no jogo. O caminho viável hoje é ler a memória do processo do
jogo em execução com uma ferramenta de terceiros. O antigo evento
`GetPlayerCardsV3` que aparecia no `Player.log` foi removido pela Wizards
em 2021, então ferramentas que dependem só do log não conseguem mais a
coleção completa — é preciso ler a memória do processo (`MTGA.exe`)
diretamente.

### Passo 1 — gerar o `mtga_collection.json`

Use o [MTGA-collection-exporter](https://github.com/NthPhantom10/MTGA-collection-exporter)
(ferramenta de terceiros, Python + `pymem`, lê a memória do `MTGA.exe`):

1. Abra o MTG Arena, vá na aba **Decks** ou **Coleção** e role a tela por
   ~30 segundos (isso garante que a coleção inteira foi carregada na
   memória do processo).
2. Clone e rode a ferramenta:
   ```bash
   git clone https://github.com/NthPhantom10/MTGA-collection-exporter
   cd MTGA-collection-exporter
   pip install pymem requests
   python mtg.py
   ```
3. O script pede **5 cartas raras/míticas que você sabe que possui, com a
   quantidade exata** (ex: "Ocelot Pride", depois "4") — isso calibra a
   busca na memória. Depois disso ele varre e gera `mtga_collection.json`
   (e `.txt`/`.csv`) na mesma pasta, com nome + edição + quantidade real
   de cada carta.

> Atenção: é uma ferramenta de terceiros que lê memória de processo —
> revise o código antes de rodar se isso for uma preocupação para você.

### Passo 2 — aplicar no banco

Na aba **Coleção**, clique em **"Importar do Arena"** e selecione o
arquivo `mtga_collection.json` gerado no passo 1. A importação roda em
background no servidor (coleções têm 5 a 10 mil+ cartas, então isso pode
levar de alguns segundos a ~1 minuto) — acompanhe a barra de progresso
que aparece sob o botão.

Isso agrega as entradas por nome de carta, cria registros mínimos para
cartas que ainda não existem no banco, e sobrescreve
`collection_digital.quantity` com a quantidade real lida da memória do
jogo (substituindo o `qty=1` fixo que vem de importações manuais).

### Passo 3 — sincronizar dados das cartas novas

Cartas criadas no passo 2 que ainda não existiam no banco entram sem
imagem/preço/keywords. Rode o sync do Scryfall (botão "Sincronizar" na UI,
ou `python sync_scryfall.py --all`) para completá-las — isso também
recalcula as tags automáticas de habilidade (ver seção abaixo).

## Tags automáticas

Tags de habilidade (`flying`, `ramp`, `draw`, `lifelink`, `sacrifice`,
`counterspell`...) são geradas automaticamente a partir de
`cards.keywords` (keywords literais do Scryfall, ex: "Flying") e de
heurísticas em `cards.oracle_text` (para habilidades funcionais sem
keyword formal, ex: ramp/draw/tutor). Não precisa marcar manualmente.

O recálculo roda automaticamente ao final de toda sincronização Scryfall
(`POST /api/sync` ou `sync_scryfall.py`). Para forçar manualmente:

```bash
curl -X POST http://localhost:3001/api/tags/auto -H "Authorization: Bearer <seu-token>"
```

Tags com menos de 2 cartas associadas são descartadas (evita ruído de
habilidades exclusivas de uma única carta, comuns em sets crossover).

## Scripts auxiliares

| Script | Função |
|---|---|
| `sync_scryfall.py` | Sincroniza dados/imagens/preços via Scryfall (equivalente ao botão "Sincronizar" da UI, via linha de comando) |
| `compute_phashes.py` | Calcula pHash das imagens locais (usado pelo Scanner) |

Os scripts Python leem configuração de banco via variáveis de ambiente
(`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`), com fallback
para os valores de desenvolvimento padrão. `sync_scryfall.py` também lê
`API_TOKEN` (ver seção "Autenticação") para recalcular tags ao final.

## Schema

Ver [`db/schema.sql`](db/schema.sql) — tabelas principais: `cards`,
`card_faces`, `card_legalities`, `collection_digital`,
`collection_physical`, `tags`/`card_tags`, `decks`/`deck_cards`, `matches`,
`sync_log`.

## Backup

Os dados do MySQL vivem num **named volume Docker** (`mysql_data`), não
num bind mount — eles sobrevivem a `docker compose down`/restart normal,
mas **não** sobrevivem a uma reinstalação completa do Docker Desktop ou
a um `docker volume prune`. Para persistência real, gere dumps SQL
periodicamente:

```bash
bash db/backup.sh                 # salva em db/backups/mtg_collection_<data>.sql
bash db/backup.sh meu_backup.sql  # nome customizado
```

Para restaurar (sobrescreve o banco atual):

```bash
bash db/restore.sh db/backups/mtg_collection_2026-06-23_120000.sql
```

`db/backups/` não é versionado (está no `.gitignore`) — guarde os dumps
em outro lugar (nuvem, outro disco) se quiser garantir contra perda total
da máquina.

## Expondo na internet (Cloudflare Tunnel)

O projeto roda 100% localmente sem nenhuma config extra. Para acessar de
fora, a forma recomendada é um **Cloudflare Tunnel apontando só para a UI**
(`localhost:5173`) — a API e o MySQL ficam na rede interna do Docker e
nunca são expostos.

Hardening já embutido (vale tanto local quanto exposto):

- **API só interna** — a UI usa `/api` relativo, o nginx faz proxy; nada
  além da UI precisa ir pro túnel.
- **Sem CORS** — mesma origem; chamadas cross-origin de outros sites são
  bloqueadas pelo browser.
- **Rate limiting** — limitador em memória (600 req/15min geral, 100/15min
  no `/api/auth` contra brute-force). Sem biblioteca.
- **Headers de segurança** no nginx (`X-Content-Type-Options`,
  `X-Frame-Options`, `Referrer-Policy`).
- **MySQL não publicado** no host (só rede Docker).
- **Body limit** 1 MB global, 25 MB só na rota de import.
- **Toda rota exige auth** (JWT); `setup.sh` gera `JWT_SECRET` e senhas
  aleatórias.

Antes de divulgar o domínio:

1. No `.env`: `NODE_ENV=production` (esconde detalhes de erro SQL do cliente).
2. Confirme senhas/`JWT_SECRET` fortes (o `setup.sh` já gera; não use os
   `change_me_*` do `.env.example`).
3. **Recomendado:** ative **Cloudflare Access** na frente do túnel (grátis
   até 50 usuários) — autentica por e-mail/OTP *antes* da requisição chegar
   na app, blindando tudo mesmo que reste alguma falha.

## Licença

Projeto pessoal, uso livre.
