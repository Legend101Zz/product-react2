https://product-2-2.netlify.app

## Development log

### 2022-08-14
- Harden the dependency version so the retry stops at the first success.
- Split the pagination cursor so the error survives the round trip instead of being flattened.

### 2022-09-04
- Rewrite the build step so the reported count matches the count actually performed.
- Pin the date formatting so the ordering holds across runs.
- Guard the error message so a truncated input is rejected rather than silently accepted.
