# API Reference

This section maps the public API exposed by the SDK.

## Import Strategy

The SDK deliberately exposes different surfaces from different import paths.

### Top-Level Package

Use `docops_sdk` for compatibility helpers and constants.

- [`top-level.md`](top-level.md)

### Contracts Package

Use `docops_sdk.contracts` for public extension contracts.

- [`contracts.md`](contracts.md)

### Domain Package

Use `docops_sdk.domain` for provider-agnostic shared models.

- [`domain.md`](domain.md)

### Compatibility Module

Use `docops_sdk.compat` for detailed compatibility behavior and exception types.

- [`compat.md`](compat.md)

## Recommended Imports

```python
from docops_sdk import ensure_plugin_api_compatible
from docops_sdk.contracts import DocumentationPlugin, DocumentProvider, PluginManifest
from docops_sdk.domain import ChangeSet, DocumentRef, ExecutionContext
```

## Important Note

The top-level package does not re-export the full contracts and domain surface. That is intentional. If you need plugin/provider contracts or domain models, import them from `docops_sdk.contracts` and `docops_sdk.domain`.
