# TypeScript conventions

Apply these rules to TypeScript source, declarations and tests alongside the [shared engineering standards](../engineering.md) and the applicable runtime and framework guides.

## Compiler settings and modules

- Enable `strict` for new TypeScript projects. Preserve existing compiler checks. In projects with weaker settings, explicitly handle nullable values and prevent implicit `any` in changed code.
- Match the project's module resolution and import paths to the runtime or bundler. Use `import type` and `export type` for type-only dependencies. Keep imports needed for runtime values or side effects explicit.

## Modeling data

- Let TypeScript infer obvious local types. Declare public contracts where callers depend on a stable shape, including function parameters and return values.
- Model mutually exclusive outcomes with a discriminated union such as `type Result<T> = { ok: true, value: T } | { ok: false, error: string }`. Check `result.ok` before reading the corresponding field. Use a `never` check when a switch must handle every variant.
- Distinguish missing values from valid empty or zero values. For example, use `count ?? defaultCount` when zero is valid.

## Runtime validation

- Treat unvalidated input as `unknown`. Narrow it with runtime checks or the project's existing validators before using it. Validate required fields, formats and ranges. An assertion such as `payload as Order` performs no runtime validation.
- Avoid `any`, unchecked casts, non-null assertions and compiler suppressions. Fix the underlying type mismatch. If an untyped integration requires an assertion, isolate it at the boundary and document the evidence that makes it safe.

## Testing and review

- Run the project's type-check command with `noCheck` off. Confirm it covers the affected source and tests, including separate test configurations when present. Transpilation or type stripping alone skips this verification.
- Check every changed first-party declaration file (`.d.ts`, `.d.mts` and `.d.cts`) with both `skipLibCheck` and `noCheck` off. Use a separate configuration if needed. For example, with `noCheck` disabled, run `tsc --noEmit --project tsconfig.json --skipLibCheck false --listFiles` and confirm each changed declaration appears in the output.
- For an order parser that requires a positive integer quantity, test a valid quantity, a missing field, a numeric string, zero and a fraction. Verify that invalid input returns a useful error before any order is written.

See the TypeScript handbook on [narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) and the [compiler options reference](https://www.typescriptlang.org/docs/handbook/compiler-options.html).
