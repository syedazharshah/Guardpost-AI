# Security

GuardPost AI prototype is a simulation lab. Login and sign up run inside the page only. No real account is created. Passwords are never stored, sent or logged.

## Prototype protections
- All user input is escaped before display (XSS protection)
- Strong password rule: 8+ characters with letter and number
- Password fields cleared after login, sign up and logout
- Input length limits and control-character filtering
- Content-Security-Policy and no-referrer policy
- No external scripts, fonts or network requests; works offline
- No API keys, secrets or tokens in code
- Plain-text report download
- Login pause after 5 wrong tries
- 15-minute idle session timeout; logout clears demo data
- Alert email shown masked; email preview and log only in prototype, real server sends actual email

## Real system security
Server authentication with hashed passwords, MFA, role-based access, HTTPS/HSTS, secure cookies, rate limiting and account lockout, clickjacking headers, secrets in environment variables, audit logs, encrypted backups, patching and least-privilege access.
