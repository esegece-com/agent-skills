# TsgcWSAPIKeyManager

unit: sgcWebSocket_Server_APIKeyManager
Edition: Professional

Add `sgcWebSocket_Server_APIKeyManager` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
| `OnKeyIssued: TsgcAPIKeyOnKeyIssued` | [TsgcAPIKeyOnKeyIssued](../types/TsgcAPIKeyOnKeyIssued.md) | `__property TsgcAPIKeyOnKeyIssued * OnKeyIssued;` | Fired when a new key has been issued; carries the owner, plaintext key and scopes. |
| `OnKeyValidated: TsgcAPIKeyOnKeyValidated` | [TsgcAPIKeyOnKeyValidated](../types/TsgcAPIKeyOnKeyValidated.md) | `__property TsgcAPIKeyOnKeyValidated * OnKeyValidated;` | Fired every time ValidateKey completes; carries the key, an aValid flag and the reason. |
| `OnKeyRevoked: TsgcAPIKeyOnKeyRevoked` | [TsgcAPIKeyOnKeyRevoked](../types/TsgcAPIKeyOnKeyRevoked.md) | `__property TsgcAPIKeyOnKeyRevoked * OnKeyRevoked;` | Fired when a key has been revoked; carries the key and revocation reason. |
| `OnKeyRotated: TsgcAPIKeyOnKeyRotated` | [TsgcAPIKeyOnKeyRotated](../types/TsgcAPIKeyOnKeyRotated.md) | `__property TsgcAPIKeyOnKeyRotated * OnKeyRotated;` | Fired when a key has been rotated; carries both the old and the new key. |
| `OnKeyExpired: TsgcAPIKeyOnKeyExpired` | [TsgcAPIKeyOnKeyExpired](../types/TsgcAPIKeyOnKeyExpired.md) | `__property TsgcAPIKeyOnKeyExpired * OnKeyExpired;` | Fired by the background sweep when a key has expired (or NotifyBeforeExpirySec earlier). |
| `OnValidation: TsgcAPIKeyOnValidation` | [TsgcAPIKeyOnValidation](../types/TsgcAPIKeyOnValidation.md) | `__property TsgcAPIKeyOnValidation * OnValidation;` | Final decision hook fired during ValidateKey; set Allow := False to reject a valid key. |
| `OnAuditEvent: TsgcAPIKeyOnAuditEvent` | [TsgcAPIKeyOnAuditEvent](../types/TsgcAPIKeyOnAuditEvent.md) | `__property TsgcAPIKeyOnAuditEvent OnAuditEvent;` | Fired for every audit entry; carries the full TsgcAPIKeyAuditEntry for SIEM forwarding. |
| `OnException: TsgcAPIKeyOnException` | [TsgcAPIKeyOnException](../types/TsgcAPIKeyOnException.md) | `__property TsgcAPIKeyOnException * OnException;` |  |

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
function GetAuditLog(const aKey: string = ''; aMaxEntries: Integer = 100) : TsgcAPIKeyAuditEntries;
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
UnicodeString __fastcall IssueKey(const UnicodeString aOwner, const TsgcAPIKeyScopes * aScopes, int aExpiresInSec = 0);
bool __fastcall ValidateKey(const UnicodeString aKey, const UnicodeString aRequiredScope = '', const UnicodeString aIP = '');
bool __fastcall RevokeKey(const UnicodeString aKey, const UnicodeString aReason = '');
bool __fastcall RotateKey(const UnicodeString aOldKey, UnicodeString &aNewKey);
bool __fastcall RenewKey(const UnicodeString aKey, int aNewExpiresInSec);
TsgcAPIKeyInfo * __fastcall GetKeyInfo(const UnicodeString aKey);
TsgcAPIKeyArray * __fastcall GetKeysByOwner(const UnicodeString aOwner);
TsgcAPIKeyScopes * __fastcall ListScopes(const UnicodeString aKey);
bool __fastcall IsExpired(const UnicodeString aKey);
bool __fastcall IsRevoked(const UnicodeString aKey);
bool __fastcall KeyExists(const UnicodeString aKey);
void __fastcall GrantScope(const UnicodeString aKey, const UnicodeString aScope);
void __fastcall RevokeScope(const UnicodeString aKey, const UnicodeString aScope);
bool __fastcall HasScope(const UnicodeString aKey, const UnicodeString aScope);
TsgcAPIKeyAuditEntries * __fastcall GetAuditLog(const UnicodeString aKey = '', int aMaxEntries = 100);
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

