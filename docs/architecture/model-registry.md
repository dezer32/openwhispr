# Model registry

Part of the OpenWhispr technical reference. The map of all documents is in the root `CLAUDE.md`.

## Model Registry Architecture

The desktop model catalog lives in **`model-registry/`** at the repository root (until November 2026 it was the separate `OpenWhispr/model-registry` repository; its history came across with it). Add, retire or correct models there (its README and CONTRIBUTING explain the rules); a merge that changes the folder is signed and published by `model-registry-publish.yml`, in the protected `registry-publish` environment, to this repository's `model-registry-published` branch, which installed apps poll between releases. Publishing is separate from app releases in both directions: its source is the last commit that changed the folder, so app merges never publish. Each run also mirrors the published commit to `OpenWhispr/model-registry`'s `published` branch, which apps released before the move still read; never remove that step while those versions are in use. `src/models/modelRegistryData.json` and the reader files beside it are generated copies, not files to edit: `npm run model-registry:verify` (part of `quality-check`) fails if they differ from the folder. A model that also needs app code goes in one PR: the data with `minAppVersion`, the code, and the regenerated copy:

```bash
npm run model-registry:sync
```

Outside a release the bundled copy has `manifestVersion` 0 and no signed bundle, so any signed publication replaces it at runtime (a dev build therefore shows the live publication's fields for models that exist in both). `release.yml` runs `npm run model-registry:pin-release`, which bundles the signed publication of that commit's catalog and fails when the catalog is not published yet or the reader is missing from `model-registry/compat/clients`. The registry's own tests run inside `npm test`; `model-registry.yml` adds the online checks and a publishing dry run (`REGISTRY_DRY_RUN=1`, a throwaway key, nothing pushed) on every PR that touches the folder. The mobile app keeps its own hand-updated copies (see below).

**Lifecycle:** `legacy: true` keeps a model working but hidden unless selected or (local) downloaded; `retired: true` with an optional `replacement` means it no longer works. Retired entries are stripped from `registryData` (what every picker and route reads) and kept in its retired index; `reconcileRetiredCloudModelSelections()` moves saved selections to the replacement (or the provider default) on startup and on every catalog update, with the retired-model toast, and `resolveRetiredCloudModel()` maps them at request time. Retired local models move the same way: Whisper and sherpa-onnx selections to the replacement or the engine's recommended model (`reconcileRetiredLocalSpeechSelections`), GGUF selections to a replacement on disk or to none (`reconcileRetiredLocalLlmSelections`), and Settings → Developer removes their files (`retiredLocalModels.js`). Moves wait in localStorage (`retiredModelSwitchesQueue`) until the control panel has focus, since it is usually closed or in the tray when a catalog changes. While a catalog is pending (`isCatalogPending`, a cached catalog that can't be used yet or, with updates off, one newer than the bundle), an ID no catalog knows is left alone (`isAwaitingCatalog`): it may be one of that catalog's additions. Otherwise it is repointed to the provider's default with a notice. A verified publication no newer than the catalog in use clears pending and replaces the unusable cache. `registryDownloadTrust.js` checks downloads at runtime, since a stolen signing key skips registry CI: Hugging Face publishers must be on its list (copied from the registry's `trusted-publishers.json`), and a new or moved download must name its hash; a failing entry keeps its shipped copy or leaves. Every Parakeet archive gets the structural check (`validateModelArchive`), hashed or not. `npm run model-registry:pin-release` runs in `release.yml` and fails unless a signed publication of that commit's catalog exists, was tested with the build's reader, and the reader is listed under `model-registry/compat/clients`. Every provider names `defaultModel`; list order is display only.

**Key files:**

- `src/models/modelRegistryData.json`, `registrySchema.cjs`, `registryEnvelope.cjs`, `registrySelection.js`, `registryTrustedKeys.json`, `registryMetadata.json` (and `registryBundle.json` in a release build) - generated from `model-registry/` by `scripts/sync-model-registry.mjs`; never edit by hand
- `src/helpers/registryLoader.js` - main-process loader: applies signed publications through `acceptCatalog` (lenient), only when their `testedClientContracts` include this build's `clientContract`, never throws, keeps a backup cache, honours `OPENWHISPR_MODEL_REGISTRY_MODE=bundled` (Settings → Privacy → Model list updates)
- `src/models/registryData.js` - the per-process catalog store (`getRegistryData`, `subscribeRegistry`, `getRetiredModel`); `src/models/modelLifecycle.js` - retired/unknown helpers
- `src/helpers/installedModels.js` - remembers each downloaded local model so it keeps working without its catalog entry
- `openwhispr-mobile/src/config/providerCatalog.json` - Mobile's trimmed copy of the OpenAI and Groq entries. It, mobile's endpoint rules and its cleanup prompt (`openwhispr-mobile/src/config/prompts/defaultPrompts.json`) are copies, not shared code, so update them by hand when desktop's change (the catalog is covered in `openwhispr-mobile/CONTRIBUTING.md`)
- `src/models/ModelRegistry.ts` - TypeScript wrapper with helper methods; also derives
  `REASONING_PROVIDERS` (`buildReasoningProviders()`), consumed by the model pickers
- `src/models/providerDefaultModel.ts` - `pickProviderDefaultModel()`: the provider's `defaultModel`, else the first model
- `src/models/legacyModels.ts` - `isListedModel()`: pickers list a legacy entry only while it is selected
  (muted, marked Legacy and disabled) or, for a local model, while its file is still downloaded so
  it can be deleted. Speech-to-text pickers don't read the flag yet, so no Whisper or Parakeet
  entry may carry it (`test/helpers/legacyModels.test.js`).
- `src/config/retiredCloudModels.ts` - the built-in retirement table, for models retired before the
  registry existed. Mobile keeps its own copy (`openwhispr-mobile/src/lib/retiredModels.ts`)
- `src/helpers/modelManagerBridge.js` - Handles local model downloads
- Adding or removing a local model also means updating `lib/local-model-catalog.ts` in openwhispr-api and openwhispr-admin, or restricted workspaces can't approve it (the API's `npm run catalog:check` reports drift against desktop `main` daily)

**Local model features:**

- Each model has `hfRepo` for direct HuggingFace download URLs
- Chat formatting comes from the GGUF's embedded template (llama-server runs with `--jinja`); the registry carries no prompt templates
- Download URLs constructed as: `{baseUrl}/{hfRepo}/resolve/{revision or main}/{fileName}`; registry-added models are pinned to a commit and carry a SHA-256 the download is checked against
