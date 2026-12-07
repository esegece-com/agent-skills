# TsgcWSAPIKeyManager

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_APIKeyManager

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcWSAPIKeyManager provides full-lifecycle management for API keys issued by sgcWebSockets servers.

TsgcWSAPIKeyManager provides full-lifecycle management for API keys issued by sgcWebSockets servers. It generates cryptographically random keys with a configurable human-readable prefix, hashes them at rest with SHA-256, SHA-512 or Bcrypt, validates incoming requests by header or query string, rotates keys with a configurable grace period, revokes and renews keys, enforces scope-based authorization, maintains a persistent audit log and supports an optional IP allowlist. Keys are stored in memory or in an encrypted file that survives restarts.

The manager attaches to TsgcWebSocketHTTPServer and TsgcWSServer_HTTPAPI through the **APIKeyManager** property. Because the server’s automatic hooks only see the peer IP, actual request authentication is performed by calling **IsRequestAuthorized** from the server’s OnConnect event — this gives access to the full HTTP header block and the URL/query string so the configured **X-API-Key** header (or query parameter) can be parsed, validated and, if requested, matched against a required scope.

**Quick Start**

**1.** Drop a **TsgcWSAPIKeyManager** component on the form.

**2.** Configure Generation (prefix, length), Hashing (algorithm, salt) and Validation (header name, IP allowlist, FailClosed). See the per-section documentation below.

**3.** Assign the manager to a server component:

sgcWebSocketHTTPServer1.APIKeyManager := sgcWSAPIKeyManager1;

**4.** Wire the server’s OnConnect to call **IsRequestAuthorized** using the connection’s headers, URL and IP. Disconnect the client when it returns False.

**5.** Issue the first key for a customer and deliver the plaintext value to them exactly once — only the hashed form remains in storage afterwards.

**Top-level Properties**

**What it does:** Master switch for the whole component. When Enabled is False every public method short-circuits to "allowed" and the server auto-hooks become no-ops, so the key manager is effectively bypassed.

**When to use it:** Temporarily disable key enforcement during a controlled maintenance window or a staging deployment without unassigning the component from the server. Re-enable it when the change is done — no keys are lost, no scopes change, and the audit log keeps running the moment you flip it back on.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | True | Master switch. When False, ValidateKey / IsRequestAuthorized always return True and server auto-hooks become no-ops. |

```csharp
    apiKeyManager.Enabled = true;
```

**Generation**

**What it does:** Controls how the plaintext key string is built by IssueKey. The key is a KeyPrefix followed by KeyLength random characters drawn from Charset. When IncludeChecksum is True a short checksum is appended so malformed keys can be rejected cheaply before a hash lookup.

**When to use it:** Branded keys for your SaaS — use `sgc_live_aB3…` in production and `sgc_test_…` on the staging cluster. The prefix makes it trivial for support staff to spot which environment a leaked key belongs to and for log scrubbers to redact it.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | True | When False, IssueKey raises instead of generating a new key. |
| KeyPrefix | string | ‘’ | Human-readable prefix prepended to the random body (for example `sgc_live_`). |
| KeyLength | Integer | 32 | Number of random characters in the body of the key. |
| Charset | string | A-Za-z0-9 | Alphabet used to generate the random body. Defaults to URL-safe alphanumerics when empty. |
| IncludeChecksum | Boolean | False | When True appends a short checksum suffix so obviously malformed keys can be rejected without a hash lookup. |

```csharp
    // Branded production keys: sgc_live_aB3...
    apiKeyManager.Generation.Enabled = true;
    apiKeyManager.Generation.KeyPrefix = "sgc_live_";
    apiKeyManager.Generation.KeyLength = 32;
    apiKeyManager.Generation.IncludeChecksum = true;
```

**Storage**

**What it does:** Controls where hashed keys and the audit log live. kstMemory keeps everything in-process (cleared on shutdown). kstFile persists to FileName, optionally encrypted with EncryptionKey, and re-saves every AutoSaveSeconds seconds. kstCustom lets you implement your own SaveToFile / LoadFromFile hooks.

**When to use it:** Keep keys in memory during development for fast iteration. Switch to kstFile with EncryptAtRest := True for production so keys survive a server restart and are never exposed as plaintext on disk.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| StorageType | TsgcAPIKeyStorageType | kstMemory | kstMemory (volatile), kstFile (persist to FileName) or kstCustom (user-provided SaveToFile / LoadFromFile). |
| FileName | string | ‘’ | File path used by SaveToFile / LoadFromFile when StorageType is kstFile. |
| EncryptAtRest | Boolean | False | When True encrypts the key store on disk using EncryptionKey. |
| EncryptionKey | string | ‘’ | Secret used to encrypt the persisted key file. Must be supplied when EncryptAtRest is True. |
| AutoSaveSeconds | Integer | 0 | When > 0 the manager re-saves the key store to disk every AutoSaveSeconds seconds. |

```csharp
    // Production: encrypted file that survives restarts, auto-saved every 60s
    apiKeyManager.Storage.StorageType = StorageType.File;
    apiKeyManager.Storage.FileName = "apikeys.dat";
    apiKeyManager.Storage.EncryptAtRest = true;
    apiKeyManager.Storage.EncryptionKey = "my-very-secret-master-key";
    apiKeyManager.Storage.AutoSaveSeconds = 60;
    apiKeyManager.LoadFromFile("apikeys.dat");
```

**Hashing**

**What it does:** Plaintext keys are never persisted. IssueKey hashes the generated key using Algorithm with an optional Salt and Iterations count; ValidateKey rehashes the incoming value and performs a constant-time comparison against the stored digest.

**When to use it:** Never store plaintext. SHA-256 is the sensible default for most deployments. Use SHA-512 for higher-security profiles (FIPS 140-2 Level 3). Use Bcrypt when you need deliberate key-stretching — slower validation but dramatically harder offline brute-force of a leaked key store.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Algorithm | TsgcAPIKeyHashAlgorithm | khaSHA256 | Hash function used for at-rest storage: khaSHA256, khaSHA512 or khaBcrypt. |
| Salt | string | ‘’ | Static salt mixed into every hash. Change invalidates all existing keys. |
| Iterations | Integer | 1 | Number of hashing rounds. Increase for key-stretching at the cost of validation latency. |

```csharp
    // SHA-512 with a static salt and 10k iterations for key stretching
    apiKeyManager.Hashing.Algorithm = HashAlgorithm.SHA512;
    apiKeyManager.Hashing.Salt = "my-salt";
    apiKeyManager.Hashing.Iterations = 10000;
```

**Scopes**

**What it does:** Catalog of allowed scope strings. When Enabled is True every scope attached to an issued key must exist in this list; unknown scopes are rejected. Individual catalog entries can be disabled without deleting them. ValidateKey / IsRequestAuthorized can require a specific scope per request.

**When to use it:** Fine-grained permissions. One customer’s key carries `read:orders` only and will be rejected on a write endpoint. A partner integration receives `read:orders` + `write:shipments` but never `admin:*`. Each request presents a scope hint and the manager enforces it consistently.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | True | Enables scope enforcement. When False, scope parameters are ignored. |
| Scopes | TCollection | empty | Collection of TsgcAPIKeyScopeItem entries defining the allowed scopes. |

Each **TsgcAPIKeyScopeItem** exposes:

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Name | string | ‘’ | Scope identifier (for example `read:orders`). Case-sensitive. |
| Description | string | ‘’ | Human-readable description shown in the object inspector and admin UIs. |
| Enabled | Boolean | True | Disables this scope without deleting it. Disabled scopes never satisfy HasScope. |

```csharp
    apiKeyManager.Scopes.Enabled = true;

    var scopeRead = apiKeyManager.Scopes.Scopes.Add();
    scopeRead.Name = "read:orders";
    scopeRead.Description = "List and read order history";

    var scopeWrite = apiKeyManager.Scopes.Scopes.Add();
    scopeWrite.Name = "write:shipments";
    scopeWrite.Description = "Create and update shipment records";
```

**Rotation**

**What it does:** Makes key rotation transparent. RotateKey issues a fresh key for the same owner and scopes and marks the old one kksRotated. During the GracePeriodSec window both keys validate so the customer can swap without downtime. When AutoRotateDays is > 0 keys older than that threshold are rotated by the background sweep; NotifyBeforeExpirySec fires OnKeyExpired early so you can email the customer.

**When to use it:** A customer reports their key was leaked but their integration is still live. Rotate the key: they receive a new one, the old one keeps working for 24 hours so they can roll it through their infrastructure, then the old one is invalidated automatically.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables rotation features (grace period and auto-rotate sweep). |
| GracePeriodSec | Integer | 86400 | Seconds the previous key stays valid after RotateKey. Default is 24 hours. |
| AutoRotateDays | Integer | 0 | When > 0 the background sweep rotates keys older than this many days. |
| NotifyBeforeExpirySec | Integer | 604800 | Fires OnKeyExpired this many seconds before a key actually expires. Default is 7 days. |

```csharp
    // 24h grace period, auto-rotate keys older than 90 days, notify 7 days ahead
    apiKeyManager.Rotation.Enabled = true;
    apiKeyManager.Rotation.GracePeriodSec = 86400;
    apiKeyManager.Rotation.AutoRotateDays = 90;
    apiKeyManager.Rotation.NotifyBeforeExpirySec = 7 * 86400;
```

**Expiration**

**What it does:** Controls how issued keys age out. DefaultTTLSec is applied to IssueKey when the caller passes 0 as ExpiresInSec. EnforceExpiry toggles whether expired keys are rejected. CheckIntervalSec controls how often the background sweep scans for expired entries, fires OnKeyExpired and updates Stats.

**When to use it:** Partner integration keys must expire after 90 days — partners have to re-sign the agreement and fetch a new key. Setting DefaultTTLSec to 90×86400 means every IssueKey call respects that policy unless the caller explicitly overrides it.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| DefaultTTLSec | Integer | 0 | Default time-to-live for newly issued keys in seconds. 0 means never expires. |
| EnforceExpiry | Boolean | True | When True ValidateKey rejects keys whose ExpiresAt is in the past. |
| CheckIntervalSec | Integer | 60 | How often the background sweep scans for expired keys and fires OnKeyExpired. |

```csharp
    // Partner keys expire after 90 days, enforced strictly, swept every minute
    apiKeyManager.Expiration.DefaultTTLSec = 90 * 86400;
    apiKeyManager.Expiration.EnforceExpiry = true;
    apiKeyManager.Expiration.CheckIntervalSec = 60;
```

**RateLimit**

**What it does:** Stores per-key rate-limit defaults (max requests per window) alongside each key. These values are informational hints that a TsgcWSRateLimiter instance can read through the PerAPIKey scope to apply tier-appropriate throttling — the API key manager itself does not throttle traffic.

**When to use it:** Tiered SaaS. Free-tier customers are provisioned at 100 req/hour, Pro-tier at 10,000 req/hour, Enterprise at 1,000,000 req/hour. Configure DefaultMaxRequests / DefaultWindowSec on the API key manager and pair it with TsgcWSRateLimiter.PerAPIKey so the rate limiter reads the per-key budget automatically.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables per-key rate-limit metadata alongside each issued key. |
| DefaultMaxRequests | Integer | 100 | Default maximum requests per window assigned to new keys. |
| DefaultWindowSec | Integer | 60 | Default window size in seconds associated with DefaultMaxRequests. |

```csharp
    // Default tier: 100 requests per hour per API key
    apiKeyManager.RateLimit.Enabled = true;
    apiKeyManager.RateLimit.DefaultMaxRequests = 100;
    apiKeyManager.RateLimit.DefaultWindowSec = 3600;
    // Pair with TsgcWSRateLimiter.PerAPIKey for actual throttling
```

**Audit**

**What it does:** Records every key-lifecycle action (issued, validated, revoked, rotated, expired, scope granted/revoked, validation failed) to the in-memory ring buffer and, when LogFile is set, appends the same entries to a file. IncludeIP records the requester’s IP; IncludePayload captures additional details. RetentionDays prunes older entries; MaxMemoryEntries caps the ring buffer.

**When to use it:** Compliance requirement: every key operation must be logged and retained for 12 months. Enable audit with LogFile pointing at your SIEM drop zone and RetentionDays set to 365. OnAuditEvent fires for every entry so you can also ship them to a message bus.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | True | Enables the audit log. When False no entries are recorded and OnAuditEvent never fires. |
| LogFile | string | ‘’ | Optional file path the audit log is appended to. |
| IncludeIP | Boolean | True | When True every entry records the requester’s IP. |
| IncludePayload | Boolean | False | When True the Details field of each audit entry carries additional context. |
| RetentionDays | Integer | 90 | Entries older than this many days are pruned by the background sweep. |
| MaxMemoryEntries | Integer | 10000 | Maximum number of entries kept in the in-memory ring buffer. |

```csharp
    // Compliance: 12-month retention, log to file, include IP + payload
    apiKeyManager.Audit.Enabled = true;
    apiKeyManager.Audit.LogFile = "apikeys-audit.log";
    apiKeyManager.Audit.IncludeIP = true;
    apiKeyManager.Audit.IncludePayload = true;
    apiKeyManager.Audit.RetentionDays = 365;
    apiKeyManager.Audit.MaxMemoryEntries = 50000;
```

**Validation**

**What it does:** Tells the manager how clients present their keys and under what conditions requests are accepted. HeaderName (default `X-API-Key`) and QueryParamName (default `api_key`) are the two places ExtractKeyFromHeaders / ExtractKeyFromQuery look. RequireHTTPS rejects plaintext traffic. IPAllowlist restricts keys to specific source IPs. FailClosed (default True) rejects any request the manager cannot positively authorize.

**When to use it:** Corporate-only API: require HTTPS for every request and restrict keys to the office egress CIDR range so even a leaked key cannot be abused from outside the corporate network.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| HeaderName | string | X-API-Key | HTTP header name used to read the incoming key. |
| QueryParamName | string | api_key | Query-string parameter used as fallback when the header is absent. |
| RequireHTTPS | Boolean | False | When True rejects every non-HTTPS request regardless of key validity. |
| IPAllowlist | TStringList | empty | When non-empty, only requests whose IP appears in the list are authorized. |
| FailClosed | Boolean | True | When True any request the manager cannot positively authorize is rejected. |

```csharp
    // Corporate API: HTTPS-only, allow only office egress IPs, fail closed
    apiKeyManager.Validation.HeaderName = "X-API-Key";
    apiKeyManager.Validation.QueryParamName = "api_key";
    apiKeyManager.Validation.RequireHTTPS = true;
    apiKeyManager.Validation.FailClosed = true;
    apiKeyManager.Validation.IPAllowlist.Add("203.0.113.10");
    apiKeyManager.Validation.IPAllowlist.Add("203.0.113.11");
```

**Stats**

**What it does:** Read-only counter object that exposes live statistics about the key store. All counters are updated atomically inside the component’s internal critical section.

**When to use it:** Live admin dashboard. Poll Stats from a TTimer and paint the current ActiveKeys / RevokedKeys / TotalValidations / TotalValidationFailures so operators can see authentication pressure in real time.

| **Property** | **Type** | **Description** |
| --- | --- | --- |
| TotalKeys | Int64 | Total number of keys ever issued by this manager instance. |
| ActiveKeys | Int64 | Number of keys currently in status kksActive. |
| RevokedKeys | Int64 | Number of keys currently in status kksRevoked. |
| ExpiredKeys | Int64 | Number of keys currently in status kksExpired. |
| TotalValidations | Int64 | Total number of ValidateKey / IsRequestAuthorized calls. |
| TotalValidationFailures | Int64 | Total number of validation calls that rejected the key. |
| LastIssuedAt | TDateTime | Timestamp of the most recent IssueKey call. |

```csharp
    // Poll from a Timer and update a dashboard
    private void StatsTimer_Tick(object sender, EventArgs e)
    {
        labelActive.Text = $"Active: {apiKeyManager.Stats.ActiveKeys}";
        labelRevoked.Text = $"Revoked: {apiKeyManager.Stats.RevokedKeys}";
        labelValidations.Text = $"Validations: {apiKeyManager.Stats.TotalValidations}";
        labelFailures.Text = $"Failures: {apiKeyManager.Stats.TotalValidationFailures}";
    }
```

**Events**

**OnKeyIssued:** Fired when a new key has been issued. Provides the owner, the raw plaintext key (last chance to observe it) and the scope array. Deliver the plaintext to the customer from this handler.

**OnKeyValidated:** Fired every time ValidateKey completes. Provides the key, a boolean aValid flag and a machine-readable reason string.

**OnKeyRevoked:** Fired when a key has been revoked. Provides the key and the revocation reason.

**OnKeyRotated:** Fired when a key has been rotated. Provides the old key and the new key so you can notify the customer.

**OnKeyExpired:** Fired by the background expiry sweep when a key’s ExpiresAt has elapsed (or NotifyBeforeExpirySec seconds earlier).

**OnValidation:** Final decision hook fired during ValidateKey. Set Allow := False and provide a Reason to reject an otherwise-valid key (custom business rules).

**OnAuditEvent:** Fired for every audit log entry. Provides the TsgcAPIKeyAuditEntry record (Timestamp, KeyPrefix, Action, IP, Details) — ideal for forwarding to an external SIEM.

**Public Methods**

| **Method** | **Description** |
| --- | --- |
| IssueKey(Owner, Scopes, ExpiresInSec) | Generates, hashes and stores a new key; returns the plaintext (only time it can be seen). Pass ExpiresInSec = 0 to inherit Expiration.DefaultTTLSec. |
| ValidateKey(Key, RequiredScope, IP) | Validates a raw key. Optionally enforces a required scope and records the requester’s IP. Returns True on success. |
| RevokeKey(Key, Reason) | Marks a key as revoked; subsequent ValidateKey calls return False. |
| RotateKey(OldKey, out NewKey) | Issues a new key for the same owner and scopes; the old key is marked kksRotated and honored during GracePeriodSec. |
| RenewKey(Key, NewExpiresInSec) | Extends the key’s expiration by the given number of seconds from now. |
| GetKeyInfo(Key) | Returns a TsgcAPIKeyInfo record with owner, scopes, status, timestamps and usage count. |
| GetKeysByOwner(Owner) | Returns hashed-key identifiers associated with the given owner. |
| ListScopes(Key) | Returns the scopes attached to a key. |
| IsExpired(Key) | Returns True if the key is past its expiry. |
| IsRevoked(Key) | Returns True if the key is revoked. |
| KeyExists(Key) | Returns True if the key is known (active, revoked or expired). |
| GrantScope(Key, Scope) | Adds a scope to an existing key. |
| RevokeScope(Key, Scope) | Removes a scope from an existing key. |
| HasScope(Key, Scope) | Returns True if the key carries the given scope. |
| GetAuditLog(Key, MaxEntries) | Returns audit entries; when Key is empty, returns entries for all keys. |
| ClearAuditLog(Key) | Clears the audit log for a specific key or (when empty) for all keys. |
| SaveToFile(FileName) | Persists keys and audit log to the given file (falls back to Storage.FileName when empty). |
| LoadFromFile(FileName) | Restores keys and audit log from file. |
| ExportKeys(Stream) | Stream-based export of keys and audit log. |
| ImportKeys(Stream) | Stream-based import of keys and audit log. |
| PurgeExpired | Removes all keys whose ExpiresAt is in the past. |
| Count | Returns the number of keys currently stored. |
| IsRequestAuthorized(Headers, QueryString, IP, RequiredScope) | One-shot authorization check: extracts the key from headers or query string, validates it and optionally enforces a scope. |
| ExtractKeyFromHeaders(Headers) | Parses the Validation.HeaderName value out of a raw HTTP header block. |
| ExtractKeyFromQuery(QueryString) | Parses the Validation.QueryParamName value out of a raw query string. |
| IsConnectionAllowed(IP) | Server hook: returns False when FailClosed is True and IPAllowlist is non-empty and IP is not listed. Called automatically. |
| IsMessageAllowed(IP, Message) | Server hook called automatically for every inbound message. IP-level no-op by default. |
| RegisterConnection(IP) | Tracks a new connection. Called automatically by the server. |
| UnregisterConnection(IP) | Releases tracking for a connection. Called automatically on disconnect. |

**Automatic Integration**

When assigned to a server’s APIKeyManager property, the component automatically:

- **On new connection:** The server calls IsConnectionAllowed(IP) which enforces the optional IPAllowlist when FailClosed is True (otherwise it is a no-op). RegisterConnection(IP) is invoked to track the live connection.
- **On message received:** The server calls IsMessageAllowed(IP, Message), also an IP-level no-op unless the allowlist rejects the IP. These hooks do not inspect HTTP headers, so API-key authentication is not performed here.
- **Request authorization (user must wire):** Call IsRequestAuthorized(Connection.HeadersRequest.Text, Connection.URL, Connection.IP, RequiredScope) from the server’s OnConnect event. This is the point where the raw HTTP headers are available, so this is where the X-API-Key header is extracted, validated and optionally scope-checked. Disconnect the connection when the function returns False.
- **Client side:** Set the X-API-Key header (or the configured HeaderName) from the client’s OnHandshake / OnBeforeConnect event so the server can read it during the HTTP upgrade.
- **On disconnect:** UnregisterConnection(IP) is called to release internal tracking.

**Complete Example**

```csharp
    // Enable and configure the API key manager
    server.APIKeyManager.Enabled = true;

    // Branded keys
    server.APIKeyManager.Generation.KeyPrefix = "sgc_live_";
    server.APIKeyManager.Generation.KeyLength = 32;

    // Persist to an encrypted file that survives restarts
    server.APIKeyManager.Storage.StorageType = StorageType.File;
    server.APIKeyManager.Storage.FileName = "apikeys.dat";
    server.APIKeyManager.Storage.EncryptAtRest = true;
    server.APIKeyManager.Storage.EncryptionKey = "master-secret";
    server.APIKeyManager.Storage.AutoSaveSeconds = 60;

    // SHA-256 with a static salt
    server.APIKeyManager.Hashing.Algorithm = HashAlgorithm.SHA256;
    server.APIKeyManager.Hashing.Salt = "my-salt";

    // Scope catalog
    server.APIKeyManager.Scopes.Enabled = true;
    var scopeRead = server.APIKeyManager.Scopes.Scopes.Add();
    scopeRead.Name = "read:orders";
    scopeRead.Description = "Read orders";
    var scopeWrite = server.APIKeyManager.Scopes.Scopes.Add();
    scopeWrite.Name = "write:orders";
    scopeWrite.Description = "Create orders";

    // 90-day default TTL and 24-hour rotation grace period
    server.APIKeyManager.Expiration.DefaultTTLSec = 90 * 86400;
    server.APIKeyManager.Rotation.Enabled = true;
    server.APIKeyManager.Rotation.GracePeriodSec = 86400;

    // Full audit log, 12-month retention
    server.APIKeyManager.Audit.Enabled = true;
    server.APIKeyManager.Audit.LogFile = "apikeys-audit.log";
    server.APIKeyManager.Audit.IncludeIP = true;
    server.APIKeyManager.Audit.RetentionDays = 365;

    // Validation: header-based, fail closed
    server.APIKeyManager.Validation.HeaderName = "X-API-Key";
    server.APIKeyManager.Validation.QueryParamName = "api_key";
    server.APIKeyManager.Validation.FailClosed = true;

    // Load previously saved keys and start the server
    server.APIKeyManager.LoadFromFile("apikeys.dat");
    server.Active = true;

    // Issue a new key for a customer (plaintext returned only here)
    string apiKey = server.APIKeyManager.IssueKey("customer-123",
        new[] { "read:orders", "write:orders" }, 30 * 86400);
    Console.WriteLine("Deliver to customer: " + apiKey);

    // Authorize every incoming connection in OnConnect
    server.OnConnect += (sender, e) =>
    {
        if (!server.APIKeyManager.IsRequestAuthorized(
              e.Connection.HeadersRequest.Text,
              e.Connection.URL, e.Connection.IP, "read:orders"))
            e.Connection.Disconnect();
    };

    // Rotate a leaked key (old one valid 24h during grace)
    string newKey;
    server.APIKeyManager.RotateKey(apiKey, out newKey);

    // Revoke a key on subscription cancellation
    server.APIKeyManager.RevokeKey(newKey, "customer cancelled subscription");
```

**Thread Safety**

The API key manager is fully thread-safe. All public methods use internal critical sections and thread-safe lists to protect concurrent access to the key store, scope index, owner index and audit log. A single component can be shared by multiple server instances and accessed from any thread (server event handlers, timer threads, background workers) without external synchronization.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAPIKeyAudit Audit { get; }` | [TsgcAPIKeyAudit](../types/TsgcAPIKeyAudit.md) | Ring-buffer and file-backed audit log of every key-lifecycle action with configurable retention. |
| `bool Enabled { get; set; }` | `bool` | Master switch. When False, ValidateKey and IsRequestAuthorized always return True and server auto-hooks become no-ops. |
| `TsgcAPIKeyExpiration Expiration { get; }` | [TsgcAPIKeyExpiration](../types/TsgcAPIKeyExpiration.md) | Default TTL, enforcement flag and background sweep interval controlling how issued keys age out. |
| `TsgcAPIKeyGeneration Generation { get; }` | [TsgcAPIKeyGeneration](../types/TsgcAPIKeyGeneration.md) | Controls how plaintext keys are built by IssueKey: KeyPrefix, KeyLength, Charset and optional checksum. |
| `TsgcAPIKeyHashing Hashing { get; }` | [TsgcAPIKeyHashing](../types/TsgcAPIKeyHashing.md) | At-rest hash algorithm (SHA-256, SHA-512 or Bcrypt) with optional Salt and Iterations for key stretching. |
| `string LastError { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcAPIKeyRateLimit RateLimit { get; }` | [TsgcAPIKeyRateLimit](../types/TsgcAPIKeyRateLimit.md) | Per-key rate-limit metadata (max requests per window) consumed by TsgcWSRateLimiter.PerAPIKey. |
| `TsgcAPIKeyRotation Rotation { get; }` | [TsgcAPIKeyRotation](../types/TsgcAPIKeyRotation.md) | Grace-period and auto-rotate settings that let a new key replace an old one without downtime. |
| `TsgcAPIKeyScopeList Scopes { get; }` | [TsgcAPIKeyScopeList](../types/TsgcAPIKeyScopeList.md) | Catalog of allowed scope strings enforced when keys are issued or checked for a required scope. |
| `TsgcAPIKeyStats Stats { get; }` | [TsgcAPIKeyStats](../types/TsgcAPIKeyStats.md) | |
| `TsgcAPIKeyStorage Storage { get; }` | [TsgcAPIKeyStorage](../types/TsgcAPIKeyStorage.md) | Controls where hashed keys and audit log are kept: in memory, in an optionally encrypted file, or in user hooks. |
| `TsgcAPIKeyValidation Validation { get; }` | [TsgcAPIKeyValidation](../types/TsgcAPIKeyValidation.md) | How keys are extracted (header, query), transport rules (HTTPS, IP allowlist) and the FailClosed policy. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAuditEvent` | [TsgcAPIKeyOnAuditEvent](../types/TsgcAPIKeyOnAuditEvent.md) | Fired for every audit entry; carries the full TsgcAPIKeyAuditEntry for SIEM forwarding. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcAPIKeyOnException](../types/TsgcAPIKeyOnException.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnKeyExpired` | [TsgcAPIKeyOnKeyExpired](../types/TsgcAPIKeyOnKeyExpired.md) | Fired by the background sweep when a key has expired (or NotifyBeforeExpirySec earlier). |
| `OnKeyIssued` | [TsgcAPIKeyOnKeyIssued](../types/TsgcAPIKeyOnKeyIssued.md) | Fired when a new key has been issued; carries the owner, plaintext key and scopes. |
| `OnKeyRevoked` | [TsgcAPIKeyOnKeyRevoked](../types/TsgcAPIKeyOnKeyRevoked.md) | Fired when a key has been revoked; carries the key and revocation reason. |
| `OnKeyRotated` | [TsgcAPIKeyOnKeyRotated](../types/TsgcAPIKeyOnKeyRotated.md) | Fired when a key has been rotated; carries both the old and the new key. |
| `OnKeyValidated` | [TsgcAPIKeyOnKeyValidated](../types/TsgcAPIKeyOnKeyValidated.md) | Fired every time ValidateKey completes; carries the key, an aValid flag and the reason. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnValidation` | [TsgcAPIKeyOnValidation](../types/TsgcAPIKeyOnValidation.md) | Final decision hook fired during ValidateKey; set Allow := False to reject a valid key. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClearAuditLog(string aKey)` | `void` | Clears the audit log for a specific key or (when empty) for all keys. |
| `int Count()` | `int` | Returns the number of keys currently stored. |
| `void Dispose()` | `void` | |
| `void ExportKeys(Stream aStream)` | `void` | Stream-based export of keys and audit log. |
| `string ExtractKeyFromHeaders(string aHeaders)` | `string` | Parses the Validation.HeaderName value out of a raw HTTP header block. |
| `string ExtractKeyFromQuery(string aQueryString)` | `string` | Parses the Validation.QueryParamName value out of a raw query string. |
| `TsgcAPIKeyAuditEntry[] GetAuditLog(string aKey, int aMaxEntries)` | [TsgcAPIKeyAuditEntry[]](../types/TsgcAPIKeyAuditEntry.md) | |
| `TsgcAPIKeyInfo GetKeyInfo(string aKey)` | [TsgcAPIKeyInfo](../types/TsgcAPIKeyInfo.md) | |
| `string[] GetKeysByOwner(string aOwner)` | `string[]` | |
| `void GrantScope(string aKey, string aScope)` | `void` | Adds a scope to an existing key. |
| `bool HasScope(string aKey, string aScope)` | `bool` | Returns True if the key carries the given scope. |
| `void ImportKeys(Stream aStream)` | `void` | Stream-based import of keys and audit log. |
| `bool IsConnectionAllowed(string aIP)` | `bool` | Server hook enforcing the optional IPAllowlist when FailClosed is True. |
| `bool IsExpired(string aKey)` | `bool` | Returns True if the key is past its expiry. |
| `bool IsMessageAllowed(string aIP, string aMessage)` | `bool` | Server hook called for every inbound message; IP-level no-op by default. |
| `bool IsRequestAuthorized(string aHeaders, string aQueryString, string aIP, string aRequiredScope)` | `bool` | One-shot authorization check: extracts the key from headers or query string and validates it. |
| `bool IsRevoked(string aKey)` | `bool` | Returns True if the key is revoked. |
| `string IssueKey(string aOwner, string[] aScopes, int aExpiresInSec)` | `string` | Generates, hashes and stores a new key; returns the plaintext (only time it can be observed). |
| `bool KeyExists(string aKey)` | `bool` | Returns True if the key is known (active, revoked, expired or rotated). |
| `string[] ListScopes(string aKey)` | `string[]` | Returns the scopes attached to a key. |
| `void LoadFromFile(string aFileName)` | `void` | Restores keys and audit log from file. |
| `void PurgeExpired()` | `void` | Removes all keys whose ExpiresAt is in the past. |
| `void QueueClear()` | `void` | |
| `void RegisterConnection(string aIP)` | `void` | Tracks a new connection. Called automatically by the server. |
| `bool RenewKey(string aKey, int aNewExpiresInSec)` | `bool` | Extends the key's expiration by the given number of seconds from now. |
| `bool RevokeKey(string aKey, string aReason)` | `bool` | Marks a key as revoked; subsequent ValidateKey calls return False. |
| `void RevokeScope(string aKey, string aScope)` | `void` | Removes a scope from an existing key. |
| `bool RotateKey(string aOldKey, out string aNewKey)` | `bool` | Issues a fresh key for the same owner and scopes and marks the old one kksRotated. |
| `void SaveToFile(string aFileName)` | `void` | Persists keys and audit log to the given file (falls back to Storage.FileName when empty). |
| `void SetAudit(TsgcAPIKeyAudit aValue)` | `void` | |
| `void SetExpiration(TsgcAPIKeyExpiration aValue)` | `void` | |
| `void SetGeneration(TsgcAPIKeyGeneration aValue)` | `void` | |
| `void SetHashing(TsgcAPIKeyHashing aValue)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void SetRateLimit(TsgcAPIKeyRateLimit aValue)` | `void` | |
| `void SetRotation(TsgcAPIKeyRotation aValue)` | `void` | |
| `void SetScopes(TsgcAPIKeyScopeList aValue)` | `void` | |
| `void SetStorage(TsgcAPIKeyStorage aValue)` | `void` | |
| `void SetValidation(TsgcAPIKeyValidation aValue)` | `void` | |
| `void UnregisterConnection(string aIP)` | `void` | Releases tracking for a connection. Called automatically on disconnect. |
| `bool ValidateKey(string aKey, string aRequiredScope, string aIP)` | `bool` | Validates a raw key and optionally enforces a required scope and records the requester's IP. |

## Method details

### ClearAuditLog

Clears the audit log for a specific key or (when empty) for all keys.

```csharp
void ClearAuditLog(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key whose entries should be discarded. Pass an empty string to wipe the entire audit log. |

**Remarks**

Destructive — removes every audit entry whose `KeyPrefix` matches the supplied key (or every entry when `aKey` is empty). The file-backed log (when `Audit.LogFile` is set) is truncated accordingly. Use it to honour a GDPR erasure request for a specific customer's key, or to shrink the log after exporting it to your SIEM. Does not affect the key store itself — the key continues to validate normally afterwards. Fires nothing (the clear action itself is not audited).

### Count

Returns the number of keys currently stored.

```csharp
int Count();
```

**Returns:** Total number of entries in the key store including active, revoked, expired and rotated ones (but excluding entries already purged by PurgeExpired). (`int`)

**Remarks**

Fast, thread-safe read — no iteration involved. Use it for capacity monitoring ("alert when we are approaching our licensed tenant count") and for quick assertions in tests. For a breakdown by status query `Stats.ActiveKeys`, `Stats.RevokedKeys` and `Stats.ExpiredKeys` instead.

### ExportKeys

Stream-based export of keys and audit log.

```csharp
void ExportKeys(Stream aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `Stream` | Destination stream; written sequentially from the current Position. Any `TStream` descendant works (`TFileStream`, `TMemoryStream`, HTTP response streams, custom streams for database or cloud storage). |

**Remarks**

Stream-based counterpart of SaveToFile. Writes exactly the same binary payload (versioned header + hashed keys + audit entries, optionally encrypted with `Storage.EncryptionKey`) into the supplied stream. Use it to replicate the key store to another process, push it into a database BLOB column, or stream it to a disaster-recovery bucket — you are not limited to the local file system. Plaintext keys are never emitted, only their hashes.

### ExtractKeyFromHeaders

Parses the Validation.HeaderName value out of a raw HTTP header block.

```csharp
string ExtractKeyFromHeaders(string aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aHeaders` | `string` | Raw HTTP header block (typically `Connection.HeadersRequest.Text`) — one `Name: Value` pair per line. |

**Returns:** Header value trimmed of whitespace, or an empty string when the configured header is absent. Header-name matching is case-insensitive per RFC 7230. (`string`)

**Remarks**

Low-level parser used internally by IsRequestAuthorized. Reads the header named by `Validation.HeaderName` (default `X-API-Key`) from the supplied block. Exposed publicly so custom integrations can reuse the same parsing when they extract the key ahead of time (for example to log the incoming key prefix before calling ValidateKey). Note: this does not validate the key; pair it with ValidateKey to actually authorize the request.

### ExtractKeyFromQuery

Parses the Validation.QueryParamName value out of a raw query string.

```csharp
string ExtractKeyFromQuery(string aQueryString);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueryString` | `string` | Raw query string (may include a leading `?`) or a full URL — anything after the first `?` is parsed as `name=value&…`. |

**Returns:** URL-decoded value of the configured parameter, or an empty string when the parameter is absent or empty. (`string`)

**Remarks**

Low-level parser used as a fallback inside IsRequestAuthorized when no header value is found. Reads the parameter named by `Validation.QueryParamName` (default `api_key`) from the supplied query string, honouring standard URL decoding (`%XX`, `+` as space). Useful when clients cannot set custom headers (CDN caches, `<img>` tags, server-side redirects). Prefer the header over the query-string form in production — query-string keys tend to leak into access logs and browser history.

### GrantScope

Adds a scope to an existing key.

```csharp
void GrantScope(string aKey, string aScope);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key whose scope list will be extended. |
| `aScope` | `string` | Case-sensitive scope identifier to add (for example `write:shipments`). Must already exist in the Scopes catalog when Scopes.Enabled is True. |

**Remarks**

Attaches an additional scope to an issued key without re-issuing it — the customer keeps the same key string but can now hit endpoints that require the new scope. No-op when the scope is already present. Appends a `kaaScopeGranted` audit entry (with the scope name in Details when Audit.IncludePayload is True) and persists the change when StorageType is `kstFile`. Use it to upgrade a customer's plan in-flight.

### HasScope

Returns True if the key carries the given scope.

```csharp
bool HasScope(string aKey, string aScope);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key to inspect (re-hashed internally to locate the entry). |
| `aScope` | `string` | Case-sensitive scope identifier to check for. |

**Returns:** True when the key exists, its scope list contains `aScope`, and the matching Scopes catalog entry is itself enabled. False in every other case (unknown key, scope absent, catalog entry disabled). (`bool`)

**Remarks**

Pure lookup, no side effects. Used internally by ValidateKey and IsRequestAuthorized when a `aRequiredScope` is supplied; you can also call it directly for fine-grained branches inside a request handler ("this endpoint needs `write:orders`, escalate error message if only `read:orders` is present"). A disabled Scopes.Scopes[x] entry causes HasScope to return False even when the scope is attached — that is how the catalog's own Enabled flag revokes a scope company-wide.

### ImportKeys

Stream-based import of keys and audit log.

```csharp
void ImportKeys(Stream aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `Stream` | Source stream positioned at the start of a payload previously produced by ExportKeys or SaveToFile. Read from the current Position to the end. |

**Remarks**

Stream-based counterpart of LoadFromFile. Parses the versioned header, decrypts the payload with `Storage.EncryptionKey` when needed, then replaces the in-memory key store and audit log with the contents of the stream. Raises on header mismatch, bad decryption or truncated input. Useful for failover (pull state from an HTTP replication endpoint) and for tests (snapshot the store into a `TMemoryStream`, mutate, then roll back with ImportKeys).

### IsConnectionAllowed

Server hook enforcing the optional IPAllowlist when FailClosed is True.

```csharp
bool IsConnectionAllowed(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP of the incoming TCP connection as reported by the server socket. |

**Returns:** False only when Enabled is True, `Validation.FailClosed` is True, `Validation.IPAllowlist` is non-empty and the supplied IP is not a member. True in every other case (allowlist empty, FailClosed off, component disabled). (`bool`)

**Remarks**

Server-side hook invoked automatically by `TsgcWebSocketHTTPServer` and `TsgcWSServer_HTTPAPI` when this manager is assigned to their APIKeyManager property. Runs before the HTTP headers are available, so it only enforces the IP allowlist — actual API-key authentication happens later from IsRequestAuthorized in OnConnect. Do not call it manually unless you are bridging the manager into a custom server loop.

### IsExpired

Returns True if the key is past its expiry.

```csharp
bool IsExpired(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key to query (re-hashed internally to locate the stored entry). |

**Returns:** True when the key exists and its `ExpiresAt` is non-zero and already in the past. False when the key is unknown, has no expiry (`ExpiresAt = 0`), or is still within its validity window. (`bool`)

**Remarks**

Pure lookup — does not alter status, fire events or touch the audit log. Use it for read-only introspection (admin dashboard, diagnostic tooling) when you need the expiry state independent of the full ValidateKey pipeline. Note that a key can be past its expiry but still validate until the background sweep flips its status to `kksExpired`; ValidateKey always re-checks the timestamp when Expiration.EnforceExpiry is True.

### IsMessageAllowed

Server hook called for every inbound message; IP-level no-op by default.

```csharp
bool IsMessageAllowed(string aIP, string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP of the connection sending the message. |
| `aMessage` | `string` | Raw message payload. Ignored by the default implementation; subclasses may inspect it. |

**Returns:** True by default. Returns False only when the IP fails IsConnectionAllowed (that is, when Enabled is True, FailClosed is True, the IPAllowlist is non-empty and the IP is not in it). (`bool`)

**Remarks**

Per-message hook invoked automatically by the server for every inbound frame. The stock implementation re-checks the IP allowlist and lets every message through otherwise — API-key authentication is not repeated per message (the initial handshake has already established identity). Override in a subclass if you need payload-based filtering. Do not perform expensive work here: this is on the hot path of every WebSocket frame.

### IsRequestAuthorized

One-shot authorization check: extracts the key from headers or query string and validates it.

```csharp
bool IsRequestAuthorized(string aHeaders, string aQueryString, string aIP, string aRequiredScope);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aHeaders` | `string` | Raw HTTP header block (typically `Connection.HeadersRequest.Text`). ExtractKeyFromHeaders reads Validation.HeaderName (`X-API-Key` by default) from it. |
| `aQueryString` | `string` | Raw query string (or full URL). Used as a fallback when the header is absent — ExtractKeyFromQuery reads Validation.QueryParamName (`api_key` by default). |
| `aIP` | `string` | Requester IP used for the IPAllowlist check and recorded on the audit entry. |
| `aRequiredScope` | `string` | Optional scope the key must carry (leave empty for a presence-only check). |

**Returns:** True when a key was found in the headers or query string and passed ValidateKey with the given scope and IP constraints. False otherwise (no key present, invalid, revoked, expired, wrong scope, IP not allowlisted, RequireHTTPS failed). (`bool`)

**Remarks**

The recommended integration point — call it from the server's OnConnect event where `Connection.HeadersRequest` is first populated. Combines ExtractKeyFromHeaders / ExtractKeyFromQuery with ValidateKey in one call, honouring `Validation.RequireHTTPS` (header block must contain evidence of HTTPS transport), `Validation.IPAllowlist` and `Validation.FailClosed`. Returns False (and appends a `kaaValidationFailed` audit entry) whenever no key can be located — exactly what FailClosed demands. Disconnect the client when this returns False.

### IsRevoked

Returns True if the key is revoked.

```csharp
bool IsRevoked(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key to query (re-hashed internally). |

**Returns:** True when the stored entry exists and its status is `kksRevoked`. False when the key is unknown, active, expired or rotated. (`bool`)

**Remarks**

Pure status lookup — no side effects, no audit entry. Useful for UI states ("show Reinstate button when revoked, show Rotate button otherwise") and for custom business rules inside OnValidation. Does not re-run the full ValidateKey pipeline; use ValidateKey itself when you need the combined answer covering expiry, scope, IP and OnValidation veto.

### IssueKey

Generates, hashes and stores a new key; returns the plaintext (only time it can be observed).

```csharp
string IssueKey(string aOwner, string[] aScopes, int aExpiresInSec);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aOwner` | `string` | Tenant, customer or user identifier the key is issued to. Indexed so GetKeysByOwner can look up all keys for a tenant. |
| `aScopes` | `string[]` | Array of scope strings to attach to the key. Every entry must already exist (and be enabled) in the Scopes catalog when Scopes.Enabled is True. |
| `aExpiresInSec` | `int` | Lifetime of the key in seconds from now. Pass 0 to inherit Expiration.DefaultTTLSec; pass 0 with DefaultTTLSec = 0 for a key that never expires. |

**Returns:** The plaintext key (prefix + random body + optional checksum) — this is the only time the raw value is observable; only its hash is persisted. Deliver it to the customer from this call or from the OnKeyIssued handler. (`string`)

**Remarks**

Generates a cryptographically random key body according to the Generation group, prepends the KeyPrefix, appends a checksum when IncludeChecksum is True, then hashes the full plaintext with the Hashing group and stores the digest plus owner, scopes, timestamps and status (`kksActive`). Fires OnKeyIssued, appends an audit entry with action `kaaIssued`, updates Stats and — when StorageType is `kstFile` — triggers a persist. Raises if Generation.Enabled is False.

### KeyExists

Returns True if the key is known (active, revoked, expired or rotated).

```csharp
bool KeyExists(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key to probe (re-hashed internally). |

**Returns:** True whenever an entry with the matching hash exists regardless of its status (`kksActive`, `kksRevoked`, `kksExpired` or `kksRotated`). False only when the key has never been issued by this manager instance. (`bool`)

**Remarks**

Presence-only check — does not imply validity. Use it to distinguish "unknown key" from "known key that is currently rejected" in user-facing error messages, and for de-duplication when importing keys from another manager instance. The hash comparison is constant-time.

### ListScopes

Returns the scopes attached to a key.

```csharp
string[] ListScopes(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key to inspect (re-hashed internally). |

**Returns:** A `TsgcAPIKeyScopes` dynamic array (`array of string`) with the scope identifiers attached to the key. Empty array when the key is unknown or carries no scopes. The returned array is a copy — modifying it does not alter the stored state. (`string[]`)

**Remarks**

Read-only snapshot of the scope list currently stored for the key, in insertion order. Use it to paint the "Permissions" panel of an admin UI, to mirror scopes into a JWT claim set, or to compare against the Scopes catalog when auditing drift. To check a single scope use HasScope (constant-time) rather than scanning the array yourself.

### LoadFromFile

Restores keys and audit log from file.

```csharp
void LoadFromFile(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Source path. Empty means use `Storage.FileName`. Returns silently when the path does not exist (first-run scenario). |

**Remarks**

Populates the in-memory store and audit log from a previously saved file, decrypting it with `Storage.EncryptionKey` when the file is encrypted. Existing in-memory entries are replaced wholesale — call it exactly once at startup, before assigning the manager to a server's APIKeyManager property. Validates the versioned header and raises on a mismatch or a failed decryption. Stats counters are rebuilt from the loaded entries.

### PurgeExpired

Removes all keys whose ExpiresAt is in the past.

```csharp
void PurgeExpired();
```

**Remarks**

Destructive compaction step — permanently deletes every entry with a non-zero `ExpiresAt` that is already in the past, regardless of status. Unlike the background sweep (which just flips status to `kksExpired` and fires OnKeyExpired), this call removes the storage row entirely — KeyExists will return False afterwards. Use it from an admin action or a nightly maintenance job to keep the key file small; do not call it before having processed OnKeyExpired events you rely on. Audit entries are kept untouched (they are only pruned by Audit.RetentionDays).

### RegisterConnection

Tracks a new connection. Called automatically by the server.

```csharp
void RegisterConnection(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP of the newly accepted connection. |

**Remarks**

Bookkeeping hook invoked automatically by the server after IsConnectionAllowed returns True — it is the symmetric counterpart of UnregisterConnection. The stock implementation is a no-op placeholder; override in a subclass if you want to track live connection counts per IP or enrich audit entries with session-level context. Safe to call manually from custom server code, but under normal use you should never need to.

### RenewKey

Extends the key's expiration by the given number of seconds from now.

```csharp
bool RenewKey(string aKey, int aNewExpiresInSec);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key whose expiry will be pushed forward. |
| `aNewExpiresInSec` | `int` | New lifetime in seconds, measured from now. The stored `ExpiresAt` is set to `Now + aNewExpiresInSec`. Pass 0 to clear the expiry (key never expires). |

**Returns:** True when a matching key was found and its ExpiresAt was updated. False when the key is unknown, revoked or already expired. (`bool`)

**Remarks**

Overwrites the key's `ExpiresAt` with an absolute timestamp `aNewExpiresInSec` seconds from now — it does not add seconds on top of the existing expiry. Use it when a customer renews their contract: rather than issuing a new key, just push the deadline out another 90 days. The audit log records the renewal and Stats.LastIssuedAt is not touched (renewal is not a reissue). Combine with OnKeyExpired (fired NotifyBeforeExpirySec early) to drive automated renewal reminders.

### RevokeKey

Marks a key as revoked; subsequent ValidateKey calls return False.

```csharp
bool RevokeKey(string aKey, string aReason);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key to revoke (the manager re-hashes it internally to find the stored entry). |
| `aReason` | `string` | Human-readable reason recorded on the audit entry and passed to OnKeyRevoked (for example `'customer cancelled subscription'`, `'key leaked on GitHub'`). |

**Returns:** True when a matching key was found and its status transitioned to `kksRevoked`. False when the key is unknown or was already revoked. (`bool`)

**Remarks**

Immediate and irreversible — the stored entry keeps its hash (so it cannot be re-used as a fresh key) but its status becomes `kksRevoked` and every future ValidateKey call rejects it with reason `"revoked"`. Fires OnKeyRevoked, appends a `kaaRevoked` audit entry, decrements Stats.ActiveKeys and increments Stats.RevokedKeys. Use RotateKey instead when the customer should keep working under a new key; use RevokeKey when the key must be killed without a replacement (cancelled subscription, compromise with no follow-up).

### RevokeScope

Removes a scope from an existing key.

```csharp
void RevokeScope(string aKey, string aScope);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key whose scope list will be trimmed. |
| `aScope` | `string` | Case-sensitive scope identifier to remove. No-op when the scope is not currently attached. |

**Remarks**

Removes a single scope from an issued key without invalidating the key itself — the customer keeps using the same key string but loses access to endpoints that required the dropped scope. Appends a `kaaScopeRevoked` audit entry and persists the change when StorageType is `kstFile`. Use it for plan downgrades or targeted permission reductions. To strip every scope at once, call RevokeScope repeatedly or RevokeKey instead when the key should be killed outright.

### RotateKey

Issues a fresh key for the same owner and scopes and marks the old one kksRotated.

```csharp
bool RotateKey(string aOldKey, out string aNewKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aOldKey` | `string` | Raw plaintext key to rotate. Must currently resolve to an active (or already-rotated within grace) entry. |
| `aNewKey` | `out string` | Receives the freshly issued plaintext key (same owner, same scopes, same remaining TTL). Returned only here — only its hash is persisted. |

**Returns:** True when the old key was located and the new one issued. False when the old key is unknown, already revoked, or expired. (`bool`)

**Remarks**

Issues a fresh key for the owner and scopes of the old one, stamps the old entry with status `kksRotated` and stores a rotation timestamp so ValidateKey keeps accepting it for `Rotation.GracePeriodSec` seconds — the customer can deploy the new key without an outage. After the grace window elapses the old key is silently invalidated. Fires OnKeyRotated, appends a `kaaRotated` audit entry and updates Stats. Enable Rotation.Enabled to get the full grace-period behaviour; when disabled, the old key is invalidated immediately.

### SaveToFile

Persists keys and audit log to the given file (falls back to Storage.FileName when empty).

```csharp
void SaveToFile(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Destination path. Empty means use `Storage.FileName`; raises when both are empty. |

**Remarks**

Writes the key store (hashes + metadata) and the audit log to a single file, encrypting it with `Storage.EncryptionKey` when `Storage.EncryptAtRest` is True. Plaintext keys are never written — only their hashes survive, so SaveToFile is safe on shared or backup storage. The file carries a versioned header (`SGCAPIKEYS:1`) so a future release can upgrade the format transparently. The background sweep triggers SaveToFile automatically every `Storage.AutoSaveSeconds` seconds when StorageType is `kstFile`; call it manually before a controlled shutdown or after a bulk administrative change.

### UnregisterConnection

Releases tracking for a connection. Called automatically on disconnect.

```csharp
void UnregisterConnection(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP of the connection that just closed. |

**Remarks**

Counterpart to RegisterConnection — called automatically by the server on OnDisconnect so any per-connection state the key manager is holding (for custom subclasses that track live counts or rolling metrics) can be released. The stock implementation is a no-op placeholder. Under normal deployment with `TsgcWebSocketHTTPServer.APIKeyManager` assigned you never call it manually.

### ValidateKey

Validates a raw key and optionally enforces a required scope and records the requester's IP.

```csharp
bool ValidateKey(string aKey, string aRequiredScope, string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Raw plaintext key as presented by the client (the value the customer received from IssueKey). The method re-hashes it internally before comparing. |
| `aRequiredScope` | `string` | Optional scope the key must carry. Empty skips the scope check; a non-empty value is matched against the scopes stored on the key. |
| `aIP` | `string` | Requester IP used for the IPAllowlist check and recorded on the audit entry when Audit.IncludeIP is True. |

**Returns:** True when the key is known, active (or within its rotation grace window), not expired, not revoked, matches aRequiredScope (when supplied) and passes the IPAllowlist / OnValidation hooks. False otherwise. (`bool`)

**Remarks**

Constant-time compares the re-hashed key against the stored digest, checks status (`kksActive` or `kksRotated` within GracePeriodSec), runs IsExpired when EnforceExpiry is True, verifies the scope with HasScope, applies the IPAllowlist and finally calls OnValidation where custom logic can still overturn the result. Every call increments Stats.TotalValidations (and TotalValidationFailures on reject), fires OnKeyValidated with the machine-readable reason and appends an audit entry. When Enabled is False it short-circuits to True.

