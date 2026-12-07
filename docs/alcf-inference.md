# ALCF Inference Service for agentic workflows

## TL;DR

DESC users, with a NERSC account, you can point a coding agent (OpenCode, Pi, Claude Code, Codex) at open-weight models hosted by ALCF, through an OpenAI- and Anthropic-compatible API with **no usage caps**. A NERSC account is all you need: authentication uses Globus with a NERSC identity.

The shortest path, using [uv](https://docs.astral.sh/uv/) and [opencode](https://opencode.ai/) installed:

```bash
uv tool install alcf-tokens && uv tool install alcf-ai   # or: pipx install alcf-ai alcf-tokens
alcf-tokens login inference                             # log in with your NERSC identity
alcf-tokens test-token inference                        # confirm the token is accepted
alcf-ai agent configure opencode                        # or: pi | claude | codex
opencode
```

And select the `Mistral 4 Large`, `Muse Spark Open` or `Inkling 2 Small` or `Ergo` models from the **Minerva** cluster. It is the only cluster offering Chat Completions, Responses and Anthropic Messages APIs with 1M-token context models.

This can be done on your local machine, directly at NERSC or at CC-IN2P3.

Stuck? Send a direct message to **Patrick Wells** on the Discovery Alliance Slack workspace (see section 5).


## Overview of Available Models

The ALCF Inference service hosts a wide variety of open weight models. These include powerful trillion-parameter models that are capable of large, complex tasks, as well as smaller models more suited for particular types of workflows. A full list of models can be found [here](https://docs.alcf.anl.gov/services/inference-endpoints/models/). A few examples:.


| Name | Parameters | Cluster | APIs | Context (tokens) | Input | Always hot |
| --- | --- | --- | --- | --- | --- | --- |
| [Mistral 4 Large "Le Chonk"](https://mistral.ai/news/mistral-large-4/) | 1T (52B active) | Minerva, Tara | chat, responses, messages | 1,048,576 | text, image | yes |
| [Meta Muse Spark Open](https://research.meta.ai/blog/muse-spark-open) | 816B (42B active) | Minerva, Tara | chat, responses, messages | 1,048,576 | text, image | yes |
| [AWS Ergo](https://huggingface.co/Amazon-FMR/Ergo) | 1.1T (55B active) | Minerva | chat, responses, messages | 1,048,576 | text | yes |
| [Inkling 2 Small](https://thinkingmachines.ai/model-card/inkling-2-small/) | 594B (17B active) | Minerva, Tara | chat, responses, messages | 1,048,576 | text, image | yes |

All four models are always hot on Minerva. The Tara replicas of Mistral 4 Large, Muse Spark Open and Inkling 2 Small are on-demand, so expect a cold start there.


## 1. Get access

Access to the inference service is obtained through the Globus compute portal, with NERSC as identity provider.

If you have a NERSC account, you have access. The service accepts Globus logins only from DOE-lab identity providers. `nersc.gov` is one of them, but a university or CNRS identity alone is rejected.

1. **Check.** Open [inference.alcf.anl.gov](https://inference.alcf.anl.gov/), choose *NERSC* as the identity provider and log in. If the chat UI loads, skip to section 2.
2. **If you are refused,** make sure you picked *NERSC* (not your university or CNRS) as the identity provider. If it still fails, see section 5. DESC members should also check the *Getting Started* tab pinned in the DESC channel.
3. **Link identities (optional).** If your everyday Globus account uses another identity, link your NERSC identity to it at [app.globus.org](https://app.globus.org/). Then log in the same way every time. Mixing unlinked identities causes `IdentityMismatchError` (section 6).

To hear about maintenance and new models, join the [service mailing list](https://mailman.cels.anl.gov/mailman3/lists/inference-service-notify.lists.alcf.anl.gov/).

## 2. Install uv or pipx

Your coding agent will have to request a token at the beginning of every session. This can be done automatically by installing the `alcf-tokens` and `alcf-ai` command-line interfaces in a place where the agent can always access it. 

The easiest ways to do this are with `uv` or `pipx`:

[pipx installation instructions](https://pipx.pypa.io/latest/how-to/install-pipx.html)
[uv installation instructions](https://docs.astral.sh/uv/getting-started/installation/)


## 3. Install and authenticate

Install two small CLIs (Python 3.10+). `alcf-tokens` handles Globus tokens, and `alcf-ai` handles model discovery and agent setup. They work the same on a laptop and on a Perlmutter or a CC-IN2P3 node.

```bash
# pick one
uv tool install alcf-tokens && uv tool install alcf-ai # with uv
pipx install alcf-ai alcf-tokens # with pipx
pip install alcf-ai alcf-tokens        # inside an activated env, not recommended
```

Prefer `uv tool` or `pipx`. With a plain `pip` install, the CLIs will only be available in one python environment and the agent will not be able to refresh its own tokens.

Log in once, then verify:

```bash
alcf-tokens login inference         # inference scopes only; use your NERSC identity
alcf-tokens test-token inference    # should succeed
alcf-tokens get-token inference     # prints a bearer token for curl or other clients
```

| Item | Value |
| --- | --- |
| Access-token lifetime | 48 h, refreshed automatically by `get-token` |
| Forced re-login | every 30 days |
| Token cache | `~/.globus/app/7f3e61f5-…/alcf_tokens/tokens.json` |
| Reset | `alcf-tokens clear-tokens` |

On Perlmutter, `$HOME` is shared across login nodes, so a single login covers all of them. No browser opens there. Check on first use that the login prints a URL you can open on your laptop.

**Rule for agents:** have the agent fetch a fresh token through a helper command rather than storing a token string. A copied token stops working after 48 h, often in the middle of a session. This is handled by `alcf-ai agent configure`.

## 4. Configure and launch your agent

To configure your agent of choice, use  `alcf-ai agent configure <agent>`. It writes the config, and when `alcf-tokens` is on your `PATH` it wires up automatic token refresh. Installing with `uv tool` or `pipx` (section 2+3) guarantees this. If neither CLI is on `PATH`, it embeds a token that expires after 48 h. You can re-run it at any time.

> [!WARNING]
> Proprietary harnesses (Claude Code and Codex) have limited support for third-party models. Pointing them at ALCF will prevent you from using their first-party models (Claude, GPT) during uer session. Prefer OpenCode or Pi for ALCF models.

```bash
alcf-ai agent configure opencode  # also: pi | claude | codex
alcf-ai agent configure opencode --include-experimental  # add non-whitelisted models
```

This command configures `claude` or `codex` to use a single model from the ALLCF Inference service. The default is currently `mistral-4-large` on the `minerva` cluster. When you run `alcf-ai agent configure ...`, the command will print out the path to the ALCF profile configuration. You can edit this configuration to specifically select which models you would like to use.

To override the default model and cluster, use the `-m` and `-c` options. This is useful for Claude Code configuration which only specifies one model at a time. You can see a list of all available models [here](https://docs.alcf.anl.gov/services/inference-endpoints/models/)

```bash
alcf-ai agent configure claude -m ergo -c minerva
```

### Launching Open Source Agents (Pi, OpenCode, etc.)

If you use the `alcf-ai agent configure ...` command, no additional step is required if working with an open source agent (e.g. Pi or OpenCode). Simply launch your agent as you normally would. ALCF Inference models will be available via `/model` command.


### Launching Proprietary Agents (Claude, Codex)

Proprietary coding agents (e.g. Claude Code, Codex) can only use one inference endpoint in a session. When launching, we have to inform the harness we want to use the ALCF endpoint instead of its default one.

For example, to launch Claude or Codex while using the ALCF inference service:

```bash
alcf-ai agent run claude # launches claude with access to the default model/cluster shown above
codex --profile alcf # launches codex with the profile written by "alcf-ai agent configure.."
claude --settings ~/.claude/profiles/alcf.json # launches claude with the profile written by "alcf-ai agent configure.."
```

When you launch Claude or Codex this way, the only models available to you during the session will be ALCF models. Other Claude/Codex sessions will be unaffected.

We recommend exploring open source harnesses for you work with the ALCF inference services. They give a lot of flexibility that first-party harnesses do not.


**Want to configure your harnesses manually?** You can skip this if you ran `alcf-ai agent configure` above. It already writes these settings for you.
<details>
<summary>Click to expand the manual configurations</summary>



### OpenCode

OpenCode has first-class support for custom providers. Add this to `~/.config/opencode/opencode.jsonc`:

```json
{
  "provider": {
    "alcf-minerva": {
      "name": "ALCF Inference Service (Minerva)",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "https://inference-api.alcf.anl.gov/resource_server/minerva/api/v1",
        "apiKey": "{env:ALCF_AI_TOKEN}"
      },
      "models": {
        "mistral-large-4-nvfp4": { "name": "mistral-large-4-nvfp4", "timeout": false, "limit": { "context": 1048576, "output": 0 } },
        "muse-spark-bf16":       { "name": "muse-spark-bf16",       "timeout": false, "limit": { "context": 1048576, "output": 0 } },
        "ergo":                  { "name": "ergo",                  "timeout": false, "limit": { "context": 1048576, "output": 0 } },
        "inkling-2-small":       { "name": "inkling-2-small",       "timeout": false, "limit": { "context": 1048576, "output": 0 } }
      }
    }
  }
}
```

The ALCF example targets Sophia with `openai/gpt-oss-120b` at 65,536 context. This version switches to Minerva for its longer context. Launch with a fresh token:

```bash
ALCF_AI_TOKEN="$(alcf-tokens get-token inference)" opencode
```

### Pi

Pi runs a shell command to obtain the key (the `!` prefix), so tokens never go stale. Add this to `~/.pi/agent/models.json`:

```json
{
  "providers": {
    "alcf-minerva": {
      "baseUrl": "https://inference-api.alcf.anl.gov/resource_server/minerva/api/v1",
      "api": "openai-completions",
      "apiKey": "!alcf-tokens get-token inference",
      "compat": { "supportsDeveloperRole": false, "supportsReasoningEffort": false },
      "models": [
        { "id": "mistral-large-4-nvfp4" },
        { "id": "muse-spark-bf16" },
        { "id": "ergo" },
        { "id": "inkling-2-small" }
      ]
    }
  }
}
```

### Claude Code

Claude Code needs a cluster with native Anthropic Messages support, which in practice means Minerva. Put a small wrapper on your `PATH` so each session starts with a fresh token and your normal `claude` setup stays untouched:

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/claude-alcf <<'EOF'
#!/usr/bin/env bash
export ANTHROPIC_BASE_URL="https://inference-api.alcf.anl.gov/resource_server/minerva/api/v1"
export ANTHROPIC_AUTH_TOKEN="$(alcf-tokens get-token inference)"
export ANTHROPIC_DEFAULT_OPUS_MODEL="${ALCF_MODEL:-mistral-large-4-nvfp4}"
export ANTHROPIC_DEFAULT_SONNET_MODEL="${ALCF_MODEL:-mistral-large-4-nvfp4}"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="${ALCF_MODEL:-mistral-large-4-nvfp4}"
exec claude "$@"
EOF
chmod +x ~/.local/bin/claude-alcf

claude-alcf                             # mistral-large-4-nvfp4
ALCF_MODEL=muse-spark-bf16 claude-alcf  # switch model
```

This wrapper is equivalent to the `env` block in `~/.claude/settings.json` that the ALCF docs show. Those docs hard-code `ANTHROPIC_AUTH_TOKEN`, which expires after 48 h, and the settings file applies to every Claude Code session. A session that outlives 48 h still needs a restart.

### Codex

Codex takes the most setup, so use it only if you need it specifically.

- Use Codex **≤ 0.94** if you want Chat Completions, since 0.95 dropped it. Against Minerva you can stay current and use `wire_api = "responses"`.
- Codex needs a generated `model_catalog_json` describing each model. ALCF provides a jq script in the [Agents guide](https://docs.alcf.anl.gov/services/inference-endpoints/agents/#codex), and you must re-run it after every Codex upgrade.
- The ALCF example uses two provider ids: `alcf-inference-service-minerva-api` in `config.toml` and `alcf_minerva` in the profile. Make them match.

```toml
# ~/.codex/config.toml
model_provider = "alcf_minerva"
model = "mistral-large-4-nvfp4"
model_catalog_json = "~/.codex/catalogs/alcf.json"

[model_providers.alcf_minerva]
name = "ALCF Inference Service (Minerva)"
base_url = "https://inference-api.alcf.anl.gov/resource_server/minerva/api/v1"
env_key = "ALCF_AI_TOKEN"
wire_api = "responses"
```

```bash
ALCF_AI_TOKEN="$(alcf-tokens get-token inference)" codex --disable apps --strict-config -c 'web_search="disabled"'
```

The ALCF example also sets `approval_policy = "never"` and `sandbox_mode = "danger-full-access"`. Leave those out unless you run Codex in a disposable environment.

### Other harnesses

Any client that speaks the OpenAI API can use the Minerva base URL above. If a harness sends requests the service rejects, put a translating shim in front of it: [alcf-proxy](https://alcf-proxy.readthedocs.io/en/latest) or [llm-rosetta](https://samf.sh/posts/2026/06/27).

</details>


## 5. Known issues and troubleshooting

Below is a list of known issues and fixes. If you run into a problem, contact:

- **Patrick Wells** (DESC member): send a direct message on the Discovery Alliance Slack workspace.
- The `#opencosmo` Slack channel, for general questions.

| Symptom | Cause | Fix |
| --- | --- | --- |
| Login refused at the identity step | Non-DOE identity (university, CNRS) | Log in with your NERSC identity, or link it in Globus |
| `Permission denied` / 401 | Token expired, or the 30-day re-login is due | Log out at [app.globus.org/logout](https://app.globus.org/logout), then `alcf-tokens login inference` |
| `IdentityMismatchError` | Logged in with a Globus identity not linked to the earlier one | `alcf-tokens clear-tokens`, then log in again with one identity |
| Request hangs or times out | Model is queued or cold | `alcf-ai ls-jobs <cluster>`, or pick an always-hot model |
| HTTP 429 | Per-second request or tokens-per-minute limit | Wait, back off, send smaller requests ([rate limits](https://docs.alcf.anl.gov/services/inference-endpoints/api/#rate-limits)) |
| Agent fails on Sophia with Responses API | Responses streaming is disabled on Sophia (vLLM) | Use Chat Completions, or switch to Minerva |
| "Model started a function call but did not complete it" | SambaNova tool-call sanitization bug on Metis | Do not use Metis for agents |
| Codex rejects tool output | Tool calls must follow the OpenAI Harmony format | Use `gpt-oss-120b` or a Minerva model |
| Claude Code errors on Sophia or Metis | Neither serves the Anthropic Messages API | Use Minerva |

For anything else, contact the official [ALCF Support](https://docs.alcf.anl.gov/services/inference-endpoints/#contact-us).

## Acknowledgement and sources

If you publish work that used the service, include the Non-INCITE, Non-ALCC acknowledgement from the [ALCF Acknowledgement Policy](https://docs.alcf.anl.gov/policies/alcf-acknowledgement-policy/). Also cite the FIRST paper (Tanikanti et al., SC '25 Workshops, [doi:10.1145/3731599.3767346](https://doi.org/10.1145/3731599.3767346)).

### Sources

- [ALCF Inference Endpoints](https://docs.alcf.anl.gov/services/inference-endpoints/)
- [Agents](https://docs.alcf.anl.gov/services/inference-endpoints/agents/)
- [Available Models](https://docs.alcf.anl.gov/services/inference-endpoints/models/)
- [alcf-ai CLI and SDK](https://docs.alcf.anl.gov/services/inference-endpoints/alcf-ai/)
- [API Usage](https://docs.alcf.anl.gov/services/inference-endpoints/api/)
