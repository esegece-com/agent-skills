# TsgcWebAuthn_CredentialRecord

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AttestationClientDataJSON { get; set; }` | `string` |
| `string AttestationObject { get; set; }` | `string` |
| `bool BackupEligible { get; set; }` | `bool` |
| `bool BackupState { get; set; }` | `bool` |
| `string CredentialId { get; set; }` | `string` |
| `string CredentialType { get; set; }` | `string` |
| `string PublicKey { get; set; }` | `string` |
| `TsgcWebAuthnAlgorithm PublicKeyAlgorithm { get; set; }` | [TsgcWebAuthnAlgorithm](TsgcWebAuthnAlgorithm.md) |
| `int SignCount { get; set; }` | `int` |
| `string Transports { get; set; }` | `string` |
| `bool UVInitialized { get; set; }` | `bool` |
| `string UserId { get; set; }` | `string` |
| `string UserName { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `string AsJSON()` | `string` |
| `void Assign(TsgcWebAuthn_CredentialRecord aValue)` | `void` |
| `TsgcWebAuthn_CredentialRecord Clone()` | [TsgcWebAuthn_CredentialRecord](TsgcWebAuthn_CredentialRecord.md) |
| `void ReadJSON(string aJSON)` | `void` |

