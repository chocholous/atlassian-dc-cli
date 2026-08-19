# Atlassian Data Center CLI/API repo

Self-hosted Jira DC a Confluence DC (URL v `.env`). Přístup přímo přes REST API
(curl podle vzoru ve skillu) a skripty v `bin/`.

**Načti skill `atlassian-dc`** — drží změřená fakta a pasti Data Center.
Neimprovizuj z paměti, API DC se liší od Cloudu.

Platí i bez načteného skillu: **tokeny žijí jen v `.env`** (gitignored, nikdy je
nevypisuj) a **zápis do Jiry/Confluence potvrď v chatu předem**, po zápisu přečti
objekt zpět.
