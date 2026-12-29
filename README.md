# Munito AI for Hermes Agent

This plugin makes [Munito AI](https://munito.ai) a model provider of [Hermes Agent](https://github.com/NousResearch/hermes-agent).
Munito AI serves open models for Europe, private by default, on an OpenAI-compatible API.

## Install

```bash
hermes plugins install munitoai/hermes-provider
```

Create an API key at [console.munito.ai/keys](https://console.munito.ai/keys), and put it in `~/.hermes/.env`:

```bash
MUNITO_API_KEY=munitoai_...
```

Then run `hermes model` and pick **Munito AI**, or run `hermes --provider munito`.

## Providers

| Provider | Host | Use it when |
|---|---|---|
| `munito` (Munito AI) | `https://api.munito.ai/inference/v1` | Any region can process the request. |
| `munito-eu` (Munito AI (EU)) | `https://api.eu.munito.ai/inference/v1` | Each request must stay in the EU. |

Both use the same key.

## Models

| Model | Context | Input |
|---|---|---|
| `deepseek-ai/deepseek-v4.1-flash-1214` | 1,048,576 | Text, images |
| `munito/deepseek-v4.1-flash-1017-abliterated` | 1,048,576 | Text, images |
| `deepseek-ai/deepseek-v4.1-flash-1017` | 1,048,576 | Text, images |

DeepSeek-V4.1-Flash-1214 is the recommended model. Hermes also uses it for side tasks, such as titles and summaries.
DeepSeek-V4.1-Flash-1017 is deprecated: on 2027-01-05 its ID becomes an alias of DeepSeek-V4.1-Flash-1214. Use DeepSeek-V4.1-Flash-1214 instead.
The plugin does not add a model that is already deprecated. See [Deprecations](https://docs.munito.ai/deprecations).

The prices are at [docs.munito.ai/models](https://docs.munito.ai/models).
A model with gated access shows in Hermes only for an organization that has access to it.
A check in CI compares `models.json` with the Munito AI API each day.

## Reasoning

The plugin sends the effort of Hermes as `reasoning_effort`. Munito AI moves each level to the nearest level that the model has.
When you turn reasoning off, the plugin sends `none`, and the model stops its reasoning.
See [Reasoning models](https://docs.munito.ai/reasoning).

## What the plugin does

The plugin registers two model providers at import, and nothing else.
Hermes sends the chat requests and the model list request to the host of the provider, with `MUNITO_API_KEY`, through its own client.
Hermes also sends a `prompt_cache_key`, which keeps a conversation on its prompt cache.
Hermes shows the cost of each response at the posted prices of `models.json`. A price rule of your organization can lower the price that you pay.

## What it reaches

- **Network:** only the host of the provider that you choose, `api.munito.ai` or `api.eu.munito.ai`. Hermes sends each request through its own client.
- **Credentials:** only `MUNITO_API_KEY`, which Hermes reads from the active profile. The plugin reads no file and stores nothing.
- **No telemetry**, no shell commands, no background process, and no self-update.

## License

MIT
