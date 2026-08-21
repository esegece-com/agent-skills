# TsgcWebAuthn_CredentialRecord

kind: class
unit: sgcWebAuthn_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `CredentialType: string` | `string` |
| `CredentialId: string` | `string` |
| `PublicKey: string` | `string` |
| `PublicKeyAlgorithm: TsgcWebAuthnAlgorithm` | [TsgcWebAuthnAlgorithm](./TsgcWebAuthnAlgorithm.md) |
| `SignCount: Cardinal` | `Cardinal` |
| `UVInitialized: Boolean` | `Boolean` |
| `Transports: string` | `string` |
| `BackupEligible: Boolean` | `Boolean` |
| `BackupState: Boolean` | `Boolean` |
| `AttestationObject: string` | `string` |
| `AttestationClientDataJSON: string` | `string` |
| `UserId: string` | `string` |
| `Username: string` | `string` |

## Methods

```pascal
function AsJSON: string;
procedure Assign(const aValue: TsgcWebAuthn_CredentialRecord);
function Clone: TsgcWebAuthn_CredentialRecord;
procedure ReadJSON(const aValue: string);
```

