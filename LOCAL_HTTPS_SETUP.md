# Local HTTPS Setup: meet.test on Your Network

## Summary

You now have:
- ✅ Self-signed certificate for `meet.test` (valid for 365 days)
- ✅ Jitsi container using the certificate (CN matches)
- ✅ HTTPS running on `https://192.168.0.192:8443`

Next: Make clients resolve `meet.test` locally.

---

## macOS Setup (Current Machine)

### Option 1: Use /etc/hosts (Simplest)

Edit `/etc/hosts` to add a permanent local DNS entry:

```bash
# Open the hosts file in an editor
sudo nano /etc/hosts

# Add this line (at the end):
192.168.0.192 meet.test

# Save: Ctrl+X, then Y, then Enter
```

Then flush the DNS cache:
```bash
sudo dscacheutil -flushcache
```

Now test:
```bash
ping meet.test
```

**Visit:** `https://meet.test:8443` → One-time cert warning, then it works.

### Option 2: mDNS (Bonjour) - Automatic on Network

macOS comes with mDNS built-in via Bonjour. Your Docker host can advertise `meet.test` automatically:

```bash
# Install avahi-compat-libdns_sd (if using brew):
# brew install avahi

# Or just use macOS built-in Bonjour (no install needed)
```

**For Docker containers to publish mDNS:**

You'd need to run an mDNS responder in a container or on the host. This is complex for Docker, so **Option 1 (/etc/hosts) is recommended for your Mac.**

---

## Other macOS Devices on Same Network

Add the same entry to `/etc/hosts` on each Mac:

```bash
sudo nano /etc/hosts
# Add: 192.168.0.192 meet.test
```

---

## iOS Setup

iOS doesn't support `.local` domains reliably without additional tools. **Recommended workaround:**

### For iPad/iPhone on the Network

**Option A: Use the IP directly**
```
https://192.168.0.192:8443
```
- Will show one-time cert warning (self-signed)
- Accept "Continue" or "Visit Website"
- Works normally

**Option B: WiFi Hotspot with DNS Spoofing (Advanced)**
Requires a DNS resolver on the network (e.g., router running dnsmasq).

**Option C: Bonjour via mDNS Resolver**
- Download "Bonjour Browser" or similar app
- Manually enter `meet.test`
- This is clunky; Option A is better

**Bottom line for iOS:** Just use `https://192.168.0.192:8443` and accept the cert warning once.

---

## Android Setup

Android similarly doesn't support `.local` natively without additional setup.

**Recommended:**
```
https://192.168.0.192:8443
```
- Accept one-time certificate warning
- Works normally

**Alternative (If your router supports it):**
Some routers allow DNS entry configuration. Add `meet.test → 192.168.0.192` in router admin panel. Then all devices on the network resolve it automatically.

---

## Windows Setup (When You Migrate)

### Step 1: Generate Certificate (Same as Mac)

On Windows in PowerShell (run as Admin):

```powershell
# Create directory
New-Item -ItemType Directory -Path "$env:USERPROFILE\.jitsi-meet-cfg\web\certs" -Force

# Generate certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 `
  -keyout "$env:USERPROFILE\.jitsi-meet-cfg\web\certs\server.key" `
  -out "$env:USERPROFILE\.jitsi-meet-cfg\web\certs\server.crt" `
  -subj "/CN=meet.test" `
  -addext "subjectAltName=DNS:meet.test,IP:192.168.x.x"
```

(Replace `192.168.x.x` with your Windows machine's IP)

### Step 2: Update .env

```bash
PUBLIC_URL=https://meet.test:8443
JVB_ADVERTISE_IPS=192.168.x.x  # Your Windows IP
```

### Step 3: Copy Cert to Jitsi Config

```powershell
Copy-Item "$env:USERPROFILE\.jitsi-meet-cfg\web\certs\server.*" `
          "$env:USERPROFILE\.jitsi-meet-cfg\web\keys\"
```

### Step 4: Add to hosts File

Edit `C:\Windows\System32\drivers\etc\hosts` (run Notepad as Admin):

```
192.168.x.x meet.test
```

Flush DNS cache:
```powershell
ipconfig /flushdns
```

### Step 5: Start Docker

```bash
docker compose up -d
```

---

## Certificate Details

**Your certificate:**
```bash
openssl x509 -in ~/.jitsi-meet-cfg/web/keys/cert.crt -text -noout
```

Key facts:
- **CN (Common Name):** `meet.test`
- **SAN (Subject Alt Names):** `DNS:meet.test`, `IP:192.168.0.192`
- **Expiry:** 365 days from generation
- **Self-signed:** Yes (no CA)

---

## Renewal (Annual)

When the certificate expires (or to proactively renew):

```bash
# Mac/Linux
rm ~/.jitsi-meet-cfg/web/keys/cert.*
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout ~/.jitsi-meet-cfg/web/certs/server.key \
  -out ~/.jitsi-meet-cfg/web/certs/server.crt \
  -subj "/CN=meet.test" \
  -addext "subjectAltName=DNS:meet.test,IP:192.168.0.192"

cp ~/.jitsi-meet-cfg/web/certs/server.* ~/.jitsi-meet-cfg/web/keys/
mv ~/.jitsi-meet-cfg/web/keys/server.crt ~/.jitsi-meet-cfg/web/keys/cert.crt
mv ~/.jitsi-meet-cfg/web/keys/server.key ~/.jitsi-meet-cfg/web/keys/cert.key

docker compose restart web
```

```powershell
# Windows
Remove-Item "$env:USERPROFILE\.jitsi-meet-cfg\web\keys\cert.*"
openssl req -x509 -nodes -days 365 -newkey rsa:2048 `
  -keyout "$env:USERPROFILE\.jitsi-meet-cfg\web\certs\server.key" `
  -out "$env:USERPROFILE\.jitsi-meet-cfg\web\certs\server.crt" `
  -subj "/CN=meet.test" `
  -addext "subjectAltName=DNS:meet.test,IP:192.168.0.192"

Copy-Item "$env:USERPROFILE\.jitsi-meet-cfg\web\certs\server.*" `
          "$env:USERPROFILE\.jitsi-meet-cfg\web\keys\"

Rename-Item "$env:USERPROFILE\.jitsi-meet-cfg\web\keys\server.crt" "cert.crt"
Rename-Item "$env:USERPROFILE\.jitsi-meet-cfg\web\keys\server.key" "cert.key"

docker compose restart web
```

---

## Troubleshooting

### "Certificate not trusted" on All Devices

**Cause:** Hostname doesn't match cert CN

**Fix:** Check cert CN:
```bash
openssl x509 -in ~/.jitsi-meet-cfg/web/keys/cert.crt -text -noout | grep "CN="
```

Should show: `CN = meet.test`

If it shows something else (e.g., `CN = 192.168.0.192`), regenerate with correct CN.

### "Cannot resolve meet.test"

**Cause:** DNS entry not added to /etc/hosts

**Fix:** Verify entry exists:
```bash
grep meet.test /etc/hosts
```

Should show: `192.168.0.192 meet.test`

Flush cache if already added:
```bash
sudo dscacheutil -flushcache
```

### "Connection refused" on Video

**Cause:** `JVB_ADVERTISE_IPS` not set or incorrect

**Fix:** Verify in `.env`:
```bash
grep JVB_ADVERTISE ~/.env
```

Should show: `JVB_ADVERTISE_IPS=192.168.0.192`

Then restart JVB:
```bash
docker compose restart jvb
```

### iPad/iPhone Shows "Cannot Connect"

**This is normal.** iOS doesn't resolve `.local` domains without extra setup.

**Workaround:** Use IP instead:
```
https://192.168.0.192:8443
```

Accept the certificate warning and it works normally.

---

## Summary

| Device | Setup | Result |
|--------|-------|--------|
| Mac | Add to /etc/hosts | `https://meet.test:8443` ✅ |
| Windows | Add to hosts file | `https://meet.test:8443` ✅ |
| iPad/iPhone | Just use IP | `https://192.168.0.192:8443` ✅ (cert warning once) |
| Android | Just use IP | `https://192.168.0.192:8443` ✅ (cert warning once) |
| PC on Network | Add to hosts file | `https://meet.test:8443` ✅ |

**Current Status:**
- ✅ Certificate generated for `meet.test`
- ✅ Jitsi running on HTTPS
- ⏳ Add `/etc/hosts` entry on your Mac to access via `https://meet.test:8443`
- ⏳ iOS/Android devices: use `https://192.168.0.192:8443` directly
