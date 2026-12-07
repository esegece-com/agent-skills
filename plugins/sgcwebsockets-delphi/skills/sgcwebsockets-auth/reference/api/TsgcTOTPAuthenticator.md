# TsgcTOTPAuthenticator

unit: sgcAuth_TOTP
Edition: Enterprise

Add `sgcAuth_TOTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Issuer: string` | `string` | `__property UnicodeString Issuer;` | Name of the service shown by the authenticator app next to the account name. |
| `Digits: Integer` | `Integer` | `__property int Digits;` | Number of digits of every code, from 6 to 8. |
| `Period: Integer` | `Integer` | `__property int Period;` | Duration in seconds of a TOTP time step. |
| `Algorithm: TsgcTOTPAlgorithm` | [TsgcTOTPAlgorithm](../types/TsgcTOTPAlgorithm.md) | `__property TsgcTOTPAlgorithm Algorithm;` | HMAC hash function used to compute the codes: SHA-1, SHA-256 or SHA-512. |
| `Window: Integer` | `Integer` | `__property int Window;` | Number of time steps accepted before and after the current one when a TOTP code is verified. |
| `SecretLength: Integer` | `Integer` | `__property int SecretLength;` | Number of random bytes of the secrets created by GenerateSecret. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |

## Methods

Delphi

```pascal
function GenerateSecret: string;
function GetProvisioningURI(const aAccountName, aSecret: string): string;
function GenerateCode(const aSecret: string): string;
function VerifyCode(const aSecret, aCode: string): Boolean;
function GenerateHOTP(const aSecret: string; aCounter: Int64): string;
function VerifyHOTP(const aSecret, aCode: string; var aCounter: Int64; aLookAhead: Integer = 0): Boolean;
procedure GenerateRecoveryCodes(aCodes: TStrings; aCount: Integer = 10);
```

C++Builder

```cpp
UnicodeString __fastcall GenerateSecret();
UnicodeString __fastcall GetProvisioningURI(const UnicodeString aAccountName, const UnicodeString aSecret);
UnicodeString __fastcall GenerateCode(const UnicodeString aSecret);
bool __fastcall VerifyCode(const UnicodeString aSecret, const UnicodeString aCode);
UnicodeString __fastcall GenerateHOTP(const UnicodeString aSecret, long long aCounter);
bool __fastcall VerifyHOTP(const UnicodeString aSecret, const UnicodeString aCode, long long &aCounter, int aLookAhead = 0);
void __fastcall GenerateRecoveryCodes(TStrings * aCodes, int aCount = 10);
```

| Methods | Description |
| --- | --- |
| `GenerateSecret` | Returns a new random secret, Base32 encoded without padding. |
| `GetProvisioningURI` | Builds the otpauth://totp/ URI that the authenticator app reads from a QR code. |
| `GenerateCode` | Returns the TOTP code of a secret for the current UTC time or for a given Unix time. |
| `VerifyCode` | Verifies a TOTP code, optionally with replay protection based on the last accepted time step. |
| `GenerateHOTP` | Returns the RFC 4226 HOTP code of a secret for a given counter. |
| `VerifyHOTP` | Verifies a HOTP code for a counter and an optional look-ahead range, advancing the counter on success. |
| `GenerateRecoveryCodes` | Clears a list and fills it with unique one-time recovery codes. |

