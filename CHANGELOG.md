# business-time-primitives

## 1.0.3

### Patch Changes

- 46ea3a2: The README now recommends `defineCalendar` for hot paths: a plain calendar object is re-serialized on every call to detect changes, which makes `isOpen` on a 2,000-holiday calendar about ten times slower.

## 1.0.2

### Patch Changes

- db88052: `businessDateOf` rejects `options` that are not an object with `businessDateOf: options must be an object, got null` instead of a `TypeError` from reading `cutoff` of `null`.

## 1.0.1

### Patch Changes

- 9d03342: Add npm version and downloads badges to the README.

## 1.0.0

### Major Changes

- Initial release.
- TypeScript support.
- Documentation.
