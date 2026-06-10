# Logger Issue Workarounds - No Operator Changes Required

**Goal:** Fix logger integration without modifying the TrustyAI operator  
**Status:** ✅ **MULTIPLE WORKAROUNDS AVAILABLE**

---

## Workaround 1: Change Python Service to Listen on Port 80 (EASIEST)

### Overview

Change the Python service to listen on port 80 instead of 8080 using the `HTTP_PORT` environment variable.

### Pros
- ✅ **No operator changes required**
- ✅ **No code changes required** (just env var)
- ✅ **Matches operator's Service port 80**
- ✅ **Quick fix** - can be deployed immediately

### Cons
- ⚠️ Requires container to run with `CAP_NET_BIND_SERVICE` capability
- ⚠️ Non-standard (most Kubernetes services use >1024 ports)

### Implementation

#### Option A: Environment Variable Only (if container has capability)

**Update TrustyAI deployment:**
```yaml
spec:
  template:
    spec:
      containers:
      - name: trustyai-service
        env:
        - name: HTTP_PORT
          value: "80"  # ← Change from 8080 to 80
```

**Apply:**
```bash
oc set env deployment/trustyai-service HTTP_PORT=80 -n {namespace}
```

#### Option B: Add Capability to Container

**Update deployment with securityContext:**
```yaml
spec:
  template:
    spec:
      containers:
      - name: trustyai-service
        env:
        - name: HTTP_PORT
          value: "80"
        securityContext:
          capabilities:
            add:
            - NET_BIND_SERVICE  # ← Allow binding to port 80
```

**Apply:**
```bash
# Patch deployment
oc patch deployment trustyai-service -n {namespace} --type=json -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/env/-",
    "value": {"name": "HTTP_PORT", "value": "80"}
  },
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/securityContext",
    "value": {"capabilities": {"add": ["NET_BIND_SERVICE"]}}
  }
]'
```

### Verification

```bash
# Check pod is listening on port 80
POD=$(oc get pod -n {namespace} -l app.kubernetes.io/name=trustyai-service -o name | head -1)
oc exec -n {namespace} $POD -- netstat -tlnp | grep 80

# Expected output:
# tcp  0  0.0.0.0:80  0.0.0.0:*  LISTEN
```

### Rollback

```bash
# Remove the env var (reverts to default 8080)
oc set env deployment/trustyai-service HTTP_PORT- -n {namespace}
```

---

## Workaround 2: Multi-Port Binding (RECOMMENDED)

### Overview

Make the Python service listen on **both port 80 AND port 8080** simultaneously.

### Pros
- ✅ **Backwards compatible** with both configurations
- ✅ **Works regardless of Service port**
- ✅ **Future-proof** - handles operator changes
- ✅ **No capability required** if we only bind 80 with capability

### Cons
- ⚠️ Requires code change to `src/main.py`
- ⚠️ Uses more resources (two listeners)

### Implementation

**Update `src/main.py:460-464`:**

```python
else:
    # HTTP only on bind (no TLS available)
    # Bind to both 8080 (standard) and 80 (operator default) for compatibility
    additional_port = int(os.getenv("ADDITIONAL_HTTP_PORT", "80"))
    config.bind = [f"{host_http}:{http_port}", f"{host_http}:{additional_port}"]
    logger.info("Binding HTTP on %s:%s (primary)", host_http, http_port)
    logger.info("Binding HTTP on %s:%s (compatibility)", host_http, additional_port)
    logger.info("TLS certificates not found - running HTTP only")
```

**With TLS, also bind both:**

```python
if tls_config:
    # HTTPS on bind (external access)
    config.bind = [f"{host_https}:{ssl_port}"]
    config.certfile = tls_config["ssl_certfile"]
    config.keyfile = tls_config["ssl_keyfile"]
    # HTTP on insecure_bind (health probes and kube-rbac-proxy)
    # Bind to both ports for compatibility
    additional_port = int(os.getenv("ADDITIONAL_HTTP_PORT", "80"))
    config.insecure_bind = [f"{host_http}:{http_port}", f"{host_http}:{additional_port}"]
    logger.info("Binding HTTPS on %s:%s for direct access", host_https, ssl_port)
    logger.info("Binding HTTP on %s:%s and %s:%s for health probes", 
                host_http, http_port, host_http, additional_port)
    logger.info("TrustyAI service running with dual HTTP/HTTPS protocol support")
```

**Still needs capability for port 80:**

```yaml
securityContext:
  capabilities:
    add:
    - NET_BIND_SERVICE
```

### Verification

```bash
# Check both ports are listening
oc exec -n {namespace} $POD -- netstat -tlnp | grep -E '80|8080'

# Expected:
# tcp  0.0.0.0:80    0.0.0.0:*  LISTEN
# tcp  0.0.0.0:8080  0.0.0.0:*  LISTEN
```

---

## Workaround 3: Add Port 8080 to Kubernetes Service (CLEANEST)

### Overview

**Manually add port 8080 to the Kubernetes Service** created by the operator.

### Pros
- ✅ **No code changes**
- ✅ **No capability required**
- ✅ **Cleanest solution**
- ✅ **No security implications**
- ✅ **Python service keeps standard port 8080**

### Cons
- ⚠️ Manual change (not managed by operator)
- ⚠️ Will be overwritten if operator reconciles

### Implementation

```bash
# Edit the Service directly
oc edit svc trustyai-service -n {namespace}
```

**Add the additional port:**

```yaml
spec:
  ports:
  - name: http
    port: 80          # ← Existing (operator-managed)
    targetPort: 8080
    protocol: TCP
  - name: http-alt    # ← ADD THIS
    port: 8080        # ← ADD THIS
    targetPort: 8080  # ← ADD THIS
    protocol: TCP     # ← ADD THIS
```

**Or patch it:**

```bash
oc patch svc trustyai-service -n {namespace} --type=json -p='[
  {
    "op": "add",
    "path": "/spec/ports/-",
    "value": {
      "name": "http-alt",
      "port": 8080,
      "targetPort": 8080,
      "protocol": "TCP"
    }
  }
]'
```

### Update Logger URL in Test Config

**In opendatahub-tests repository:**

File: `tests/ai_safety/trustyai_service/trustyai_service_utils.py`

**Line 433:**
```python
# Change from:
== f"{scheme}://{trustyai_service.name}.{isvc.namespace}.svc.cluster.local"

# To:
== f"{scheme}://{trustyai_service.name}.{isvc.namespace}.svc.cluster.local:8080"
```

### Verification

```bash
# Check both ports are exposed
oc get svc trustyai-service -n {namespace} -o jsonpath='{.spec.ports[*].port}'
# Expected: 80 8080

# Test both ports work
oc exec -n {namespace} {isvc-pod} -- curl -v http://trustyai-service:80/
oc exec -n {namespace} {isvc-pod} -- curl -v http://trustyai-service:8080/
```

### Persistence

**Problem:** Operator may overwrite this change during reconciliation.

**Solutions:**

1. **Add annotation to prevent reconciliation:**
   ```yaml
   metadata:
     annotations:
       trustyai.opendatahub.io/managed: "false"  # May or may not work
   ```

2. **Use a MutatingWebhook** to inject the port on Service creation

3. **Monitor and reapply:**
   ```bash
   # Watch for changes and reapply
   while true; do
     oc get svc trustyai-service -o jsonpath='{.spec.ports[*].port}' | grep -q 8080 || \
       oc patch svc trustyai-service --type=json -p='[{"op":"add","path":"/spec/ports/-","value":{"name":"http-alt","port":8080,"targetPort":8080,"protocol":"TCP"}}]'
     sleep 60
   done
   ```

4. **Kustomize overlay** (if using GitOps):
   ```yaml
   # kustomization.yaml
   patches:
   - target:
       kind: Service
       name: trustyai-service
     patch: |-
       - op: add
         path: /spec/ports/-
         value:
           name: http-alt
           port: 8080
           targetPort: 8080
           protocol: TCP
   ```

---

## Workaround 4: Use Service Name with Explicit Port in Tests

### Overview

Keep everything as-is, but configure tests to use explicit port in logger URL.

### Pros
- ✅ **No operator changes**
- ✅ **No code changes to Python service**
- ✅ **Only test configuration changes**

### Cons
- ⚠️ Requires operator to accept logger URL with port
- ⚠️ Assumes port 80→8080 forwarding works (may not)

### Implementation

**Requires investigating where logger URL is set:**

The logger URL is likely set by:
1. TrustyAI CR spec
2. Operator internal logic
3. Test fixtures

**If it's in test fixtures:**

Update wherever ISVC logger configuration is set to:
```python
logger_url = f"http://trustyai-service.{namespace}.svc.cluster.local:80"
```

**This may not work** if the underlying issue is that port 80→8080 forwarding is broken.

---

## Comparison: Workarounds Ranked

| Workaround | Difficulty | Reliability | Persistence | Security |
|------------|-----------|-------------|-------------|----------|
| **1. Change to port 80** | Easy | ✅ High | ✅ Permanent | ⚠️ Needs capability |
| **2. Multi-port binding** | Medium | ✅ High | ✅ Permanent | ⚠️ Needs capability |
| **3. Add port to Service** | Easy | ✅ High | ⚠️ Manual | ✅ No issues |
| **4. Explicit port in tests** | Easy | ❓ Unknown | ✅ Permanent | ✅ No issues |

---

## Recommended Approach

### For Immediate Testing (Quick Fix)

**Use Workaround 3: Add port 8080 to Service manually**

```bash
# 1. Add port to Service
oc patch svc trustyai-service -n {namespace} --type=json -p='[
  {
    "op": "add",
    "path": "/spec/ports/-",
    "value": {"name": "http-alt", "port": 8080, "targetPort": 8080, "protocol": "TCP"}
  }
]'

# 2. Update test to use :8080 in logger URL
# (in opendatahub-tests repository)
```

**Time to implement:** 5 minutes  
**Risk:** Low (can be easily reverted)

### For Production Deployment (Permanent Fix)

**Use Workaround 2: Multi-port binding**

1. Update `src/main.py` to bind both 80 and 8080
2. Add `NET_BIND_SERVICE` capability to deployment
3. Rebuild and deploy container image

**Time to implement:** 1-2 hours  
**Risk:** Low (backwards compatible)

### For Simplest Solution (Acceptable Trade-off)

**Use Workaround 1: Change to port 80**

1. Set `HTTP_PORT=80` environment variable
2. Add `NET_BIND_SERVICE` capability

**Time to implement:** 10 minutes  
**Risk:** Low, but non-standard

---

## Implementation Steps for Quick Fix (Workaround 3)

```bash
# 1. Add port 8080 to Service
NAMESPACE="test-drift-pvc"  # or actual namespace

oc patch svc trustyai-service -n $NAMESPACE --type=json -p='[
  {
    "op": "add",
    "path": "/spec/ports/-",
    "value": {
      "name": "http-alt",
      "port": 8080,
      "targetPort": 8080,
      "protocol": "TCP"
    }
  }
]'

# 2. Verify Service has both ports
oc get svc trustyai-service -n $NAMESPACE -o yaml | grep -A3 "ports:"

# Expected output:
#   ports:
#   - name: http
#     port: 80
#     ...
#   - name: http-alt
#     port: 8080
#     ...

# 3. Test port 8080 works
ISVC_POD=$(oc get pod -n $NAMESPACE -l serving.kserve.io/inferenceservice=gaussian-credit-model -o name | head -1)
oc exec -n $NAMESPACE $ISVC_POD -c kserve-container -- \
  curl -v http://trustyai-service:8080/

# Expected: {"message": "Welcome to TrustyAI Explainability Service"}

# 4. Update test configuration (in opendatahub-tests repo)
# File: tests/ai_safety/trustyai_service/trustyai_service_utils.py
# Line 433: Add :8080 to the URL

# 5. Run test
cd /Users/sudsinha/Repositories/2_midstream/opendatahub-tests
# (run appropriate test)
```

---

## Avoiding Capability Requirement

### Use iptables Redirect (Advanced)

**Add init container** to redirect port 80 → 8080 using iptables:

```yaml
initContainers:
- name: port-redirect
  image: registry.access.redhat.com/ubi9/ubi-minimal
  command:
  - sh
  - -c
  - |
    iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
  securityContext:
    capabilities:
      add:
      - NET_ADMIN  # Required for iptables
```

**Pros:**
- Main container doesn't need capability
- Transparent redirect

**Cons:**
- Requires `NET_ADMIN` capability on init container
- More complex
- Init container must run as privileged

---

## Conclusion

**Best immediate workaround:** **Workaround 3** - Add port 8080 to Service manually

- ✅ No code changes
- ✅ No capability required  
- ✅ Can be tested immediately
- ⚠️ May need to be reapplied if operator reconciles

**Best long-term workaround:** **Workaround 2** - Multi-port binding in code

- ✅ Permanent solution
- ✅ Backwards compatible
- ✅ Survives operator changes
- ⚠️ Requires capability for port 80

**You can fix this issue completely without touching the operator!**
