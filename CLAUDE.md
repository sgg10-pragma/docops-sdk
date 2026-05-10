# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Identity

- Repository directory is `docops-sdk`, but the **distributed package is `wikiops-sdk`** and the **importable module is `wikiops_sdk`**. Do not rename one to match the other; the divergence is intentional.
- This is a **pure SDK / contract library**. It deliberately ships no host, no CLI, no orchestrator, and no concrete plugin or provider implementations. If a task seems to require any of those, push back — they belong in downstream repos.

## Common Commands

Dependencies and tooling are managed by Poetry (`poetry-core >= 2.2`). Python `>= 3.10` is required.

```bash
# Install runtime + test deps
poetry install --with tests

# Full test suite (strict markers, strict config, branch coverage, fail-under 90)
poetry run pytest

# Single test file or test
poetry run pytest tests/domain/test_models.py
poetry run pytest tests/compat/test_compat.py::TestEnsurePluginApiCompatible -k "strict"

# Coverage is enforced via pyproject (`--cov-fail-under=90`). Do not lower it casually.

# Packaging checks (mirrors CI build-check job)
poetry check
poetry build
python -m twine check dist/*

# Smoke-test the built wheel against the public API surface
python scripts/smoke_test_sdk.py --expected-distribution-version "$(poetry version -s)"
```

There is **no linter and no formatter wired into the project** — do not invent `ruff`/`black`/`mypy` invocations. Match the existing style by reading neighbors.

CI (`.github/workflows/ci.yml`) runs the test suite on Python 3.10/3.11/3.12 plus the build/smoke-test pipeline. The release pipeline (`release.yml`) publishes to TestPyPI then PyPI on `v*` tags using trusted publishing; `scripts/check_release_version.py` enforces that the tag matches `pyproject.toml`'s version.

## Architecture (Big Picture)

The SDK is the **stable contract layer** in this dependency graph:

```
plugin -> sdk <- host
provider -> sdk <- host
```

Plugins **plan** (emit `ChangeSet`s). Providers **persist** (apply `ChangeSet`s and return `ApplyResult`s). The host orchestrates. The SDK only defines the boundary objects and version rules that make that separation work.

Three top-level subpackages, each with a focused responsibility:

### `wikiops_sdk.compat` — versioning & compatibility

- `SDK_VERSION`, `PLUGIN_API_VERSION`, `PROVIDER_API_VERSION` are the canonical constants.
- `PLUGIN_ENTRYPOINT_GROUP = "wikiops.plugins"`, `PROVIDER_ENTRYPOINT_GROUP = "wikiops.providers"` — the SDK does **not** perform discovery; it only owns the group names.
- Compatibility policy is `Literal["same_major", "exact"]`, default `"same_major"`.
- Strict mode is gated by env var `WIKIOPS_SDK_STRICT_COMPAT`. In non-strict mode, omitted plugin/provider API versions resolve to the current SDK constants; in strict mode they raise `InvalidVersionError`.
- Hierarchy: `CompatibilityError` ← `{InvalidVersionError, PluginAPIIncompatibleError, ProviderAPIIncompatibleError, PythonRuntimeIncompatibleError}`. Use these subclasses, don't raise the base.

### `wikiops_sdk.contracts` — extension protocols

- `DocumentationPlugin`, `DocumentProvider`, `PluginResourceProvider` are `@runtime_checkable` `Protocol`s, **not ABCs**. Extensions implement the shape; the SDK provides no base class behavior or lifecycle hooks.
- `PluginManifest`, `PluginConfigModel`, `PluginInputModel`, `ProviderSettings` are Pydantic v2 models.
- `PluginManifest.for_current_api(...)` is the convenience constructor that pins `plugin_api_version` to the current SDK.

### `wikiops_sdk.domain` — provider-agnostic data

- `Operation` is a **discriminated union** keyed by `operation` field: `put_asset | create_document | update_document | create_child_document`. When adding/modifying ops, preserve the `Literal[...]` discriminator and update `Operation`'s `Annotated[Union[...], Field(discriminator="operation")]`.
- `AssetSource` is a discriminated union keyed by `kind`: `plugin_resource | local_file`. Same pattern as `Operation`.
- `DocumentRef` and `AssetRef` use `model_config = ConfigDict(extra="allow")` — provider-specific fields are allowed on refs but **not** on operations or other domain models.
- `DocumentFormat` only has `MARKDOWN`. Adding another format is a public-API expansion and should be deliberate.
- `ExecutionContext` is intentionally mutable shared state. Mutation rules and key-naming conventions are a host concern, documented in `docs/reference/constraints.md`.
- Results: `OperationStatus = applied | skipped | failed`; `ApplyResult.has_failures()` is the canonical check.

## Public API Discipline

The `__all__` list in `src/wikiops_sdk/__init__.py` only re-exports compat helpers. Contracts and domain models are imported from their subpackages:

```python
from wikiops_sdk import ensure_plugin_api_compatible
from wikiops_sdk.contracts import DocumentationPlugin, DocumentProvider, PluginManifest
from wikiops_sdk.domain import ChangeSet, DocumentRef, ExecutionContext
```

If you add a new public symbol:

1. Export it from the relevant subpackage's `__init__.py` and `__all__`.
2. Re-export from the top-level `__init__.py` **only if** it's a top-level concern (currently: only compat helpers).
3. Add it to `tests/api/test_public_exports.py` so the public surface stays asserted.
4. Mirror it in `scripts/smoke_test_sdk.py` if it's load-bearing for downstream installs.
5. Update `docs/api/`.

## Testing Conventions

- Tests live under `tests/` and mirror the source layout (`tests/compat/`, `tests/contracts/`, `tests/domain/`, `tests/api/`).
- `tests/conftest.py` puts `src/` on `sys.path` and **autouses a fixture that clears `WIKIOPS_SDK_STRICT_COMPAT`** — never set that env var directly in a test; pass `strict=True/False` as a kwarg or use `monkeypatch`.
- Coverage is branch-mode and gated at 90%. New code paths need tests, including the failure branches of the compat error hierarchy.
- The test suite doubles as the executable spec for the public API. When changing semantics, update tests **first** to reflect the new contract.

## Documentation

The `docs/` tree is the human-facing spec. Authoritative pages:

- `docs/architecture.md` — boundary responsibilities of host / plugin / provider / SDK.
- `docs/concepts.md` — domain vocabulary.
- `docs/compatibility.md` — versioning policy and strict-mode semantics.
- `docs/reference/constraints.md` — explicit non-goals and the recommended interpretations of intentionally ambiguous areas (e.g. `ExecutionContext.refs` keying, `provider_id` vs `provider_name` vs `DocumentRef.provider`, dry-run enforcement responsibility).
- `docs/api/` — per-module reference (`compat`, `contracts`, `domain`, `top-level`).

When you change the public surface or its semantics, update the corresponding `docs/api/*.md` page in the same change.

## Versioning & Releases

- `pyproject.toml` `version` is the source of truth. Release tags must be `v<version>` exactly — `scripts/check_release_version.py` enforces this in CI.
- Bumping `PLUGIN_API_VERSION` or `PROVIDER_API_VERSION` is a contract change; under the default `same_major` policy a major bump invalidates all existing plugins/providers. Treat it accordingly.
- Releases publish to TestPyPI first, smoke-test on Python 3.10 and 3.12, then publish to PyPI. Trusted publishing is configured — no API tokens.
