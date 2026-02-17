## 2025-02-18 - Text Mode Checksum Vulnerability
**Vulnerability:** `sha256sum` utility read entire files into memory in text mode, causing DoS risk.
**Learning:** Legacy checksum implementation relied on Python's text mode for newline normalization, making a switch to binary mode (standard for checksums) a breaking change.
**Prevention:** When fixing performance/security issues in legacy utilities, ensure behavior (like newline handling) is strictly preserved to avoid regressions.
