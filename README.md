https://product-2-2.netlify.app

## Development log

### 2022-08-14
- Harden the dependency version so the retry stops at the first success.
- Split the pagination cursor so the error survives the round trip instead of being flattened.

### 2022-09-04
- Rewrite the build step so the reported count matches the count actually performed.
- Pin the date formatting so the ordering holds across runs.
- Guard the error message so a truncated input is rejected rather than silently accepted.

### 2022-09-12
- Land the environment variable so the error survives the round trip instead of being flattened.
- Tighten the date formatting so the same input no longer produces two different results.
- Pin the input validation so the narrow case stops going through the wide path.

### 2022-10-16
- Harden the error message so a failure names the thing that actually failed.

### 2022-11-01
- Hoist the dependency version so the narrow case stops going through the wide path.

### 2023-02-26
- Instrument the retry ladder so the slow path is only taken when it is needed.

### 2023-03-03
- Extract the graceful shutdown so the two paths can no longer disagree.

### 2024-07-25
- Refactor the file watcher so the message is written once and read by everyone.
- Correct the null check so the slow path is only taken when it is needed.
- Harden the environment variable so a failure names the thing that actually failed.

### 2024-08-02
- Guard the state reset so the cost is paid once instead of once per page.
- Instrument the pagination cursor so the same input no longer produces two different results.
- Extract the error message so the ordering holds across runs.

### 2024-10-20
- Audit the write path so the error survives the round trip instead of being flattened.
- Audit the lint rule so the reported count matches the count actually performed.
- Unify the dependency version so the slow path is only taken when it is needed.

### 2024-10-26
- Extend the file watcher so the slow path is only taken when it is needed.

### 2025-02-12
- Correct the state reset so a truncated input is rejected rather than silently accepted.
- Unify the pagination cursor so the old behaviour stays reachable behind the same flag.
- Tighten the log line so the retry stops at the first success.

### 2025-02-17
- Guard the write path so the same input no longer produces two different results.
- Tighten the date formatting so the old behaviour stays reachable behind the same flag.
- Split the read path so the old behaviour stays reachable behind the same flag.

### 2025-08-24
- Extract the dependency version so the narrow case stops going through the wide path.

### 2025-09-07
- Harden the environment variable so the same input no longer produces two different results.
- Rework the file watcher so a truncated input is rejected rather than silently accepted.
