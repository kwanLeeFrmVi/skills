> AI agents: this is one page from PostHog's docs. Full index of Markdown docs for LLMs: https://posthog.com/llms.txt

# Server-side local evaluation

Canonical URL: https://posthog.com/docs/feature-flags/local-evaluation

> **Cloud region:** This page uses US Cloud hosts. For an EU Cloud project, use `https://eu.i.posthog.com` instead of `https://us.i.posthog.com` (ingestion host), and use `https://eu.posthog.com` instead of `https://app.posthog.com` (app host for links).

## On this page

- [How local evaluation works](#how-local-evaluation-works)
- [Step 1: Get a secret API key](#step-1-get-a-secret-api-key)
- [Step 2: Initialize PostHog with your secret API key](#step-2-initialize-posthog-with-your-secret-api-key)
- [Step 3: Evaluate your feature flag](#step-3-evaluate-your-feature-flag)
- [Reloading flags](#reloading-flags)
- [Restriction on local evaluation](#restriction-on-local-evaluation)

> **Note:** Local evaluation is only available in the [Node](https://posthog.com/docs/libraries/node.md), [Ruby](https://posthog.com/docs/libraries/ruby.md), [Go](https://posthog.com/docs/libraries/go.md), [Python](https://posthog.com/docs/libraries/python.md), [C#/.NET](https://posthog.com/docs/libraries/dotnet.md), [PHP](https://posthog.com/docs/libraries/php.md), [Java](https://posthog.com/docs/libraries/java.md), [Rust](https://posthog.com/docs/libraries/rust.md), and [Elixir](https://posthog.com/docs/libraries/elixir.md) SDKs. It requires a [secret API key](#step-1-get-a-secret-api-key), which must **not** be used in the frontend or exposed to users.

> **Note:** Creating a client for each invocation in edge/Lambda environments or stateless PHP applications loses the default in-memory flag cache between requests. This adds fetches and cold-start latency. A shared module/process client retains its cache while that runtime lives. Use an [external cache provider](https://posthog.com/docs/feature-flags/local-evaluation/distributed-environments.md) to share definitions across runtimes or retain them across runtime replacement, or use regular remote flag evaluation instead.

Evaluating feature flags requires making a request to PostHog for each flag. However, you can improve performance by evaluating flags locally. Instead of making a request for each flag, PostHog will periodically request and store feature flag definitions locally, enabling you to evaluate flags without making additional requests.

It is best practice to use local evaluation flags when possible, since this enables you to resolve flags faster and with fewer API calls.

## How local evaluation works

To understand local evaluation, it helps to see how **remote evaluation** (the default) works first.

With remote evaluation, your server sends a request to PostHog's `/flags` API every time you check a flag. PostHog looks up all the data it needs — flag definitions, person properties, group properties, and cohort memberships — from its own database, evaluates the flag, and returns the result:

sequenceDiagram participant App as Your app participant SDK as PostHog SDK participant PH as PostHog App->>SDK: flag key + user ID SDK->>PH: POST /flags Note right of PH: Resolves using stored flag definitions,<br/>person properties, group properties,<br/>and cohort memberships PH-->>SDK: true / false / variant SDK-->>App: true / false / variant

Every flag check is a network round trip. PostHog already has all the data it needs, so you just pass the flag key and a user ID.

With local evaluation, the SDK periodically fetches **flag definitions** from PostHog's `/flags/definitions` endpoint in the background. When you check a flag, **you provide the properties** and the SDK evaluates locally — no round trip:

sequenceDiagram participant App as Your app participant SDK as PostHog SDK participant PH as PostHog Note over SDK,PH: Background (every 30s) SDK->>PH: GET /flags/definitions PH-->>SDK: Flag definitions Note over App,SDK: At evaluation time App->>SDK: flag key + person properties + group properties Note right of SDK: Evaluates locally using<br/>cached flag definitions +<br/>properties you provided SDK-->>App: true / false / variant

Notice that PostHog is not involved at evaluation time. The tradeoff: **you are responsible for providing every property the flag's release conditions depend on**. If you forget to pass a property, the SDK can't evaluate the flag locally and will either fall back to a remote request or return `undefined` (depending on your configuration).

Local evaluation is also more cost-effective: with remote evaluation, every flag check is a billable request, whereas local evaluation only bills for the periodic poll for flag definitions (counted as 10 flag requests when the definitions changed, and 1 when they didn't). For high-traffic services, this can significantly reduce your flag usage costs.

Each flag definition includes a `version` number that the SDK uses to detect changes. PostHog increments this version whenever you modify the flag itself. It also increments the version when any [cohort](https://posthog.com/docs/data/cohorts.md) referenced by the flag — directly or through nested cohorts — has its conditions changed. This ensures your SDK cache stays in sync even when the flag's effective definition changes through a cohort update rather than a direct flag edit.

There are 3 steps to enable local evaluation:

## Step 1: Get a secret API key

Initialize the SDK with your public project token. Server-side SDKs also need a secret API key for local evaluation and server-side remote config. This can be a project secret API key (recommended) or the legacy feature flags secure API key. Keep it secret: don't use it in frontend code or expose it to users.

We recommend using a **project secret API key** with the `feature_flag:read` scope. Project secret API keys are hashed at rest, scoped to only what they need, and you can create up to 50 per project, so you can issue and roll keys per deployment without affecting the others.

A [personal API key](https://posthog.com/docs/api/personal-api-keys.md) is a private credential tied to your account for management API access. [Source-map uploads](https://posthog.com/docs/error-tracking/upload-source-maps/node.md#manual-setup) use separate CLI authentication, not the `feature_flag:read` project secret.

> **Building a frontend, mobile, or CLI app?** Local evaluation and the secret API key are for server-side use only. To evaluate flags from client-side code, use a [client-side SDK](https://posthog.com/docs/libraries.md) or call the public [`/flags` endpoint](https://posthog.com/docs/api/flags.md) with your [project token](https://posthog.com/docs/feature-flags/installation.md#where-to-find-your-project-api-key) instead. The project token is safe to expose to users. Never include secret or personal API keys in distributed client code.

> **Note:** Existing [feature flags secure API keys](https://posthog.com/docs/feature-flags/project-wide-settings.md#feature-flags-secure-api-key) (deprecated) and personal API keys continue to work. We recommend [switching to a project secret API key](https://posthog.com/docs/feature-flags/project-wide-settings.md#migrating-to-a-project-secret-api-key). If you use [encrypted payloads](https://posthog.com/docs/feature-flags/remote-config.md#encrypted-payloads), keep a personal API key for those requests, since it's the only key that returns them decrypted.

#### How to create a project secret API key

1.  Go to [**Project secret API keys**](https://app.posthog.com/settings/environment-secret-api-keys) in your project settings. You need project admin access to create a key.

2.  Create a new key with the **Local feature flag evaluation** preset (the `feature_flag:read` scope) and give it a label.

3.  Copy the key. It's only displayed once, so store it somewhere safe, like a secrets manager.

4.  Pass it in the client's options, separately from the public project token. Use `secretKey` in `posthog-node` 5.40.0+ or `secret_key` in synchronous `posthog` 7.22.1+. Older versions use `personalApiKey` or `personal_api_key`, respectively. These legacy options remain deprecated aliases in newer versions. The Java SDK uses `personalApiKey`. The option name does not change the key's permissions.

## Step 2: Initialize PostHog with your secret API key

When you initialize PostHog with your secret API key, PostHog will use the key to automatically fetch feature flag definitions. These definitions are then used to evaluate feature flags locally.

By default, PostHog fetches these definitions every 30 seconds (or 5 minutes in the Go SDK). However, you can change this frequency by specifying a different value in the polling interval argument.

> **Note:** For billing purposes, we count a request that returns the feature flag definitions as being equivalent to `10 flags` requests.
>
> This is because one of these requests can compute feature flags for hundreds or thousands of users. It ensures local evaluation is priced fairly while remaining the most cost-effective option (by far!).
>
> Most polls don't return the definitions. The SDK sends the ETag of the definitions it already holds, and when nothing changed PostHog replies `304 Not Modified` with an empty body. We count that poll as 1 request. See [reducing local evaluation costs](https://posthog.com/docs/feature-flags/cutting-costs.md#reducing-local-evaluation-costs) for the SDK versions that send ETags.

### Node.js

```javascript
import { PostHog } from "posthog-node"

const client = new PostHog(
    "<ph_project_token>",
    {
        host: "https://us.i.posthog.com",
        // Requires posthog-node 5.40.0+. Older versions use personalApiKey instead.
        secretKey: "<ph_personal_api_key>", // or your project secret API key
        featureFlagsPollingInterval: 30000 // Optional. Measured in milliseconds. Defaults to 30000 (30 seconds)
    }
)
```

### Ruby

```ruby
posthog = PostHog::Client.new({
  api_key: "<ph_project_token>",
  host: "https://us.i.posthog.com",
  personal_api_key: 'your secret API key from step 1',
  feature_flags_polling_interval: 30 # Optional. Measured in seconds. Defaults to 30.
})
```

### Go

```go
package main

import (
    "os"
    "time"
    posthog "github.com/posthog/posthog-go/v2"
)

func main() {
    client, _ := posthog.NewWithConfig(
        os.Getenv("POSTHOG_API_KEY"),
        posthog.Config{
            Endpoint:       "https://us.i.posthog.com",
            SecretKey: "your secret API key", // Optional, but much more performant. If this token is not supplied, then fetching feature flag values will be slower.
            DefaultFeatureFlagsPollingInterval: time.Minute * 5, // time.Duration // Optional. Defaults to 5 minutes.
            // NextFeatureFlagsPollingTick: func() time.Duration {} // Optional. Use this to sync polling intervals between instances. For an example see: https://github.com/PostHog/posthog-go/pull/36#issuecomment-1991734125
        },
    )
    defer client.Close()
    // run commands
}
```

### PHP

```php
PostHog::init(
    '<ph_project_token>',
    ['host' => 'https://us.i.posthog.com'],
    personalAPIKey: 'your secret API key from step 1'
);
// NOTE: PHP currently doesn't support a poller, so you'll need to reload flags as and when needed, or re-initialize the posthog client
```

### Python

```python
from posthog import Posthog

posthog = Posthog("<ph_project_token>",
    host="https://us.i.posthog.com",
    poll_interval=30, # Optional. Measured in seconds. Defaults to 30.
    # Requires posthog 7.22.1+. Older versions use personal_api_key instead.
    secret_key="<ph_personal_api_key>" # or your project secret API key
)
```

### C#

```csharp
// Note: We don't recommend passing these in directly.
// Instead, rely on the config system and set the personal
// api key in a secrets manager.
var client = new PostHogClient(
    new PostHogOptions {
        ProjectToken = "<ph_project_token>",
        PersonalApiKey = "your secret API key from step 1"
    });
```

### Java

```java
import com.posthog.server.PostHog;
import com.posthog.server.PostHogConfig;
import com.posthog.server.PostHogInterface;

PostHogConfig config = PostHogConfig.builder("<ph_project_token>")
    .host("https://us.i.posthog.com")
    .personalApiKey("your secret API key from step 1")
    .pollIntervalSeconds(30)  // Optional. Measured in seconds. Defaults to 30.
    .build();

PostHogInterface posthog = PostHog.with(config);
```

### Rust

```rust
use posthog::ClientOptionsBuilder;

let options = ClientOptionsBuilder::default()
    .api_key("<ph_project_token>".to_string())
    .secret_key("your secret API key from step 1")
    .enable_local_evaluation(true)
    .poll_interval_seconds(30) // Optional. Measured in seconds. Defaults to 30.
    .build()
    .unwrap();

let client = posthog::client(options).await;
```

### config/runtime.exs

```elixir
config :posthog,
  api_host: "https://us.i.posthog.com",
  api_key: "<ph_project_token>",
  secret_key: System.fetch_env!("POSTHOG_FEATURE_FLAGS_SECURE_API_KEY"),
  feature_flags_poll_interval_ms: 30_000
```

## Step 3: Evaluate your feature flag

To evaluate the feature flag, call the flag evaluation method for your SDK. In server-side APIs, evaluate flags once and read values from the returned snapshot. The only difference is that you must provide any `person properties`, `groups`, or `group properties` used to evaluate the [release conditions](https://posthog.com/docs/feature-flags/creating-feature-flags.md#release-conditions) of the flag.

Then, by default, PostHog attempts to evaluate the flag locally using definitions it loads on initialization and at the `poll interval`. If this fails, PostHog then makes a server request to fetch the flag value.

You can disable this behavior by setting `onlyEvaluateLocally` to `true`. In this case, PostHog will **only** attempt to evaluate the flag locally, and return `undefined` / `None` / `nil` if it was unable to.

### Cold start and fallback defaults

When the SDK first starts, it needs up to one polling interval (30 seconds by default) to fetch flag definitions. During this window, local evaluation returns `undefined` / `None` because no definitions are loaded yet. Use per-flag defaults to control what users see during this period:

```javascript
// Without a default, undefined is falsy — users see nothing
const variant = posthog.getFeatureFlag("checkout-redesign") || false;

// With a per-flag default, you control the experience
const variant = posthog.getFeatureFlag("checkout-redesign") ?? "control";
```

If you deploy frequently or have many short-lived workers, consider using a [shared flag definition cache](https://posthog.com/docs/feature-flags/local-evaluation/distributed-environments.md) so definitions survive restarts and the cold start window is eliminated.

### Node.js

```javascript
const flags = await client.evaluateFlags("distinct_id_of_the_user", {
  // Include any person properties, groups, or group properties required to evaluate the flag
  personProperties: { property_name: "value" },
  groups: {
    your_group_type: "your_group_id",
    another_group_type: "another_group_id",
  },
  groupProperties: {
    your_group_type: { group_property_name: "value" },
    another_group_type: { group_property_name: "another value" },
  },
  onlyEvaluateLocally: false, // Optional. Defaults to false. Set to true if you don't want PostHog to make a server request if it can't evaluate locally.
});

const flagValue = flags.getFlag("flag-key");
```

### Ruby

```ruby
flags = posthog.evaluate_flags(
    'distinct_id_of_the_user',
    # Include any person properties, groups, or group properties required to evaluate the flag
    person_properties: { property_name: 'value' },
    groups: {
        your_group_type: 'your_group_id',
        another_group_type: 'another_group_id',
    },
    group_properties: {
        your_group_type: { group_property_name: 'value' },
        another_group_type: { group_property_name: 'another value' },
    },
    only_evaluate_locally: false, # Optional. Defaults to false. Set to true if you don't want PostHog to make a server request if it can't evaluate locally.
)

flag_value = flags.get_flag('flag-key')
```

### Go

```go
flags, err := client.EvaluateFlags(posthog.EvaluateFlagsPayload{
    DistinctId: "distinct_id_of_the_user",
    // Include any person properties, groups, or group properties required to evaluate the flag
    Groups: posthog.NewGroups().
        Set("your_group_type", "your_group_id").
        Set("another_group_type", "another_group_id"),
    PersonProperties: posthog.NewProperties().
        Set("property_name", "value"),
    GroupProperties: map[string]posthog.Properties{
        "your_group_type": posthog.NewProperties().
            Set("group_property_name", "value"),
        "another_group_type": posthog.NewProperties().
            Set("group_property_name", "another value"),
    },
    OnlyEvaluateLocally: false, // Optional. Defaults to false. Set to true if you don't want PostHog to make a server request if it can't evaluate locally.
})
if err != nil {
    // Handle error
}

flagValue := flags.GetFlag("flag-key")
```

### Python

```python
flags = posthog.evaluate_flags(
    "distinct_id_of_the_user",
    # Include any person properties, groups, or group properties required to evaluate the flag
    person_properties={"property_name": "value"},
    groups={
        "your_group_type": "your_group_id",
        "another_group_type": "another_group_id",
    },
    group_properties={
        "your_group_type": {"group_property_name": "value"},
        "another_group_type": {"group_property_name": "another value"},
    },
    only_evaluate_locally=False,  # Optional. Defaults to False. Set to True if you don't want PostHog to make a server request if it can't evaluate locally.
)

flag_value = flags.get_flag("flag-key")
```

### PHP

```php
$flags = PostHog::evaluateFlags(
    distinctId: 'distinct_id_of_the_user',
    // Include any person properties, groups, or group properties required to evaluate the flag
    groups: [
        'your_group_type' => 'your_group_id',
        'another_group_type' => 'another_group_id',
    ],
    personProperties: ['property_name' => 'value'],
    groupProperties: [
        'your_group_type' => ['group_property_name' => 'value'],
        'another_group_type' => ['group_property_name' => 'another value'],
    ],
    onlyEvaluateLocally: false, // Optional. Defaults to false. Set to true if you don't want PostHog to make a server request if it can't evaluate locally.
);

$flagValue = $flags->getFlag('flag-key');
```

### C#

```csharp
var flags = await posthog.EvaluateFlagsAsync(
    "distinct_id_of_the_user",
    options: new AllFeatureFlagsOptions
    {
        PersonProperties = new()
        {
            ["property_name"] = "value",
        },
        Groups = new()
        {
            new Group("your_group_type", "your_group_id")
            {
                ["group_property_name"] = "value",
            },
            new Group("another_group_type", "another_group_id")
            {
                ["group_property_name"] = "another value",
            },
        },
        OnlyEvaluateLocally = false, // Optional. Defaults to false. Set to true if you don't want PostHog to make a server request if it can't evaluate locally.
    }
);

var flagValue = flags.GetFlag("flag-key");
```

### Java

```java
PostHogFeatureFlagEvaluations flags = posthog.evaluateFlags(
    "distinct_id_of_the_user",
    PostHogEvaluateFlagsOptions.builder()
        .personProperty("property_name", "value")
        .group("your_group_type", "your_group_id")
        .group("another_group_type", "another_group_id")
        .groupProperty("your_group_type", "group_property_name", "value")
        .groupProperty("another_group_type", "group_property_name", "another value")
        .onlyEvaluateLocally(false) // Optional. Defaults to false. Set to true if you don't want PostHog to make a server request if it can't evaluate locally.
        .build()
);

Object flagValue = flags.getFlag("flag-key");
```

### Rust

```rust
use std::collections::HashMap;
use posthog::EvaluateFlagsOptions;
use serde_json::json;

// Include any person properties, groups, or group properties required to evaluate the flag
let mut groups = HashMap::new();
groups.insert("your_group_type".to_string(), "your_group_id".to_string());
groups.insert("another_group_type".to_string(), "another_group_id".to_string());

let mut person_props = HashMap::new();
person_props.insert("property_name".to_string(), json!("value"));

let mut group_props = HashMap::new();
let mut your_group_props = HashMap::new();
your_group_props.insert("group_property_name".to_string(), json!("value"));
group_props.insert("your_group_type".to_string(), your_group_props);

let mut another_group_props = HashMap::new();
another_group_props.insert("group_property_name".to_string(), json!("another value"));
group_props.insert("another_group_type".to_string(), another_group_props);

let mut options = EvaluateFlagsOptions::default();
options.groups = Some(groups);
options.person_properties = Some(person_props);
options.group_properties = Some(group_props);
options.only_evaluate_locally = false; // Optional. Defaults to false. Set to true if you don't want PostHog to make a server request if it can't evaluate locally.

let flags = client
    .evaluate_flags("distinct_id_of_the_user", options)
    .await
    .unwrap();

let flag = flags.get_flag("flag-key");
```

### Elixir

```elixir
{:ok, flags} =
  PostHog.FeatureFlags.evaluate_flags(%{
    distinct_id: "distinct_id_of_the_user",
    # Include any person properties, groups, or group properties required to evaluate the flag
    person_properties: %{property_name: "value"},
    groups: %{
      your_group_type: "your_group_id",
      another_group_type: "another_group_id"
    },
    group_properties: %{
      your_group_type: %{group_property_name: "value"},
      another_group_type: %{group_property_name: "another value"}
    },
    # Optional. Defaults to false. Set to true to prevent remote fallback.
    only_evaluate_locally: false
  })

flag_value = PostHog.FeatureFlags.Evaluations.get_flag(flags, "flag-key")
```

## Reloading flags

As mentioned in [step 2](#step-2-initialize-posthog-with-your-secret-api-key), PostHog periodically fetches feature flag definitions. However, you can also force a reload by calling `reloadFeatureFlags()`:

### Node.js

```javascript
await client.reloadFeatureFlags();
```

### Ruby

```ruby
posthog.reload_feature_flags()
```

### Go

```go
client.ReloadFeatureFlags()
```

### Python

```python
posthog.load_feature_flags()
```

### PHP

```php
PostHog::getClient()->loadFlags()
```

### Java

```java
posthog.reloadFeatureFlags()
```

### Rust

```rust
// The Rust SDK automatically reloads flags in the background
// at the interval specified by poll_interval_seconds (default: 30).
// Manual reload is not currently supported.
```

### Elixir

```elixir
# The Elixir SDK automatically reloads flags in the background at the interval
# specified by feature_flags_poll_interval_ms (default: 30_000).
# Manual reload is not currently supported.
```

## Restriction on local evaluation

### General restrictions

Local evaluation is not possible for flags that:

1.  Have experience continuity enabled, which is set when you check ['persist flag across authentication steps'](https://posthog.com/docs/feature-flags/creating-feature-flags.md#persisting-feature-flags-across-authentication-steps-optional) on your feature flag.
2.  Are linked to an [early access feature](https://posthog.com/docs/feature-flags/early-access-feature-management.md)
3.  Depend on [static cohorts](https://posthog.com/docs/data/cohorts.md#static-cohorts)
4.  Use the `is_not_set` property operator, since local evaluation can only check properties you provide — it can't determine whether a property is absent on a person.
5.  Have ["Stop evaluation at first matching condition set"](https://posthog.com/docs/feature-flags/creating-feature-flags.md#stop-evaluation-at-first-matching-condition-set) (early exit) enabled. This restriction does not apply to v2.15.0 and above of our [Elixir](https://posthog.com/docs/libraries/elixir.md) SDK, which honors early exit during local evaluation. Other SDKs currently evaluate all condition groups locally, even when this setting is enabled. This is a temporary limitation while support is rolled out across SDKs. For those SDKs, the setting only takes effect when flags are evaluated through the `/flags` endpoint.

### Dynamic cohort restrictions

> **Note:** This restriction **does not apply** to our [Go](https://posthog.com/docs/libraries/go.md) SDK, [Rust](https://posthog.com/docs/libraries/rust.md) SDK, v2.6.0 and above of our [Node](https://posthog.com/docs/libraries/node.md) SDK, and to v2.4.0 and above of our [Python](https://posthog.com/docs/libraries/python.md) SDK.

To enable local evaluation of feature flags that depend on [dynamic cohorts](https://posthog.com/docs/data/cohorts.md#dynamic-cohorts), we translate the cohort definition into person properties.

However, there are a few constraints, and cohorts cannot be evaluated locally if:

1.  There is a variant override on the condition with the cohort.
2.  They have non-person properties.
3.  There's more than one cohort in the feature flag definition.
4.  The cohort in the feature flag is in the same group as another condition.
5.  The cohort has nested AND-OR filters. In affected SDKs, only simple cohorts that have a top level OR group, and inner level ANDs can be evaluated locally. This restriction does not apply to v2.15.0 and above of our [Elixir](https://posthog.com/docs/libraries/elixir.md) SDK, which supports nested AND/OR groups and negation during local evaluation.
