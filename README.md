# ckyrouac-dev/actions

> This text is LLM generated.

GitHub Actions and reusable workflows for `ckyrouac-dev` repositories. Actions live
in their corresponding directories; the agent deployment is described below.

## Agent deployment

[`cgwalters-agentic-job.yml`](.github/workflows/cgwalters-agentic-job.yml) is
the dispatch wrapper for [`ckyrouac-dev/agentic-job`](https://github.com/ckyrouac-dev/agentic-job),
pinned at `aa0bee2eaa483184f70bb26386b998805d359aec`. Its shared runner job is
[`cgwalters-agent.yml`](.github/workflows/cgwalters-agent.yml). The event-review
wrapper is [`cgwalters-review.yml`](.github/workflows/cgwalters-review.yml); it
uses the same deployment and runner boundaries.

Defaults are Claude (`claude-opus-5-5`), 500 AIC, and at most 400 requests.
The agent configuration repository is `ckyrouac-dev/agenthome`; use
`agent-config-path: opencode` for both Claude and OpenCode. Agenthome documents
that Claude loads its `opencode/CLAUDE.md` from that path.

The configured inference endpoint is a **user-hosted Praxis credential broker**
at `http://100.105.16.125:18080`, with audience `praxis-credential-broker`.
Praxis is alpha software. The endpoint and audience are deployment settings,
not proof that the broker is online or that a live run has succeeded.

The `ckyrouac-dev` Tailscale federation entry in
[`tailscale/tailnets.json`](tailscale/tailnets.json) uses OAuth client
`T8YNYDDg5R11CNTRL-kJXRLwAZcg11CNTRL`, audience
`api.tailscale.com/T8YNYDDg5R11CNTRL-kJXRLwAZcg11CNTRL`, and tag
`tag:gh-runner`. The [`admit`](admit/owners.json) allowlist checks GitHub
owner IDs and includes `ckyrouac-dev` ID `324118703`. These values configure access;
the tailnet join and broker registration require live deployment verification.

Call the dispatch wrapper from a workflow in a public repository:

```yaml
jobs:
  run:
    uses: ckyrouac-dev/actions/.github/workflows/cgwalters-agentic-job.yml@main
    permissions:
      contents: read
      issues: write
      pull-requests: write
      actions: read
      id-token: write
    with:
      task: Implement the requested change.
      repo: OWNER/REPOSITORY
      item: "123"
      kind: implement
      apply-environment: agent-apply
```

Provide the caller-owned bounds and runner configuration files documented in
the workflow inputs. Set the repository variable `APPLY_ENVIRONMENT` (or pass
the input) to the environment protecting the safe-output apply token.

### Retry recovery

Re-run **all jobs** after a failed or delayed agent run so policy and the
trusted register job issue a fresh single-use tailnet key. Do not rerun only
the agent job: GitHub can reuse the previous attempt's key, which is spent by
the join or expires after one hour while waiting for a runner or review slot.

## Lock new items

`lock-new-items` locks newly opened issues without reading or running their
contents. A repository can call it with:

```yaml
name: lock
on:
  issues:
    types: [opened]
permissions: {}
jobs:
  lock:
    uses: ckyrouac-dev/actions/.github/workflows/lock-new-items.yml@main
    permissions:
      issues: write
```

## Checks

Run `just lint`, `just test-lint`, and `just test-action-scripts` for the
workflow, Rust and action-script checks. Node-based action tests are run by CI
with `node --test`.

Licensed under either of [Apache-2.0](LICENSE-APACHE) or
[MIT](LICENSE-MIT), at your option.
