# Caelo

**By Irth Labs**

[Install Caelo](https://github.com/arthi-arumugam-git/caelo-plugins#readme) for scanning, Quick Fix and Guard together. [Choose a tier on caelo.sh](https://caelo.sh/#pricing). You only need one install.

This repository keeps the original Guard integration available for existing installations. Skip the commands below if you already have the unified plugin.

Set up Caelo Guard in GitHub Actions, check repository coverage and review evidence of new findings on pushes and pull requests.

## Compatibility install

Use the command for your client. This is direct distribution from Irth Labs. Installation does not start a transaction. Review local permissions before enabling the plugin. Node.js 18 or newer and Git are required.

### Claude Code

~~~
/plugin marketplace add arthi-arumugam-git/caelo-guard
/plugin install caelo-guard@caelo-guard
~~~

### Codex and the ChatGPT desktop local marketplace

~~~sh
codex plugin marketplace add arthi-arumugam-git/caelo-guard
codex plugin add caelo-guard@caelo-guard
~~~

Restart supported desktop clients to refresh local marketplaces. This is separate from public directory review.

### GitHub Copilot CLI

~~~sh
copilot plugin marketplace add arthi-arumugam-git/caelo-guard
copilot plugin install caelo-guard@caelo-guard
~~~

### Gemini CLI

~~~sh
gemini extensions install https://github.com/arthi-arumugam-git/caelo-guard
~~~

### Other skill-capable agents

Install the entire [skill folder](skills/guard) with its resources in a trusted skills location. A chat client without local execution cannot perform this workflow.

## Try it

- Set up Guard for this GitHub repository.
- Check whether Guard compared this pull request.
- Explain this Guard run and any new findings.

A native skill for existing Caelo Guard subscribers: private account confirmation, repository onboarding, safe GitHub Actions setup and counts-only delivery verification. Publisher: Irth Labs. Product: https://caelo.sh. [Source](https://github.com/arthi-arumugam-git/caelo-guard)

The current public Guard offer is $249/month for up to five GitHub repositories. This skill never starts a subscription or collects payment. Entitlement and repository token checks remain in the real Caelo account service. Installing a plugin does not activate paid access.

## Included

- A skill in `skills/guard/SKILL.md`, portable as a standalone skill with its relative scripts/templates.
- Redacted account status, SHA256 verification of all 49 published Caelo 0.1.7 bin/lib files, strict arguments and removal of Node preload environment options.
- A token-free PR preview plus a separate trusted paid comparison for default-branch pushes and same-repository PRs. Forks require a manually approved exact head SHA. No project scripts or dependencies run in the secret-bearing workflow.
- Fail-closed counts verification, including a workaround for published 0.1.7 returning zero when Guard access is unavailable.
- Counts-only job summaries and seven-day artifacts. Optional local human reports remain private and are never automatically shown to the model.

## Setup

Follow the skill's account and repository approval steps. The customer signs in and creates/copies the repository token privately. Do not send tokens to an assistant. A repository secret named `CAELO_GUARD_TOKEN` is required. The public CLI's `guard` command prints a private grant URL and is deliberately not run through captured assistant tools.

Copy the five CI helper files named in the skill to `.github/caelo-guard/`, and both workflow templates to `.github/workflows/`, preserving existing files. Review the diff before authorized activation. Workflows use GitHub-hosted Ubuntu, Node 22, SHA-pinned official setup/checkout/artifact actions and official-registry `caelo@0.1.7` installed outside project checkouts with lifecycle scripts disabled. An eligible paid workflow run must produce fresh complete counts evidence before delivery is reported verified.

For a standalone local check, run the bundled `scripts/run-ci.mjs` with `--cli <trusted-package>/bin/caelo.js --head <head-directory> --base <base-directory> --evidence <new-external-file>`. It prints counts JSON only. `--head-sha` and `--base-sha` bind Git checkouts; `--fail-on-new-critical` adds the critical gate; `--human-report <new-external-file>` saves private output only on a verified comparison. Keep all outputs outside both input trees. Never put token values into command arguments or chat.

For opt-in delivery of counts, see the [optional notification setup](skills/guard/OPTIONAL.md).

## Boundaries and remaining verification

The templates compare known patterns locally and ask the Caelo service to authorize paid features. They do not certify application security. Runtime bin/lib hashes are pinned. Transitive npm dependencies, runner integrity and scanner vulnerabilities remain risks. Hash verification does not sandbox a scanner. Use only trusted hosted runners and reviewed default-branch helpers.

The workflow_run job is not automatically a native PR required check. PR comments, branch protection, Slack/HTTPS alerts and remediation deployments are not configured by these safe defaults. They need separately authorized setup and tests. This limitation is intentional and must be visible in delivery reports. The existing offer includes those notification capabilities in the CLI. This plugin has not verified their live delivery.

Local synthetic tests prove byte-integrity refusal, context/SHA/fork gates, evidence validation and unavailable-access handling against the published CLI. They do not prove an active subscription, real token, real GitHub workflow run, payment, refund or alert delivery. Those need an existing customer's authorized live journey. No live changes are made by these files alone.

## Privacy and support

Your host may send tool output and changes to its model provider under its own settings. Keep credentials out of prompts, reports and issue trackers. For private security reports contact arthi@caelo.sh. [Privacy](https://www.irthlabs.com/privacy) | [Terms](https://www.irthlabs.com/terms) | [Support](https://github.com/arthi-arumugam-git/caelo-guard/issues)
