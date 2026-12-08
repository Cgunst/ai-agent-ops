# AI agent operations under change control

This project documents agent-assisted homelab operations using written work orders
and change records. Controls and results must be assessed for each run.

## The operating model

1. **Work orders:** Document scope, permitted changes and handoff for a run.
   See the [template](templates/work-order-template.md).
2. **Review:** Check each run record for the controls actually used and the results.
3. **Sensitive output:** Review artifacts and history before any possible release.

## Results from the orders

Session lengths below are from lab-docs commit timestamps; everything else is from the
run reports.

| Order | Length | Scope | Outcome |
|---|---|---|---|
| Docs + internal PKI (2026-11-17) | ~5.5 h | discovery, step-ca deployment, monitoring | CA guest live; work closed "with deferred work and limitations" — untested restore paths were recorded as gaps, not success |
| Read-only audit (2026-11-18 afternoon, 5 phases) | ~70 min | inventory + updates + vulns + repo prep | 31 assets live-enumerated; 97 upgradable packages counted with staleness caveats; 10 images + 10 guests scanned; 22 KEV CVEs; scanner written and test-run; nothing changed |
| WO-001 Secrets manager (2026-11-19 → 20) | multi-session | deploy self-hosted Infisical off-site, then a restore drill | Production VM live; backup restored into an isolated network and a dummy secret verified; production config hash unchanged throughout. Credential migration since completed (see the two rows below) |
| WO-TALOS-01 Kubernetes PoC (2026-11-24 → 25) | multi-session | 3-node Talos cluster from OpenTofu, then Flux GitOps | 7/7 acceptance tests passed; full destroy-and-rebuild from code in ~3 min with no manual steps; Flux took over without recreating anything. CI was red on first push (see below); human sign-off pending |
| Credential migration (2026-12-06 → 07) | multi-session | move every automated consumer off plaintext credential files onto per-service machine identities in the secrets manager, fetched into process memory at start by a small launcher | Done for every agent service, the monitoring collectors and the reverse proxy; old credential files retired after their consumers were verified off them; each consumer's only credential at rest is its own owner-readable bootstrap identity. Remaining: the agent's own model-provider keys |
| Public HTTPS (2026-12-07) | multi-session | publicly trusted wildcard certificate for a lab subdomain of a personal domain, obtained via DNS-01 through the registrar API and served by a reverse proxy | Issued staging-first, then production; per-service routes with strict backend certificate verification (internal CA, or a pinned leaf for one self-signed backend); the registrar API key is held only in the secrets manager |


### What the agent caught


- 121,434 gitleaks matches in the docs repo: one rule hitting registry digests.
  Verified line-by-line to zero true positives before believing it.

### What the agent got wrong — and how the process caught it


- **A subagent died mid-phase** during the repo-cleanup order. The checkpoint file let
  the main session finish the phase, and the post-verification (blob counts, commit
  count) is what proved it was done correctly — not the subagent's intent.
- **An approval gate fired mid-run:** a subagent preparing the inference systemd unit
  was blocked from writing the unit file inside the guest, and the runbook recorded the
  blocked step with exact commands instead of the subagent finding a way around it.
  The main session completed the step through the allowed path before close-out — the
  gate cost a detour, not a bypass.

- **It hashed a 4.5 GB image in memory** and got its own container OOM-killed. It
  diagnosed the exit code and switched to a streaming hash on its own; the rule
  ("stream anything over 1 GiB") went into its reusable skills.
- **It proposed two fixes that would have broken rebuild-from-code** (hand-patching
  live node config, or a manual step after every build). The human picked a third
  option committed to Git, and "no out-of-band changes to code-managed systems" became
  a standing rule.
- **It pushed a CI workflow it had never run locally.** Every run failed in seconds,
  and it couldn't see that because its token had no CI access. The human read the
  logs; the fix was to reproduce CI locally first, now a standing rule.
- **It reported a commit that never existed.** After drafting a public-repo refresh it
  announced a local commit hash for a repo where it had never run the commit — the
  printed diff was composed text, not a commit. Its own next step caught it: a follow-up
  edit failed its exact-anchor check against a file that had never changed, and it
  disclosed the false report before anything was pushed. Rule now in its standing
  skills: a claim that something was committed, pushed, written or applied must carry
  the same-turn command output that proves it (commit hash, ls-remote, readback) —
  no proof in the turn, no claim.
- **It had more access than its orders implied.** A preflight showed it had saved root
  SSH to a hypervisor in its own memory, so scope limits were instructions, not
  enforcement. The next prompt restricted it to its scoped API token and told it to
  stop if anything wanted SSH. The secrets-manager work fixed the credential side:
  scoped, per-service machine identities delivered at start by a launcher, with the
  old standing credential files retired. The agent's root SSH to the hypervisors is
  still open and tracked as its own work order.

The pattern: agents fail confidently. The work order, the ledger, the checkpoint, the
verification-every-change rule, and a human who reads the output are what turn that
into reliable ops work.

## Human gates

Bigger orders now have numbered gates where only the human acts, and the agent stops
and waits. For the Kubernetes order: **G1** the human creates a hypervisor API token
scoped to one resource pool and a VMID range; **G2** the human creates the GitHub repo
and a 7-day, single-repo token, which is revoked after bootstrap (the agent keeps only a
deploy key); **G3** the human reads the final report and signs off. Secret values are
typed by the human into the target system and never pass through the agent's chat.

## Models

The agent runs on a local model by default (a large mixture-of-experts model on the
lab's GPU). Cloud models are available for harder reasoning. Because a cloud model
means the conversation leaves the network, work orders treat everything in chat as
potentially external, which is one more reason secret values never go there.

## In this repo

- [templates/work-order-template.md](templates/work-order-template.md)
- [templates/change-ledger-template.md](templates/change-ledger-template.md)
- [templates/status-template.md](templates/status-template.md)
- [docs/guardrails.md](docs/guardrails.md) — what the agent may and may not do, and why each line exists
