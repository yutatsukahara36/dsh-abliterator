# dsh-abliterator

An [Abliterator.ai](https://abliterator.ai/?utm_source=dsh&utm_medium=plugin&utm_campaign=abl14_partner) provider for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (dsh).

Installing it adds an **Abliterator** provider to dsh with two abliterated models: open-weight models with the refusal direction removed from their weights. You bring your own Abliterator API key; the plugin contains no key and sends nothing anywhere except your model requests to `https://abliterator.ai/v1`.

| Model id | Name | Context window | Max output in dsh | Input |
|---|---|---|---|---|
| `kimi-k3.1-pro-abliterated` | Kimi K3.1 Pro Abliterated | 1,048,576 | 65,536 | text, image |
| `deepseek-v4.1-flash-abliterated` | DeepSeek V4.1 Flash Abliterated | 1,048,576 | 65,536 | text, image |

Both models offer the reasoning levels `off`, `low`, `medium`, `high` and `max` in the composer's Effort menu, starting at `high`.

## What the plugin does

The whole plugin is one configuration layer, [`cordis.patch.yml`](cordis.patch.yml). It inserts a row of dsh's built-in pi-ai provider plugin (`@deepseek-ai/dsh-llm-pi-ai/provider`) that registers the route `abliterator`: OpenAI Chat Completions protocol, base URL `https://abliterator.ai/v1`, and the two models above with their context windows, output caps, image input and reasoning levels.

Because it is a provider row, it adds a route without replacing the providers you configured yourself on the Models page. It has no runtime code, no dependencies and no install scripts.

## Requirements

- DeepSeek Harness 0.3.x (tested on `0.3.0-rc.2`). dsh 0.3 needs Node.js 24.22.3 or newer, or 26.13.1 or newer.
- pnpm 11 on your `PATH`: `dsh plugin` runs the pnpm it finds there.
- An Abliterator API key. Create one at [abliterator.ai/keys](https://abliterator.ai/keys?utm_source=dsh&utm_medium=plugin&utm_campaign=abl14_partner&utm_content=readme_keys).

## Install

Into the Web UI's profile:

```sh
dsh plugin --profile web add github:yutatsukahara36/dsh-abliterator
```

Nothing is built on install, so pnpm asks for no `allowBuilds` approval. To pin a release, add a commit: `github:yutatsukahara36/dsh-abliterator#<sha>`.

For headless runs, install into that profile too: `dsh plugin --profile headless add github:yutatsukahara36/dsh-abliterator`.

## Set your API key

Pick one:

1. **Settings → Models → Abliterator → Edit**, paste the key into **API key**, and **Apply**. dsh stores it in `$DSH_HOME/.credentials.yaml`; the settings file keeps only the reference.
2. Export `ABLITERATOR_API_KEY` before starting dsh.
3. Put `ABLITERATOR_API_KEY=...` in `$DSH_HOME/.env` (`~/.dsh/.env` by default).

Until a key is found, the card shows **API key missing** and the models stay out of the model picker.

The headless profile ignores keys saved in the Web UI. For `dsh --profile headless`, use the environment variable or `$DSH_HOME/.env`.

## Pick a model

Open the model picker in the composer and choose **Abliterator → Kimi K3.1 Pro Abliterated** or **DeepSeek V4.1 Flash Abliterated**. The choice becomes the default for new sessions.

To run subagents on the cheaper Flash model while the main session stays on Kimi, open **Settings → Subagent** and set **Default Subagent model** to `abliterator` / `deepseek-v4.1-flash-abliterated`.

## Change a setting

Override the row by its id in your profile's `$DSH_HOME/profiles/<profile>/cordis.patch.yml`. A patch replaces the row's whole `config`, so restate every field, for example to raise the output cap:

```yaml
- id: llm-pi-ai-abliterator
  config:
    provider: abliterator
    displayName: Abliterator
    apiKeyEnv: ABLITERATOR_API_KEY
    api: openai-completions
    baseURL: https://abliterator.ai/v1
    reasoning: high
    models:
      - id: kimi-k3.1-pro-abliterated
        name: Kimi K3.1 Pro Abliterated
        contextWindow: 1048576
        maxTokens: 131072
        input: [text, image]
        reasoningEfforts: { off: none, low: low, medium: medium, high: high, max: max }
      - id: deepseek-v4.1-flash-abliterated
        name: DeepSeek V4.1 Flash Abliterated
        contextWindow: 1048576
        maxTokens: 131072
        input: [text, image]
        reasoningEfforts: { off: none, low: low, medium: medium, high: high, max: max }
```

The output cap is 65,536 by default because Abliterator holds balance for a request's whole output cap while it runs; a smaller cap leaves more of your balance free for parallel subagents.

## Already added Abliterator by hand?

If you followed the manual setup and created a Custom model API provider with the id `abliterator`, this plugin serves that route instead, with the same id, base URL, models and key reference (`ABLITERATOR_API_KEY`), so your saved key and sessions keep working. You can delete the hand-made provider, or keep it: it serves again if you remove the plugin.

## Uninstall

```sh
dsh plugin --profile web remove dsh-abliterator
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `MISSING_CREDENTIAL` | No key found for `ABLITERATOR_API_KEY`. Set it with one of the three ways above. |
| `401 Invalid or revoked API key.` | Replace the key on the Models page. |
| `402` balance errors | Add credit on your Abliterator account, or lower the output cap. |
| `429 Too many requests in flight` | Lower **Settings → Subagent → Subagent parallelism limit**. |
| `ERR_PNPM_ADDING_TO_ROOT` on install | `dsh plugin` found pnpm 9 or 10 on your `PATH`. Install pnpm 11. |

More setup notes for dsh: [abliterator.ai/docs/deepseek-harness](https://abliterator.ai/docs/deepseek-harness?utm_source=dsh&utm_medium=plugin&utm_campaign=abl14_partner&utm_content=readme_docs).

## License

MIT
