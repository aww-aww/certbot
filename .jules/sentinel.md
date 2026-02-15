## 2024-05-22 - Unbounded File Reads in Utility Functions
**Vulnerability:** The `sha256sum` utility in `certbot/crypto_util.py` read entire files into memory before hashing, creating a potential Denial of Service (DoS) vector via memory exhaustion if processing large files.
**Learning:** Utility functions in the codebase may not be designed with large inputs in mind. Text-mode file reading in Python (`open(..., 'r')`) combined with `read()` loads the full content, whereas iterative reading (`read(chunk_size)`) is memory-safe.
**Prevention:** Always implement file processing loops with fixed chunk sizes (e.g., 4096 bytes) for hashing or parsing, even if the expected file size is small, to ensure robustness against unexpected inputs.

## 2024-05-22 - Certbot Security Wrappers
**Vulnerability:** Standard `os` module functions (like `chmod`, `open`) may have insecure defaults or platform inconsistencies (Windows vs Linux).
**Learning:** Certbot implements a comprehensive compatibility layer in `certbot.compat.os` and `certbot.compat.filesystem` to enforce secure file permissions and handling across platforms.
**Prevention:** When modifying filesystem operations, always use `certbot.compat.os` wrappers instead of the standard `os` module to ensure security policies (like specific umasks and ownership checks) are applied.
