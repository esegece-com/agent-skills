# TsgcWSAPIKeyManager

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_APIKeyManager

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAPIKeyAudit Audit { get; }` | [TsgcAPIKeyAudit](../types/TsgcAPIKeyAudit.md) |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcAPIKeyExpiration Expiration { get; }` | [TsgcAPIKeyExpiration](../types/TsgcAPIKeyExpiration.md) |
| `TsgcAPIKeyGeneration Generation { get; }` | [TsgcAPIKeyGeneration](../types/TsgcAPIKeyGeneration.md) |
| `TsgcAPIKeyHashing Hashing { get; }` | [TsgcAPIKeyHashing](../types/TsgcAPIKeyHashing.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcAPIKeyRateLimit RateLimit { get; }` | [TsgcAPIKeyRateLimit](../types/TsgcAPIKeyRateLimit.md) |
| `TsgcAPIKeyRotation Rotation { get; }` | [TsgcAPIKeyRotation](../types/TsgcAPIKeyRotation.md) |
| `TsgcAPIKeyScopeList Scopes { get; }` | [TsgcAPIKeyScopeList](../types/TsgcAPIKeyScopeList.md) |
| `TsgcAPIKeyStats Stats { get; }` | [TsgcAPIKeyStats](../types/TsgcAPIKeyStats.md) |
| `TsgcAPIKeyStorage Storage { get; }` | [TsgcAPIKeyStorage](../types/TsgcAPIKeyStorage.md) |
| `TsgcAPIKeyValidation Validation { get; }` | [TsgcAPIKeyValidation](../types/TsgcAPIKeyValidation.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAuditEvent` | [TsgcAPIKeyOnAuditEvent](../types/TsgcAPIKeyOnAuditEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcAPIKeyOnException](../types/TsgcAPIKeyOnException.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnKeyExpired` | [TsgcAPIKeyOnKeyExpired](../types/TsgcAPIKeyOnKeyExpired.md) |
| `OnKeyIssued` | [TsgcAPIKeyOnKeyIssued](../types/TsgcAPIKeyOnKeyIssued.md) |
| `OnKeyRevoked` | [TsgcAPIKeyOnKeyRevoked](../types/TsgcAPIKeyOnKeyRevoked.md) |
| `OnKeyRotated` | [TsgcAPIKeyOnKeyRotated](../types/TsgcAPIKeyOnKeyRotated.md) |
| `OnKeyValidated` | [TsgcAPIKeyOnKeyValidated](../types/TsgcAPIKeyOnKeyValidated.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnValidation` | [TsgcAPIKeyOnValidation](../types/TsgcAPIKeyOnValidation.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearAuditLog(string aKey)` | `void` |
| `int Count()` | `int` |
| `void Dispose()` | `void` |
| `void ExportKeys(Stream aStream)` | `void` |
| `string ExtractKeyFromHeaders(string aHeaders)` | `string` |
| `string ExtractKeyFromQuery(string aQueryString)` | `string` |
| `TsgcAPIKeyAuditEntry[] GetAuditLog(string aKey, int aMaxEntries)` | [TsgcAPIKeyAuditEntry[]](../types/TsgcAPIKeyAuditEntry.md) |
| `TsgcAPIKeyInfo GetKeyInfo(string aKey)` | [TsgcAPIKeyInfo](../types/TsgcAPIKeyInfo.md) |
| `string[] GetKeysByOwner(string aOwner)` | `string[]` |
| `void GrantScope(string aKey, string aScope)` | `void` |
| `bool HasScope(string aKey, string aScope)` | `bool` |
| `void ImportKeys(Stream aStream)` | `void` |
| `bool IsConnectionAllowed(string aIP)` | `bool` |
| `bool IsExpired(string aKey)` | `bool` |
| `bool IsMessageAllowed(string aIP, string aMessage)` | `bool` |
| `bool IsRequestAuthorized(string aHeaders, string aQueryString, string aIP, string aRequiredScope)` | `bool` |
| `bool IsRevoked(string aKey)` | `bool` |
| `string IssueKey(string aOwner, string[] aScopes, int aExpiresInSec)` | `string` |
| `bool KeyExists(string aKey)` | `bool` |
| `string[] ListScopes(string aKey)` | `string[]` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void PurgeExpired()` | `void` |
| `void QueueClear()` | `void` |
| `void RegisterConnection(string aIP)` | `void` |
| `bool RenewKey(string aKey, int aNewExpiresInSec)` | `bool` |
| `bool RevokeKey(string aKey, string aReason)` | `bool` |
| `void RevokeScope(string aKey, string aScope)` | `void` |
| `bool RotateKey(string aOldKey, out string aNewKey)` | `bool` |
| `void SaveToFile(string aFileName)` | `void` |
| `void SetAudit(TsgcAPIKeyAudit aValue)` | `void` |
| `void SetExpiration(TsgcAPIKeyExpiration aValue)` | `void` |
| `void SetGeneration(TsgcAPIKeyGeneration aValue)` | `void` |
| `void SetHashing(TsgcAPIKeyHashing aValue)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SetRateLimit(TsgcAPIKeyRateLimit aValue)` | `void` |
| `void SetRotation(TsgcAPIKeyRotation aValue)` | `void` |
| `void SetScopes(TsgcAPIKeyScopeList aValue)` | `void` |
| `void SetStorage(TsgcAPIKeyStorage aValue)` | `void` |
| `void SetValidation(TsgcAPIKeyValidation aValue)` | `void` |
| `void UnregisterConnection(string aIP)` | `void` |
| `bool ValidateKey(string aKey, string aRequiredScope, string aIP)` | `bool` |

