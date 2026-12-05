building production ai systems and operator tools for domain experts · [buildooor.com](https://buildooor.com)

**finance** -- ai-powered accounting infrastructure

**health** -- clinical lab analysis and personalized health optimization

**ai for domain experts** -- forward-deployed engineering, custom agentic workflows, and training for senior practitioners and founder-execs

---

### primary
linked entries point at public pages/repos; unlinked entries are private or operator-internal.

**[skillbox](https://github.com/build000r/skillbox)** -- private single-tenant dev box for you and your coding agents. docker-based, tailscale-first, with durable agent homes and client-scoped overlays.

**[swimmers](https://github.com/build000r/swimmers)** -- terminal aquarium for tmux sessions. each session is an animated ascii fish. active ones swim, busy ones bubble, sleeping ones sink. rust tui + axum api.

**sweet potato** -- self-hostable auth + payments control plane. email/password, magic links, multi-wallet identity, application keys, stripe checkout/subscriptions/webhooks, tiered entitlements, pii encryption, and audit logs so multiple apps can agree on who a user is and what they paid for.

- [`spaps-sdk`](https://www.npmjs.com/package/spaps-sdk) -- typescript client with permission checking, rbac, and dayrate scheduling
- [`spaps`](https://www.npmjs.com/package/spaps) -- cli and docker compose orchestrator for local spaps server
- [`spaps`](https://pypi.org/project/spaps/) -- python client (pypi)
- `spaps-server-quickstart`, `spaps-types`, and `spaps-issue-reporting-react` -- backend starter, shared contracts, and reusable feedback UI

**cfo** -- ai-powered accounting infrastructure. quickbooks online compatible mcp server, client portal and advisory site, and a mobile financial assistant. built for cpas managing multiple company files.

**[htma labs](https://htmalabs.com)** -- mineral analysis visualizations and recovery protocols for data driven holistic health practitioners and their clients.

**cycle chef** -- practitioner-supervised, cycle-synced meal planning. ios app, backend api, public site, and component catalog for phase-aware nutrition workflows.

**[skills](https://github.com/build000r/skills)** -- a very particular set of skills for claude code.

**human as a service** -- accountable, ai-augmented expertise. clients hire the responsible operator, not a chatbot: ai handles search, synthesis, critique, implementation, and packaging behind the scenes; the human owns context, judgment, communication, and final output. current shape: ai build diagnosis, production hardening, custom expert workflows, and private playbooks that stay private until they are safe to publish.

---

### open source

**[clawgs](https://github.com/build000r/clawgs)** -- turn claude code and codex transcripts into stable json snapshots, and stream changed agent thoughts from tmux panes as ndjson.

**[etcha](https://github.com/build000r/etcha)** -- turn a prompt into an etch a sketch tape. macos native, swift 6.

**[dogswipe](https://github.com/build000r/dogswipe)** -- public codex "/goal" experiment in taking an ios/backend idea to production in roughly ~40 hours. Swipe-first local hotdog discovery, spaps auth, edge deploy, and TestFlight handoff.

---

### side projects

**unclawg** -- governed control plane for ai agent work. agents propose, humans approve.

**dream** -- iphone-first lucid dream coach. local-first wake capture, nightmare patterns, and nightly ritual flow with cloud agents as session-time helpers.

**meaning** -- local cli for asking a coding agent to compare multiple plausible framings of a lived moment. local-first reflection, provenance-aware lenses, explicit uncertainty, and safety boundaries instead of one overconfident ai answer.

open to ai build diagnosis, production hardening, and implementation engagements · [buildooor.com](https://buildooor.com)

### source of truth

`portfolio-manifest.json` is the canonical structured source for the public
portfolio block above. `README.md` carries the rendered public copy, and this
repo still does not contain an executable sync from buildooor.com.

Drift is controlled by keeping portfolio entries in `portfolio-manifest.json`,
the rendered README block in sync, and public/private link intent in
`portfolio-link-policy.json`. Run `make check` after changing portfolio entries,
links, or private/internal status; it validates that the manifest renders the
README portfolio block, validates public README links, and fails when an
unlinked entry is missing an explicit policy reason.

To update the portfolio, edit `portfolio-manifest.json`, render the block with
`python3 scripts/check_portfolio_readme.py --render-portfolio` (it prints to
stdout; paste the output over the README block above this section), update
`portfolio-link-policy.json` when link status changes, and compare the affected
public buildooor.com page by hand before publishing a claim that points there.

### validation

```bash
make check
```

This runs the checker's unit tests, then validates that
`portfolio-manifest.json` renders the README portfolio block, fetches every
public README link, and requires every unlinked portfolio entry to be listed in
`portfolio-link-policy.json` with an explicit private/internal reason.
`python3 scripts/check_portfolio_readme.py --offline` runs the same checks
without fetching links.
