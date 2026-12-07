# TsgcWSAPIKeyManager

unit: sgcWebSocket_Server_APIKeyManager
Edition: Professional

Add `sgcWebSocket_Server_APIKeyManager` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
    sgcWSAPIKeyManager1.Enabled := True;
```

```cpp
    sgcWSAPIKeyManager1->Enabled = true;
```

**Generation**

**What it does:** Controls how the plaintext key string is built by *IssueKey*. The key is a *KeyPrefix* followed by *KeyLength* random characters drawn from *Charset*. When IncludeChecksum is True a short checksum is appended so malformed keys can be rejected cheaply before a hash lookup.

**When to use it:** Branded keys for your SaaS — use `sgc_live_aB3…` in production and `sgc_test_…` on the staging cluster. The prefix makes it trivial for support staff to spot which environment a leaked key belongs to and for log scrubbers to redact it.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | True | When False, IssueKey raises instead of generating a new key. |
| KeyPrefix | string | ‘’ | Human-readable prefix prepended to the random body (for example `sgc_live_`). |
| KeyLength | Integer | 32 | Number of random characters in the body of the key. |
| Charset | string | A-Za-z0-9 | Alphabet used to generate the random body. Defaults to URL-safe alphanumerics when empty. |
| IncludeChecksum | Boolean | False | When True appends a short checksum suffix so obviously malformed keys can be rejected without a hash lookup. |

```pascal
    // Branded production keys: sgc_live_aB3...
    sgcWSAPIKeyManager1.Generation.Enabled := True;
    sgcWSAPIKeyManager1.Generation.KeyPrefix := 'sgc_live_';
    sgcWSAPIKeyManager1.Generation.KeyLength := 32;
    sgcWSAPIKeyManager1.Generation.IncludeChecksum := True;
```

```cpp
    // Branded production keys: sgc_live_aB3...
    sgcWSAPIKeyManager1->Generation->Enabled = true;
    sgcWSAPIKeyManager1->Generation->KeyPrefix = "sgc_live_";
    sgcWSAPIKeyManager1->Generation->KeyLength = 32;
    sgcWSAPIKeyManager1->Generation->IncludeChecksum = true;
```

**Storage**

**What it does:** Controls where hashed keys and the audit log live. *kstMemory* keeps everything in-process (cleared on shutdown). *kstFile* persists to *FileName*, optionally encrypted with *EncryptionKey*, and re-saves every *AutoSaveSeconds* seconds. *kstCustom* lets you implement your own SaveToFile / LoadFromFile hooks.

**When to use it:** Keep keys in memory during development for fast iteration. Switch to *kstFile* with *EncryptAtRest := True* for production so keys survive a server restart and are never exposed as plaintext on disk.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| StorageType | TsgcAPIKeyStorageType | kstMemory | kstMemory (volatile), kstFile (persist to FileName) or kstCustom (user-provided SaveToFile / LoadFromFile). |
| FileName | string | ‘’ | File path used by SaveToFile / LoadFromFile when StorageType is kstFile. |
| EncryptAtRest | Boolean | False | When True encrypts the key store on disk using EncryptionKey. |
| EncryptionKey | string | ‘’ | Secret used to encrypt the persisted key file. Must be supplied when EncryptAtRest is True. |
| AutoSaveSeconds | Integer | 0 | When > 0 the manager re-saves the key store to disk every AutoSaveSeconds seconds. |

```pascal
    // Production: encrypted file that survives restarts, auto-saved every 60s
    sgcWSAPIKeyManager1.Storage.StorageType := kstFile;
    sgcWSAPIKeyManager1.Storage.FileName := 'apikeys.dat';
    sgcWSAPIKeyManager1.Storage.EncryptAtRest := True;
    sgcWSAPIKeyManager1.Storage.EncryptionKey := 'my-very-secret-master-key';
    sgcWSAPIKeyManager1.Storage.AutoSaveSeconds := 60;
    sgcWSAPIKeyManager1.LoadFromFile('apikeys.dat');
```

```cpp
    // Production: encrypted file that survives restarts, auto-saved every 60s
    sgcWSAPIKeyManager1->Storage->StorageType = kstFile;
    sgcWSAPIKeyManager1->Storage->FileName = "apikeys.dat";
    sgcWSAPIKeyManager1->Storage->EncryptAtRest = true;
    sgcWSAPIKeyManager1->Storage->EncryptionKey = "my-very-secret-master-key";
    sgcWSAPIKeyManager1->Storage->AutoSaveSeconds = 60;
    sgcWSAPIKeyManager1->LoadFromFile("apikeys.dat");
```

**Hashing**

**What it does:** Plaintext keys are never persisted. IssueKey hashes the generated key using *Algorithm* with an optional *Salt* and *Iterations* count; ValidateKey rehashes the incoming value and performs a constant-time comparison against the stored digest.

**When to use it:** Never store plaintext. SHA-256 is the sensible default for most deployments. Use SHA-512 for higher-security profiles (FIPS 140-2 Level 3). Use Bcrypt when you need deliberate key-stretching — slower validation but dramatically harder offline brute-force of a leaked key store.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Algorithm | TsgcAPIKeyHashAlgorithm | khaSHA256 | Hash function used for at-rest storage: khaSHA256, khaSHA512 or khaBcrypt. |
| Salt | string | ‘’ | Static salt mixed into every hash. Change invalidates all existing keys. |
| Iterations | Integer | 1 | Number of hashing rounds. Increase for key-stretching at the cost of validation latency. |

```pascal
    // SHA-512 with a static salt and 10k iterations for key stretching
    sgcWSAPIKeyManager1.Hashing.Algorithm := khaSHA512;
    sgcWSAPIKeyManager1.Hashing.Salt := 'my-salt';
    sgcWSAPIKeyManager1.Hashing.Iterations := 10000;
```

```cpp
    // SHA-512 with a static salt and 10k iterations for key stretching
    sgcWSAPIKeyManager1->Hashing->Algorithm = khaSHA512;
    sgcWSAPIKeyManager1->Hashing->Salt = "my-salt";
    sgcWSAPIKeyManager1->Hashing->Iterations = 10000;
```

**Scopes**

**What it does:** Catalog of allowed scope strings. When *Enabled* is True every scope attached to an issued key must exist in this list; unknown scopes are rejected. Individual catalog entries can be disabled without deleting them. ValidateKey / IsRequestAuthorized can require a specific scope per request.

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

```pascal
    sgcWSAPIKeyManager1.Scopes.Enabled := True;

    with sgcWSAPIKeyManager1.Scopes.Scopes.Add as TsgcAPIKeyScopeItem do
    begin
      Name := 'read:orders';
      Description := 'List and read order history';
    end;

    with sgcWSAPIKeyManager1.Scopes.Scopes.Add as TsgcAPIKeyScopeItem do
    begin
      Name := 'write:shipments';
      Description := 'Create and update shipment records';
    end;
```

```cpp
    sgcWSAPIKeyManager1->Scopes->Enabled = true;

    TsgcAPIKeyScopeItem *scopeRead = (TsgcAPIKeyScopeItem*)
      sgcWSAPIKeyManager1->Scopes->Scopes->Add();
    scopeRead->Name = "read:orders";
    scopeRead->Description = "List and read order history";

    TsgcAPIKeyScopeItem *scopeWrite = (TsgcAPIKeyScopeItem*)
      sgcWSAPIKeyManager1->Scopes->Scopes->Add();
    scopeWrite->Name = "write:shipments";
    scopeWrite->Description = "Create and update shipment records";
```

**Rotation**

**What it does:** Makes key rotation transparent. RotateKey issues a fresh key for the same owner and scopes and marks the old one *kksRotated*. During the *GracePeriodSec* window both keys validate so the customer can swap without downtime. When *AutoRotateDays* is > 0 keys older than that threshold are rotated by the background sweep; *NotifyBeforeExpirySec* fires OnKeyExpired early so you can email the customer.

**When to use it:** A customer reports their key was leaked but their integration is still live. Rotate the key: they receive a new one, the old one keeps working for 24 hours so they can roll it through their infrastructure, then the old one is invalidated automatically.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables rotation features (grace period and auto-rotate sweep). |
| GracePeriodSec | Integer | 86400 | Seconds the previous key stays valid after RotateKey. Default is 24 hours. |
| AutoRotateDays | Integer | 0 | When > 0 the background sweep rotates keys older than this many days. |
| NotifyBeforeExpirySec | Integer | 604800 | Fires OnKeyExpired this many seconds before a key actually expires. Default is 7 days. |

```pascal
    // 24h grace period, auto-rotate keys older than 90 days, notify 7 days ahead
    sgcWSAPIKeyManager1.Rotation.Enabled := True;
    sgcWSAPIKeyManager1.Rotation.GracePeriodSec := 86400;
    sgcWSAPIKeyManager1.Rotation.AutoRotateDays := 90;
    sgcWSAPIKeyManager1.Rotation.NotifyBeforeExpirySec := 7 * 86400;
```

```cpp
    // 24h grace period, auto-rotate keys older than 90 days, notify 7 days ahead
    sgcWSAPIKeyManager1->Rotation->Enabled = true;
    sgcWSAPIKeyManager1->Rotation->GracePeriodSec = 86400;
    sgcWSAPIKeyManager1->Rotation->AutoRotateDays = 90;
    sgcWSAPIKeyManager1->Rotation->NotifyBeforeExpirySec = 7 * 86400;
```

**Expiration**

**What it does:** Controls how issued keys age out. *DefaultTTLSec* is applied to IssueKey when the caller passes 0 as ExpiresInSec. *EnforceExpiry* toggles whether expired keys are rejected. *CheckIntervalSec* controls how often the background sweep scans for expired entries, fires OnKeyExpired and updates Stats.

**When to use it:** Partner integration keys must expire after 90 days — partners have to re-sign the agreement and fetch a new key. Setting DefaultTTLSec to 90×86400 means every IssueKey call respects that policy unless the caller explicitly overrides it.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| DefaultTTLSec | Integer | 0 | Default time-to-live for newly issued keys in seconds. 0 means never expires. |
| EnforceExpiry | Boolean | True | When True ValidateKey rejects keys whose ExpiresAt is in the past. |
| CheckIntervalSec | Integer | 60 | How often the background sweep scans for expired keys and fires OnKeyExpired. |

```pascal
    // Partner keys expire after 90 days, enforced strictly, swept every minute
    sgcWSAPIKeyManager1.Expiration.DefaultTTLSec := 90 * 86400;
    sgcWSAPIKeyManager1.Expiration.EnforceExpiry := True;
    sgcWSAPIKeyManager1.Expiration.CheckIntervalSec := 60;
```

```cpp
    // Partner keys expire after 90 days, enforced strictly, swept every minute
    sgcWSAPIKeyManager1->Expiration->DefaultTTLSec = 90 * 86400;
    sgcWSAPIKeyManager1->Expiration->EnforceExpiry = true;
    sgcWSAPIKeyManager1->Expiration->CheckIntervalSec = 60;
```

**RateLimit**

**What it does:** Stores per-key rate-limit defaults (max requests per window) alongside each key. These values are informational hints that a TsgcWSRateLimiter instance can read through the PerAPIKey scope to apply tier-appropriate throttling — the API key manager itself does not throttle traffic.

**When to use it:** Tiered SaaS. Free-tier customers are provisioned at 100 req/hour, Pro-tier at 10,000 req/hour, Enterprise at 1,000,000 req/hour. Configure DefaultMaxRequests / DefaultWindowSec on the API key manager and pair it with TsgcWSRateLimiter.PerAPIKey so the rate limiter reads the per-key budget automatically.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables per-key rate-limit metadata alongside each issued key. |
| DefaultMaxRequests | Integer | 100 | Default maximum requests per window assigned to new keys. |
| DefaultWindowSec | Integer | 60 | Default window size in seconds associated with DefaultMaxRequests. |

```pascal
    // Default tier: 100 requests per hour per API key
    sgcWSAPIKeyManager1.RateLimit.Enabled := True;
    sgcWSAPIKeyManager1.RateLimit.DefaultMaxRequests := 100;
    sgcWSAPIKeyManager1.RateLimit.DefaultWindowSec := 3600;
    // Pair with TsgcWSRateLimiter.PerAPIKey for actual throttling
```

```cpp
    // Default tier: 100 requests per hour per API key
    sgcWSAPIKeyManager1->RateLimit->Enabled = true;
    sgcWSAPIKeyManager1->RateLimit->DefaultMaxRequests = 100;
    sgcWSAPIKeyManager1->RateLimit->DefaultWindowSec = 3600;
    // Pair with TsgcWSRateLimiter.PerAPIKey for actual throttling
```

**Audit**

**What it does:** Records every key-lifecycle action (issued, validated, revoked, rotated, expired, scope granted/revoked, validation failed) to the in-memory ring buffer and, when *LogFile* is set, appends the same entries to a file. *IncludeIP* records the requester’s IP; *IncludePayload* captures additional details. *RetentionDays* prunes older entries; *MaxMemoryEntries* caps the ring buffer.

**When to use it:** Compliance requirement: every key operation must be logged and retained for 12 months. Enable audit with LogFile pointing at your SIEM drop zone and RetentionDays set to 365. OnAuditEvent fires for every entry so you can also ship them to a message bus.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | True | Enables the audit log. When False no entries are recorded and OnAuditEvent never fires. |
| LogFile | string | ‘’ | Optional file path the audit log is appended to. |
| IncludeIP | Boolean | True | When True every entry records the requester’s IP. |
| IncludePayload | Boolean | False | When True the Details field of each audit entry carries additional context. |
| RetentionDays | Integer | 90 | Entries older than this many days are pruned by the background sweep. |
| MaxMemoryEntries | Integer | 10000 | Maximum number of entries kept in the in-memory ring buffer. |

```pascal
    // Compliance: 12-month retention, log to file, include IP + payload
    sgcWSAPIKeyManager1.Audit.Enabled := True;
    sgcWSAPIKeyManager1.Audit.LogFile := 'apikeys-audit.log';
    sgcWSAPIKeyManager1.Audit.IncludeIP := True;
    sgcWSAPIKeyManager1.Audit.IncludePayload := True;
    sgcWSAPIKeyManager1.Audit.RetentionDays := 365;
    sgcWSAPIKeyManager1.Audit.MaxMemoryEntries := 50000;
```

```cpp
    // Compliance: 12-month retention, log to file, include IP + payload
    sgcWSAPIKeyManager1->Audit->Enabled = true;
    sgcWSAPIKeyManager1->Audit->LogFile = "apikeys-audit.log";
    sgcWSAPIKeyManager1->Audit->IncludeIP = true;
    sgcWSAPIKeyManager1->Audit->IncludePayload = true;
    sgcWSAPIKeyManager1->Audit->RetentionDays = 365;
    sgcWSAPIKeyManager1->Audit->MaxMemoryEntries = 50000;
```

**Validation**

**What it does:** Tells the manager how clients present their keys and under what conditions requests are accepted. *HeaderName* (default `X-API-Key`) and *QueryParamName* (default `api_key`) are the two places ExtractKeyFromHeaders / ExtractKeyFromQuery look. *RequireHTTPS* rejects plaintext traffic. *IPAllowlist* restricts keys to specific source IPs. *FailClosed* (default True) rejects any request the manager cannot positively authorize.

**When to use it:** Corporate-only API: require HTTPS for every request and restrict keys to the office egress CIDR range so even a leaked key cannot be abused from outside the corporate network.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| HeaderName | string | X-API-Key | HTTP header name used to read the incoming key. |
| QueryParamName | string | api_key | Query-string parameter used as fallback when the header is absent. |
| RequireHTTPS | Boolean | False | When True rejects every non-HTTPS request regardless of key validity. |
| IPAllowlist | TStringList | empty | When non-empty, only requests whose IP appears in the list are authorized. |
| FailClosed | Boolean | True | When True any request the manager cannot positively authorize is rejected. |

```pascal
    // Corporate API: HTTPS-only, allow only office egress IPs, fail closed
    sgcWSAPIKeyManager1.Validation.HeaderName := 'X-API-Key';
    sgcWSAPIKeyManager1.Validation.QueryParamName := 'api_key';
    sgcWSAPIKeyManager1.Validation.RequireHTTPS := True;
    sgcWSAPIKeyManager1.Validation.FailClosed := True;
    sgcWSAPIKeyManager1.Validation.IPAllowlist.Add('203.0.113.10');
    sgcWSAPIKeyManager1.Validation.IPAllowlist.Add('203.0.113.11');
```

```cpp
    // Corporate API: HTTPS-only, allow only office egress IPs, fail closed
    sgcWSAPIKeyManager1->Validation->HeaderName = "X-API-Key";
    sgcWSAPIKeyManager1->Validation->QueryParamName = "api_key";
    sgcWSAPIKeyManager1->Validation->RequireHTTPS = true;
    sgcWSAPIKeyManager1->Validation->FailClosed = true;
    sgcWSAPIKeyManager1->Validation->IPAllowlist->Add("203.0.113.10");
    sgcWSAPIKeyManager1->Validation->IPAllowlist->Add("203.0.113.11");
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

```pascal
    // Poll from a TTimer and update a dashboard
    procedure TForm1.StatsTimer(Sender: TObject);
    begin
      LabelActive.Caption := Format('Active: %d', [sgcWSAPIKeyManager1.Stats.ActiveKeys]);
      LabelRevoked.Caption := Format('Revoked: %d', [sgcWSAPIKeyManager1.Stats.RevokedKeys]);
      LabelValidations.Caption := Format('Validations: %d', [sgcWSAPIKeyManager1.Stats.TotalValidations]);
      LabelFailures.Caption := Format('Failures: %d', [sgcWSAPIKeyManager1.Stats.TotalValidationFailures]);
    end;
```

```cpp
    // Poll from a TTimer and update a dashboard
    void __fastcall TForm1::StatsTimer(TObject *Sender)
    {
      LabelActive->Caption = "Active: " + IntToStr(sgcWSAPIKeyManager1->Stats->ActiveKeys);
      LabelRevoked->Caption = "Revoked: " + IntToStr(sgcWSAPIKeyManager1->Stats->RevokedKeys);
      LabelValidations->Caption = "Validations: " + IntToStr(sgcWSAPIKeyManager1->Stats->TotalValidations);
      LabelFailures->Caption = "Failures: " + IntToStr(sgcWSAPIKeyManager1->Stats->TotalValidationFailures);
    }
```

**Events**

**OnKeyIssued:** Fired when a new key has been issued. Provides the owner, the raw plaintext key (last chance to observe it) and the scope array. Deliver the plaintext to the customer from this handler.

**OnKeyValidated:** Fired every time ValidateKey completes. Provides the key, a boolean *aValid* flag and a machine-readable reason string.

**OnKeyRevoked:** Fired when a key has been revoked. Provides the key and the revocation reason.

**OnKeyRotated:** Fired when a key has been rotated. Provides the old key and the new key so you can notify the customer.

**OnKeyExpired:** Fired by the background expiry sweep when a key’s ExpiresAt has elapsed (or NotifyBeforeExpirySec seconds earlier).

**OnValidation:** Final decision hook fired during ValidateKey. Set *Allow* := False and provide a *Reason* to reject an otherwise-valid key (custom business rules).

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
- **On message received:** The server calls IsMessageAllowed(IP, Message), also an IP-level no-op unless the allowlist rejects the IP. These hooks *do not* inspect HTTP headers, so API-key authentication is not performed here.
- **Request authorization (user must wire):** Call *IsRequestAuthorized(Connection.HeadersRequest.Text, Connection.URL, Connection.IP, RequiredScope)* from the server’s OnConnect event. This is the point where the raw HTTP headers are available, so this is where the X-API-Key header is extracted, validated and optionally scope-checked. Disconnect the connection when the function returns False.
- **Client side:** Set the X-API-Key header (or the configured HeaderName) from the client’s OnHandshake / OnBeforeConnect event so the server can read it during the HTTP upgrade.
- **On disconnect:** UnregisterConnection(IP) is called to release internal tracking.

**Complete Example**

```pascal
    // Enable and configure the API key manager
    sgcWSAPIKeyManager1.Enabled := True;

    // Branded keys
    sgcWSAPIKeyManager1.Generation.KeyPrefix := 'sgc_live_';
    sgcWSAPIKeyManager1.Generation.KeyLength := 32;

    // Persist to an encrypted file that survives restarts
    sgcWSAPIKeyManager1.Storage.StorageType := kstFile;
    sgcWSAPIKeyManager1.Storage.FileName := 'apikeys.dat';
    sgcWSAPIKeyManager1.Storage.EncryptAtRest := True;
    sgcWSAPIKeyManager1.Storage.EncryptionKey := 'master-secret';
    sgcWSAPIKeyManager1.Storage.AutoSaveSeconds := 60;

    // SHA-256 with a static salt
    sgcWSAPIKeyManager1.Hashing.Algorithm := khaSHA256;
    sgcWSAPIKeyManager1.Hashing.Salt := 'my-salt';

    // Scope catalog
    sgcWSAPIKeyManager1.Scopes.Enabled := True;
    with sgcWSAPIKeyManager1.Scopes.Scopes.Add as TsgcAPIKeyScopeItem do
    begin Name := 'read:orders';     Description := 'Read orders'; end;
    with sgcWSAPIKeyManager1.Scopes.Scopes.Add as TsgcAPIKeyScopeItem do
    begin Name := 'write:orders';    Description := 'Create orders'; end;

    // 90-day default TTL and 24-hour rotation grace period
    sgcWSAPIKeyManager1.Expiration.DefaultTTLSec := 90 * 86400;
    sgcWSAPIKeyManager1.Rotation.Enabled := True;
    sgcWSAPIKeyManager1.Rotation.GracePeriodSec := 86400;

    // Full audit log, 12-month retention
    sgcWSAPIKeyManager1.Audit.Enabled := True;
    sgcWSAPIKeyManager1.Audit.LogFile := 'apikeys-audit.log';
    sgcWSAPIKeyManager1.Audit.IncludeIP := True;
    sgcWSAPIKeyManager1.Audit.RetentionDays := 365;

    // Validation: header-based, fail closed
    sgcWSAPIKeyManager1.Validation.HeaderName := 'X-API-Key';
    sgcWSAPIKeyManager1.Validation.QueryParamName := 'api_key';
    sgcWSAPIKeyManager1.Validation.FailClosed := True;

    // Load previously saved keys and attach to server
    sgcWSAPIKeyManager1.LoadFromFile('apikeys.dat');
    sgcWebSocketHTTPServer1.APIKeyManager := sgcWSAPIKeyManager1;
    sgcWebSocketHTTPServer1.Active := True;

    // Issue a new key for a customer (plaintext returned only here)
    var
      LKey, LNewKey: string;
    begin
      LKey := sgcWSAPIKeyManager1.IssueKey('customer-123',
        TArray<string>.Create('read:orders', 'write:orders'), 30 * 86400);
      ShowMessage('Deliver to customer: ' + LKey);
    end;

    // Authorize every incoming connection in OnConnect
    procedure TForm1.ServerConnect(Connection: TsgcWSConnection);
    begin
      if not sgcWSAPIKeyManager1.IsRequestAuthorized(
        Connection.HeadersRequest.Text, Connection.URL, Connection.IP, 'read:orders') then
        Connection.Disconnect;
    end;

    // Rotate a leaked key (old one valid 24h during grace)
    sgcWSAPIKeyManager1.RotateKey(LKey, LNewKey);

    // Revoke a key on subscription cancellation
    sgcWSAPIKeyManager1.RevokeKey(LNewKey, 'customer cancelled subscription');
```

```cpp
    // Enable and configure the API key manager
    sgcWSAPIKeyManager1->Enabled = true;

    // Branded keys
    sgcWSAPIKeyManager1->Generation->KeyPrefix = "sgc_live_";
    sgcWSAPIKeyManager1->Generation->KeyLength = 32;

    // Persist to an encrypted file that survives restarts
    sgcWSAPIKeyManager1->Storage->StorageType = kstFile;
    sgcWSAPIKeyManager1->Storage->FileName = "apikeys.dat";
    sgcWSAPIKeyManager1->Storage->EncryptAtRest = true;
    sgcWSAPIKeyManager1->Storage->EncryptionKey = "master-secret";
    sgcWSAPIKeyManager1->Storage->AutoSaveSeconds = 60;

    // SHA-256 with a static salt
    sgcWSAPIKeyManager1->Hashing->Algorithm = khaSHA256;
    sgcWSAPIKeyManager1->Hashing->Salt = "my-salt";

    // Scope catalog
    sgcWSAPIKeyManager1->Scopes->Enabled = true;
    TsgcAPIKeyScopeItem *scopeRead = (TsgcAPIKeyScopeItem*)
      sgcWSAPIKeyManager1->Scopes->Scopes->Add();
    scopeRead->Name = "read:orders";
    scopeRead->Description = "Read orders";
    TsgcAPIKeyScopeItem *scopeWrite = (TsgcAPIKeyScopeItem*)
      sgcWSAPIKeyManager1->Scopes->Scopes->Add();
    scopeWrite->Name = "write:orders";
    scopeWrite->Description = "Create orders";

    // 90-day default TTL and 24-hour rotation grace period
    sgcWSAPIKeyManager1->Expiration->DefaultTTLSec = 90 * 86400;
    sgcWSAPIKeyManager1->Rotation->Enabled = true;
    sgcWSAPIKeyManager1->Rotation->GracePeriodSec = 86400;

    // Full audit log, 12-month retention
    sgcWSAPIKeyManager1->Audit->Enabled = true;
    sgcWSAPIKeyManager1->Audit->LogFile = "apikeys-audit.log";
    sgcWSAPIKeyManager1->Audit->IncludeIP = true;
    sgcWSAPIKeyManager1->Audit->RetentionDays = 365;

    // Validation: header-based, fail closed
    sgcWSAPIKeyManager1->Validation->HeaderName = "X-API-Key";
    sgcWSAPIKeyManager1->Validation->QueryParamName = "api_key";
    sgcWSAPIKeyManager1->Validation->FailClosed = true;

    // Load previously saved keys and attach to server
    sgcWSAPIKeyManager1->LoadFromFile("apikeys.dat");
    sgcWebSocketHTTPServer1->APIKeyManager = sgcWSAPIKeyManager1;
    sgcWebSocketHTTPServer1->Active = true;

    // Issue a new key for a customer (plaintext returned only here)
    DynamicArray<String> scopes;
    scopes.Length = 2;
    scopes[0] = "read:orders";
    scopes[1] = "write:orders";
    String LKey = sgcWSAPIKeyManager1->IssueKey("customer-123", scopes, 30 * 86400);
    String LNewKey;
    ShowMessage("Deliver to customer: " + LKey);

    // Authorize every incoming connection in OnConnect
    void __fastcall TForm1::ServerConnect(TsgcWSConnection *Connection)
    {
      if (!sgcWSAPIKeyManager1->IsRequestAuthorized(
            Connection->HeadersRequest->Text,
            Connection->URL, Connection->IP, "read:orders"))
        Connection->Disconnect();
    }

    // Rotate a leaked key (old one valid 24h during grace)
    sgcWSAPIKeyManager1->RotateKey(LKey, LNewKey);

    // Revoke a key on subscription cancellation
    sgcWSAPIKeyManager1->RevokeKey(LNewKey, "customer cancelled subscription");
```

**Thread Safety**

The API key manager is fully thread-safe. All public methods use internal critical sections and thread-safe lists to protect concurrent access to the key store, scope index, owner index and audit log. A single component can be shared by multiple server instances and accessed from any thread (server event handlers, timer threads, background workers) without external synchronization.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Stats: TsgcAPIKeyStats (read-only)` | [TsgcAPIKeyStats](../types/TsgcAPIKeyStats.md) | `__property TsgcAPIKeyStats * Stats /* read-only */;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Master switch. When False, ValidateKey and IsRequestAuthorized always return True and server auto-hooks become no-ops. |
| `Generation: TsgcAPIKeyGeneration` | [TsgcAPIKeyGeneration](../types/TsgcAPIKeyGeneration.md) | `__property TsgcAPIKeyGeneration * Generation;` | Controls how plaintext keys are built by IssueKey: KeyPrefix, KeyLength, Charset and optional checksum. |
| `Storage: TsgcAPIKeyStorage` | [TsgcAPIKeyStorage](../types/TsgcAPIKeyStorage.md) | `__property TsgcAPIKeyStorage * Storage;` | Controls where hashed keys and audit log are kept: in memory, in an optionally encrypted file, or in user hooks. |
| `Hashing: TsgcAPIKeyHashing` | [TsgcAPIKeyHashing](../types/TsgcAPIKeyHashing.md) | `__property TsgcAPIKeyHashing * Hashing;` | At-rest hash algorithm (SHA-256, SHA-512 or Bcrypt) with optional Salt and Iterations for key stretching. |
| `Scopes: TsgcAPIKeyScopeList` | [TsgcAPIKeyScopeList](../types/TsgcAPIKeyScopeList.md) | `__property TsgcAPIKeyScopeList * Scopes;` | Catalog of allowed scope strings enforced when keys are issued or checked for a required scope. |
| `Rotation: TsgcAPIKeyRotation` | [TsgcAPIKeyRotation](../types/TsgcAPIKeyRotation.md) | `__property TsgcAPIKeyRotation * Rotation;` | Grace-period and auto-rotate settings that let a new key replace an old one without downtime. |
| `Expiration: TsgcAPIKeyExpiration` | [TsgcAPIKeyExpiration](../types/TsgcAPIKeyExpiration.md) | `__property TsgcAPIKeyExpiration * Expiration;` | Default TTL, enforcement flag and background sweep interval controlling how issued keys age out. |
| `RateLimit: TsgcAPIKeyRateLimit` | [TsgcAPIKeyRateLimit](../types/TsgcAPIKeyRateLimit.md) | `__property TsgcAPIKeyRateLimit * RateLimit;` | Per-key rate-limit metadata (max requests per window) consumed by TsgcWSRateLimiter.PerAPIKey. |
| `Audit: TsgcAPIKeyAudit` | [TsgcAPIKeyAudit](../types/TsgcAPIKeyAudit.md) | `__property TsgcAPIKeyAudit * Audit;` | Ring-buffer and file-backed audit log of every key-lifecycle action with configurable retention. |
| `Validation: TsgcAPIKeyValidation` | [TsgcAPIKeyValidation](../types/TsgcAPIKeyValidation.md) | `__property TsgcAPIKeyValidation * Validation;` | How keys are extracted (header, query), transport rules (HTTPS, IP allowlist) and the FailClosed policy. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnKeyIssued: TsgcAPIKeyOnKeyIssued` | [TsgcAPIKeyOnKeyIssued](../types/TsgcAPIKeyOnKeyIssued.md) | `__property TsgcAPIKeyOnKeyIssued OnKeyIssued;` | Fired when a new key has been issued; carries the owner, plaintext key and scopes. |
| `OnKeyValidated: TsgcAPIKeyOnKeyValidated` | [TsgcAPIKeyOnKeyValidated](../types/TsgcAPIKeyOnKeyValidated.md) | `__property TsgcAPIKeyOnKeyValidated OnKeyValidated;` | Fired every time ValidateKey completes; carries the key, an aValid flag and the reason. |
| `OnKeyRevoked: TsgcAPIKeyOnKeyRevoked` | [TsgcAPIKeyOnKeyRevoked](../types/TsgcAPIKeyOnKeyRevoked.md) | `__property TsgcAPIKeyOnKeyRevoked OnKeyRevoked;` | Fired when a key has been revoked; carries the key and revocation reason. |
| `OnKeyRotated: TsgcAPIKeyOnKeyRotated` | [TsgcAPIKeyOnKeyRotated](../types/TsgcAPIKeyOnKeyRotated.md) | `__property TsgcAPIKeyOnKeyRotated OnKeyRotated;` | Fired when a key has been rotated; carries both the old and the new key. |
| `OnKeyExpired: TsgcAPIKeyOnKeyExpired` | [TsgcAPIKeyOnKeyExpired](../types/TsgcAPIKeyOnKeyExpired.md) | `__property TsgcAPIKeyOnKeyExpired OnKeyExpired;` | Fired by the background sweep when a key has expired (or NotifyBeforeExpirySec earlier). |
| `OnValidation: TsgcAPIKeyOnValidation` | [TsgcAPIKeyOnValidation](../types/TsgcAPIKeyOnValidation.md) | `__property TsgcAPIKeyOnValidation OnValidation;` | Final decision hook fired during ValidateKey; set Allow := False to reject a valid key. |
| `OnAuditEvent: TsgcAPIKeyOnAuditEvent` | [TsgcAPIKeyOnAuditEvent](../types/TsgcAPIKeyOnAuditEvent.md) | `__property TsgcAPIKeyOnAuditEvent OnAuditEvent;` | Fired for every audit entry; carries the full TsgcAPIKeyAuditEntry for SIEM forwarding. |
| `OnException: TsgcAPIKeyOnException` | [TsgcAPIKeyOnException](../types/TsgcAPIKeyOnException.md) | `__property TsgcAPIKeyOnException OnException;` |  |

## Methods

Delphi

```pascal
function IssueKey(const aOwner: string; const aScopes: TsgcAPIKeyScopes; aExpiresInSec: Integer = 0): string;
function ValidateKey(const aKey: string; const aRequiredScope: string = ''; const aIP: string = ''): Boolean;
function RevokeKey(const aKey: string; const aReason: string = ''): Boolean;
function RotateKey(const aOldKey: string; out aNewKey: string): Boolean;
function RenewKey(const aKey: string; aNewExpiresInSec: Integer): Boolean;
function GetKeyInfo(const aKey: string): TsgcAPIKeyInfo;
function GetKeysByOwner(const aOwner: string): TsgcAPIKeyArray;
function ListScopes(const aKey: string): TsgcAPIKeyScopes;
function IsExpired(const aKey: string): Boolean;
function IsRevoked(const aKey: string): Boolean;
function KeyExists(const aKey: string): Boolean;
procedure GrantScope(const aKey, aScope: string);
procedure RevokeScope(const aKey, aScope: string);
function HasScope(const aKey, aScope: string): Boolean;
function GetAuditLog(const aKey: string = ''; aMaxEntries: Integer = 100): TsgcAPIKeyAuditEntries;
procedure ClearAuditLog(const aKey: string = '');
procedure SaveToFile(const aFileName: string = '');
procedure LoadFromFile(const aFileName: string = '');
procedure ExportKeys(aStream: TStream);
procedure ImportKeys(aStream: TStream);
procedure PurgeExpired;
function Count: Integer;
function IsConnectionAllowed(const aIP: string): Boolean;
function IsMessageAllowed(const aIP: string; const aMessage: string = ''): Boolean;
procedure RegisterConnection(const aIP: string);
procedure UnregisterConnection(const aIP: string);
function IsRequestAuthorized(const aHeaders: string; const aQueryString: string = ''; const aIP: string = ''; const aRequiredScope: string = ''): Boolean;
function ExtractKeyFromHeaders(const aHeaders: string): string;
function ExtractKeyFromQuery(const aQueryString: string): string;
```

C++Builder

```cpp
UnicodeString __fastcall IssueKey(const UnicodeString aOwner, const TsgcAPIKeyScopes aScopes, int aExpiresInSec = 0);
bool __fastcall ValidateKey(const UnicodeString aKey, const UnicodeString aRequiredScope = '', const UnicodeString aIP = '');
bool __fastcall RevokeKey(const UnicodeString aKey, const UnicodeString aReason = '');
bool __fastcall RotateKey(const UnicodeString aOldKey, UnicodeString &aNewKey);
bool __fastcall RenewKey(const UnicodeString aKey, int aNewExpiresInSec);
TsgcAPIKeyInfo __fastcall GetKeyInfo(const UnicodeString aKey);
TsgcAPIKeyArray __fastcall GetKeysByOwner(const UnicodeString aOwner);
TsgcAPIKeyScopes __fastcall ListScopes(const UnicodeString aKey);
bool __fastcall IsExpired(const UnicodeString aKey);
bool __fastcall IsRevoked(const UnicodeString aKey);
bool __fastcall KeyExists(const UnicodeString aKey);
void __fastcall GrantScope(const UnicodeString aKey, const UnicodeString aScope);
void __fastcall RevokeScope(const UnicodeString aKey, const UnicodeString aScope);
bool __fastcall HasScope(const UnicodeString aKey, const UnicodeString aScope);
TsgcAPIKeyAuditEntries __fastcall GetAuditLog(const UnicodeString aKey = '', int aMaxEntries = 100);
void __fastcall ClearAuditLog(const UnicodeString aKey = '');
void __fastcall SaveToFile(const UnicodeString aFileName = '');
void __fastcall LoadFromFile(const UnicodeString aFileName = '');
void __fastcall ExportKeys(TStream * aStream);
void __fastcall ImportKeys(TStream * aStream);
void __fastcall PurgeExpired();
int __fastcall Count();
bool __fastcall IsConnectionAllowed(const UnicodeString aIP);
bool __fastcall IsMessageAllowed(const UnicodeString aIP, const UnicodeString aMessage = '');
void __fastcall RegisterConnection(const UnicodeString aIP);
void __fastcall UnregisterConnection(const UnicodeString aIP);
bool __fastcall IsRequestAuthorized(const UnicodeString aHeaders, const UnicodeString aQueryString = '', const UnicodeString aIP = '', const UnicodeString aRequiredScope = '');
UnicodeString __fastcall ExtractKeyFromHeaders(const UnicodeString aHeaders);
UnicodeString __fastcall ExtractKeyFromQuery(const UnicodeString aQueryString);
```

| Methods | Description |
| --- | --- |
| `IssueKey` | Generates, hashes and stores a new key; returns the plaintext (only time it can be observed). |
| `ValidateKey` | Validates a raw key and optionally enforces a required scope and records the requester's IP. |
| `RevokeKey` | Marks a key as revoked; subsequent ValidateKey calls return False. |
| `RotateKey` | Issues a fresh key for the same owner and scopes and marks the old one kksRotated. |
| `RenewKey` | Extends the key's expiration by the given number of seconds from now. |
| `ListScopes` | Returns the scopes attached to a key. |
| `IsExpired` | Returns True if the key is past its expiry. |
| `IsRevoked` | Returns True if the key is revoked. |
| `KeyExists` | Returns True if the key is known (active, revoked, expired or rotated). |
| `GrantScope` | Adds a scope to an existing key. |
| `RevokeScope` | Removes a scope from an existing key. |
| `HasScope` | Returns True if the key carries the given scope. |
| `ClearAuditLog` | Clears the audit log for a specific key or (when empty) for all keys. |
| `SaveToFile` | Persists keys and audit log to the given file (falls back to Storage.FileName when empty). |
| `LoadFromFile` | Restores keys and audit log from file. |
| `ExportKeys` | Stream-based export of keys and audit log. |
| `ImportKeys` | Stream-based import of keys and audit log. |
| `PurgeExpired` | Removes all keys whose ExpiresAt is in the past. |
| `Count` | Returns the number of keys currently stored. |
| `IsConnectionAllowed` | Server hook enforcing the optional IPAllowlist when FailClosed is True. |
| `IsMessageAllowed` | Server hook called for every inbound message; IP-level no-op by default. |
| `RegisterConnection` | Tracks a new connection. Called automatically by the server. |
| `UnregisterConnection` | Releases tracking for a connection. Called automatically on disconnect. |
| `IsRequestAuthorized` | One-shot authorization check: extracts the key from headers or query string and validates it. |
| `ExtractKeyFromHeaders` | Parses the Validation.HeaderName value out of a raw HTTP header block. |
| `ExtractKeyFromQuery` | Parses the Validation.QueryParamName value out of a raw query string. |

## Method details

### IssueKey

Generates, hashes and stores a new key; returns the plaintext (only time it can be observed).

```pascal
function IssueKey(const aOwner: string; const aScopes: TsgcAPIKeyScopes; aExpiresInSec: Integer = 0): string;
```

```cpp
UnicodeString __fastcall IssueKey(const UnicodeString aOwner, const TsgcAPIKeyScopes aScopes, int aExpiresInSec = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aOwner` | `const string` | Tenant, customer or user identifier the key is issued to. Indexed so GetKeysByOwner can look up all keys for a tenant. |
| `aScopes` | `const TsgcAPIKeyScopes` | Array of scope strings to attach to the key. Every entry must already exist (and be enabled) in the Scopes catalog when Scopes.Enabled is True. |
| `aExpiresInSec` | `Integer` | Lifetime of the key in seconds from now. Pass 0 to inherit Expiration.DefaultTTLSec; pass 0 with DefaultTTLSec = 0 for a key that never expires. |

**Returns:** The plaintext key (prefix + random body + optional checksum) — this is the only time the raw value is observable; only its hash is persisted. Deliver it to the customer from this call or from the OnKeyIssued handler. (`string`)

**Remarks**

Generates a cryptographically random key body according to the Generation group, prepends the KeyPrefix, appends a checksum when IncludeChecksum is True, then hashes the full plaintext with the Hashing group and stores the digest plus owner, scopes, timestamps and status (`kksActive`). Fires OnKeyIssued, appends an audit entry with action `kaaIssued`, updates Stats and — when StorageType is `kstFile` — triggers a persist. Raises if Generation.Enabled is False.

**Example**

```pascal
var
  vKey: string;
begin
  vKey := sgcWSAPIKeyManager1.IssueKey('customer-123',
    TsgcAPIKeyScopes.Create('read:orders', 'write:orders'),
    30 * 86400);
  ShowMessage('Deliver to customer once: ' + vKey);
end;
```

### ValidateKey

Validates a raw key and optionally enforces a required scope and records the requester's IP.

```pascal
function ValidateKey(const aKey: string; const aRequiredScope: string = ''; const aIP: string = ''): Boolean;
```

```cpp
bool __fastcall ValidateKey(const UnicodeString aKey, const UnicodeString aRequiredScope = '', const UnicodeString aIP = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key as presented by the client (the value the customer received from IssueKey). The method re-hashes it internally before comparing. |
| `aRequiredScope` | `const string` | Optional scope the key must carry. Empty skips the scope check; a non-empty value is matched against the scopes stored on the key. |
| `aIP` | `const string` | Requester IP used for the IPAllowlist check and recorded on the audit entry when Audit.IncludeIP is True. |

**Returns:** True when the key is known, active (or within its rotation grace window), not expired, not revoked, matches aRequiredScope (when supplied) and passes the IPAllowlist / OnValidation hooks. False otherwise. (`Boolean`)

**Remarks**

Constant-time compares the re-hashed key against the stored digest, checks status (`kksActive` or `kksRotated` within GracePeriodSec), runs IsExpired when EnforceExpiry is True, verifies the scope with HasScope, applies the IPAllowlist and finally calls OnValidation where custom logic can still overturn the result. Every call increments Stats.TotalValidations (and TotalValidationFailures on reject), fires OnKeyValidated with the machine-readable reason and appends an audit entry. When Enabled is False it short-circuits to True.

**Example**

```pascal
if not sgcWSAPIKeyManager1.ValidateKey(vRawKey, 'read:orders', Connection.IP) then
  Connection.Disconnect;
```

### RevokeKey

Marks a key as revoked; subsequent ValidateKey calls return False.

```pascal
function RevokeKey(const aKey: string; const aReason: string = ''): Boolean;
```

```cpp
bool __fastcall RevokeKey(const UnicodeString aKey, const UnicodeString aReason = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key to revoke (the manager re-hashes it internally to find the stored entry). |
| `aReason` | `const string` | Human-readable reason recorded on the audit entry and passed to OnKeyRevoked (for example `'customer cancelled subscription'`, `'key leaked on GitHub'`). |

**Returns:** True when a matching key was found and its status transitioned to `kksRevoked`. False when the key is unknown or was already revoked. (`Boolean`)

**Remarks**

Immediate and irreversible — the stored entry keeps its hash (so it cannot be re-used as a fresh key) but its status becomes `kksRevoked` and every future ValidateKey call rejects it with reason `"revoked"`. Fires OnKeyRevoked, appends a `kaaRevoked` audit entry, decrements Stats.ActiveKeys and increments Stats.RevokedKeys. Use RotateKey instead when the customer should keep working under a new key; use RevokeKey when the key must be killed without a replacement (cancelled subscription, compromise with no follow-up).

**Example**

```pascal
// Subscription cancellation — kill the key with no replacement
sgcWSAPIKeyManager1.RevokeKey(vKey, 'customer cancelled subscription');
```

### RotateKey

Issues a fresh key for the same owner and scopes and marks the old one kksRotated.

```pascal
function RotateKey(const aOldKey: string; out aNewKey: string): Boolean;
```

```cpp
bool __fastcall RotateKey(const UnicodeString aOldKey, UnicodeString &aNewKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aOldKey` | `const string` | Raw plaintext key to rotate. Must currently resolve to an active (or already-rotated within grace) entry. |
| `aNewKey` | `out string` | Receives the freshly issued plaintext key (same owner, same scopes, same remaining TTL). Returned only here — only its hash is persisted. |

**Returns:** True when the old key was located and the new one issued. False when the old key is unknown, already revoked, or expired. (`Boolean`)

**Remarks**

Issues a fresh key for the owner and scopes of the old one, stamps the old entry with status `kksRotated` and stores a rotation timestamp so ValidateKey keeps accepting it for `Rotation.GracePeriodSec` seconds — the customer can deploy the new key without an outage. After the grace window elapses the old key is silently invalidated. Fires OnKeyRotated, appends a `kaaRotated` audit entry and updates Stats. Enable Rotation.Enabled to get the full grace-period behaviour; when disabled, the old key is invalidated immediately.

**Example**

```pascal
// Leaked key — issue replacement but keep old one alive 24h during grace
var
  vNewKey: string;
begin
  if sgcWSAPIKeyManager1.RotateKey(vOldKey, vNewKey) then
    SendMail(vCustomer, 'Your new API key: ' + vNewKey);
end;
```

### RenewKey

Extends the key's expiration by the given number of seconds from now.

```pascal
function RenewKey(const aKey: string; aNewExpiresInSec: Integer): Boolean;
```

```cpp
bool __fastcall RenewKey(const UnicodeString aKey, int aNewExpiresInSec);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key whose expiry will be pushed forward. |
| `aNewExpiresInSec` | `Integer` | New lifetime in seconds, measured from now. The stored `ExpiresAt` is set to `Now + aNewExpiresInSec`. Pass 0 to clear the expiry (key never expires). |

**Returns:** True when a matching key was found and its ExpiresAt was updated. False when the key is unknown, revoked or already expired. (`Boolean`)

**Remarks**

Overwrites the key's `ExpiresAt` with an absolute timestamp `aNewExpiresInSec` seconds from now — it does not add seconds on top of the existing expiry. Use it when a customer renews their contract: rather than issuing a new key, just push the deadline out another 90 days. The audit log records the renewal and Stats.LastIssuedAt is not touched (renewal is not a reissue). Combine with OnKeyExpired (fired NotifyBeforeExpirySec early) to drive automated renewal reminders.

**Example**

```pascal
// Contract renewed — give the customer another 90 days
sgcWSAPIKeyManager1.RenewKey(vKey, 90 * 86400);
```

### ListScopes

Returns the scopes attached to a key.

```pascal
function ListScopes(const aKey: string): TsgcAPIKeyScopes;
```

```cpp
TsgcAPIKeyScopes __fastcall ListScopes(const UnicodeString aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key to inspect (re-hashed internally). |

**Returns:** A `TsgcAPIKeyScopes` dynamic array (`array of string`) with the scope identifiers attached to the key. Empty array when the key is unknown or carries no scopes. The returned array is a copy — modifying it does not alter the stored state. (`TsgcAPIKeyScopes`)

**Remarks**

Read-only snapshot of the scope list currently stored for the key, in insertion order. Use it to paint the "Permissions" panel of an admin UI, to mirror scopes into a JWT claim set, or to compare against the Scopes catalog when auditing drift. To check a single scope use HasScope (constant-time) rather than scanning the array yourself.

**Example**

```pascal
var
  oScopes: TsgcAPIKeyScopes;
  vScope: string;
begin
  oScopes := sgcWSAPIKeyManager1.ListScopes(vKey);
  for vScope in oScopes do
    Memo1.Lines.Add('Scope: ' + vScope);
end;
```

### IsExpired

Returns True if the key is past its expiry.

```pascal
function IsExpired(const aKey: string): Boolean;
```

```cpp
bool __fastcall IsExpired(const UnicodeString aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key to query (re-hashed internally to locate the stored entry). |

**Returns:** True when the key exists and its `ExpiresAt` is non-zero and already in the past. False when the key is unknown, has no expiry (`ExpiresAt = 0`), or is still within its validity window. (`Boolean`)

**Remarks**

Pure lookup — does not alter status, fire events or touch the audit log. Use it for read-only introspection (admin dashboard, diagnostic tooling) when you need the expiry state independent of the full ValidateKey pipeline. Note that a key can be past its expiry but still validate until the background sweep flips its status to `kksExpired`; ValidateKey always re-checks the timestamp when Expiration.EnforceExpiry is True.

**Example**

```pascal
if sgcWSAPIKeyManager1.IsExpired(vKey) then
  Memo1.Lines.Add('Key expired — trigger renewal reminder.');
```

### IsRevoked

Returns True if the key is revoked.

```pascal
function IsRevoked(const aKey: string): Boolean;
```

```cpp
bool __fastcall IsRevoked(const UnicodeString aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key to query (re-hashed internally). |

**Returns:** True when the stored entry exists and its status is `kksRevoked`. False when the key is unknown, active, expired or rotated. (`Boolean`)

**Remarks**

Pure status lookup — no side effects, no audit entry. Useful for UI states ("show Reinstate button when revoked, show Rotate button otherwise") and for custom business rules inside OnValidation. Does not re-run the full ValidateKey pipeline; use ValidateKey itself when you need the combined answer covering expiry, scope, IP and OnValidation veto.

**Example**

```pascal
ButtonReinstate.Enabled := sgcWSAPIKeyManager1.IsRevoked(vKey);
```

### KeyExists

Returns True if the key is known (active, revoked, expired or rotated).

```pascal
function KeyExists(const aKey: string): Boolean;
```

```cpp
bool __fastcall KeyExists(const UnicodeString aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key to probe (re-hashed internally). |

**Returns:** True whenever an entry with the matching hash exists regardless of its status (`kksActive`, `kksRevoked`, `kksExpired` or `kksRotated`). False only when the key has never been issued by this manager instance. (`Boolean`)

**Remarks**

Presence-only check — does not imply validity. Use it to distinguish "unknown key" from "known key that is currently rejected" in user-facing error messages, and for de-duplication when importing keys from another manager instance. The hash comparison is constant-time.

**Example**

```pascal
if not sgcWSAPIKeyManager1.KeyExists(vKey) then
  ShowMessage('Unknown key — please check for typos.');
```

### GrantScope

Adds a scope to an existing key.

```pascal
procedure GrantScope(const aKey, aScope: string);
```

```cpp
void __fastcall GrantScope(const UnicodeString aKey, const UnicodeString aScope);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key whose scope list will be extended. |
| `aScope` | `const string` | Case-sensitive scope identifier to add (for example `write:shipments`). Must already exist in the Scopes catalog when Scopes.Enabled is True. |

**Remarks**

Attaches an additional scope to an issued key without re-issuing it — the customer keeps the same key string but can now hit endpoints that require the new scope. No-op when the scope is already present. Appends a `kaaScopeGranted` audit entry (with the scope name in Details when Audit.IncludePayload is True) and persists the change when StorageType is `kstFile`. Use it to upgrade a customer's plan in-flight.

**Example**

```pascal
// Upgrade: customer also needs to create shipments now
sgcWSAPIKeyManager1.GrantScope(vKey, 'write:shipments');
```

### RevokeScope

Removes a scope from an existing key.

```pascal
procedure RevokeScope(const aKey, aScope: string);
```

```cpp
void __fastcall RevokeScope(const UnicodeString aKey, const UnicodeString aScope);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key whose scope list will be trimmed. |
| `aScope` | `const string` | Case-sensitive scope identifier to remove. No-op when the scope is not currently attached. |

**Remarks**

Removes a single scope from an issued key without invalidating the key itself — the customer keeps using the same key string but loses access to endpoints that required the dropped scope. Appends a `kaaScopeRevoked` audit entry and persists the change when StorageType is `kstFile`. Use it for plan downgrades or targeted permission reductions. To strip every scope at once, call RevokeScope repeatedly or RevokeKey instead when the key should be killed outright.

**Example**

```pascal
// Downgrade: customer no longer has write access
sgcWSAPIKeyManager1.RevokeScope(vKey, 'write:shipments');
```

### HasScope

Returns True if the key carries the given scope.

```pascal
function HasScope(const aKey, aScope: string): Boolean;
```

```cpp
bool __fastcall HasScope(const UnicodeString aKey, const UnicodeString aScope);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key to inspect (re-hashed internally to locate the entry). |
| `aScope` | `const string` | Case-sensitive scope identifier to check for. |

**Returns:** True when the key exists, its scope list contains `aScope`, and the matching Scopes catalog entry is itself enabled. False in every other case (unknown key, scope absent, catalog entry disabled). (`Boolean`)

**Remarks**

Pure lookup, no side effects. Used internally by ValidateKey and IsRequestAuthorized when a `aRequiredScope` is supplied; you can also call it directly for fine-grained branches inside a request handler ("this endpoint needs `write:orders`, escalate error message if only `read:orders` is present"). A disabled Scopes.Scopes[x] entry causes HasScope to return False even when the scope is attached — that is how the catalog's own Enabled flag revokes a scope company-wide.

**Example**

```pascal
if not sgcWSAPIKeyManager1.HasScope(vKey, 'write:orders') then
  Response.StatusCode := 403;
```

### ClearAuditLog

Clears the audit log for a specific key or (when empty) for all keys.

```pascal
procedure ClearAuditLog(const aKey: string = '');
```

```cpp
void __fastcall ClearAuditLog(const UnicodeString aKey = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Raw plaintext key whose entries should be discarded. Pass an empty string to wipe the entire audit log. |

**Remarks**

Destructive — removes every audit entry whose `KeyPrefix` matches the supplied key (or every entry when `aKey` is empty). The file-backed log (when `Audit.LogFile` is set) is truncated accordingly. Use it to honour a GDPR erasure request for a specific customer's key, or to shrink the log after exporting it to your SIEM. Does not affect the key store itself — the key continues to validate normally afterwards. Fires nothing (the clear action itself is not audited).

**Example**

```pascal
// GDPR erasure for a single customer key
sgcWSAPIKeyManager1.ClearAuditLog(vKey);

// Wipe the entire audit log
sgcWSAPIKeyManager1.ClearAuditLog;
```

### SaveToFile

Persists keys and audit log to the given file (falls back to Storage.FileName when empty).

```pascal
procedure SaveToFile(const aFileName: string = '');
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Destination path. Empty means use `Storage.FileName`; raises when both are empty. |

**Remarks**

Writes the key store (hashes + metadata) and the audit log to a single file, encrypting it with `Storage.EncryptionKey` when `Storage.EncryptAtRest` is True. Plaintext keys are never written — only their hashes survive, so SaveToFile is safe on shared or backup storage. The file carries a versioned header (`SGCAPIKEYS:1`) so a future release can upgrade the format transparently. The background sweep triggers SaveToFile automatically every `Storage.AutoSaveSeconds` seconds when StorageType is `kstFile`; call it manually before a controlled shutdown or after a bulk administrative change.

**Example**

```pascal
// Explicit flush before shutdown
sgcWSAPIKeyManager1.SaveToFile('apikeys.dat');
```

### LoadFromFile

Restores keys and audit log from file.

```pascal
procedure LoadFromFile(const aFileName: string = '');
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Source path. Empty means use `Storage.FileName`. Returns silently when the path does not exist (first-run scenario). |

**Remarks**

Populates the in-memory store and audit log from a previously saved file, decrypting it with `Storage.EncryptionKey` when the file is encrypted. Existing in-memory entries are replaced wholesale — call it exactly once at startup, before assigning the manager to a server's APIKeyManager property. Validates the versioned header and raises on a mismatch or a failed decryption. Stats counters are rebuilt from the loaded entries.

**Example**

```pascal
// Restore state at startup, then attach the manager to the server
sgcWSAPIKeyManager1.LoadFromFile('apikeys.dat');
sgcWebSocketHTTPServer1.APIKeyManager := sgcWSAPIKeyManager1;
sgcWebSocketHTTPServer1.Active := True;
```

### ExportKeys

Stream-based export of keys and audit log.

```pascal
procedure ExportKeys(aStream: TStream);
```

```cpp
void __fastcall ExportKeys(TStream * aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `TStream` | Destination stream; written sequentially from the current Position. Any `TStream` descendant works (`TFileStream`, `TMemoryStream`, HTTP response streams, custom streams for database or cloud storage). |

**Remarks**

Stream-based counterpart of SaveToFile. Writes exactly the same binary payload (versioned header + hashed keys + audit entries, optionally encrypted with `Storage.EncryptionKey`) into the supplied stream. Use it to replicate the key store to another process, push it into a database BLOB column, or stream it to a disaster-recovery bucket — you are not limited to the local file system. Plaintext keys are never emitted, only their hashes.

**Example**

```pascal
// Push the key store into an HTTP response for replication to a standby
var
  oStream: TMemoryStream;
begin
  oStream := TMemoryStream.Create;
  try
    sgcWSAPIKeyManager1.ExportKeys(oStream);
    oStream.Position := 0;
    Response.ContentStream := oStream;
    Response.SendResponse;
  finally
    sgcFree(oStream);
  end;
end;
```

### ImportKeys

Stream-based import of keys and audit log.

```pascal
procedure ImportKeys(aStream: TStream);
```

```cpp
void __fastcall ImportKeys(TStream * aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `TStream` | Source stream positioned at the start of a payload previously produced by ExportKeys or SaveToFile. Read from the current Position to the end. |

**Remarks**

Stream-based counterpart of LoadFromFile. Parses the versioned header, decrypts the payload with `Storage.EncryptionKey` when needed, then replaces the in-memory key store and audit log with the contents of the stream. Raises on header mismatch, bad decryption or truncated input. Useful for failover (pull state from an HTTP replication endpoint) and for tests (snapshot the store into a `TMemoryStream`, mutate, then roll back with ImportKeys).

**Example**

```pascal
// Pull the key store from a replication endpoint on startup
var
  oStream: TMemoryStream;
begin
  oStream := TMemoryStream.Create;
  try
    oHTTPClient.Get('https://primary/apikeys/replicate', oStream);
    oStream.Position := 0;
    sgcWSAPIKeyManager1.ImportKeys(oStream);
  finally
    sgcFree(oStream);
  end;
end;
```

### PurgeExpired

Removes all keys whose ExpiresAt is in the past.

```pascal
procedure PurgeExpired;
```

```cpp
void __fastcall PurgeExpired();
```

**Remarks**

Destructive compaction step — permanently deletes every entry with a non-zero `ExpiresAt` that is already in the past, regardless of status. Unlike the background sweep (which just flips status to `kksExpired` and fires OnKeyExpired), this call removes the storage row entirely — KeyExists will return False afterwards. Use it from an admin action or a nightly maintenance job to keep the key file small; do *not* call it before having processed OnKeyExpired events you rely on. Audit entries are kept untouched (they are only pruned by Audit.RetentionDays).

**Example**

```pascal
// Nightly maintenance — free storage by compacting expired rows
sgcWSAPIKeyManager1.PurgeExpired;
sgcWSAPIKeyManager1.SaveToFile;
```

### Count

Returns the number of keys currently stored.

```pascal
function Count: Integer;
```

```cpp
int __fastcall Count();
```

**Returns:** Total number of entries in the key store including active, revoked, expired and rotated ones (but excluding entries already purged by PurgeExpired). (`Integer`)

**Remarks**

Fast, thread-safe read — no iteration involved. Use it for capacity monitoring ("alert when we are approaching our licensed tenant count") and for quick assertions in tests. For a breakdown by status query `Stats.ActiveKeys`, `Stats.RevokedKeys` and `Stats.ExpiredKeys` instead.

**Example**

```pascal
LabelTotal.Caption := Format('Total keys in store: %d', [sgcWSAPIKeyManager1.Count]);
```

### IsConnectionAllowed

Server hook enforcing the optional IPAllowlist when FailClosed is True.

```pascal
function IsConnectionAllowed(const aIP: string): Boolean;
```

```cpp
bool __fastcall IsConnectionAllowed(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | Peer IP of the incoming TCP connection as reported by the server socket. |

**Returns:** False only when Enabled is True, `Validation.FailClosed` is True, `Validation.IPAllowlist` is non-empty and the supplied IP is not a member. True in every other case (allowlist empty, FailClosed off, component disabled). (`Boolean`)

**Remarks**

Server-side hook invoked automatically by `TsgcWebSocketHTTPServer` and `TsgcWSServer_HTTPAPI` when this manager is assigned to their APIKeyManager property. Runs before the HTTP headers are available, so it only enforces the IP allowlist — actual API-key authentication happens later from IsRequestAuthorized in OnConnect. Do not call it manually unless you are bridging the manager into a custom server loop.

**Example**

```pascal
// Custom server loop bridging the manager
if not sgcWSAPIKeyManager1.IsConnectionAllowed(oPeer.IP) then
  oPeer.Disconnect;
```

### IsMessageAllowed

Server hook called for every inbound message; IP-level no-op by default.

```pascal
function IsMessageAllowed(const aIP: string; const aMessage: string = ''): Boolean;
```

```cpp
bool __fastcall IsMessageAllowed(const UnicodeString aIP, const UnicodeString aMessage = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | Peer IP of the connection sending the message. |
| `aMessage` | `const string` | Raw message payload. Ignored by the default implementation; subclasses may inspect it. |

**Returns:** True by default. Returns False only when the IP fails IsConnectionAllowed (that is, when Enabled is True, FailClosed is True, the IPAllowlist is non-empty and the IP is not in it). (`Boolean`)

**Remarks**

Per-message hook invoked automatically by the server for every inbound frame. The stock implementation re-checks the IP allowlist and lets every message through otherwise — API-key authentication is not repeated per message (the initial handshake has already established identity). Override in a subclass if you need payload-based filtering. Do not perform expensive work here: this is on the hot path of every WebSocket frame.

**Example**

```pascal
// Custom subclass adding payload-based filtering
function TMyAPIKeyManager.IsMessageAllowed(const aIP, aMessage: string): Boolean;
begin
  Result := inherited IsMessageAllowed(aIP, aMessage);
  if Result and (Length(aMessage) > 1024 * 1024) then
    Result := False; // reject oversized frames
end;
```

### RegisterConnection

Tracks a new connection. Called automatically by the server.

```pascal
procedure RegisterConnection(const aIP: string);
```

```cpp
void __fastcall RegisterConnection(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | Peer IP of the newly accepted connection. |

**Remarks**

Bookkeeping hook invoked automatically by the server after IsConnectionAllowed returns True — it is the symmetric counterpart of UnregisterConnection. The stock implementation is a no-op placeholder; override in a subclass if you want to track live connection counts per IP or enrich audit entries with session-level context. Safe to call manually from custom server code, but under normal use you should never need to.

**Example**

```pascal
// Called automatically by TsgcWebSocketHTTPServer. Custom loops:
sgcWSAPIKeyManager1.RegisterConnection(oPeer.IP);
```

### UnregisterConnection

Releases tracking for a connection. Called automatically on disconnect.

```pascal
procedure UnregisterConnection(const aIP: string);
```

```cpp
void __fastcall UnregisterConnection(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | Peer IP of the connection that just closed. |

**Remarks**

Counterpart to RegisterConnection — called automatically by the server on OnDisconnect so any per-connection state the key manager is holding (for custom subclasses that track live counts or rolling metrics) can be released. The stock implementation is a no-op placeholder. Under normal deployment with `TsgcWebSocketHTTPServer.APIKeyManager` assigned you never call it manually.

**Example**

```pascal
// Called automatically by the server on disconnect. Custom loops:
sgcWSAPIKeyManager1.UnregisterConnection(oPeer.IP);
```

### IsRequestAuthorized

One-shot authorization check: extracts the key from headers or query string and validates it.

```pascal
function IsRequestAuthorized(const aHeaders: string; const aQueryString: string = ''; const aIP: string = ''; const aRequiredScope: string = ''): Boolean;
```

```cpp
bool __fastcall IsRequestAuthorized(const UnicodeString aHeaders, const UnicodeString aQueryString = '', const UnicodeString aIP = '', const UnicodeString aRequiredScope = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aHeaders` | `const string` | Raw HTTP header block (typically `Connection.HeadersRequest.Text`). ExtractKeyFromHeaders reads Validation.HeaderName (`X-API-Key` by default) from it. |
| `aQueryString` | `const string` | Raw query string (or full URL). Used as a fallback when the header is absent — ExtractKeyFromQuery reads Validation.QueryParamName (`api_key` by default). |
| `aIP` | `const string` | Requester IP used for the IPAllowlist check and recorded on the audit entry. |
| `aRequiredScope` | `const string` | Optional scope the key must carry (leave empty for a presence-only check). |

**Returns:** True when a key was found in the headers or query string and passed ValidateKey with the given scope and IP constraints. False otherwise (no key present, invalid, revoked, expired, wrong scope, IP not allowlisted, RequireHTTPS failed). (`Boolean`)

**Remarks**

The recommended integration point — call it from the server's OnConnect event where `Connection.HeadersRequest` is first populated. Combines ExtractKeyFromHeaders / ExtractKeyFromQuery with ValidateKey in one call, honouring `Validation.RequireHTTPS` (header block must contain evidence of HTTPS transport), `Validation.IPAllowlist` and `Validation.FailClosed`. Returns False (and appends a `kaaValidationFailed` audit entry) whenever no key can be located — exactly what FailClosed demands. Disconnect the client when this returns False.

**Example**

```pascal
procedure TForm1.WSServerConnect(Connection: TsgcWSConnection);
begin
  if not sgcWSAPIKeyManager1.IsRequestAuthorized(
    Connection.HeadersRequest.Text, Connection.URL, Connection.IP, 'read:orders') then
    Connection.Disconnect;
end;
```

### ExtractKeyFromHeaders

Parses the Validation.HeaderName value out of a raw HTTP header block.

```pascal
function ExtractKeyFromHeaders(const aHeaders: string): string;
```

```cpp
UnicodeString __fastcall ExtractKeyFromHeaders(const UnicodeString aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aHeaders` | `const string` | Raw HTTP header block (typically `Connection.HeadersRequest.Text`) — one `Name: Value` pair per line. |

**Returns:** Header value trimmed of whitespace, or an empty string when the configured header is absent. Header-name matching is case-insensitive per RFC 7230. (`string`)

**Remarks**

Low-level parser used internally by IsRequestAuthorized. Reads the header named by `Validation.HeaderName` (default `X-API-Key`) from the supplied block. Exposed publicly so custom integrations can reuse the same parsing when they extract the key ahead of time (for example to log the incoming key prefix before calling ValidateKey). Note: this does not validate the key; pair it with ValidateKey to actually authorize the request.

**Example**

```pascal
var
  vKey: string;
begin
  vKey := sgcWSAPIKeyManager1.ExtractKeyFromHeaders(Connection.HeadersRequest.Text);
  if vKey <> '' then
    Log('Incoming key prefix: ' + Copy(vKey, 1, 10) + '…');
end;
```

### ExtractKeyFromQuery

Parses the Validation.QueryParamName value out of a raw query string.

```pascal
function ExtractKeyFromQuery(const aQueryString: string): string;
```

```cpp
UnicodeString __fastcall ExtractKeyFromQuery(const UnicodeString aQueryString);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQueryString` | `const string` | Raw query string (may include a leading `?`) or a full URL — anything after the first `?` is parsed as `name=value&…`. |

**Returns:** URL-decoded value of the configured parameter, or an empty string when the parameter is absent or empty. (`string`)

**Remarks**

Low-level parser used as a fallback inside IsRequestAuthorized when no header value is found. Reads the parameter named by `Validation.QueryParamName` (default `api_key`) from the supplied query string, honouring standard URL decoding (`%XX`, `+` as space). Useful when clients cannot set custom headers (CDN caches, `<img>` tags, server-side redirects). Prefer the header over the query-string form in production — query-string keys tend to leak into access logs and browser history.

**Example**

```pascal
var
  vKey: string;
begin
  vKey := sgcWSAPIKeyManager1.ExtractKeyFromQuery(Connection.URL);
  if vKey = '' then
    vKey := sgcWSAPIKeyManager1.ExtractKeyFromHeaders(Connection.HeadersRequest.Text);
end;
```

