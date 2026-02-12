## 2025-02-17 - Secure Log Rotation Pattern
**Vulnerability:** Default `RotatingFileHandler` creates files with default umask permissions (often 0o644), which may expose sensitive log data to other users on the system.
**Learning:** Even if the directory has strict permissions, defense-in-depth requires files to also have strict permissions to protect against directory permission changes or file movements. `RotatingFileHandler` does not provide a hook to set permissions on creation easily without subclassing.
**Prevention:** Use a custom `SafeRotatingFileHandler` that explicitly sets file permissions to `0o600` in `__init__` and `doRollover`. Ensure this is done using cross-platform compatible filesystem utilities (`certbot.compat.filesystem`) if supporting multiple OSes.
