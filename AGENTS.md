Fleet canon: `fleet-canon` v3 at https://github.com/JackReis/vault-fleet/blob/canon-v3/canon/fleet-canon.md (private repo). Each host resolves its local copy as `$VAULT_ROOT/canon/fleet-canon.md` from `~/.fleet/hosts.env`.

## Change Verification

Before changing code, trace direct callers and imports in source and assess affected behavior. Surface material risks before proceeding. Before committing, inspect the diff for unintended changes and run the relevant normal tests and checks.

GitNexus is optional, only when explicitly requested; it is not an editing or commit prerequisite. Do not run it or reindex automatically.

## Agentic OS alignment

`vs-tipi` is the VS Code enclosure for the Agentic OS, not a separate coordination system.

- **Consciousness substrate**: Body = vault/repos/runtime state; Mind = Cortex/OBn/Khoj retrieval and working context; Spirit = belief/proof/meaning.
- **Sinew**: connection tissue across Linear, Beads, ContextForge, Bifrost, Uptime Kuma, Cortex, n8n, rbitr, Dramatis, RepoWeaver, GitNexus, Telegram, and VS Code.
- **Operational rule**: Dramatis decides. Linear and Beads remember. Sinew connects. n8n executes. rbitr records and spawns. ContextForge and Bifrost expose tools. Uptime Kuma observes service health. Cortex carries context. RepoWeaver explains the fleet. GitNexus explains symbols when healthy.
- **Boundary**: VS Tipi consumes and routes. It does not own work records, execute workflows directly, or let individual agents own public transport identities.

For alignment work, prefer updating plugin/agent manifests and generated projection surfaces before changing portable `tipi` code. If a shared function/class/method needs edits, trace direct callers and imports in source and report material blast radius before editing (GitNexus impact analysis is optional, only when explicitly requested).
