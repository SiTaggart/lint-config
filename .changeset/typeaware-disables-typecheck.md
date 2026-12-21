---
"@sitaggart/lint-config": patch
---

Turn `options.typeCheck` off when `defineConfig()` sets `typeAware: false`. `@nkzw/oxlint-config` 4.2 enables type checking, and Oxlint rejects type checking without type-aware linting.
