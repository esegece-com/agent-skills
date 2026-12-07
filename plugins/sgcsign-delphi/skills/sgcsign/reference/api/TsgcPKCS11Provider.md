# TsgcPKCS11Provider

unit: sgcSign_KeyProvider_PKCS11

Add `sgcSign_KeyProvider_PKCS11` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Unit: **sgcSign_KeyProvider_PKCS11**

Signs using smart cards, USB tokens, and HSMs via the PKCS#11 standard interface. The component loads a vendor-supplied PKCS#11 DLL, opens a session on the specified slot, and performs signing operations on the hardware device.

### Certificate Details and Filters

The detail overload of `EnumerateCertificates` and `EnumerateCertificateList` take a set of details to include and a set of filters to apply. These are the same `TsgcCertificateDetail` / `TsgcCertificateFilter` types used by TsgcWindowsCertStoreProvider and TsgcPFXKeyProvider, declared in **sgcSign_Types**.

| TsgcCertificateDetail value | Adds to each line |
| --- | --- |
| cdThumbprint | `, HASH:<SHA-1 thumbprint, uppercase hex>` |
| cdNIF | `, NIF:<subject serialNumber attribute, OID 2.5.4.5>` |
| cdSerialNumber | `, SERIAL:<certificate serial number, hex>` |
| cdIssuer | `, ISSUER:<issuer display name>` |
| cdValidity | `, VALID:<NotBefore> - <NotAfter>` (yyyy-mm-dd) |

| TsgcCertificateFilter value | Effect |
| --- | --- |
| cfNotExpired | Excludes certificates that are expired or not yet valid. |
| cfPrivateKey | Excludes certificates with no associated private key, i.e. certificates you cannot sign with. |

A detail with no value for a given certificate, for example a NIF-less certificate under `cdNIF`, is simply skipped on that line.

### Login-Free, Slot-Aware Enumeration

Some smart cards carry several independent containers, or profiles, on a single card, and each container is protected by its own PIN. To prompt the user for the right PIN, the application first has to know what the card holds: which certificates exist, and which container each one lives in. That inventory has to be taken *before* any PIN is available.

PKCS#11 makes it possible, because certificate objects on a token are normally readable without authenticating: only private key operations need a PIN. The `EnumerateCertificateList(aSlotIndex, aFilters, aLogin)` overload and `EnumerateCertificateListAllSlots` build on that and list the certificates without supplying any credentials. Both open a **read-only** session, which a driver is far more likely to grant while other software, typically the card vendor's own management tool, already has the card open.

Two consequences follow from not logging in, and neither one is a defect:

- Private key objects are not visible, so `HasPrivateKey` reports `False` for every certificate returned.
- Because of that, the `cfPrivateKey` filter matches nothing and yields an empty list. Pass `aLogin = True` to the slot overload, with the PIN of *that* slot set, when the private keys really have to be resolved.

An empty result is not an error either: a token is free to mark its certificate objects `CKA_PRIVATE = TRUE`, in which case they only become visible after a login.

#### Slot Numbering

Only slots that currently have a token present are addressable, and the position of a slot in *that* list is the value to assign to `SlotIndex`. `EnumerateSlots` prints exactly that number, so what it shows can be assigned to `SlotIndex` as is. Empty readers and uninitialized card profiles are still listed, because seeing them is useful, but they are printed without a selectable index:

```
Slot 0: Certum Profil bezpieczny [Asseco] (Card reader 0)
Slot (n/a): Card reader 1 (no token)
Slot 1: Sigillum PWPW [PWPW SA] (Card reader 2)
```

The card above reports 2 as `TokenSlotCount` and 3 as `EnumerateSlots.Count`. A loop meant to visit every container has to use the first number:

```pascal
for i := 0 to vPKCS11.TokenSlotCount - 1 do
  vLists[i] := vPKCS11.EnumerateCertificateList(i);
```

```cpp
for (int i = 0; i < vPKCS11->TokenSlotCount(); i++)
  vLists[i] = vPKCS11->EnumerateCertificateList(i);
```

#### Finding the Issuer Certificate

`GetIssuerCertificate` resolves the issuing CA from the certificate objects the **token** itself carries. Most smart cards do not carry their own CA certificate, but some USB tokens do, shipping the intermediate and root right next to the signing certificate, and this is the case that method exists for. The container the component is connected to, or has selected, is searched first, then the other slots that have a token present; neither search logs in, so resolving an issuer never prompts for a PIN. Not found is reported as an empty result rather than an exception, so a removed card or a middleware that fails to load surfaces as the caller's own PAdES-LT / XAdES-LT error, not as a PKCS#11 exception thrown from underneath a signature that was otherwise already produced.

```pascal
vSigner.KeyProvider := vPKCS11;
vSigner.OCSPClient := vOCSP;
// vSigner.IssuerCertificate left empty, resolved from the token itself
```

```cpp
vSigner->KeyProvider = vPKCS11;
vSigner->OCSPClient = vOCSP;
// vSigner->IssuerCertificate left empty, resolved from the token itself
```

When the token does not carry its own chain, ask a different key provider instead, handing it the DER bytes of the card certificate: every key provider inherits a `GetIssuerCertificate(aCertDER)` overload, and TsgcWindowsCertStoreProvider resolves it from the `CA` and `ROOT` system stores.

```pascal
vSigner.IssuerCertificate :=
  vWinCert.GetIssuerCertificate(vPKCS11.Certificate.RawData);
```

```cpp
vSigner->IssuerCertificate =
    vWinCert->GetIssuerCertificate(vPKCS11->Certificate->RawData);
```

#### Reading the Whole Chain

To show a certificate path in the interface rather than only the immediate issuer, `GetCertificateChain` returns the certificate first and then each issuer in turn, DER encoded. It follows `GetIssuerCertificate` repeatedly, so on a token that ships its chain it reaches the root without any other provider being involved, and it stops on its own at a self-signed certificate or as soon as the next issuer cannot be resolved. A path that stops short of a root comes back shorter, which is not an error.

Most qualified signature cards carry only the end-entity certificate, so the token alone resolves nothing above it. The CA certificates are normally installed in the Windows certificate store by the card software, and the `IssuerLookup` property inherited from the key-provider base class searches there by default once the token has nothing more to offer, which is what turns a path of one into the full chain. See Architecture for the other sources it can use.

```pascal
vChain := vPKCS11.GetCertificateChain;
for i := 0 to Length(vChain) - 1 do
  Memo1.Lines.Add(TsgcX509Certificate.Create(vChain[i]).Subject);
```

```cpp
TsgcCertificateChain vChain = vPKCS11->GetCertificateChain();
for (int i = 0; i < vChain.Length; i++)
  Memo1->Lines->Add(new TsgcX509Certificate(vChain[i])->Subject);
```

### TsgcX509Certificate Fields (token enumeration)

Each item is a full TsgcX509Certificate, declared in **sgcSign_X509**, so that unit belongs in your uses clause. The certificate is parsed once during enumeration and nothing is copied out of it, so every property of the parser is available on the item, not only the ones listed here.

| Property | Type | Description |
| --- | --- | --- |
| Subject | string | Simple display name, taken from the certificate's DER-encoded subject, or from the PKCS#11 object's label when the certificate has no usable subject. |
| Issuer | string | Issuer display name. |
| SerialNumber | string | Certificate serial number, hex. |
| Thumbprint | string | SHA-1 thumbprint, uppercase hex, no separators. |
| NIF | string | Subject serialNumber attribute (OID 2.5.4.5), falling back to organizationIdentifier (OID 2.5.4.97) when the certificate carries no serialNumber, which is what a qualified company seal does. Empty when it carries neither. |
| NotBefore / NotAfter | TDateTime | Validity period, in UTC. Use `NotBeforeLocal` / `NotAfterLocal` to show it in local time. |
| HasPrivateKey | Boolean | True when the token has a private key object matching this certificate. |
| RawData | TBytes | DER-encoded certificate. |
| SlotIndex | Integer | Token slot this certificate was read from, in the same index space as the `SlotIndex` property, so it can be assigned to that property as is. This is what makes a card-wide inventory usable: it tells which container, and therefore which PIN, a given certificate belongs to. `-1` when the certificate does not come from a token. |
| TokenLabel | string | Token label as reported by the driver, empty when not applicable. |

### Supported Mechanisms

- **CKM_RSA_PKCS**: RSA PKCS#1 v1.5 signing, over a DigestInfo the provider builds.
- **CKM_ECDSA**: ECDSA signing, over the digest the provider computes.

Both are "sign exactly what you are given" mechanisms: the token performs no hashing of its own, so the provider does the hashing before the data reaches `C_Sign`.

### Signing

#### Hash Algorithm

The provider is handed the raw octets to be signed, hashes them itself with `HashAlgorithm`, and signs that digest. For an RSA key it wraps the digest in a PKCS#1 v1.5 DigestInfo whose algorithm prefix is chosen from `HashAlgorithm`, so SHA-1, SHA-256, SHA-384 and SHA-512 are all available. For an EC key it feeds the digest to `CKM_ECDSA`.

Because the prefix follows the configured algorithm rather than the length of the input, a digest is never mistaken for anything else and SHA-1 is expressible. A signer that declares a digest in the structure it is building sets `HashAlgorithm` to that digest immediately before signing and restores the previous value afterwards, so the DigestInfo and the declared algorithm always agree.

#### Reported Signature Algorithm

`GetSignatureAlgorithm` reports the algorithm of the key that is about to sign. The key type is read from the token itself, through the private key object's `CKA_KEY_TYPE` attribute, which is authoritative; when the token does not answer, the subject public key algorithm of the certificate is used instead, `id-ecPublicKey` (1.2.840.10045.2.1) for EC and `rsaEncryption` (1.2.840.113549.1.1.1) for RSA. The digest half comes from `HashAlgorithm`.

**Note:** this is a behaviour change for existing code. The reported algorithm previously came from the certificate's own `signatureAlgorithm` field, which is the algorithm the certificate authority used when it signed the certificate, a different thing that commonly differs in practice. A qualified signature card holding an EC key whose certificate was issued by an RSA authority was reported as RSA, and every structure built from that answer, the PAdES and CMS timestamp `signatureAlgorithm` and the XAdES `ds:SignatureMethod` URI, declared the wrong algorithm. Such a token now reports ECDSA, and the mirror case reports RSA. An EC key configured for SHA-1 reports `smECDSA_SHA1`. Earlier versions had no SHA-1 ECDSA member in `TsgcSignatureMethod` and reported the SHA-256 variant instead, so the structure built from that answer declared SHA-256 over a SHA-1 signature.

### PIN Retry Guard

A hardware token locks its user PIN after a few wrong attempts, and only its admin tool or the PUK unlocks it again. The provider therefore never retries a wrong PIN on its own. Before every `C_Login` it reads the token flags and refuses the login, raising `EsgcPKCS11Error` without reaching the token, when:

- the token reports its PIN as locked (`CKF_USER_PIN_LOCKED`), whatever `MaxPinAttempts` says,
- `FailedPinAttempts` has reached `MaxPinAttempts` (default 2, `0` for no limit),
- the token reports that the next wrong PIN locks it (`CKF_USER_PIN_FINAL_TRY`) and `AllowFinalPinTry` is False.

A token that reports a low retry counter (`CKF_USER_PIN_COUNT_LOW`) is still tried, and the error message of a failed login mentions it. Each incorrect PIN is counted and raised, for example *PKCS#11 login failed: incorrect PIN, 1 of 2 allowed attempts used*. A successful login sets the counter back to 0. Ask the user for the PIN again before calling `ResetPinGuard`.

```pascal
vPKCS11 := TsgcPKCS11Provider.Create(nil);
try
  vPKCS11.LibraryPath := 'C:\token\pkcs11.dll';
  vPKCS11.PIN := GetEnvironmentVariable('TOKEN_PIN');
  // stop after the first wrong PIN, never spend the token's last try
  vPKCS11.MaxPinAttempts := 1;
  vPKCS11.AllowFinalPinTry := False;
  try
    vPKCS11.Connect;
  except
    on E: EsgcPKCS11Error do
    begin
      WriteLn(E.Message);
      WriteLn('Failed attempts: ', vPKCS11.FailedPinAttempts);
      if vPKCS11.PinGuardTripped then
      begin
        // ask the user for the PIN again, then allow one more login
        vPKCS11.PIN := GetEnvironmentVariable('TOKEN_PIN_RETYPED');
        vPKCS11.ResetPinGuard;
      end;
    end;
  end;
finally
  vPKCS11.Free;
end;
```

The .NET `TsgcPKCS11Provider` has the same members with the same defaults.

### Example

```pascal
var
  vPKCS11: TsgcPKCS11Provider;
begin
  vPKCS11 := TsgcPKCS11Provider.Create(nil);
  try
    vPKCS11.LibraryPath := 'C:\token\pkcs11.dll';
    vPKCS11.SlotIndex := 0;
    vPKCS11.PIN := '1234';
    vPKCS11.CertificateLabel := 'MyCert';
    vPKCS11.Connect;
    // Assign to signer: vSigner.KeyProvider := vPKCS11;
  finally
    vPKCS11.Free;
  end;
end;
```

```cpp
TsgcPKCS11Provider *vPKCS11 = new TsgcPKCS11Provider(NULL);
try {
    vPKCS11->LibraryPath = "C:\\token\\pkcs11.dll";
    vPKCS11->SlotIndex = 0;
    vPKCS11->PIN = "1234";
    vPKCS11->CertificateLabel = "MyCert";
    vPKCS11->Connect();
    // Assign to signer: vSigner->KeyProvider = vPKCS11;
}
__finally {
    delete vPKCS11;
}
```

### Example: Disambiguating Certificates with the Same Label

A token can hold more than one certificate under the same label or subject, for example an expired certificate and its renewal. Use the detail overload to tell them apart, then select the right one by thumbprint before connecting.

```pascal
var
  vPKCS11: TsgcPKCS11Provider;
  vCerts: TStringList;
  vList: TsgcX509CertificateList;
  I: Integer;
begin
  vPKCS11 := TsgcPKCS11Provider.Create(nil);
  try
    vPKCS11.LibraryPath := 'C:\token\pkcs11.dll';
    vPKCS11.SlotIndex := 0;
    vPKCS11.PIN := '1234';

    // List certificates with thumbprint, NIF and validity, skipping expired
    // certificates and certificates without a private key
    vCerts := vPKCS11.EnumerateCertificates([cdThumbprint, cdNIF, cdValidity],
      [cfNotExpired, cfPrivateKey]);
    try
      for I := 0 to vCerts.Count - 1 do
        memoLog.Lines.Add(vCerts[I]);
    finally
      vCerts.Free;
    end;

    // Same enumeration as certificate objects: pick the renewed certificate
    // when the token holds an expired one under the same label
    vList := vPKCS11.EnumerateCertificateList([cfNotExpired, cfPrivateKey]);
    try
      for I := 0 to vList.Count - 1 do
        if vList[I].NIF = '12345678A' then
        begin
          vPKCS11.SelectCertificateByThumbprint(vList[I].Thumbprint);
          Break;
        end;
    finally
      vList.Free;
    end;

    // SelectCertificateByThumbprint takes effect on the next Connect
    vPKCS11.Connect;
    // Assign to signer: vSigner.KeyProvider := vPKCS11;
  finally
    vPKCS11.Free;
  end;
end;
```

```cpp
TsgcPKCS11Provider *vPKCS11 = new TsgcPKCS11Provider(NULL);
try {
    vPKCS11->LibraryPath = "C:\\token\\pkcs11.dll";
    vPKCS11->SlotIndex = 0;
    vPKCS11->PIN = "1234";

    // List certificates with thumbprint, NIF and validity, skipping expired
    // certificates and certificates without a private key
    Set<TsgcCertificateDetail, cdThumbprint, cdValidity> vDetails;
    vDetails << cdThumbprint << cdNIF << cdValidity;
    Set<TsgcCertificateFilter, cfNotExpired, cfPrivateKey> vFilters;
    vFilters << cfNotExpired << cfPrivateKey;

    TStringList *vCerts = vPKCS11->EnumerateCertificates(vDetails, vFilters);
    try {
        for (int i = 0; i < vCerts->Count; i++)
            memoLog->Lines->Add(vCerts->Strings[i]);
    }
    __finally {
        delete vCerts;
    }

    // Same enumeration as certificate objects: pick the renewed certificate
    // when the token holds an expired one under the same label
    TsgcX509CertificateList *vList = vPKCS11->EnumerateCertificateList(vFilters);
    try {
        for (int i = 0; i < vList->Count; i++)
            if (vList->Items[i]->NIF == "12345678A") {
                vPKCS11->SelectCertificateByThumbprint(vList->Items[i]->Thumbprint);
                break;
            }
    }
    __finally {
        delete vList;
    }

    // SelectCertificateByThumbprint takes effect on the next Connect
    vPKCS11->Connect();
    // Assign to signer: vSigner->KeyProvider = vPKCS11;
}
__finally {
    delete vPKCS11;
}
```

### Example: Inventory a Multi-Container Card Without a PIN

List everything the card holds first, decide which certificate is wanted, and only then ask the user for the PIN that belongs to that certificate's container.

```pascal
var
  vPKCS11: TsgcPKCS11Provider;
  vSlots: TStringList;
  vList: TsgcX509CertificateList;
  I: Integer;
begin
  vPKCS11 := TsgcPKCS11Provider.Create(nil);
  try
    vPKCS11.LibraryPath := 'C:\token\pkcs11.dll';

    // Which readers and tokens are present? The number printed for a slot
    // that holds a token is exactly the value SlotIndex takes
    vSlots := vPKCS11.EnumerateSlots;
    try
      for I := 0 to vSlots.Count - 1 do
        memoLog.Lines.Add(vSlots[I]);
    finally
      vSlots.Free;
    end;

    // Whole-card inventory, no PIN needed. No login is performed, so
    // HasPrivateKey is False on every item and cfPrivateKey would return
    // an empty list
    vList := vPKCS11.EnumerateCertificateListAllSlots([cfNotExpired]);
    try
      for I := 0 to vList.Count - 1 do
        memoLog.Lines.Add(Format('slot %d [%s] %s',
          [vList[I].SlotIndex, vList[I].TokenLabel, vList[I].Subject]));
    finally
      vList.Free;
    end;

    // One container only, and logging in this time, so HasPrivateKey and
    // the cfPrivateKey filter become meaningful:
    // vList := vPKCS11.EnumerateCertificateList(1, [cfPrivateKey], True);

    // The user picked a certificate: now ask for the PIN of ITS container
    vPKCS11.SlotIndex := 1;
    vPKCS11.PIN := '1234';
    vPKCS11.SelectCertificateByThumbprint('A1B2C3D4E5F6...');
    vPKCS11.Connect;
  finally
    vPKCS11.Free;
  end;
end;
```

```cpp
TsgcPKCS11Provider *vPKCS11 = new TsgcPKCS11Provider(NULL);
try {
    vPKCS11->LibraryPath = "C:\\token\\pkcs11.dll";

    // Which readers and tokens are present? The number printed for a slot
    // that holds a token is exactly the value SlotIndex takes
    TStringList *vSlots = vPKCS11->EnumerateSlots();
    try {
        for (int i = 0; i < vSlots->Count; i++)
            memoLog->Lines->Add(vSlots->Strings[i]);
    }
    __finally {
        delete vSlots;
    }

    // Whole-card inventory, no PIN needed. No login is performed, so
    // HasPrivateKey is false on every item and cfPrivateKey would return
    // an empty list
    Set<TsgcCertificateFilter, cfNotExpired, cfPrivateKey> vFilters;
    vFilters << cfNotExpired;

    TsgcX509CertificateList *vList = vPKCS11->EnumerateCertificateListAllSlots(vFilters);
    try {
        for (int i = 0; i < vList->Count; i++)
            memoLog->Lines->Add("slot " + IntToStr(vList->Items[i]->SlotIndex) +
                " [" + vList->Items[i]->TokenLabel + "] " + vList->Items[i]->Subject);
    }
    __finally {
        delete vList;
    }

    // One container only, and logging in this time, so HasPrivateKey and
    // the cfPrivateKey filter become meaningful:
    // vList = vPKCS11->EnumerateCertificateList(1, vFilters, true);

    // The user picked a certificate: now ask for the PIN of ITS container
    vPKCS11->SlotIndex = 1;
    vPKCS11->PIN = "1234";
    vPKCS11->SelectCertificateByThumbprint("A1B2C3D4E5F6...");
    vPKCS11->Connect();
}
__finally {
    delete vPKCS11;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |  |
| `IsInitialized: Boolean (read-only)` | `Boolean` | `__property bool IsInitialized /* read-only */;` | Read-only. True after the PKCS#11 library has been loaded and initialized. |
| `IsLoggedIn: Boolean (read-only)` | `Boolean` | `__property bool IsLoggedIn /* read-only */;` | Read-only. True after a successful PIN login. |
| `FailedPinAttempts: Integer (read-only)` | `Integer` | `__property int FailedPinAttempts /* read-only */;` | Read-only. Incorrect PIN results counted since the last successful login or the last `ResetPinGuard`. |
| `PinGuardTripped: Boolean (read-only)` | `Boolean` | `__property bool PinGuardTripped /* read-only */;` | Read-only. True once `FailedPinAttempts` has reached `MaxPinAttempts`. Every further login is refused without reaching the token until `ResetPinGuard` is called. |
| `LibraryPath: string` | `string` | `__property UnicodeString LibraryPath;` | Path to the vendor PKCS#11 DLL. |
| `SlotIndex: Integer` | `Integer` | `__property int SlotIndex;` | Zero-based index of the token slot to use. |
| `PIN: string` | `string` | `__property UnicodeString PIN;` | User PIN for token authentication. |
| `MaxPinAttempts: Integer` | `Integer` | `__property int MaxPinAttempts;` | PIN retry guard. How many incorrect PIN results (`CKR_PIN_INCORRECT`) the component accepts before it stops calling `C_Login`. `0` removes the limit. The token's own locked flag is honoured whatever the value. See PIN Retry Guard. |
| `AllowFinalPinTry: Boolean` | `Boolean` | `__property bool AllowFinalPinTry;` | When the token reports that one more incorrect PIN locks it (`CKF_USER_PIN_FINAL_TRY`), the login is refused unless this is True. |
| `CertificateLabel: string` | `string` | `__property UnicodeString CertificateLabel;` | Label of the certificate object on the token. |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` | Digest the provider applies to the data it is asked to sign. Accepts `haSHA1`, `haSHA256`, `haSHA384` and `haSHA512`. A signer sets it to match the digest it declares and puts the previous value back afterwards, so most callers never assign it directly. See Signing. |
| `IsLoaded: Boolean (read-only)` | `Boolean` | `__property bool IsLoaded /* read-only */;` |  |
| `HasSignHashAlgorithm: Boolean (read-only)` | `Boolean` | `__property bool HasSignHashAlgorithm /* read-only */;` |  |
| `SignHashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm SignHashAlgorithm;` |  |
| `ProviderType: TsgcKeyProviderType (read-only)` | [TsgcKeyProviderType](../types/TsgcKeyProviderType.md) | `__property TsgcKeyProviderType ProviderType /* read-only */;` |  |
| `IssuerLookup: TsgcIssuerLookupSet` | `TsgcIssuerLookupSet` | `__property TsgcIssuerLookupSet IssuerLookup;` |  |
| `IssuerFiles: TStrings` | `TStrings` | `__property TStrings * IssuerFiles;` |  |
| `HTTPOptions: TsgcSignHTTPOptions` | [TsgcSignHTTPOptions](../types/TsgcSignHTTPOptions.md) | `__property TsgcSignHTTPOptions * HTTPOptions;` |  |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnProgress: TsgcPKCS11ProgressEvent` | [TsgcPKCS11ProgressEvent](../types/TsgcPKCS11ProgressEvent.md) | `__property TsgcPKCS11ProgressEvent OnProgress;` |
| `OnHTTPRequest: TsgcSignHTTPRequestEvent` | [TsgcSignHTTPRequestEvent](../types/TsgcSignHTTPRequestEvent.md) | `__property TsgcSignHTTPRequestEvent OnHTTPRequest;` |

## Methods

Delphi

```pascal
procedure Connect;
procedure Disconnect;
function EnumerateSlots: TStringList;
function TokenSlotCount: Integer;
function EnumerateCertificates: TStringList;
function EnumerateCertificates(aDetails: sgcSign_Types.TsgcCertificateDetails; aFilters: sgcSign_Types.TsgcCertificateFilters = []): TStringList;
function EnumerateCertificateList (aFilters: sgcSign_Types.TsgcCertificateFilters = []): TsgcX509CertificateList;
function EnumerateCertificateList(aSlotIndex: Integer; aFilters: sgcSign_Types.TsgcCertificateFilters = []; aLogin: Boolean = False): TsgcX509CertificateList;
function EnumerateCertificateListAllSlots (aFilters: sgcSign_Types.TsgcCertificateFilters = []): TsgcX509CertificateList;
procedure SelectCertificateByThumbprint(const aThumbprint: string);
function SupportsSignDigest: Boolean;
procedure ResetPinGuard;
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
function GetCertificateChain: TsgcCertificateChain;
function GetCertificateChain(const aCertDER: TBytes): TsgcCertificateChain;
function SignDigest(const aDigest: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
function SignDataWithHash(const aData: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
```

C++Builder

```cpp
void __fastcall Connect();
void __fastcall Disconnect();
TStringList * __fastcall EnumerateSlots();
int __fastcall TokenSlotCount();
TStringList * __fastcall EnumerateCertificates();
TStringList * __fastcall EnumerateCertificates(sgcSign_Types.TsgcCertificateDetails aDetails, sgcSign_Types.TsgcCertificateFilters aFilters = []);
TsgcX509CertificateList * __fastcall EnumerateCertificateList(sgcSign_Types.TsgcCertificateFilters aFilters = []);
TsgcX509CertificateList * __fastcall EnumerateCertificateList(int aSlotIndex, sgcSign_Types.TsgcCertificateFilters aFilters = [], bool aLogin = False);
TsgcX509CertificateList * __fastcall EnumerateCertificateListAllSlots(sgcSign_Types.TsgcCertificateFilters aFilters = []);
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
bool __fastcall SupportsSignDigest();
void __fastcall ResetPinGuard();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
TsgcCertificateChain __fastcall GetCertificateChain();
TsgcCertificateChain __fastcall GetCertificateChain(const System::DynamicArray<System::Byte> aCertDER);
System::DynamicArray<System::Byte> __fastcall SignDigest(const System::DynamicArray<System::Byte> aDigest, TsgcHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignDataWithHash(const System::DynamicArray<System::Byte> aData, TsgcHashAlgorithm aHashAlg);
```

| Methods | Description |
| --- | --- |
| `Connect` | Loads the PKCS#11 library, opens a session on the specified slot, logs in with the PIN, and locates the certificate. |
| `Disconnect` | Logs out, closes the session, and unloads the library. |
| `EnumerateSlots` | Returns one line per reader slot reported by the driver. A slot that currently holds a token is numbered with the exact value to assign to `SlotIndex`; a slot with no token is printed as `Slot (n/a)`, because it cannot be addressed. See Login-Free, Slot-Aware Enumeration below for a sample of the output. |
| `TokenSlotCount` | Number of slots that currently have a token present, i.e. the valid range for `aSlotIndex` in `EnumerateCertificateList(aSlotIndex, ...)` is `0 .. TokenSlotCount - 1`. This is **not** the same number as `EnumerateSlots.Count`, which also counts empty readers and uninitialized profiles: a loop written as `for i := 0 to EnumerateSlots.Count - 1` raises an out-of-range error as soon as the card has any empty slot. See Login-Free, Slot-Aware Enumeration. |
| `EnumerateCertificates` | Returns a list of certificate labels available on the current slot. |
| `EnumerateCertificateList` | Same enumeration and filtering as above, returned as a list of certificate objects instead of formatted text. Walks every X.509 certificate object on the token, not just the first one matching `CertificateLabel`. Reads the slot named by the `SlotIndex` property and always logs in, so a valid `PIN` must be set before calling it. The caller is responsible for freeing the returned list, which owns and frees its items. |
| `EnumerateCertificateListAllSlots` | Card-wide inventory: walks every slot that currently has a token present, aggregates the certificates found in each one, and never logs in, so no PIN is required. Every item carries the `SlotIndex` and `TokenLabel` it was read from. A slot that cannot be opened, or that reports nothing, is announced through `OnProgress` and skipped, an uninitialized container is an expected finding on these cards rather than an error. |
| `SelectCertificateByThumbprint` | Sets the SHA-1 thumbprint of the certificate to select on the token, as an alternative to `CertificateLabel` for tokens holding multiple certificates under the same label, for example an expired certificate and its renewal. Like `CertificateLabel`, this is a pre-connect filter: it takes effect on the next call to `Connect`, not immediately. |
| `ResetPinGuard` | Clears the PIN retry guard once the application has checked the PIN with the user: `FailedPinAttempts` returns to 0 and logins are allowed again. Calling it in a loop around `Connect` is exactly the automatic retry the guard exists to stop. |

## Method details

### Connect

Loads the PKCS#11 library, opens a session on the specified slot, logs in with the PIN, and locates the certificate.

```pascal
procedure Connect;
```

```cpp
void __fastcall Connect();
```

### Disconnect

Logs out, closes the session, and unloads the library.

```pascal
procedure Disconnect;
```

```cpp
void __fastcall Disconnect();
```

### EnumerateSlots

Returns one line per reader slot reported by the driver. A slot that currently holds a token is numbered with the exact value to assign to `SlotIndex`; a slot with no token is printed as `Slot (n/a)`, because it cannot be addressed. See Login-Free, Slot-Aware Enumeration below for a sample of the output.

```pascal
function EnumerateSlots: TStringList;
```

```cpp
TStringList * __fastcall EnumerateSlots();
```

### TokenSlotCount

Number of slots that currently have a token present, i.e. the valid range for `aSlotIndex` in `EnumerateCertificateList(aSlotIndex, ...)` is `0 .. TokenSlotCount - 1`. This is **not** the same number as `EnumerateSlots.Count`, which also counts empty readers and uninitialized profiles: a loop written as `for i := 0 to EnumerateSlots.Count - 1` raises an out-of-range error as soon as the card has any empty slot. See Login-Free, Slot-Aware Enumeration.

```pascal
function TokenSlotCount: Integer;
```

```cpp
int __fastcall TokenSlotCount();
```

### EnumerateCertificates

Returns a list of certificate labels available on the current slot.

```pascal
function EnumerateCertificates: TStringList;
function EnumerateCertificates(aDetails: sgcSign_Types.TsgcCertificateDetails; aFilters: sgcSign_Types.TsgcCertificateFilters = []): TStringList;
```

```cpp
TStringList * __fastcall EnumerateCertificates();
TStringList * __fastcall EnumerateCertificates(sgcSign_Types.TsgcCertificateDetails aDetails, sgcSign_Types.TsgcCertificateFilters aFilters = []);
```

### EnumerateCertificateList

Same enumeration and filtering as above, returned as a list of certificate objects instead of formatted text. Walks every X.509 certificate object on the token, not just the first one matching `CertificateLabel`. Reads the slot named by the `SlotIndex` property and always logs in, so a valid `PIN` must be set before calling it. The caller is responsible for freeing the returned list, which owns and frees its items.

```pascal
function EnumerateCertificateList (aFilters: sgcSign_Types.TsgcCertificateFilters = []): TsgcX509CertificateList;
function EnumerateCertificateList(aSlotIndex: Integer; aFilters: sgcSign_Types.TsgcCertificateFilters = []; aLogin: Boolean = False): TsgcX509CertificateList;
```

```cpp
TsgcX509CertificateList * __fastcall EnumerateCertificateList(sgcSign_Types.TsgcCertificateFilters aFilters = []);
TsgcX509CertificateList * __fastcall EnumerateCertificateList(int aSlotIndex, sgcSign_Types.TsgcCertificateFilters aFilters = [], bool aLogin = False);
```

### EnumerateCertificateListAllSlots

Card-wide inventory: walks every slot that currently has a token present, aggregates the certificates found in each one, and never logs in, so no PIN is required. Every item carries the `SlotIndex` and `TokenLabel` it was read from. A slot that cannot be opened, or that reports nothing, is announced through `OnProgress` and skipped, an uninitialized container is an expected finding on these cards rather than an error.

```pascal
function EnumerateCertificateListAllSlots (aFilters: sgcSign_Types.TsgcCertificateFilters = []): TsgcX509CertificateList;
```

```cpp
TsgcX509CertificateList * __fastcall EnumerateCertificateListAllSlots(sgcSign_Types.TsgcCertificateFilters aFilters = []);
```

### SelectCertificateByThumbprint

Sets the SHA-1 thumbprint of the certificate to select on the token, as an alternative to `CertificateLabel` for tokens holding multiple certificates under the same label, for example an expired certificate and its renewal. Like `CertificateLabel`, this is a pre-connect filter: it takes effect on the next call to `Connect`, not immediately.

```pascal
procedure SelectCertificateByThumbprint(const aThumbprint: string);
```

```cpp
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
```

### ResetPinGuard

Clears the PIN retry guard once the application has checked the PIN with the user: `FailedPinAttempts` returns to 0 and logins are allowed again. Calling it in a loop around `Connect` is exactly the automatic retry the guard exists to stop.

```pascal
procedure ResetPinGuard;
```

```cpp
void __fastcall ResetPinGuard();
```

