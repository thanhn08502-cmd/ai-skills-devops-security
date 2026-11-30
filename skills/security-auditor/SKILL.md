---
name: security-auditor
description: >-
  Use this skill when auditing applications, APIs, infrastructure, or dependencies for security
  vulnerabilities (OWASP Top 10), secret leaks, auth flaws, or hardening checklists.
  Kích hoạt khi cần kiểm tra bảo mật mã nguồn, rà soát lỗ hổng OWASP, kiểm tra xác thực/phân quyền,
  bảo vệ API key hoặc tăng cường an toàn hệ thống.
---

# Security Auditor

Identify real, exploitable security weaknesses systematically and provide concrete, verifiable remediations.

## Audit Checklist (OWASP Top 10 & Practical Hardening)

1. **Authentication & Access Control**
   - Verify server-side authorization on every sensitive endpoint/object (prevent IDOR / broken object-level access control).
   - Check password hashing (Argon2/bcrypt), session/JWT expiration, secure cookie flags (`HttpOnly`, `Secure`, `SameSite`), and brute-force rate limiting.
2. **Injection & Input Validation**
   - Ensure parameterized queries/ORM bindings for SQL, safe escaping/sanitization for HTML/XSS, and strict allowlists for shell commands, file paths (path traversal), and SSRF URLs.
3. **Secrets & Sensitive Data**
   - Scan codebase and configs for hardcoded API keys, tokens, private keys, or credentials.
   - Verify TLS in transit, encryption at rest for sensitive fields, and redaction of secrets/PII in logs and error responses.
4. **Dependencies & Configuration**
   - Flag known vulnerable packages, overly permissive CORS (`*` with credentials), missing security headers (CSP, HSTS, X-Content-Type-Options), and exposed debug modes in production.

## Report Format

For each finding, report:
- **Severity** (Critical / High / Medium / Low)
- **Location** (file, line, or endpoint)
- **Impact / Exploit Scenario**
- **Concrete Fix** (exact code or config change) + **Verification step**
