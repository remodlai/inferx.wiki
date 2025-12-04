# Keycloak Configuration for InferX Platform

**CRITICAL:** This configuration is essential for InferX authentication to work properly. Follow these steps exactly.

---

## Prerequisites

- ✅ Keycloak deployed and accessible at `https://model-gateway.remodl.ai/authn`
- ✅ Keycloak database (keycloak-postgres) running
- ✅ Traefik Ingress with SSL/TLS configured
- ✅ Traefik middleware for proxy headers applied

---

## Step 1: Access Keycloak Admin Console

**URL:** `https://model-gateway.remodl.ai/authn`

**Default Admin Credentials:**
- Username: `admin`
- Password: `admin`

⚠️ **Change these credentials immediately in production!**

---

## Step 2: Create Realm "inferx"

1. Click **Realm dropdown** (top left, shows "master")
2. Click **Create Realm**
3. **Realm name:** `inferx` (lowercase - the code expects lowercase)
4. **Enabled:** ON
5. Click **Create**

---

## Step 3: Configure Realm Settings (CRITICAL)

### General Tab

1. Go to **Realm Settings** (left sidebar)
2. **General** tab
3. **Frontend URL:** `https://model-gateway.remodl.ai/authn`

   ⚠️ **CRITICAL:** This MUST be set here, NOT via `KC_HOSTNAME_URL` environment variable. The env var is deprecated and causes issuer mismatches.

4. Click **Save**

### Login Tab

1. Switch to **Login** tab
2. **Require SSL:** `none`

   **Why:** Allows Keycloak to accept internal HTTP requests from gateway while still serving HTTPS externally. The Ingress handles SSL termination.

3. **User registration:** ON (if you want self-service signup)
4. **Forgot password:** ON (recommended)
5. Click **Save**

---

## Step 4: Create Client "infer_client"

1. Go to **Clients** (left sidebar)
2. Click **Create client**
3. **Client ID:** `infer_client`
4. **Client type:** OpenID Connect
5. Click **Next**

### Capability config

1. **Client authentication:** ON (this is a confidential client)
2. **Authorization:** OFF
3. **Authentication flow:**
   - ✅ Standard flow
   - ✅ Direct access grants
4. Click **Next**

### Login settings

**Root URL:** `https://model-gateway.remodl.ai`

**Valid redirect URIs:**
```
https://model-gateway.remodl.ai/demo/*
https://model-gateway.remodl.ai/api/*
```

**Valid post logout redirect URIs:**
```
https://model-gateway.remodl.ai/demo/
```

**Web origins:**
```
https://model-gateway.remodl.ai
```

**Admin URL:** `https://model-gateway.remodl.ai/demo`

4. Click **Save**

---

## Step 5: Get Client Secret

1. Stay on the `infer_client` client page
2. Go to **Credentials** tab
3. Copy the **Client secret** value
4. Update InferX dashboard deployment:

```yaml
# /Users/brianbagdasarian/projects/inferx-2/k8s/remodl-cluster/dashboard/dashboard.yaml
env:
  - name: KEYCLOAK_CLIENT_SECRET
    value: "<PASTE_CLIENT_SECRET_HERE>"
```

5. Redeploy dashboard:
```bash
kubectl apply -f k8s/remodl-cluster/dashboard/dashboard.yaml
```

---

## Step 6: Create Test User

1. Go to **Users** (left sidebar)
2. Click **Add user**
3. **Username:** `brian` (or any username)
4. **Email:** `brian@remodl.ai`
5. **First name:** Brian
6. **Last name:** Bags
7. **Email verified:** ON
8. Click **Create**

### Set Password

1. On the user page, go to **Credentials** tab
2. Click **Set password**
3. **Password:** `123456` (or secure password)
4. **Temporary:** OFF (user won't be forced to change on first login)
5. Click **Save**
6. Confirm **Save password**

---

## Step 7: Test Authentication

### Test via curl (Direct Access Grant)

```bash
curl -X POST "https://model-gateway.remodl.ai/authn/realms/inferx/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=infer_client" \
  -d "client_secret=<YOUR_CLIENT_SECRET>" \
  -d "username=brian" \
  -d "password=123456" \
  -d "grant_type=password"
```

**Expected response:**
```json
{
  "access_token": "eyJhbG...",
  "expires_in": 300,
  "refresh_token": "eyJhbG...",
  "token_type": "Bearer",
  ...
}
```

**Verify issuer in token:**
Decode the access_token at https://jwt.io. The `iss` claim should be:
```
https://model-gateway.remodl.ai/authn/realms/inferx
```

✅ HTTPS (not HTTP)
✅ No `:8080` port
✅ Full path including `/authn`

### Test via Dashboard

1. Go to `https://model-gateway.remodl.ai/demo/`
2. Click **Login** (should redirect to Keycloak)
3. Enter credentials (brian / 123456)
4. Should redirect back to dashboard
5. Try **Admin** page → **Create API Key**

If successful, the API key appears in the list.

---

## Common Issues & Solutions

### Issue 1: Token validation fails - "invalid auth token"

**Symptom:** Dashboard shows errors, gateway logs show "invalid auth token"

**Cause:** Issuer mismatch. Tokens issued with HTTPS issuer but gateway queries Keycloak and sees HTTP:8080 issuer.

**Solution:**
1. ✅ Set **Frontend URL** in Realm Settings → General tab
2. ✅ Set **Require SSL: none** in Realm Settings → Login tab
3. ✅ Ensure `KC_HOSTNAME_URL` is NOT in environment variables (deprecated)
4. ✅ Restart gateway: `kubectl rollout restart deployment gateway`
5. ✅ Log out and log back in to get fresh token

### Issue 2: Mixed content errors in browser

**Symptom:** Browser console shows "Mixed Content: The page at 'https://...' was loaded over HTTPS, but requested an insecure resource 'http://...'"

**Cause:** Missing Traefik middleware to inject X-Forwarded-Proto headers.

**Solution:**
1. Create Traefik Middleware (see Step 2 in learnings above)
2. Apply to Ingress via annotation
3. Restart Keycloak deployment

### Issue 3: Redirect loops or OAuth errors

**Symptom:** Login redirect doesn't complete, browser shows redirect loop

**Cause:** Invalid redirect URIs in client configuration

**Solution:**
Verify Valid Redirect URIs match exactly:
```
https://model-gateway.remodl.ai/demo/*
```

NOT:
- `http://...` (must be HTTPS)
- Without wildcard `*`
- With `:port` numbers

### Issue 4: "Client not found" errors

**Cause:** Client ID mismatch between dashboard env var and Keycloak

**Solution:**
Verify `KEYCLOAK_CLIENT_ID` in dashboard.yaml matches client ID in Keycloak exactly (case-sensitive):
```yaml
- name: KEYCLOAK_CLIENT_ID
  value: "infer_client"  # Must match exactly
```

### Issue 5: Database connection errors

**Symptom:** Keycloak crashloops, logs show "password authentication failed"

**Cause:** Password mismatch between Keycloak env vars and database

**Solution:**
```bash
# Option 1: Use simple password
kubectl exec keycloak-postgres-pod -- psql -U postgres -c "ALTER USER keycloak WITH PASSWORD '123456';"

# Update keycloak_with_header.yaml
env:
  - name: KC_DB_PASSWORD
    value: "123456"

# Option 2: Use Crunchy-generated password (requires URL encoding for special characters)
```

---

## Configuration Files

### Keycloak Deployment (keycloak_with_header.yaml)

**Correct configuration:**
```yaml
env:
  # Admin credentials
  - name: KEYCLOAK_ADMIN
    value: admin
  - name: KEYCLOAK_ADMIN_PASSWORD
    value: admin

  # Database connection
  - name: KC_DB
    value: postgres
  - name: KC_DB_URL
    value: jdbc:postgresql://keycloak-postgres:5432/keycloak
  - name: KC_DB_USERNAME
    value: keycloak
  - name: KC_DB_PASSWORD
    value: "123456"  # Must match database password

  # HTTP/HTTPS configuration
  - name: KC_HTTP_ENABLED
    value: "true"  # Allow HTTP internally (TLS at ingress)
  - name: KC_PROXY_HEADERS
    value: xforwarded  # v2 syntax for Keycloak 22+
  - name: KC_HOSTNAME
    value: model-gateway.remodl.ai  # Public domain
  - name: KC_HOSTNAME_STRICT
    value: "false"  # Allow flexible hostname matching
  - name: KC_HTTP_RELATIVE_PATH
    value: /authn  # Keycloak at /authn path
```

**DO NOT include these (deprecated/wrong):**
- ❌ `KC_HOSTNAME_URL` - Set in admin UI instead
- ❌ `KC_PROXY: edge` - Deprecated v1 syntax
- ❌ `KC_HOSTNAME_STRICT_HTTPS` - Deprecated
- ❌ `KC_HOSTNAME_PATH` - Deprecated

### Dashboard Configuration (dashboard.yaml)

```yaml
env:
  - name: KEYCLOAK_URL
    value: "https://model-gateway.remodl.ai/authn"  # HTTPS, no port
  - name: KEYCLOAK_REALM_NAME
    value: "inferx"  # lowercase
  - name: KEYCLOAK_CLIENT_ID
    value: "infer_client"
  - name: KEYCLOAK_CLIENT_SECRET
    value: "<FROM_KEYCLOAK_CLIENT_CREDENTIALS_TAB>"
  - name: INFERX_APIGW_ADDR
    value: "http://gateway:4000"  # Internal connection
```

### Traefik Middleware (keycloak-headers)

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: keycloak-headers
  namespace: default
spec:
  headers:
    customRequestHeaders:
      X-Forwarded-Proto: "https"
      X-Forwarded-Port: "443"
```

### Ingress Configuration

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    traefik.ingress.kubernetes.io/router.middlewares: default-keycloak-headers@kubernetescrd,default-redirect-https@kubernetescrd
spec:
  rules:
    - host: model-gateway.remodl.ai
      http:
        paths:
          - path: /demo
            pathType: Prefix
            backend:
              service:
                name: inferx-dashboard
                port:
                  number: 1250
          - path: /authn
            pathType: Prefix
            backend:
              service:
                name: keycloak
                port:
                  number: 8080
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: gateway
                port:
                  number: 4000
```

---

## Verification Checklist

After configuration, verify:

- [ ] Keycloak admin console loads at `https://model-gateway.remodl.ai/authn`
- [ ] No mixed content errors in browser console
- [ ] Login redirects work (dashboard → keycloak → dashboard)
- [ ] Token issuer is `https://model-gateway.remodl.ai/authn/realms/inferx` (no `:8080`)
- [ ] Gateway accepts valid tokens (no "invalid auth token" errors)
- [ ] Dashboard can create API keys, tenants, namespaces
- [ ] All services show 1/1 Running with 0 or minimal restarts

**Test token issuer:**
```bash
# Get token
curl -X POST "https://model-gateway.remodl.ai/authn/realms/inferx/protocol/openid-connect/token" \
  -d "client_id=infer_client" \
  -d "client_secret=<SECRET>" \
  -d "username=brian" \
  -d "password=123456" \
  -d "grant_type=password" | jq -r '.access_token' | cut -d. -f2 | base64 -d 2>/dev/null | jq -r '.iss'

# Expected: https://model-gateway.remodl.ai/authn/realms/inferx
```

---

## Key Learnings

### DO:
1. ✅ Set Frontend URL in Keycloak admin UI (Realm Settings → General)
2. ✅ Use `KC_PROXY_HEADERS: xforwarded` (v2 syntax for Keycloak 22+)
3. ✅ Set `KC_HOSTNAME` to public domain without protocol/port
4. ✅ Create Traefik middleware to inject X-Forwarded-Proto headers
5. ✅ Set Require SSL to "none" for flexible internal/external access
6. ✅ Use simple alphanumeric passwords to avoid authentication issues

### DON'T:
1. ❌ Use `KC_HOSTNAME_URL` environment variable (v1/deprecated)
2. ❌ Use `KC_PROXY: edge` (deprecated in Keycloak 22+)
3. ❌ Assume YAML changes auto-apply to running pods (always restart deployment)
4. ❌ Use Crunchy-generated passwords with special characters without URL encoding
5. ❌ Skip setting Frontend URL in admin UI
6. ❌ Include `:8080` or port numbers in public URLs

---

## Why This Configuration Matters

**The Token Validation Flow:**

1. User logs in via browser → Gets token from Keycloak (external HTTPS query)
2. Dashboard sends token to gateway → Gateway validates with Keycloak (internal HTTP query)
3. **If issuers don't match** → Gateway rejects token with "invalid auth token"
4. **If gateway returns plain text instead of JSON** → Dashboard crashes with JSONDecodeError → 500 error

**The Solution:**

Setting **Frontend URL in admin UI** forces Keycloak to return the same HTTPS issuer for BOTH internal and external queries, ensuring token validation succeeds.

---

## Troubleshooting Commands

**Check Keycloak configuration:**
```bash
kubectl exec -n default $(kubectl get pod -l app=keycloak -o name | cut -d/ -f2) -- \
  /opt/keycloak/bin/kc.sh show-config | grep hostname
```

**Check token issuer (internal query):**
```bash
kubectl exec gateway-pod -- wget -qO- http://keycloak:8080/authn/realms/inferx | grep token-service
```

**Check token issuer (external query):**
```bash
curl -s https://model-gateway.remodl.ai/authn/realms/inferx | jq -r '."token-service"'
```

Both should return the same URL (HTTPS, no `:8080`).

**Test gateway token validation:**
```bash
# Get valid token
TOKEN=$(curl -s -X POST "https://model-gateway.remodl.ai/authn/realms/inferx/protocol/openid-connect/token" \
  -d "client_id=infer_client" \
  -d "client_secret=<SECRET>" \
  -d "username=brian" \
  -d "password=123456" \
  -d "grant_type=password" | jq -r '.access_token')

# Test gateway endpoint
kubectl exec dashboard-pod -- curl -H "Authorization: Bearer $TOKEN" http://gateway:4000/apikey/

# Expected: [] (empty JSON array)
# NOT: "invalid auth token"
```

**Check database connectivity:**
```bash
kubectl exec keycloak-postgres-pod -- psql -U keycloak -d keycloak -c "SELECT count(*) FROM client WHERE client_id='infer_client';"

# Expected: count = 1
```

---

## Related Documentation

- Keycloak Official Docs: https://www.keycloak.org/docs/latest/server_admin/
- Traefik Middleware: https://doc.traefik.io/traefik/middlewares/overview/
- InferX Service Deployment: `inferx-service-deployment-guide.md`
- K3s Hybrid Cloud Setup: `K3S-hybrid-cloud-setup-guide.md`

---

## Quick Reference

**Admin Console:** `https://model-gateway.remodl.ai/authn`
**Realm:** `inferx` (lowercase)
**Client:** `infer_client`
**Frontend URL:** `https://model-gateway.remodl.ai/authn` (set in admin UI)
**Require SSL:** `none`
**Valid Redirects:** `https://model-gateway.remodl.ai/demo/*`

**Critical Environment Variables:**
- `KC_PROXY_HEADERS: xforwarded` ✅
- `KC_HOSTNAME: model-gateway.remodl.ai` ✅
- `KC_HOSTNAME_STRICT: false` ✅
- `KC_HOSTNAME_URL` ❌ (DO NOT USE)
