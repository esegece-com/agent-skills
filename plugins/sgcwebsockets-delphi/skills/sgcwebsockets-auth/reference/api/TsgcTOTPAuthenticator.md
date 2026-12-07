# TsgcTOTPAuthenticator

unit: sgcAuth_TOTP
Edition: Enterprise

Add `sgcAuth_TOTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TOTP (RFC 6238) and HOTP (RFC 4226) one-time password component for two-factor authentication.

The **TsgcTOTPAuthenticator** component implements time-based one-time passwords (**TOTP**, RFC 6238) and HMAC-based one-time passwords (**HOTP**, RFC 4226), the codes shown by authenticator apps such as Google Authenticator, Microsoft Authenticator or Authy. Use it to add a second authentication factor to a login form, a REST API or a WebSocket server.

The component is non-visual and never opens a connection: it creates secrets, builds the `otpauth://` provisioning URI shown as a QR code, generates and verifies codes, and creates one-time recovery codes. Storing the secrets is the job of the application.

### Availability

TsgcTOTPAuthenticator is included in **sgcWebSockets Enterprise** and in the **sgcAuth** pack. The unit is `sgcAuth_TOTP`.

### How TOTP works

1. The server creates a random secret for every user and shares it once with the authenticator app, usually as a QR code.
2. Both sides divide the current Unix time by **Period** (30 seconds) to get the same time step counter.
3. Both sides compute the HMAC (SHA-1 by default) of that counter keyed with the secret.
4. A dynamic truncation turns the HMAC into a decimal code of **Digits** digits (6 by default).
5. The server accepts the code when it matches the current time step or one of the **Window** steps before or after it.

### Quick Start: enrolment

Create a secret, show the provisioning URI as a QR code and confirm the enrolment with a first code typed by the user. Save the secret only when the first code is valid.

```pascal
oTOTP := TsgcTOTPAuthenticator.Create(nil);
oTOTP.Issuer := 'My Company';

// 1. new secret for the user and the URI rendered as a QR code
vSecret := oTOTP.GenerateSecret;
vURI := oTOTP.GetProvisioningURI('john@example.com', vSecret);
ShowQRCode(vURI); // any QR code library

// 2. the user scans the QR code and types the first code
vLastStep := -1;
vNow := StrToInt64(GetDateTimeUnix(Now, False)); // UTC Unix time, sgcBase_Helpers
if oTOTP.VerifyCode(vSecret, vCode, vNow, vLastStep) then
begin
  SaveUserSecret('john@example.com', Encrypt(vSecret), vLastStep);
  // 3. recovery codes: show them once, store only their hashes
  oCodes := TStringList.Create;
  try
    oTOTP.GenerateRecoveryCodes(oCodes, 10);
    ShowRecoveryCodes(oCodes);
    SaveRecoveryCodeHashes('john@example.com', oCodes);
  finally
    oCodes.Free;
  end;
end;
```

### Quick Start: verification with replay protection

A TOTP code stays valid for the whole time step, and with **Window** = 1 for the steps before and after it. Store the last accepted time step of every user and pass it to **VerifyCode**: only a code for a later step is accepted, so a code which has already been used, or which was captured by an attacker, can not be used again.

```pascal
function TMyServer.CheckSecondFactor(const aUser, aCode: string): Boolean;
var
  vSecret: string;
  vLastStep, vNow: Int64;
begin
  LoadUserSecret(aUser, vSecret, vLastStep); // vSecret decrypted, vLastStep = -1 the first time
  vNow := StrToInt64(GetDateTimeUnix(Now, False));
  Result := oTOTP.VerifyCode(vSecret, Trim(aCode), vNow, vLastStep);
  if Result then
    SaveLastTimeStep(aUser, vLastStep); // updated with the matched step
end;
```

### Security notes

- **Store the secrets encrypted.** The TOTP secret works like a password shared between the server and the app. Anyone who reads it can generate valid codes, so keep it encrypted at rest and never log it.
- **Store the recovery codes hashed.** **GenerateRecoveryCodes** only creates the codes. Show them to the user once, save a hash of every code (for example SHA-256), compare the hash when a code is used and delete it after a successful login, because every recovery code is valid only once.
- **Persist the last time step.** Replay protection only works when the value returned in `aLastTimeStep` is saved for the user after every successful verification.
- **Limit the attempts.** A 6 digit code has one million values, lock the account or add a delay after a few failed codes.
- **Delphi 7.** On Delphi 7 HMAC-SHA256 and HMAC-SHA512 are computed by OpenSSL. When **Algorithm** is `totpSHA256` or `totpSHA512`, deploy the OpenSSL 3 libraries with the application and keep OpenSSL 3 selected (`OPENSSL_API_VERSION := opSSL_3_0`, the default value in `sgcIdSSLOpenSSLHeaders`).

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
function GenerateCode(const aSecret: string; aUnixTime: Int64): string;
function VerifyCode(const aSecret, aCode: string): Boolean;
function VerifyCode(const aSecret, aCode: string; aUnixTime: Int64; var aLastTimeStep: Int64): Boolean;
function GenerateHOTP(const aSecret: string; aCounter: Int64): string;
function VerifyHOTP(const aSecret, aCode: string; var aCounter: Int64; aLookAhead: Integer = 0): Boolean;
procedure GenerateRecoveryCodes(aCodes: TStrings; aCount: Integer = 10);
```

C++Builder

```cpp
UnicodeString __fastcall GenerateSecret();
UnicodeString __fastcall GetProvisioningURI(const UnicodeString aAccountName, const UnicodeString aSecret);
UnicodeString __fastcall GenerateCode(const UnicodeString aSecret);
UnicodeString __fastcall GenerateCode(const UnicodeString aSecret, long long aUnixTime);
bool __fastcall VerifyCode(const UnicodeString aSecret, const UnicodeString aCode);
bool __fastcall VerifyCode(const UnicodeString aSecret, const UnicodeString aCode, long long aUnixTime, long long &aLastTimeStep);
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

## Method details

### GenerateSecret

Returns a new random secret, Base32 encoded without padding.

```pascal
function GenerateSecret: string;
```

```cpp
UnicodeString __fastcall GenerateSecret();
```

**Returns:** The new secret as a Base32 string of uppercase letters and digits 2 to 7 (`string`).

**Remarks**

Reads **SecretLength** bytes from the cryptographically secure random generator of the library and encodes them as Base32 without `=` padding. Create one secret per user during the enrolment and store it encrypted.

**Example**

```pascal
vSecret := oTOTP.GenerateSecret; // e.g. 'JBSWY3DPEHPK3PXPJBSWY3DPEHPK3PXP'
```

### GetProvisioningURI

Builds the otpauth://totp/ URI that the authenticator app reads from a QR code.

```pascal
function GetProvisioningURI(const aAccountName, aSecret: string): string;
```

```cpp
UnicodeString __fastcall GetProvisioningURI(const UnicodeString aAccountName, const UnicodeString aSecret);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aAccountName` | `const string` | Account shown in the app, usually the user name or the email address. Must not be empty. |
| `aSecret` | `const string` | Base32 secret of the user, as returned by GenerateSecret. |

**Returns:** The provisioning URI (`string`).

**Remarks**

The URI has the format `otpauth://totp/Issuer:account?secret=...&issuer=Issuer&algorithm=SHA1&digits=6&period=30`. The Issuer part is only present when the **Issuer** property is not empty, and the label and issuer are percent encoded as UTF-8. The secret is validated and written in canonical form (uppercase, spaces and padding removed).

An empty account name raises "TOTP account name is empty.", an invalid secret raises "TOTP secret is not a valid Base32 string." or "TOTP secret is empty.". Render the result as a QR code with any QR library, and do not send it to logs because it contains the secret.

**Example**

```pascal
vURI := oTOTP.GetProvisioningURI('john@example.com', vSecret);
```

### GenerateCode

Returns the TOTP code of a secret for the current UTC time or for a given Unix time.

```pascal
function GenerateCode(const aSecret: string): string;
function GenerateCode(const aSecret: string; aUnixTime: Int64): string;
```

```cpp
UnicodeString __fastcall GenerateCode(const UnicodeString aSecret);
UnicodeString __fastcall GenerateCode(const UnicodeString aSecret, long long aUnixTime);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSecret` | `const string` | Base32 secret of the user. |
| `aUnixTime` | `Int64` | Seconds since 1970-01-01 UTC, must be 0 or greater. |

**Returns:** The code for the current UTC time, left padded with zeros to **Digits** digits (`string`).

**Remarks**

Uses the current UTC time of the computer.

Useful for tests (RFC 6238 test vectors) and to compute the code of a known moment. A negative time raises "TOTP Unix time must be 0 or greater.".

The server only needs this method to show or send a code, for example by email as a fallback. To check a code typed by the user call **VerifyCode**.

**Example**

```pascal
vCode := oTOTP.GenerateCode(vSecret);
```

```pascal
vCode := oTOTP.GenerateCode(vSecret, 59);
```

### VerifyCode

Verifies a TOTP code, optionally with replay protection based on the last accepted time step.

```pascal
function VerifyCode(const aSecret, aCode: string): Boolean;
function VerifyCode(const aSecret, aCode: string; aUnixTime: Int64; var aLastTimeStep: Int64): Boolean;
```

```cpp
bool __fastcall VerifyCode(const UnicodeString aSecret, const UnicodeString aCode);
bool __fastcall VerifyCode(const UnicodeString aSecret, const UnicodeString aCode, long long aUnixTime, long long &aLastTimeStep);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSecret` | `const string` | Base32 secret of the user. |
| `aCode` | `const string` | Code typed by the user. |
| `aUnixTime` | `Int64` | Current time as seconds since 1970-01-01 UTC. |
| `aLastTimeStep` | `var Int64` | Last time step accepted for this user, -1 the first time. Updated with the matched step on success. |

**Returns:** True when the code matches one of the steps of the window around the current UTC time (`Boolean`).

**Remarks**

This overload has no replay protection: the same code is accepted again while it is inside the window. Prefer the second overload for logins.

Only a time step greater than `aLastTimeStep` is accepted, so a code which has already been used can not be replayed. When several steps match, the highest one wins, so the stored step never moves backwards. Save the updated `aLastTimeStep` after every successful call.

The code must have exactly **Digits** decimal digits, otherwise the result is False. The comparison runs in constant time and every step of the **Window** is always computed, so the response time does not depend on the code. An empty or invalid secret raises an exception.

**Example**

```pascal
if oTOTP.VerifyCode(vSecret, vCode) then
  ShowMessage('Valid code');
```

```pascal
vNow := StrToInt64(GetDateTimeUnix(Now, False));
if oTOTP.VerifyCode(vSecret, vCode, vNow, vLastStep) then
  SaveLastTimeStep(vUser, vLastStep);
```

### GenerateHOTP

Returns the RFC 4226 HOTP code of a secret for a given counter.

```pascal
function GenerateHOTP(const aSecret: string; aCounter: Int64): string;
```

```cpp
UnicodeString __fastcall GenerateHOTP(const UnicodeString aSecret, long long aCounter);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSecret` | `const string` | Base32 secret. |
| `aCounter` | `Int64` | Counter value, 0 or greater. |

**Returns:** The HOTP code with **Digits** digits (`string`).

**Remarks**

HOTP codes are based on a counter instead of the time, the counter is increased every time a code is used. A negative counter raises "HOTP counter must be 0 or greater.". **Algorithm** and **Digits** apply as for TOTP.

**Example**

```pascal
vCode := oTOTP.GenerateHOTP(vSecret, 0);
```

### VerifyHOTP

Verifies a HOTP code for a counter and an optional look-ahead range, advancing the counter on success.

```pascal
function VerifyHOTP(const aSecret, aCode: string; var aCounter: Int64; aLookAhead: Integer = 0): Boolean;
```

```cpp
bool __fastcall VerifyHOTP(const UnicodeString aSecret, const UnicodeString aCode, long long &aCounter, int aLookAhead = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSecret` | `const string` | Base32 secret. |
| `aCode` | `const string` | Code typed by the user. |
| `aCounter` | `var Int64` | Next expected counter. On success it is set to the matched counter + 1. |
| `aLookAhead` | `Integer` | Number of extra counters accepted after `aCounter`, to resynchronize tokens where codes were generated but not used. Default 0. |

**Returns:** True when the code matches a counter from `aCounter` to `aCounter + aLookAhead` (`Boolean`).

**Remarks**

The lowest matching counter wins and the counter is advanced past it, so a HOTP code can only be used once. Save the updated counter after every successful call. A negative counter or look-ahead raises an exception.

**Example**

```pascal
if oTOTP.VerifyHOTP(vSecret, vCode, vCounter, 5) then
  SaveCounter(vUser, vCounter);
```

### GenerateRecoveryCodes

Clears a list and fills it with unique one-time recovery codes.

```pascal
procedure GenerateRecoveryCodes(aCodes: TStrings; aCount: Integer = 10);
```

```cpp
void __fastcall GenerateRecoveryCodes(TStrings * aCodes, int aCount = 10);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCodes` | `TStrings` | List which receives the codes. It is cleared first and must be assigned. |
| `aCount` | `Integer` | Number of codes, 1 or greater. Default 10. |

**Remarks**

Every code has 8 random characters in two groups of 4, for example `k7wm-3qpz`, taken from an alphabet without the ambiguous characters `0`, `1`, `i`, `l` and `o`. The characters come from the secure random generator of the library and the codes in the list are unique.

The component does not verify recovery codes. Show the codes once, store only a hash of each one, and delete a code from your store after it has been used. A nil list or a count below 1 raises an exception.

**Example**

```pascal
oCodes := TStringList.Create;
try
  oTOTP.GenerateRecoveryCodes(oCodes, 10);
  ShowRecoveryCodes(oCodes);
finally
  oCodes.Free;
end;
```

