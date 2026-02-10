## 2025-02-19 - [Text-Mode Checksums]
**Vulnerability:** `certbot.crypto_util.sha256sum` processes files in text mode (normalizing line endings).
**Learning:** This is intentional to handle configuration files across different operating systems (Windows/Linux) where line endings differ but semantic content is the same.
**Prevention:** Do not assume `sha256sum` in this codebase means binary integrity. Use it for config files, but be careful with binary data.
