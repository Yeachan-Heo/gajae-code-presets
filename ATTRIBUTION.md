# Attribution

Each registry revision is a deterministic, safety-filtered projection of model metadata and built-in model profiles from [Yeachan-Heo/gajae-code](https://github.com/Yeachan-Heo/gajae-code).

Revision `00000010`:

- Source revision: `77d36236b9c538b24789f4979a3dfcb6d164e693` (gajae-code `work/8720-claude-5-6-catalog`, issue #8720)
- Source timestamp: `2026-12-21T22:45:08.000Z`
- Adds Claude Opus 5.6 and Sonnet 5.6 catalog entries for Anthropic and the Amazon Bedrock global inference profile, and moves built-in profile roles from Opus 5.5 and Sonnet 5.5 to Opus 5.6 and Sonnet 5.6 at the same effort. Contains 4,812 presets (+4) and the same 63 profiles; no presets are removed or changed, and explicit Opus 5.5, Sonnet 5.5, and Opus 4.6 pins remain selectable.

Revision `00000009`:

- Source revision: `f46d838eabbe225ae6f747fbd21c48ae39927253` (gajae-code `feat/gpt-6-3-astra`)
- Source timestamp: `2026-12-12T02:18:26.000Z`
- Adds seven GPT-6.3 Astra catalog entries and moves ten Astra profile role bindings from GPT-6.2 Astra to GPT-6.3 Astra at the same effort. Transfers Codex priority from GPT-6.2 Astra to GPT-6.3 Astra. Imports the already-landed upstream Qwen4 Max image-input and Kimi K3.1 Pro explicit reasoning-level corrections. Contains 4,808 presets and the same 63 profiles; no presets are removed and retired `google-gemini-cli` entries remain absent. GPT-6.2 Sol and all non-Astra profile bindings are unchanged.

Revision `00000007`:

- Source revision: `28e51662fd4ace56abd532d6ae0bd504c65c452d` (gajae-code `chore/refresh-model-profiles`, PR #8210)
- Source timestamp: `2026-12-03T02:54:51.000Z`
- Adds 10 new provider models from latest catalog refresh: minimax-m3.1-flash, kimi-k3.1-pro, longcat-2.5, hy4, hy4-flash, qwen4-max, step-5, gemini-4-argon (opencode-go); deepseek-v4.1-flash-1017, qwen4-max (alibaba-token-plan). Updates model profiles to use latest strongest models per role for opencodego, alibaba-token-plan-*, and Fable variants. Profile count stays at 63.

Revision `00000006`:

- Source revision: `b017b524fdbb20184a68397943724f08b2126627` (gajae-code `dev`, merge of #7862)
- Source timestamp: `2026-11-18T03:37:40.000Z`
- Adds the GPT-6.2 Astra and GPT-6.2 Sol catalog entries and imports the intervening upstream catalog changes. Built-in profile roles on `gpt-6-astra` move to `gpt-6.2-astra` and roles on `gpt-6.1-sol` move to `gpt-6.2-sol`, each at the same effort. Profile count stays at 63.

Revision `00000005`:

- Source revision: `7f1b3c7ec416382371577c21cfc09e75be5725d9` (gajae-code #6163, `feat/codex-pro-sol61`, on top of `dev` 467f6c1)
- Source timestamp: `2026-09-30T13:15:41.000Z`
- Adds the Claude Sonnet 5.5 and GPT-6.1-Sol catalog entries. Built-in Codex profile roles on `gpt-6-sol` or `gpt-5.6-terra` move to `gpt-6.1-sol` at the same effort, `codex-eco` becomes GPT-6 Luna in every role, and Sonnet 5 roles move to Sonnet 5.5. Profile count stays at 63: the upstream `codex-sol61` profile is removed because `codex-pro` now carries GPT-6.1 Sol.

Revision `00000004`:

- Source revision: `69e39df425b182694000bfcc81162c2bffb071c6` (gajae-code #5995, after #5993)
- Source timestamp: `2026-09-26T12:26:53.000Z`
- Updates Opus profiles to 5.5 and imports the intervening GPT-6 model/profile changes.

Revision `00000003`:

- Source revision: `bf6a86b3107a2a2a21dfed38edb617bedd280c27`
- Source timestamp: `2026-09-05T06:27:11.000Z`
- Adds the GPT-6 Astra Codex catalog entry and five ASTRA tier/Fable combination profiles while preserving the previous 58 profiles.

Revision `00000002`:

- Source revision: `67fb0355a6c7d124a2dbbfd701228069b991858b`
- Source timestamp: `2026-09-02T00:38:18.000Z`

Revision `00000001`:

- Source revision: `65d0d2fdae36a4512959a6a8c143339b8ec98c58`
- Source timestamp: `2026-08-24T09:41:42.000Z`
- Source files:
  - `packages/ai/src/models.json`
  - `packages/coding-agent/src/config/model-profiles.ts`
- Imported by: `scripts/import-upstream.mjs@1`

The upstream project is licensed under the MIT License. The imported projection omits transport configuration, headers, credentials, arbitrary request bodies, and other fields outside this registry's strict safe-data schemas.

The generated revision manifest and snapshot repeat this provenance in machine-readable form.

Revision `00000008`:

- Source revision: `621f00fa2217e68d7b6a9de6cbcb5c482c721207` (gajae-code `chore/refresh-model-profiles`, PR #8210, merged with `dev` at `6b54d900c`)
- Source timestamp: `2026-12-06T07:46:16.000Z`
- Removes the 38 `google-gemini-cli` presets. That API was removed from gajae-code in #8197, and GJC 0.22.4 rejects the whole revision 7 snapshot when it sees them ("The model profile registry is unavailable", #8262). Every other preset and all 63 profiles are byte-identical to revision 7.
