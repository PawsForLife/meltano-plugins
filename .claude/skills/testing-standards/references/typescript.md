# TypeScript (Jest, Vitest)

TypeScript-specific application of the testing standards in [`../SKILL.md`](../SKILL.md).

## Mocks

- Inject clients through a required constructor or function parameter typed as the narrowest interface the code uses; the app's wiring (e.g. NestJS module providers, `main.ts`) creates the real client.
- A mock is a small object implementing that interface and recording what it was sent; assert on the record and the result rather than on `jest.fn()` call counts.

## Expected output

- Whole-output comparison against a stored expected file (or an inline literal for small outputs), never `toContain` on fragments.
- Model data with zod only where the code already validates at a boundary; tests assert our behaviour, never zod's.

## Reference implementation

- pet-intelligence-graph `services/pig-api/test/`: in-process specs with injected fakes (e.g. the snapshot store and storage client).
