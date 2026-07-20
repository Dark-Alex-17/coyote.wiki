Coyote supports a large number of model providers (referred to as `clients` since Coyote is a client of these providers). In 
order to use them, you must configure each one in the `clients` array in the global Coyote configuration file.

The location of the global Coyote configuration file varies between systems, so you can use the following command to 
locate your configuration file:

```shell
coyote --info | grep 'config_file' | awk '{print $2}'
```

---

# Supported Clients
Coyote supports the following model client types:

* Azure AI Foundry
* AWS Bedrock
* Anthropic Claude
* Cohere
* Google Gemini
* OpenAI
* OpenAI-Compatible (e.g. Ollama)
* GCP Vertex AI

In addition to the settings detailed below, each client may have additional settings specific to the provider. Check the
[example global configuration file](https://github.com/Dark-Alex-17/coyote/blob/main/config.example.yaml) to verify that your client has all the necessary fields
defined.

# Client Configuration
Each client in Coyote has the same configuration settings available to them, with only special authentication fields added
for specific clients as necessary. They are each placed under the `clients` array in your global configuration file:

```yaml
clients:
  - name: client1
    # ... client configuration ...
  - name: client2
    # ... client configuration ...
```

## Metadata
The client metadata uniquely identifies the client in Coyote so you can reference it across your configurations. The 
available settings are listed below:

| Setting  | Description                                                                                                |
|----------|------------------------------------------------------------------------------------------------------------|
| `name`   | The name of the client (e.g. `openai`, `gemini`, etc.)                                                     |
| `auth`   | Authentication method: `oauth` for OAuth, or omit to use `api_key` (see [Authentication](#authentication)) |
| `models` | See the [model settings](#model-settings) documentation below                                              |
| `patch`  | See the [client patch configuration](Patches#client-configuration-patches) documentation                   |
| `extra`  | See the [extra settings](#extra-settings) documentation below                                              |

Be sure to also check provider-specific configurations for any extra fields that are added for authentication purposes.

## Model Settings
The `models` array lists the available models from the model client. Each one has the following settings:

| Setting                     | Required | Model Type  | Description                                                                                                                                                                                                                                   |
|-----------------------------|----------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                      | *        | `all`       | The name of the model                                                                                                                                                                                                                         |
| `real_name`                 |          | `all`       | You can define model aliases via the `name` field. However, Coyote still needs to know the real name <br>of the model so it can query it. For example: If you have `name: gpt-alias`, then you must <br>also define `real_name: gpt-oss:latest` |
| `type`                      | *        | `all`       | The type of model. Coyote supports only 3 types of models: <ul><li>`chat`</li><li>`embedding`</li><li>`reranker`</li></ul>                                                                                                                      |
| `input_price`               |          | `all`       | The cost in USD per 1M tokens for each input sequence; Coyote will keep track of usage costs if this is defined                                                                                                                                 |
| `output_price`              |          | `all`       | The cost in USD per 1M tokens of the model output; Coyote will keep track of usage costs if this is defined                                                                                                                                     |
| `patch`                     |          | `all`       | See the [model-specific patch configuration](Patches#model-specific-patches) documentation                                                                                                                                               |
| `max_input_tokens`          |          | `all`       | The maximum number of input tokens for the model                                                                                                                                                                                              |
| `max_output_tokens`         |          | `chat`      | The maximum number of output tokens for the model                                                                                                                                                                                             |
| `require_max_tokens`        |          | `chat`      | Whether to enforce the `max_output_tokens` constraint.                                                                                                                                                                                        |
| `supports_vision`           |          | `chat`      | Indicates if the model supports multimodal queries that would require vision (i.e. image recognition)                                                                                                                                         |
| `supports_function_calling` |          | `chat`      | Indicates if the model supports function calling                                                                                                                                              |
| `reasoning_levels`          |          | `chat`      | A list of named reasoning effort levels the model accepts (e.g. `[low, medium, high]`). When non-empty, `.reasoning` and `.set reasoning_effort` become available in the REPL for this model |
| `default_reasoning_effort`  |          | `chat`      | The effort level applied by default when `reasoning_levels` is non-empty and no explicit override is set. Must be one of the values listed in `reasoning_levels`                              |
| `no_stream`                 |          | `chat`      | Enable or disable streaming API responses                                                                                                                                                     |
| `no_system_message`         |          | `chat`      | Controls whether the model supports system messages                                                                                                                                                                                           |
| `system_prompt_prefix`      |          | `chat`      | An additional prefix prompt to add to all system prompts to ensure consistent behavior across all interactions                                                                                                                                |
| `max_tokens_per_chunk`      |          | `embedding` | The maximum chunk size supported by the embedding model                                                                                                                                                                                       |
| `default_chunk_size`        |          | `embedding` | The default chunk size to use with the given model                                                                                                                                                                                            |
| `max_batch_size`            |          | `embedding` | The maximum batch size that the given embedding model supports                                                                                                                                                                                |

# Authentication

Coyote clients support two authentication methods: **API keys** and **OAuth**. Each client entry in your configuration
must use one or the other.

## API Key Authentication

Most clients authenticate using an API key. Simply set the `api_key` field directly or inject it from the
[Coyote vault](Vault):

```yaml
clients:
  - type: claude
    api_key: '{{ANTHROPIC_API_KEY}}'
```

API keys can also be provided via environment variables named `{CLIENT_NAME}_API_KEY` (e.g. `OPENAI_API_KEY`,
`GEMINI_API_KEY`). See the [environment variables documentation](Environment-Variables#client-related-variables)
for details.

## OAuth Authentication

For [providers that support OAuth](#providers-that-support-oauth), you can authenticate using your existing subscription instead of an API key. This uses
the OAuth 2.0 PKCE flow.

**Step 1: Configure the client**

Add a client entry with `auth: oauth` and no `api_key`:

```yaml
clients:
  - type: claude
    name: my-claude-oauth
    auth: oauth
```

**Step 2: Authenticate**

Run the `--authenticate` flag with the client name:

```sh
coyote --authenticate my-claude-oauth
```

Or if you have only one OAuth-configured client, you can omit the name:

```sh
coyote --authenticate
```

Alternatively, you can use the REPL command `.authenticate`.

This opens your browser for the OAuth authorization flow. Depending on the provider, Coyote will either start a
temporary localhost server to capture the callback automatically (e.g. Gemini, OpenAI) or ask you to paste the authorization
code back into the terminal (e.g. Claude). Coyote stores the tokens in `<coyote_cache_dir>/coyote/oauth` and automatically refreshes
them when they expire.

**Step 3: Use normally**

Once authenticated, the client works like any other. Coyote uses the stored OAuth tokens automatically:

```sh
coyote -m my-claude-oauth:claude-sonnet-4-20250514 "Hello!"
```

> **Note:** You can have multiple clients for the same provider. For example: you can have one with an API key and 
> another with OAuth. Use the `name` field to distinguish them.

### OpenAI OAuth Note

OpenAI OAuth requires a **ChatGPT Plus or Pro subscription**. It uses the shared Codex CLI OAuth app registered with
OpenAI, so no additional API credentials or app registration are needed.

When authenticating, Coyote starts a localhost server on port **1455** to capture the OAuth callback automatically. This port is
fixed by OpenAI's app registration and cannot be changed. Make sure port 1455 is available when you run
`--authenticate`/`.authenticate`.

When `auth: oauth` is set and no `api_base` is configured, Coyote automatically routes all requests through
`chatgpt.com/backend-api/codex/responses` (the OpenAI Responses API), which is what ChatGPT Plus/Pro subscribers have
access to. If you later add an `api_key` or a custom `api_base`, Coyote will use the standard `api.openai.com/v1`
endpoint instead.

Example configuration:

```yaml
clients:
  - type: openai
    name: openai-oauth
    auth: oauth
```

### Gemini OAuth Note
Coyote uses the following scopes for OAuth with Gemini:
* https://www.googleapis.com/auth/generative-language.peruserquota 
* https://www.googleapis.com/auth/userinfo.email
* https://www.googleapis.com/auth/generative-language.retriever (Sensitive)

Since the `generative-language.retriever` scope is a sensitive scope, Google needs to verify Coyote, which requires full
branding (logo, official website, privacy policy, terms of service, etc.). The Coyote app is open-source and is designed 
to be used as a simple CLI. As such, there's no terms of service or privacy policy associated with it, and thus Google 
cannot verify Coyote. 

So, when you kick off OAuth with Gemini, you may see a page similar to the following:
![](./images/clients/gemini-oauth-page.png)

Simply click the `Advanced` link and click `Go to Coyote (unsafe)` to continue the OAuth flow.

![](./images/clients/gemini-oauth-unverified.png)
![](./images/clients/gemini-oauth-unverified-allow.png)

### xAI OAuth Note

xAI OAuth requires a **SuperGrok** or **X Premium+** subscription. Coyote ships with the required OAuth endpoints and
client ID bundled in `models.yaml`, so you can enable OAuth by just adding `auth: oauth` to your xAI client entry. No
additional endpoints or app registration needed.

When authenticating, Coyote starts a localhost server on port **56121** to capture the OAuth callback automatically.
This port matches what xAI's OAuth app expects and cannot be changed. Make sure port 56121 is available when you run
`--authenticate`/`.authenticate`.

If the authorization succeeds but the token exchange returns 403, that indicates your account does not have a valid
SuperGrok / X Premium+ subscription. This is not a Coyote configuration error.

Example configuration:

```yaml
clients:
  - type: openai-compatible
    name: xai
    api_base: https://api.x.ai/v1
    auth: oauth
```

### OAuth for OpenAI-Compatible Providers

For any provider that speaks the OpenAI API shape, you can enable OAuth on an `openai-compatible` client. Coyote resolves
OAuth configuration in two layers:

1. **Bundled defaults** in `models.yaml` under `provider: <name>` (Coyote ships defaults for providers like xAI).
2. **Inline overrides** in your `config.yaml` under `clients[i].oauth`. You can either supply the whole block (for
   providers not shipped with Coyote) or override individual fields (e.g. to point at a corporate token endpoint).

For each optional field, the user's `config.yaml` value wins over the `models.yaml` default. If neither source provides
a required field (`client_id`, `token_url`), Coyote will bail with a clear error when you attempt to authenticate.

**Example: inline OAuth for a private gateway:**

```yaml
clients:
  - type: openai-compatible
    name: acme-gateway
    api_base: https://gateway.acme.com/v1
    auth: oauth
    oauth:
      client_id: '{{ACME_CLIENT_ID}}'
      client_secret: '{{ACME_CLIENT_SECRET}}'
      token_url: https://auth.acme.com/oauth/token
      scopes: [openai.chat]
      flow: client_credentials
```

### Providers with Bundled OAuth Defaults

Coyote ships OAuth defaults for the following providers, so you only need `auth: oauth` in your config:

* **xAI:** SuperGrok / X Premium+ subscribers

To bundle defaults for additional providers locally, edit your `models.yaml` (see [Local Models Override](#local-models-override))
and add an `oauth:` block under the provider entry.

### client_credentials Flow

For headless machine-to-machine (M2M) authentication (i.e. no browser, no user interaction), set `flow: client_credentials`
in your `oauth` block. Coyote will `POST` directly to the token endpoint with `client_id` and `client_secret` and cache
the returned access token.

RFC 6749 forbids refresh tokens for the client credentials flow, so when the token expires Coyote silently
re-runs the client credentials exchange (still no browser). This makes it suitable for CI, servers, and other
non-interactive environments.

### Device Authorization Grant (Device Flow, RFC 8628)

For CLIs and headless environments — no browser callback required. Coyote displays a short
`user_code` and a `verification_uri`. You visit the URL on any device (your phone, another
computer, or the same browser Coyote tries to open) and enter the code to approve. Coyote
polls the token endpoint until you approve or the code expires.

To enable, set `flow: device_code` in your `oauth:` block and provide a `device_authorization_url`:

    clients:
      - type: openai-compatible
        name: my-device-flow-provider
        api_base: https://api.example.com/v1
        auth: oauth
        oauth:
          client_id: '{{MY_CLIENT_ID}}'
          device_authorization_url: https://auth.example.com/oauth/device_authorization
          token_url: https://auth.example.com/oauth/token
          flow: device_code

**Optional:** some providers require PKCE with device flow (per draft-ietf-oauth-device-flow §5.4).
Set `use_pkce_in_device_flow: true` to opt in — Coyote generates a fresh `code_verifier` and
`code_challenge` (S256) on each authentication.

Token refresh works the same as the Auth Code + PKCE flow: `refresh_token` is silently
exchanged for a new `access_token` when the current one expires.

**Sandbox / headless environments:** when Coyote runs inside a sandbox (`coyote --sandbox`),
your host OAuth tokens (`~/.cache/coyote/oauth/`) are copied into the container so agents can
call OAuth-authenticated providers without re-authenticating. If you do need to authenticate
from inside a sandbox, Device Flow works out of the box — Coyote prints a QR code you can
scan with your phone camera to visit the verification URL. Auth Code + PKCE flows (like xAI's)
generally cannot complete inside a sandbox because they require an inbound callback listener;
authenticate on the host first and let the token copy carry you through.

### Known Limitation: Token Namespacing

OAuth tokens are stored on disk at `~/.cache/coyote/oauth/{client_name}_oauth_tokens.json`, keyed by the client's `name`
field only (not by provider type). Two clients with the same `name`, even if they use different provider types, will
overwrite each other's tokens.

To prevent accidental collisions, Coyote now rejects configuration files with duplicate `name` values across all
`clients[]` entries at load time. Fixing the underlying single-namespace layout is future work.

## Providers That Support OAuth
* Claude
* Gemini
* OpenAI (requires ChatGPT Plus or Pro subscription)
* xAI (requires SuperGrok or X Premium+ subscription; configured via `type: openai-compatible`)
* Any OpenAI-compatible provider via an inline `oauth:` block (see [OAuth for OpenAI-Compatible Providers](#oauth-for-openai-compatible-providers))

> Additional providers using Device Authorization Grant (RFC 8628) can be configured inline via
> `flow: device_code` in the `oauth:` block. See [Device Authorization Grant](#device-authorization-grant-device-flow-rfc-8628).

# Extra Settings
Coyote also lets you customize some extra settings for interacting with APIs:

| Setting           | Description                                           |
|-------------------|-------------------------------------------------------|
| `proxy`           | Set a proxy to use                                    |
| `connect_timeout` | Set the timeout in seconds for connections to the API |
