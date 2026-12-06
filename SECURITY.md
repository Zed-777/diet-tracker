# 🔒 Security Policy

## Credential Management

### Local Development (`config.js`)

- **What:** Local configuration file with Supabase credentials
- **Where:** `config.js` (root directory, gitignored)
- **Who:** Only developers (never committed to git)
- **How to set up:**

  ```bash
  cp config.example.js config.js
  # Edit config.js with your real Supabase credentials
  ```

- **Access:** Local only; not deployed

### Production (`Cloudflare Environment Variables`)

- **What:** Production Supabase credentials
- **Where:** Cloudflare Pages Environment Variables (Project Settings)
- **Who:** Only you (via Cloudflare dashboard)
- **How:**
    1. Go to your Cloudflare Pages project
    2. Settings → Environment Variables
    3. Add two variables:
     - `SUPABASE_URL`: Your Supabase project URL
     - `SUPABASE_KEY`: Your Supabase anonymous key
- **Access:** Injected at runtime via `/api/env` endpoint
- **Never:** Committed to git, visible in code, or logged

### Runtime Injection Flow

```
Production Request
    ↓
Cloudflare Pages (serves diet-tracker.html)
    ↓
Page calls: <script src="/api/env"></script>
    ↓
Cloudflare Worker (functions/api/env.js)
    ↓
Reads env vars, returns: window.__ENV = { SUPABASE_URL, SUPABASE_KEY }
    ↓
App uses window.__ENV for all database calls
    ↓
Credentials never visible in network tab, console, or git history
```

---

## Current Access Model: one owner account

- `/api/env` sends the Supabase project URL and **anon key** to every visitor. These are public by design and visible in the browser's Network tab. `/api/env` refuses to serve a service-role or secret key and is never cached.
- The app shows a sign-in screen first (`auth-gate.js`, `auth-client.js`, adapted from job-tracker). Nothing is read before sign-in, and every request carries the owner's JWT.
- `supabase/migrations/20261206000000_owner_only_diet_data.sql` adds `owner_id` (default `auth.uid()`), makes the primary key `(owner_id, id)`, drops the old "allow all" policy, revokes all access from `anon`, and allows each signed-in user only their own rows.
- Sign-ups must be disabled in Supabase (Authentication → Sign In / Providers).
- The data is only protected after the migration has run. See [SECURITY_FIXES.md](SECURITY_FIXES.md) for the order of steps.
- The sign-in session (tokens, never the password) is kept in `sessionStorage`, or in `localStorage` when "Keep me signed in on this device" is ticked. Signing out removes it.

## What Is Protected

- No service_role key, password or private token is used anywhere in the client or the repo.
- Data travels over HTTPS.
- Untrusted text is HTML-escaped before rendering, and ids/dates are sanitised before use in inline handlers.
- `_headers` sets a Content-Security-Policy (only this site, Google Fonts and `*.supabase.co`), `X-Frame-Options: DENY`, `nosniff`, a referrer policy and a permissions policy.

---

## Files in `.gitignore` (Never Committed)

```
# Local config (production use config.example.js as template)
config.js
config.local.js
config.*.js

# Environment files
*.env
*.env.local
*.env.*.local

# Backups
*.backup
*.bak

# System
.DS_Store
Thumbs.db
*.log

# IDE
.vscode/
.idea/
```

---

## Security Implementation

### Verified Safeguards

- ✅ No hardcoded secrets in code
- ✅ Environment variable injection at runtime (values serialised with `JSON.stringify`)
- ✅ HTTPS-only (Cloudflare Pages enforces this)
- ✅ Proper .gitignore excludes sensitive files
- ✅ Local development uses gitignored config.js
- ✅ Owner sign-in; owner-only RLS once the migration has run

### Deployment Safety

1. Push to GitHub → Cloudflare auto-deploys
2. Cloudflare builds and deploys
3. `/api/env` endpoint serves credentials at runtime
4. Browser loads, app calls `window.__ENV` (secure injection)
5. App makes authenticated requests using injected credentials
6. The anon key is visible in the Network tab by design; access control comes from the owner sign-in + owner-only RLS

### Data Protection

- All requests use HTTPS (Cloudflare)
- Requests to Supabase use HTTPS
- The anon key is sent in the `apikey` header and the owner's JWT in the `Authorization` header on every request
- Supabase encrypts data at rest
- RLS is enabled with owner-only policies after the 2026-12-06 migration

---

## Access Control

### Who Can Rotate Keys?

- Only you (Supabase account owner)

### Who Can See Your Git History?

- Anyone with GitHub access to the repo (but no credentials there)
- Code review is safe; credentials are not included

### Who Can See Production Credentials?

- The URL and anon key: every visitor (public by design)
- The service_role key: nobody. It must never be added to this app

---

## Emergency Procedures

### If You Suspect a Leak

1. **Regenerate Supabase API Key:**
   - Go to Supabase Dashboard → Project → Settings → API Keys
   - Click "Reveal" next to "anon public" key
   - Click the menu icon → "Rotate Key"
   - Update Cloudflare environment variable with new key
   - App will use new key immediately

2. **Update Cloudflare Environment Variable:**

   ```
   Cloudflare Pages → diet-tracker → Settings → Environment Variables
   Edit SUPABASE_KEY → paste new key → Save
   ```

---

## Transparency

This repository is designed to be **safe to fork and copy**:
- ✅ No credentials in the code
- ✅ No personal data embedded
- ✅ Example configuration provided (`config.example.js`)
- ✅ Full deployment documentation
- ✅ Clear security architecture

**Anyone who forks this can:**
- Read the code
- Understand the architecture
- Deploy their own version with their own Supabase/Cloudflare

**Be aware:**
- Until the owner-only migration has run, anyone with your deployment's URL can read and change its `diet_data`
- Forks can't reach your database unless you give them your URL and key, but your live site hands both to every visitor

---

**Last Updated:** December 6, 2026  
**Status:** Owner sign-in, output encoding and security headers in place; owner-only RLS migration ready to apply (SECURITY_FIXES.md)
