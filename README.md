# Atlassian Data Center — CLI/API

Minimální repo pro práci s **self-hosted Jira Data Center a Confluence
Data Center** přímo přes REST API — curl podle bezpečného vzoru, ověřovací
skript a připnutá OpenAPI specifikace. Bez MCP: funguje s čímkoli, co umí
spustit shell.

## Co repo umožňuje

- **Ověřit přístup a drift verzí** (`bin/atl-check`): GET na `/myself`,
  `/serverInfo`, `/user/current` a applinks manifest, porovnání verzí proti
  `config/pins.json`. Kontrakt rc kódů: **0** vše ok, **1** selhání nebo
  drift, **2** nic neověřeno (chybí token) — hodí se jako healthcheck v CI.
- **Dotazovat připnutou OpenAPI specifikaci** (`bin/atl-spec`): stažení
  s ověřením sha256, grep cest a metod, výpis parametrů — bez čtení 1 MB
  JSONu.
- **Bezpečný curl vzor** pro libovolný endpoint: token na stdin (`-K -`),
  nikdy v argv ani přes `-H`.
- **Změřená fakta o DC REST API** (skill `atlassian-dc`): čím se Data Center
  liší od Cloudu, které cesty vrací 403/404 a proč, pasti createmeta/epic —
  změřeno proti živým instancím, ne opsáno z dokumentace.

## Kde to použiješ

| Nástroj | Co z repa využiješ | Jak |
|---|---|---|
| **shell / CI / cron** | `atl-check`, `atl-spec`, curl vzor | žádná závislost kromě `curl`, `jq`, bash |
| **Claude Code** | skripty + skill | skill se načítá z `.claude/skills/` ([docs: Skills](https://code.claude.com/docs/en/skills)), skripty přes Bash |
| **claude.ai / Claude Desktop (Chat, Cowork)** | skill (fakta o DC API) | složku `.claude/skills/atlassian-dc/` zabal do zipu a nahraj v *Customize → Skills* ([návod](https://support.claude.com/en/articles/12512180-use-skills-in-claude)); skripty v sandboxu nepoběží — potřebují síť k tvé instanci |
| **jiní agenti / nástroje** | skripty + curl vzor | cokoli, co umí spustit shell |

Chceš místo REST volání MCP nástroje? Sesterská repa:
[atlassian-dc-mcp](https://github.com/chocholous/atlassian-dc-mcp) (konfigurace)
nebo [atlassian-dc-plugin](https://github.com/chocholous/atlassian-dc-plugin)
(plugin jedním příkazem — Claude Code, claude.ai i Claude Desktop/Cowork).

## Nastavení

```bash
cp .env.example .env && chmod 600 .env             # doplň URL a tokeny
cp config/pins.example.json config/pins.json       # doplň verze své instance
bin/atl-check                                      # musí dát rc=0
bin/atl-spec fetch                                 # stáhne OpenAPI specifikace
```

Personal Access Token si vytvoř ve webovém UI (v DC má povinnou expiraci):
`<JIRA_URL>/secure/ViewProfile.jspa` a
`<CONFLUENCE_URL>/users/viewmyprofile.action` → *Personal access tokens*.

`rc=2` z `atl-check` znamená, že se nic neověřilo — **není to úspěch**.

## Příkazy

```bash
bin/atl-check                                  # přístup, verze, shoda s config/pins.json
bin/atl-spec fetch                             # stáhne specifikace, ověří sha256
bin/atl-spec jira createmeta                   # dotaz do specifikace
bin/atl-spec jira --show '/api/2/serverInfo'
```

Proměnné: `ATL_TIMEOUT` (default 30 s), `ATL_ENV_FILE`.

Ad-hoc dotaz: curl s tokenem **na stdin, nikdy přes `-H`** — přesný vzor je
ve skillu a v hlavičce `bin/atl-check`.

## Co se necommituje

`.env` (tokeny), `config/pins.json` (verze instance), `spec/` (specifikace jsou
Atlassianova díla — repo drží jen URL a sha256).

## Oficiální `acli` tady nefunguje

Je Cloud-only: jede nad `/rest/api/3`, které Data Center nemá. Ověřeno probem
i Atlassianovou vlastní specifikací (0 cest pod `/api/3`, 252 pod `/api/2`).

## Sesterská repa

| Repo | Obsah |
|---|---|
| [atlassian-dc-ops](https://github.com/chocholous/atlassian-dc-ops) | vše — MCP + skill + CLI skripty (referenční) |
| [atlassian-dc-plugin](https://github.com/chocholous/atlassian-dc-plugin) | totéž + marketplace s pluginem (skill + MCP) pro Claude Code, claude.ai i Claude Desktop/Cowork |
| [atlassian-dc-mcp](https://github.com/chocholous/atlassian-dc-mcp) | jen MCP + skill, bez CLI |
| **atlassian-dc-cli** (tady) | jen CLI/REST + skill, bez MCP |
