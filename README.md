# WordPress Security Hardening

Production-ready configurations to lock down WordPress against common attacks.
Tested across 100+ sites — real security practices, not just theory.

---

## 🔐 Pre-Launch Security Checklist

### File & Directory Security
- [ ] Change WP_SITEURL and WP_HOME in wp-config (avoid guessing)
- [ ] Disable file editing: `define( 'DISALLOW_FILE_EDIT', true );`
- [ ] Remove wp-config.php from web root if possible
- [ ] Protect .htaccess and wp-config with proper permissions (644)
- [ ] Disable directory listing: `Options -Indexes`

### Admin & Login Security
- [ ] Remove 'admin' default username completely
- [ ] Rename wp-login.php using security plugin
- [ ] Enable 2FA for all admin accounts
- [ ] Limit login attempts (5 failed attempts = lock 30 min)
- [ ] Change WordPress table prefix from 'wp_' to random prefix

### Database Security
- [ ] Use strong database password (20+ chars, mixed case, numbers, symbols)
- [ ] Never use default 'root' database user
- [ ] Restrict database user privileges (no SUPER, FILE, etc.)
- [ ] Enable WordPress user password hashing verification
- [ ] Sanitize and validate all user input

### Permissions & Access
- [ ] Set proper file permissions: 644 for files, 755 for directories
- [ ] Restrict access to sensitive files: .htaccess, wp-config.php
- [ ] Use SFTP with SSH keys (never FTP)
- [ ] Disable XML-RPC if not needed: Disable Bloat plugin or htaccess rules
- [ ] Limit REST API access: Disable endpoints not in use

### SSL & HTTPS
- [ ] Force HTTPS on all pages (redirect HTTP to HTTPS)
- [ ] Use HTTP Strict Transport Security (HSTS) header
- [ ] Ensure SSL certificate is valid and not self-signed
- [ ] Set HTTPS in WordPress settings (WP_SITEURL, WP_HOME)

### Security Headers
```apache
# Add to .htaccess
Header set X-Content-Type-Options "nosniff"
Header set X-Frame-Options "SAMEORIGIN"
Header set X-XSS-Protection "1; mode=block"
Header set Referrer-Policy "no-referrer-when-downgrade"
Header set Permissions-Policy "geolocation=(), microphone=(), camera=()"
```

---

## 🔒 Firewall & WAF Rules

### Block Suspicious Requests
```apache
# Block access to .env files
<FilesMatch "\.env">
    <IfModule mod_authz_core.c>
        Require all denied
    </IfModule>
</FilesMatch>

# Block access to sensitive directories
<Directory ~ "^/wp-content/plugins/.*wp-load\.php">
    <IfModule mod_authz_core.c>
        Require all denied
    </IfModule>
</Directory>

# Block direct access to PHP files in uploads
<Directory /var/www/html/wp-content/uploads>
    <FilesMatch "\.php$">
        <IfModule mod_authz_core.c>
            Require all denied
        </IfModule>
    </FilesMatch>
</Directory>
```

### Rate Limiting & DDoS Protection
- [ ] Limit /wp-login.php to 5 requests per 15 minutes per IP
- [ ] Limit /wp-json/ to 50 requests per minute per IP
- [ ] Enable CloudFlare DDoS protection
- [ ] Block known bot user-agents (if safe)

---

## 🛡️ Essential Security Plugins

**Recommended:**
- Wordfence (malware scanning, firewall)
- Sucuri (malware detection, CDN, DNS firewall)
- iThemes Security (auditing, 2FA, IP whitelisting)

**Optional but valuable:**
- Disable Comments (reduce attack surface)
- WP Hide & Security Enhancer (mask WP version)
- Plugin Check (detect vulnerable plugins)

---

## 🚨 Incident Response

### If Hacked:
1. Take site offline immediately
2. Change all passwords (WordPress, FTP, database, hosting)
3. Restore from clean backup before breach date
4. Run full malware scan (Wordfence, Sucuri)
5. Update all plugins and WordPress
6. Review logs for attack vector
7. Implement fix + security hardening

---

## Author

**Grace Cruz** — Senior WordPress Developer & Performance Specialist  
15+ years building and optimizing WordPress sites for US and AU clients.  
🌐 [codewisestudio.com](https://codewisestudio.com)
