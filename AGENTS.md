# AGENTS.md

## Production release test isolation

- Keep Maestro flows, test fixtures, mocks and test-only helpers outside production entry points and native main resources. Production modules must not import test-only modules or assets, directly or transitively.
- Keep test-only dependencies in devDependencies or native test/debug configurations. Test IDs may remain in production UI.
- Any E2E speech, AI, entitlement or service injection must be excluded at build time from production; a runtime flag alone is insufficient. Never embed test credentials or enable entitlement bypass in production.
- Before publishing, verify the actual APK/AAB/IPA, production bundle module inventory and native release dependencies for test-only content. Missing evidence is not a passing audit. Do not publish on a failed audit.
- Use isolated synthetic test data; never clear real user data. Keep app-specific tests in this repository and use Factory for orchestration.
