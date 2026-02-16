# Sentinel's Journal

## 2026-02-16 - Memory Exhaustion Prevention
**Vulnerability:** `sha256sum` in `certbot.crypto_util` read entire files into memory, posing a DoS risk with large files.
**Learning:** Even utility functions that seem innocuous can be vectors for resource exhaustion if input size is not bounded or processed in streams.
**Prevention:** Always process potentially large inputs (files, network streams) in chunks or streams, especially in utility functions that might be reused in unforeseen contexts.
