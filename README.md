https://product-2-2.netlify.app

## Development log

### 2022-08-14
- Harden the dependency version so the retry stops at the first success.
- Split the pagination cursor so the error survives the round trip instead of being flattened.
