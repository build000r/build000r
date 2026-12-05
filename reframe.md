# Reframe: build000r

_Source description_, from `README.md`, section "source of truth":

> `portfolio-manifest.json` is the canonical structured source for the public portfolio block above. `README.md` carries the rendered public copy, and this repo still does not contain an executable sync from buildooor.com. Drift is controlled by keeping portfolio entries in `portfolio-manifest.json`, the rendered README block in sync, and public/private link intent in `portfolio-link-policy.json`. Run `make check` after changing portfolio entries, links, or private/internal status; it validates that the manifest renders the README portfolio block, validates public README links, and fails when an unlinked entry is missing an explicit policy reason.

What the code does: one 315-line Python script (`scripts/check_portfolio_readme.py`) renders the portfolio block from the JSON manifest and fails if the README copy differs. It also requires a reason in the policy file for every unlinked entry, and it fetches every Markdown link in the README one at a time. `--render-portfolio` only prints the block to stdout. A person pastes it into the README by hand.

This is a thin repo. It is the GitHub profile README for the account (remote `build000r/build000r`), with 12 tracked files and one script. The doc is short to match. Nine terms are given because the script is a real mechanism with real gaps, not because the repo is large.

## Which problem is this?

The repo's words could point at three problems:

1. **Single-source publishing.** One structured file feeds every public place that describes the portfolio. The sign: all of the code serves this. It has a manifest, a renderer, a diff check, and a link policy.
2. **Positioning.** This means deciding what the README says the operator sells and to whom. The sign: most of the commit history is copy edits ("tighten positioning", "reframe ai tutoring as ai for domain experts"). The tagline "building production ai systems and operator tools for domain experts" is the subject.
3. **Engagement terms for selling time.** The sign: `time-for-money.md`, a standalone contract for prepaid four-week cycles.

**Pick: single-source publishing.** It is the only problem the code works on, and the "source of truth" section is the only place the repo describes a system. Positioning is real work, but it is copywriting, and no code here touches it. The terms file has no code and no link from the README.

## Expert terms

Ranked by how much each would change what gets built.

1. **COPE (Create Once, Publish Everywhere)**: you store content once, with no display formatting, and every output is a template that pulls from that store.
   - Names: "canonical structured source" and "does not contain an executable sync from buildooor.com". The description words the missing sync as coming *from* the site. COPE reverses that direction and makes the manifest the store and both the README and the site its outputs.
   - Example: NPR's Daniel Jacobson defined COPE around keeping content separate from display, where "the presentation layer needs to be a series of templates that know how to pull in the content from the repository" ([ProgrammableWeb, 2009, archived](https://cybercemetery.unt.edu/oilspill/20130121135722mp_/http://blog.programmableweb.com/2009/10/13/cope-create-once-publish-everywhere)).
   - Ask an agent for: "Make buildooor.com read `portfolio-manifest.json` (build-time fetch or a published copy) instead of carrying its own portfolio text."

2. **Inject mode (marker-delimited generated region)**: a tool writes generated text into an existing file, between fixed begin and end comment markers, and leaves the rest of the file alone.
   - Names: "the rendered README block". Today the block's end is found by a heading named "source of truth". The commit "Fix portfolio parser boundary" shows that boundary has already broken once.
   - Example: terraform-docs writes into `README.md` between `<!-- BEGIN_TF_DOCS -->` and `<!-- END_TF_DOCS -->` ([terraform-docs output config](https://terraform-docs.io/user-guide/configuration/output/)).
   - Ask an agent for: "Add `<!-- BEGIN PORTFOLIO -->` / `<!-- END PORTFOLIO -->` markers and a `--write` flag that rewrites only that region in place."

3. **Check mode**: the same generator, run so that it changes nothing and fails if the file would change.
   - Names: "validates that the manifest renders the README portfolio block". The repo has this check. It lacks the matching write mode and a diff in the error message.
   - Example: cog's `--check` means "Check that the files would not change if run again", and it pairs with `--diff` and `--check-fail-msg` for CI ([cog: Running cog](https://cog.readthedocs.io/en/latest/running.html)).
   - Ask an agent for: "Make `--check` print a unified diff and the exact fix command when the README is stale."

4. **Hermetic check**: a check whose result depends only on files in the repo, not on outside services.
   - Names: "Run `make check`". `make check` fetches 11 live URLs every run, so it can fail when nothing in the repo changed.
   - Example: Bazel describes a hermetic build as one that "doesn't rely on services external to the build environment" ([Bazel: Hermeticity](https://bazel.build/basics/hermeticity)).
   - Ask an agent for: "Make `make check` run `--offline` only, and move the URL fetch to a separate `make links` target."

5. **Link rot vs. content drift**: link rot is a link that stops resolving; content drift is a link that still returns 200 but now shows something else.
   - Names: "validates public README links". The checker only looks at status codes. `urlopen` follows redirects, so a renamed or moved repo still passes as 200.
   - Example: Wikipedia's link rot article cites a study where "13% of functional links no longer lead to the original content—a phenomenon called content drift". It also notes that automatic checks miss "links that return a 200 OK response but point to content that has changed" ([Link rot](https://en.wikipedia.org/wiki/Link_rot)).
   - Ask an agent for: "Fail on a redirect to a different repo path. For GitHub links, also check the repo is not archived and its name matches the manifest entry."

6. **Scheduled link check**: a timed job that checks external links and opens an issue on failure, instead of blocking edits.
   - Names: "validates public README links" together with the npm 403 entries in `link_overrides`.
   - Example: lychee-action shows a workflow that "will check all repository links once per day and create an issue in case of errors" ([lychee-action](https://github.com/lycheeverse/lychee-action)). lychee itself has `--accept` status ranges and an on-disk `--cache`, which would replace the hand-written `fetch_status` and `link_overrides` ([lychee](https://github.com/lycheeverse/lychee)).
   - Ask an agent for: "Add a daily GitHub Actions link check that opens an issue, and delete the custom HTTP code."

7. **Schema validation (JSON Schema)**: a second JSON file states which fields each entry must have and what type each field is, and a validator checks the data against it.
   - Names: "canonical structured source". Today a missing field shows up only as a Python `KeyError` inside the renderer.
   - Example: the JSON Schema tutorial uses `properties` and `"required": [...]` to make a validator reject bad documents ([JSON Schema: getting started](https://json-schema.org/learn/getting-started-step-by-step)).
   - Ask an agent for: "Write `portfolio-manifest.schema.json` and validate the manifest against it as the first step of `make check`."

8. **Lifecycle field**: each entry carries its own status value from a small fixed set, instead of status being implied by which list it sits in.
   - Names: "public/private link intent" and "private/internal status". Today status lives in two places: the section an entry sits in (primary, open source, side projects), and a separate policy file keyed by name. The checker catches a mismatch either way, but every rename needs matching edits in two files.
   - Example: Backstage's software catalog requires `spec.lifecycle` on every component, with the known values `experimental`, `production` and `deprecated` ([Backstage descriptor format](https://backstage.io/docs/features/software-catalog/descriptor-format/)).
   - Ask an agent for: "Add `lifecycle` and `visibility` (with `visibility_reason`) to each manifest entry, derive the sections from them, and fold `portfolio-link-policy.json` into the manifest."

9. **Suppression with a reason, plus unused-suppression reporting**: every opt-out of a rule must say why, and an opt-out that no longer suppresses anything is itself an error.
   - Names: "fails when an unlinked entry is missing an explicit policy reason". The checker already does both halves. It also errors when a policy entry has no matching unlinked README entry.
   - Example: ESLint lets a disable comment carry a reason after `--`, and `reportUnusedDisableDirectives` flags disable comments that suppress nothing ([ESLint: configure rules](https://eslint.org/docs/latest/use/configure/rules)).
   - Ask an agent for: "Keep this pattern when the policy moves into the manifest, and apply it to `link_overrides` too: fail when an override's URL is no longer in the README."

## Neighboring fields

**Technical writing: single-source publishing (DITA, DocBook, Sphinx).** This field "allows the same source content to be used across different forms of media and more than one time", so a correction is made once ([Single-source publishing](https://en.wikipedia.org/wiki/Single-source_publishing)).
- Carries over: content kept apart from layout, many renderers, and one edit that updates every output.
- Breaks: those tools own every output. Here one output is a GitHub profile, which must be a committed file. The other, buildooor.com, lives in another repo with its own copy.
- Terms that come back: COPE, inject mode, check mode.

**Infrastructure as code: drift detection (Terraform).** Terraform compares its recorded state with real infrastructure on every plan. `plan -refresh-only` shows "Objects have changed outside of Terraform" before anything is written ([Terraform: manage resource drift](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift)).
- Carries over: declared state in a file, a read step against the real world, and a diff shown before any change.
- Breaks: Terraform has a provider API that reads the real state. Here, the "real world" is buildooor.com and each project's actual status, and nothing reads them by machine. Whether a project still has "multi-wallet identity" is not a URL status code.
- Terms that come back: drift, check mode, scheduled link check, lifecycle field.

**Resume-as-data (JSON Resume).** JSON Resume is "the open standard for resumes", built on JSON Schema, with a `projects` section ([JSON Resume schema](https://jsonresume.org/schema)). "Every theme renders the same resume.json" ([JSON Resume themes](https://jsonresume.org/themes)).
- Carries over: a person's public work as validated JSON, plus interchangeable renderers. This is the same shape as manifest plus README.
- Breaks: the schema describes one person's history. It has no field for public vs. private, and no reason for withholding a link.
- Terms that come back: schema validation, lifecycle field.

## What you didn't mention but should care about

- **Nothing runs the check automatically.** The repo has no `.github/` directory, so `make check` runs only when someone remembers to run it.
- **Everything here is public.** This is the profile repo, and GitHub requires it to be public ([GitHub: managing your profile README](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme)). The reasons in `portfolio-link-policy.json` and the dated proof notes in `docs/proof/` are public copy too. Write them as public copy.
- **The claims are not checked.** Entries make specific claims ("rust tui + axum api", "stripe checkout/subscriptions/webhooks", "self-hostable"). Nothing ties a claim to evidence or records when it was last verified. A `last_verified` date per entry is the smallest guard.
- **The checker parses twice.** It proves the README block equals the rendered manifest, then parses the README again with regexes to find entries. It could read the entries from the manifest instead. That would remove the parser-boundary bug class.
- **Link status lives in two files.** Whether an entry has a URL is in the manifest, and the reason it has none is in the policy file. The two are joined only by a normalized name string.
- **The status diagram is a stale snapshot.** `diagrams/build000r-project-status.mmdx` still shows the manifest refactor as planned (yellow). The recorded publish attempt failed with a 401 (`docs/proof/mmdx/...publish-2026-06-01.md`), and the repo holds no proof of a later one.
- **`time-for-money.md` is a second public document with no check.** If it is the offer behind the README footer, nothing links them or keeps them consistent.

## Rewritten description

> `portfolio-manifest.json` is the single source for the portfolio, following the COPE pattern: content lives there with no layout, and each public surface is a rendered output. `README.md` holds one generated region. It is meant to be written in inject mode between begin/end markers, but today a person pastes the rendered block by hand and a heading marks where it ends. buildooor.com is a second output, but it is not wired up yet, so the site still keeps its own copy and can drift. Each entry should carry its own lifecycle and visibility fields. A private entry should carry its visibility reason as a required suppression reason, checked for staleness. Today that reason lives in `portfolio-link-policy.json`. `make check` runs the generator in check mode: it fails if the README region is stale, and it fails if an unlinked entry has no reason. It should also validate the manifest against a JSON Schema, which does not exist yet. The live link check is not hermetic. It belongs in a scheduled job that reports link rot, and ideally content drift, without blocking edits. Today it still runs inside `make check` and checks only status codes.
