---
name: remote-config
description: "Connect typed remote configuration, refresh, shared policy binders, and Kit Lab controls."
---

# Remote config

## Owner rule: the local file and Firebase are always in sync

An app's `config/remote_config.json` and its live Firebase Remote Config
template must always hold the same keys, values, types, descriptions, groups
and conditions. **When the owner asks for any Remote Config change** (a value,
a new or removed key, turning a feature or ad on or off), that request is the
direction to publish: edit the local file **and** upload it in the same task,
without asking again. Never change only one side.

1. **Read the live template first:**
   `firebase remoteconfig:get --project <id> -o live.json` (into the scratchpad).
2. **Compare before editing.** Diff every key: value, `valueType`,
   description, group, `conditionalValues`, and the template's `conditions`.
   If they already differ, report each difference. Keep live conditions and
   anything changed in the console (pull those into the local file), push
   local-only keys up, and resolve value conflicts with the owner before
   publishing if the intended side is not clear.
3. **Edit the local file** (`config/remote_config.json`). For a new key, also
   add the typed key to the app's schema in code: the app refuses to start
   when a schema key is missing from the bundled file.
4. **Build the upload from the live template plus the change**, so console
   conditions and unrelated keys are never lost. Point a scratch
   `firebase.json` at it (`{"remoteconfig": {"template": "merged.json"}}`) and
   run `firebase deploy --only remoteconfig --project <id>` from that folder.
5. **Read it back and diff again.** Fetch the live template and confirm zero
   differences with the local file. Report the new version number
   (`firebase remoteconfig:versions:list --limit 1`). Earlier versions stay
   available for rollback.

A change reaches users only on builds whose code reads the key; say so when a
key is new. Keys the code reads once at start-up apply from the next launch.

Use `RemoteConfigCoordinator` with the selected provider. Firebase is optional;
the kit also has a SharedPreferences adapter for local configuration.

1. Build one schema. `PortfolioRemoteConfigSchema.build()` supplies the shared
   keys; a smaller `RemoteConfigSchema` can include only the groups the app needs.
   Add app keys explicitly. Analytics-name overrides are opt-in.
2. Initialize defaults and cached values before consumers read them. Bound this
   wait in startup. Initialization does not perform a fresh fetch.
3. Connect the relevant shared policy binders and dispose them with the runtime.
4. Call `refresh()` after startup without holding the first frame. Handle/report
   its outcome. A successful initialization does not prove refresh was called.
5. Pass the same schema and coordinator to Kit Lab. Inspect value origins and
   fetch health; all-default values alone do not prove a fault.

The [Firebase template](remote_config_template.json) uses shared schema keys
at the [checked revision](../../references/kit-compatibility.md), with global
replay masking disabled for new integrations. Align bundled schema defaults with
that template using the explicit `replayDefaults` below. It includes keys for
optional capabilities; remove unused groups when making an app-specific template.
A key cannot install a missing SDK or turn an unsupported operation into a
supported one.

Preserve existing production key spellings, including
`time_before_first_rewared_ad`. For an existing app, compare its remote values
and conditions before adopting the template. Do not replace live policy with
new defaults. Publish only as part of a Remote Config change the owner asked
for, and then always (see the owner rule above).

Every app must have a populated, Firebase-format `config/remote_config.json`
([required project files](../../../../AGENTS.md#required-project-files)),
initially copied from this agents template. Keep app-specific defaults and keys in that copy;
do not change the agents template to tune one app. Use the app copy for bundled
defaults and as the source for a future Firebase upload or merge. Preserve typed
schema validation and cached/remote precedence. When updating the shared template,
review the changes into each app copy instead of overwriting its custom values.
Before publishing, compare against the current Firebase template and preserve
remote conditions and unrelated keys. An owner-requested change is published in
the same task, so the two never drift (owner rule above).

The "Analytics providers" group holds per-provider kill switches
(`analytics_mixpanel_enabled`, `analytics_posthog_enabled`, default `true`).
They take effect only when the app wraps those sinks and binds them; see
[analytics](../analytics/SKILL.md#turn-one-paid-provider-off-remotely).

For new replay integrations, keep 0% rollout and default global text/image
masking to off. The current kit code still defaults masking to on, so pass
`replayDefaults: const SessionReplayPolicy(maskAllText: false, maskAllImages: false)`
to `PortfolioRemoteConfigSchema.build()` and set `session_replay_mask_text` and
`session_replay_mask_images` to `false` in the app template. Remote Config controls
both masks; `session_replay_enabled` and `session_replay_percent` independently
control recording. Preserve an existing app's deliberate choices unless changing
them is requested. See [replay](../session-replay/SKILL.md) for targeted sensitive
content protection, cached/remote precedence and restart requirements.

Check that refresh is called and results reach consumers, including failed fetch
and invalid values. This wiring can be checked in code and tested when tests are
requested; grep alone is not proof of runtime behavior.

## Wire defaults, refresh, and consumers separately

The [integration source](../../references/examples/integrations/shared_features.dart)
contains `makeRemoteConfig` and `makeSharedSchema` with the actual constructor
names and imports. Keep this construction in the runtime factory. Register the
coordinator with GetIt for readers; do not create another Firebase adapter in a
settings screen.

For each remote key, record its type, default, valid range, consumer, and when
changes take effect. For example, an ad switch changes a policy read by placement
code; a replay mask can require SDK restart. The presence of a key in Firebase
is not proof that the app observes it.

| Stage | What the app must do |
|---|---|
| Construct | Give the provider and coordinator the same schema. |
| Initialize | Make defaults/cached values available before dependent policies read them. |
| Bind | Attach the relevant policy binder to the actual live consumer. |
| Refresh | Fetch after the initial screen and handle the result. |
| Inspect | Show origins and refresh health using the same coordinator in Lab. |
| Dispose | Remove binders before replacing the runtime and its providers. |

### Publish the app template

Follow the owner rule at the top for every requested change. Lunaris
points `backend/firebase.json` at it:

```json
"remoteconfig": { "template": "../lunaris_network_app/config/remote_config.json" }
```

then `firebase deploy --only remoteconfig --project <id>` from `backend/`. Before
the first publish, read the live template with `firebase remoteconfig:get` and
keep its conditions and unrelated keys. After publishing, read it back to confirm
the values. Remote values reach the app on its next fetch; settings read once at
start-up (replay, ad SDK mode) apply from the launch after that.

### Add an app-specific key

Choose a namespaced, stable name and define a typed key using the schema API.
Set a safe offline default and any supported validation. Include the key in the
app's schema and template, then implement the consumer. State whether a change
applies immediately, next navigation, or next launch. Handle missing and invalid
remote values through the defined default/validation behavior instead of casts
scattered through widgets.

For an existing app, compare its published conditions as well as default values.
Copying a template over a production configuration can erase regional or version
conditions. A schema or template change made while editing skills or source,
without an owner request to change Remote Config, is prepared for review, not
published; once the owner asks for the change, sync both sides as above.

On fetch failure, retain usable defaults/cached policy and expose the failure.
Do not block app navigation waiting indefinitely for fresh remote values.

## Package references

Read the public API and setup for the packages used by this task:

- [genrevibes_remote_config](../../../../../packages/genrevibes_starter_kit/modules/remote_config/genrevibes_remote_config/README.md); [public exports](../../../../../packages/genrevibes_starter_kit/modules/remote_config/genrevibes_remote_config/lib/genrevibes_remote_config.dart).
- [genrevibes_remote_config_firebase](../../../../../packages/genrevibes_starter_kit/modules/remote_config/genrevibes_remote_config_firebase/README.md); [public exports](../../../../../packages/genrevibes_starter_kit/modules/remote_config/genrevibes_remote_config_firebase/lib/genrevibes_remote_config_firebase.dart).
- [genrevibes_remote_config_shared_preferences](../../../../../packages/genrevibes_starter_kit/modules/remote_config/genrevibes_remote_config_shared_preferences/README.md); [public exports](../../../../../packages/genrevibes_starter_kit/modules/remote_config/genrevibes_remote_config_shared_preferences/lib/genrevibes_remote_config_shared_preferences.dart).
- [genrevibes_remote_policy](../../../../../packages/genrevibes_starter_kit/modules/remote_config/genrevibes_remote_policy/README.md); [public exports](../../../../../packages/genrevibes_starter_kit/modules/remote_config/genrevibes_remote_policy/lib/genrevibes_remote_policy.dart).
