## 2025-02-23 - Insecure Log Rotation Permissions
**Vulnerability:** Standard `RotatingFileHandler` creates rotated log files with default system permissions (often 0644), potentially exposing sensitive log data if directory permissions are insufficient.
**Learning:** Python's `logging` module does not automatically apply restrictive permissions to rotated files. It relies on the process umask, which is often too permissive for sensitive logs.
**Prevention:** Subclass `RotatingFileHandler` and wrap the `_open` method with `os.umask(0o077)` (or a thread-safe equivalent) to enforce 0600 permissions on all created log files.
