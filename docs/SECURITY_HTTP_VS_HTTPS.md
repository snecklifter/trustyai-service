# Why KServe Logger Uses HTTP Instead of HTTPS

**TL;DR:** For **cluster-internal communication** between KServe logger and TrustyAI service, HTTP is used because:
1. Traffic never leaves the cluster (secure by network isolation)
2. RHOAI 3.4.0 KServe logger doesn't support HTTPS for internal sinks
3. External access uses HTTPS via kube-rbac-proxy
4. This is a deliberate design choice, not a security issue

---

## Architecture Overview

### Dual-Protocol Design

The TrustyAI Python service implements a **dual HTTP/HTTPS** architecture:

**From `src/main.py:449-464`:**
```python
if tls_config:
    # HTTPS on bind (external access)
    config.bind = [f"{host_https}:{ssl_port}"]  # Port 4443
    config.certfile = tls_config["ssl_certfile"]
    config.keyfile = tls_config["ssl_keyfile"]
    # HTTP on insecure_bind (health probes and kube-rbac-proxy)
    config.insecure_bind = [f"{host_http}:{http_port}"]  # Port 8080
else:
    # HTTP only on bind (no TLS available)
    config.bind = [f"{host_http}:{http_port}"]  # Port 8080
```

### Port Usage

| Port | Protocol | Purpose | Accessible From |
|------|----------|---------|-----------------|
| **8080** | HTTP | Health probes, cluster-internal traffic, KServe logger | Cluster-internal only |
| **4443** | HTTPS | External access via kube-rbac-proxy | External (with proper RBAC) |

---

## Why HTTP for KServe Logger?

### 1. Cluster-Internal Communication is Already Secure

**Network Isolation:**
- KServe logger runs in the same namespace as TrustyAI
- Communication is `Pod → Service → Pod` within the same Kubernetes cluster
- Traffic never leaves the cluster network
- Kubernetes Network Policies can further restrict access

**From test code** (`opendatahub-tests/tests/ai_safety/trustyai_service/trustyai_service_utils.py:398-399`):
```python
# RHOAI 3.4.0: Logger always uses HTTP, not HTTPS
scheme = "http"
```

This is **intentional and documented behavior** for RHOAI 3.4.0.

### 2. KServe Logger Design

The KServe logger component in RHOAI 3.4.0:
- Sends inference payloads to a configured sink URL
- Uses HTTP for cluster-internal sinks
- Would require CA bundle configuration for HTTPS (see `conftest.py:125-127`)
- Adds operational complexity without security benefit for internal traffic

**Logger configuration** (`conftest.py:118-128`):
```python
logger_config = {
    "image": storage_initializer_image,
    "memoryRequest": "100Mi",
    "memoryLimit": "1Gi",
    "cpuRequest": "100m",
    "cpuLimit": "1",
    "defaultUrl": "http://default-broker",  # HTTP for internal
    "caBundle": "kserve-logger-ca-bundle",  # Available but not required
    "caCertFile": "service-ca.crt",
    "tlsSkipVerify": False,
}
```

### 3. External Access is HTTPS

**The security model:**
```
External User
    ↓ HTTPS (TLS)
kube-rbac-proxy (port 443)
    ↓ HTTP (cluster-internal)
TrustyAI Service (port 8080)
```

**Kubernetes patterns:**
- External traffic terminates TLS at the proxy layer
- Internal traffic uses HTTP for performance and simplicity
- This is **standard Kubernetes practice** (e.g., Ingress → Service → Pod)

### 4. Health Probes Require HTTP

Kubernetes liveness/readiness probes need to access:
- `/q/health/live`
- `/q/health/ready`

These probes run from the kubelet on the node, which:
- Cannot easily provide client certificates
- Should use lightweight HTTP checks
- Run frequently (every 10s typically)

**From `src/main.py:455-456`:**
```python
# HTTP on insecure_bind (health probes and kube-rbac-proxy)
config.insecure_bind = [f"{host_http}:{http_port}"]
```

---

## Security Considerations

### ✅ What's Protected

1. **External API access**: HTTPS via kube-rbac-proxy with RBAC
2. **Authentication**: ServiceAccount tokens required
3. **Network isolation**: Kubernetes network policies
4. **Data at rest**: Encrypted storage (MariaDB with TLS, or encrypted PVCs)

### ⚠️ What's Not Encrypted

1. **Cluster-internal traffic**: HTTP between pods in same namespace
   - This includes: KServe logger → TrustyAI, Prometheus → TrustyAI
   - **Mitigation**: Network isolation, namespace boundaries

### 🔐 When to Use HTTPS Internally

**Use mTLS (mutual TLS) for internal traffic when:**
- Multi-tenant clusters with untrusted workloads
- Compliance requirements (PCI-DSS, HIPAA, etc.)
- Service mesh deployment (Istio, Linkerd)
- Cross-namespace communication

**For TrustyAI in RHOAI:**
- Single-tenant namespace model
- Trusted workloads only
- **HTTP for internal traffic is acceptable**

---

## Could We Use HTTPS for Logger?

### Technical Feasibility: YES

**Requirements:**
1. TrustyAI service needs TLS certificates (already supported!)
2. Logger needs to trust the CA (ConfigMap already exists: `kserve-logger-ca-bundle`)
3. Update logger URL from `http://` to `https://`
4. Point to HTTPS port 4443 instead of HTTP port 8080

**Configuration changes needed:**
```python
# In opendatahub-tests
scheme = "https"  # Change from "http"
port = 4443       # Change from 8080
url = f"{scheme}://{trustyai_service.name}.{isvc.namespace}.svc.cluster.local:{port}"
```

### Should We? Probably Not.

**Reasons to keep HTTP:**
1. ✅ **Simpler deployment**: No certificate management for internal traffic
2. ✅ **Better performance**: No TLS handshake overhead (10-30ms per connection)
3. ✅ **Easier debugging**: Can inspect traffic with `tcpdump` if needed
4. ✅ **Follows Kubernetes patterns**: Most internal traffic is HTTP
5. ✅ **Already documented**: RHOAI 3.4.0 design decision

**Reasons to switch to HTTPS:**
1. ⚠️ **Compliance requirements**: Some regulations require encryption in transit
2. ⚠️ **Defense in depth**: Extra layer even if not strictly necessary
3. ⚠️ **Future-proofing**: Multi-namespace deployments might need it

---

## Comparison: Java vs Python Service

### Java TrustyAI Service

- Also accepts HTTP on port 8080 for internal traffic
- Also uses HTTPS via kube-rbac-proxy for external access
- Same dual-protocol pattern

### Python TrustyAI Service

- **Identical behavior**: HTTP internal, HTTPS external
- **Advantage**: Explicitly documented in code comments
- **Advantage**: Configurable TLS paths via environment variables

---

## Environment Variables for TLS

**To enable HTTPS (port 4443):**
```bash
# Provide TLS certificates
TLS_CERT_FILE=/etc/tls/internal/tls.crt
TLS_KEY_FILE=/etc/tls/internal/tls.key

# Optional: customize ports
HTTP_PORT=8080   # Cluster-internal
SSL_PORT=4443    # External via kube-rbac-proxy
```

**To disable HTTPS (HTTP only):**
```bash
# Simply don't mount certificates
# Service will log: "TLS certificates not found - running HTTP only"
```

---

## Recommendations

### For Current Deployment (RHOAI 3.4.0)

**✅ Keep using HTTP** for KServe logger → TrustyAI:
- URL: `http://trustyai-service.{namespace}.svc.cluster.local:8080`
- Matches RHOAI design decisions
- Simpler operational model
- No security downside for cluster-internal traffic

### For Future Enhancements

**Consider HTTPS** if:
1. Compliance requires encryption in transit
2. Multi-namespace deployments become common
3. Service mesh (Istio) is deployed (would be automatic)

### For Fix Implementation

**Immediate fix** (this blocks tests):
```python
# opendatahub-tests/tests/ai_safety/trustyai_service/trustyai_service_utils.py:399
scheme = "http"
port = ":8080"  # ADD THIS - currently missing!

# Line 433
url = f"{scheme}://{trustyai_service.name}.{isvc.namespace}.svc.cluster.local{port}"
```

**Optional future enhancement**:
```python
# Support both HTTP and HTTPS based on TrustyAI service configuration
# Query TrustyAI service at runtime to detect which ports are open
# Use HTTPS if port 4443 is available, HTTP otherwise
```

---

## References

**Code locations:**
- `src/main.py:408-474` - TLS configuration and dual-bind setup
- `src/main.py:455-456` - HTTP for health probes and internal traffic
- `CLAUDE.md:160-162` - Environment variable documentation
- `README.md:68-84` - TLS support documentation

**Test infrastructure:**
- `opendatahub-tests/tests/ai_safety/trustyai_service/trustyai_service_utils.py:398-399` - HTTP scheme for logger
- `opendatahub-tests/tests/ai_safety/trustyai_service/conftest.py:118-128` - Logger configuration

**RHOAI documentation:**
- Logger always uses HTTP in RHOAI 3.4.0 (documented in test code)

---

## Conclusion

**Using HTTP for cluster-internal KServe logger traffic is:**
1. ✅ **Secure** - traffic never leaves the cluster
2. ✅ **Standard** - follows Kubernetes best practices
3. ✅ **Documented** - RHOAI 3.4.0 design decision
4. ✅ **Practical** - simpler than internal mTLS
5. ✅ **Compatible** - matches Java service behavior

**The current issue is NOT about HTTP vs HTTPS**, it's about the **missing port number** (`:8080`).

**Fix the port first, consider HTTPS later if compliance requires it.**
