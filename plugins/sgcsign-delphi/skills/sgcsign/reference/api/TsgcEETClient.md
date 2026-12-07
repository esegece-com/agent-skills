# TsgcEETClient

unit: sgcSign_EET_Client

Add `sgcSign_EET_Client` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** `sgcSign_EET_Client`

Client for the Czech EET 2.0 registered sale service. It builds the `Trzba` element for one sale, wraps it in a SOAP 1.1 envelope, signs the envelope with the taxpayer certificate under WS-Security, posts it over HTTPS and hands back the parsed answer. It also checks the signature on an acknowledgement before returning it.

The regulatory background, the sale fields and the rules that decide acceptance are in EET 2.0 (Czech Republic). This page is the component reference.

### Diagnostics

These six properties are read only and all of them describe the **last** message. They are cleared before a new message is posted, so they never mix two of them.

| Property | Type | Description |
| --- | --- | --- |
| LastRequestXML | string | The envelope as it was posted, with `OnBeforeSend` already applied |
| LastResponseXML | string | The response body exactly as it arrived |
| LastStatusCode | Integer | The HTTP status. Log it, do not branch on it, see Reading the Outcome |
| LastTransactionId | string | The `X-Global-Transaction-Id` response header. **This is the value EET support asks for first**, so a point of sale should log it with every message. It is read case insensitively on purpose: the service spells it `X-Global-Transaction-Id` on an error response and `X-Global-Transaction-ID` on an acknowledgement, both seen live, so a case sensitive read would fill it on one path and leave it empty on the other. Empty when the service sent no such header |
| LastMessageUUID | string | The `uuid_zpravy` of the message that was last built, whether the sale carried it or the component generated it. Read it after every build and every send: it is the item the tax authority echoes back and the one support quotes, and a generated one exists nowhere else, because the caller sale record is never written to |
| LastVerificationDetails | string | The step by step verdict of the response signature check, kept whether the check passed or failed. Empty when no check ran, either because `VerifyResponseSignature` is off or because the answer was an error response. This is the property to read when an acknowledgement fails to verify |

### Loading the Certificate, the Part That Catches Everyone

**`TsgcPFXKeyProvider` does not load on its own.** Setting `FileName` and `Password` only records the values. Until `LoadFromFile` has run, `Certificate` is empty and the provider returns no certificate data, so the envelope would carry no `wsse:BinarySecurityToken` for the tax authority to verify the signature against. `BuildMessage` refuses to build in that case rather than posting a message nobody can check.

```pascal
oProvider := TsgcPFXKeyProvider.Create(nil);
oProvider.FileName := 'CZ00000019.p12';
oProvider.Password := '...';
oProvider.LoadFromFile;          // without this line the certificate is empty

oClient := TsgcEETClient.Create(nil);
oClient.KeyProvider := oProvider as IsgcKeyProvider;
```

```cpp
TsgcPFXKeyProvider *oProvider = new TsgcPFXKeyProvider(NULL);
oProvider->FileName = "CZ00000019.p12";
oProvider->Password = "...";
oProvider->LoadFromFile();       // without this line the certificate is empty

TsgcEETClient *oClient = new TsgcEETClient(NULL);
oClient->KeyProvider = oProvider;
```

The common name of an EET certificate **is** the taxpayer identifier, so read `Certificate.SubjectCN` after loading and use that string as `TaxpayerEIC`. Any other value earns warning 1, the identifiers in the message and in the certificate differ.

### Reading the Outcome

**Read the outcome with `sgcEETResponseOutcome`, never from `TsgcEETResponse.IsError` and never from the HTTP status.** Every outcome arrives as HTTP 200, a rejection included, and there is no SOAP fault to branch on. `IsError` is the *shape* of the response and not its meaning: a verification mode message that passed every check comes back as an error element carrying code 0, which is the documented success.

| TsgcEETOutcome | Meaning |
| --- | --- |
| eoRejected | The sale was not registered. The duty to report it is not discharged, so the point of sale still owes this message and has to store it and send it again. This is the zero value of the enumeration on purpose, so a record nobody filled in can never read as a success |
| eoAcknowledged | The tax authority issued an acknowledgement code, `POK`, 39 characters. This is the only outcome that reports a sale. A code issued by the non production environment ends in `ff` and is not a valid POK under the ZoET, so read `Test` alongside it |
| eoVerified | A verification mode message was processed successfully. The message is well formed, correctly signed and would be accepted, but **nothing was filed**. In law no sale has been reported and the same sale still has to be sent for real |

One field name follows the specification rather than the meaning, and it surprises everybody once. A verification mode success carries `dat_odmit`, the rejection time, because the error shape has no `dat_prij` to carry. So a perfectly good verification run leaves `HasReceiptDateTime` False and `HasRejectDateTime` True, with a field named after a rejection holding the time the message was accepted. The outcome function is the thing to read.

### Verifying the Acknowledgement, and the Trust Anchor Trap

An acknowledgement is signed, an error response is not, by design. `VerifyResponseSignature` is True by default and the check is skipped for an error response, so a rejection never turns into a verification failure.

**The obvious trust anchor is the wrong one.** The acknowledgement is signed with a **commercial I.CA certificate**, `I.CA Public CA/RSA 06/2022`, and not with an EET certificate. The playground root and issuer certificates that ship with the test material authorize the **client** certificate, the one that signs the sale, and they will not validate a response. Neither issuer is present in the Windows root store either. A customer who feeds the playground root into `TrustedCertificates` and turns `RequireTrustedChain` on concludes that the verifier is broken. It is not, those anchors are simply for the other direction.

That is why `RequireTrustedChain` is False while `VerifyResponseSignature` is True. The signature itself is checked out of the box, and the chain is only checked once the right anchors are named. To turn the chain check on, put the I.CA issuing certificate in `TrustedCertificates`, one file name per line, and set `RequireTrustedChain` to True.

When a check does fail, `LastVerificationDetails` names the step that failed, which is the difference between fixing the anchors in a minute and opening a support ticket.

### What Raises and What Does Not

`Send` returns the parsed response rather than raising when the tax authority rejects the sale. A point of sale has to be able to store an unsent sale and retry it, and an exception is the wrong shape for that. `EsgcEETError` is raised only in these cases.

- A programming error: no key provider, a provider that returns no certificate, no endpoint, or a sale that fails validation.
- A transport failure, or an envelope that `BuildMessage` measured over the 12 kB ceiling.
- A response that cannot be parsed at all, a SOAP fault included, since neither carries an `Odpoved` element to read.
- An acknowledgement whose signature does not verify.

### Example

Verification mode first, which is what the specification tells taxpayers to do, then the same sale for real. Fill the sale record with `sgcEETInitSale` and never with `FillChar`: it holds strings and a dynamic array, and zeroing a reference counted pointer corrupts the heap on the next assignment.

```pascal
var
  oProvider: TsgcPFXKeyProvider;
  oClient: TsgcEETClient;
  oSale: TsgcEETSale;
  oResponse: TsgcEETResponse;
begin
  oProvider := TsgcPFXKeyProvider.Create(nil);
  oClient := TsgcEETClient.Create(nil);
  try
    oProvider.FileName := 'CZ00000019.p12';
    oProvider.Password := '...';
    oProvider.LoadFromFile;
    oClient.KeyProvider := oProvider as IsgcKeyProvider;
    oClient.Environment := eetPlayground;

    sgcEETInitSale(oSale);
    // uuid_zpravy is left empty. It names the MESSAGE and not the sale,
    // so the client generates one and reports it in LastMessageUUID.
    oSale.SendDateTime := Now;
    oSale.SaleDateTime := Now;
    oSale.FirstSending := True;
    oSale.TaxpayerEIC := oProvider.Certificate.SubjectCN;
    oSale.UnitID := 11;
    oSale.PosID := '1';
    oSale.ReceiptNumber := '0/6460/ZQ42';
    oSale.TotalAmount := 349;

    // 1. Verification mode. The message is checked in full and never filed.
    oClient.VerificationMode := True;
    oResponse := oClient.Send(oSale);
    if sgcEETResponseOutcome(oResponse) <> eoVerified then
      raise Exception.Create('Verification failed: ' + oResponse.ErrorText);

    // 2. The same sale, for real. Only eoAcknowledged reports a sale.
    oClient.VerificationMode := False;
    oResponse := oClient.Send(oSale);
    case sgcEETResponseOutcome(oResponse) of
      eoAcknowledged:
        StoreReceipt(oResponse.POK, oResponse.Test);
      // Nothing was filed. Queue the sale and replay it later with Resend.
      eoRejected, eoVerified:
        QueueSale(oSale, oClient.LastRequestXML);
    end;
    Log('uuid_zpravy ' + oClient.LastMessageUUID +
      ', trace ' + oClient.LastTransactionId);
  finally
    oClient.Free;
    oProvider.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *oProvider = new TsgcPFXKeyProvider(NULL);
TsgcEETClient *oClient = new TsgcEETClient(NULL);
try {
    oProvider->FileName = "CZ00000019.p12";
    oProvider->Password = "...";
    oProvider->LoadFromFile();
    oClient->KeyProvider = oProvider;
    oClient->Environment = eetPlayground;

    TsgcEETSale oSale;
    sgcEETInitSale(oSale);
    oSale.SendDateTime = Now();
    oSale.SaleDateTime = Now();
    oSale.FirstSending = true;
    oSale.TaxpayerEIC = oProvider->Certificate->SubjectCN;
    oSale.UnitID = 11;
    oSale.PosID = "1";
    oSale.ReceiptNumber = "0/6460/ZQ42";
    oSale.TotalAmount = 349;

    // 1. Verification mode. The message is checked in full and never filed.
    oClient->VerificationMode = true;
    TsgcEETResponse oResponse = oClient->Send(oSale);
    if (sgcEETResponseOutcome(oResponse) != eoVerified)
        throw Exception("Verification failed");

    // 2. The same sale, for real. Only eoAcknowledged reports a sale.
    oClient->VerificationMode = false;
    oResponse = oClient->Send(oSale);
    if (sgcEETResponseOutcome(oResponse) == eoAcknowledged)
        StoreReceipt(oResponse.POK, oResponse.Test);
    else
        QueueSale(oSale, oClient->LastRequestXML);
}
__finally {
    delete oClient;
    delete oProvider;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `LastRequestXML: string (read-only)` | `string` | `__property UnicodeString LastRequestXML /* read-only */;` | The envelope as it was posted, with `OnBeforeSend` already applied |
| `LastResponseXML: string (read-only)` | `string` | `__property UnicodeString LastResponseXML /* read-only */;` | The response body exactly as it arrived |
| `LastStatusCode: Integer (read-only)` | `Integer` | `__property int LastStatusCode /* read-only */;` | The HTTP status. Log it, do not branch on it, see Reading the Outcome |
| `LastTransactionId: string (read-only)` | `string` | `__property UnicodeString LastTransactionId /* read-only */;` | The `X-Global-Transaction-Id` response header. **This is the value EET support asks for first**, so a point of sale should log it with every message. It is read case insensitively on purpose: the service spells it `X-Global-Transaction-Id` on an error response and `X-Global-Transaction-ID` on an acknowledgement, both seen live, so a case sensitive read would fill it on one path and leave it empty on the other. Empty when the service sent no such header |
| `LastMessageUUID: string (read-only)` | `string` | `__property UnicodeString LastMessageUUID /* read-only */;` | The `uuid_zpravy` of the message that was last built, whether the sale carried it or the component generated it. Read it after every build and every send: it is the item the tax authority echoes back and the one support quotes, and a generated one exists nowhere else, because the caller sale record is never written to |
| `LastVerificationDetails: string (read-only)` | `string` | `__property UnicodeString LastVerificationDetails /* read-only */;` | The step by step verdict of the response signature check, kept whether the check passed or failed. Empty when no check ran, either because `VerifyResponseSignature` is off or because the answer was an error response. This is the property to read when an acknowledgement fails to verify |
| `LastResponse: TsgcEETResponse (read-only)` | [TsgcEETResponse](../types/TsgcEETResponse.md) | `__property TsgcEETResponse LastResponse /* read-only */;` |  |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Signs the message. The certificate it carries also becomes the `wsse:BinarySecurityToken` the tax authority verifies the signature against, so it has to be the taxpayer EET certificate and no other. Any key provider in the library can be used, and a PKCS#12 file through `TsgcPFXKeyProvider` is the usual one |
| `Environment: TsgcEETEnvironment` | [TsgcEETEnvironment](../types/TsgcEETEnvironment.md) | `__property TsgcEETEnvironment Environment;` | Where the message is posted. `eetPlayground` is the non production environment and is the default on purpose, so a component dropped on a form and sent without a thought cannot file a real sale. `eetProduction` resolves to `EET_ENDPOINT_PRODUCTION`, which the interface specification does not publish, so it is an empty string and sending raises rather than posting nowhere. `eetCustom` sends to `URL` |
| `URL: string` | `string` | `__property UnicodeString URL;` | Endpoint used when `Environment` is `eetCustom`. This is the only way to reach the production service until its address is published |
| `VerificationMode: Boolean` | `Boolean` | `__property bool VerificationMode;` | Asks for verification mode, the `overeni` attribute. The message is checked in full and never filed. Setting this to True forces the attribute on. Leaving it False does **not** force the attribute off, it leaves the sale record saying what it says, so a caller that set the `VerificationMode` and `HasVerificationMode` pair on its own `TsgcEETSale` record keeps control. When the attribute is not asked for it is left out of the message entirely rather than written with an empty value, which the specification makes an error |
| `HTTPOptions: TsgcSignHTTPOptions` | [TsgcSignHTTPOptions](../types/TsgcSignHTTPOptions.md) | `__property TsgcSignHTTPOptions * HTTPOptions;` | Proxy, proxy credentials, minimum TLS version and client certificate for the POST. `MinTLSVersion` starts at `tlsTLS1_2` because the specification requires TLS 1.2 or higher, so a machine that still offers TLS 1.0 cannot quietly negotiate it. `ClientCertificate` is deliberately left unconfigured: the EET service does not use a TLS client certificate, the taxpayer certificate authenticates the message through the WS-Security signature instead. See Architecture |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` | Milliseconds. The response deadline the law calls *mezní doba odezvy* is at least two seconds and is chosen by the taxpayer, so a till that must not block a queue of customers lowers this |
| `VerifyResponseSignature: Boolean` | `Boolean` | `__property bool VerifyResponseSignature;` | Verifies the WS-Security signature on an acknowledgement. An error response is unsigned by design and is never checked, so a rejection never turns into a verification failure |
| `TrustedCertificates: TStrings` | `TStrings` | `__property TStrings * TrustedCertificates;` | Trust anchors for that check, one certificate file name per line, DER or PEM. Passed straight to `TsgcSignatureVerifier`. Read Verifying the Acknowledgement before filling it in, because the obvious certificates are the wrong ones |
| `RequireTrustedChain: Boolean` | `Boolean` | `__property bool RequireTrustedChain;` | When True, an acknowledgement whose signing certificate does not chain to one of those anchors is rejected. False by default, and that is not laziness: the issuing certificates of the Czech tax authority are not shipped with this library, so a default of True would make every response fail out of the box |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeSend: TsgcEETBeforeSendEvent` | [TsgcEETBeforeSendEvent](../types/TsgcEETBeforeSendEvent.md) | `__property TsgcEETBeforeSendEvent OnBeforeSend;` | `procedure(Sender: TObject; var aEnvelopeXML: string) of object`. Fired with the exact envelope about to be posted. The envelope is a var parameter, so a handler can archive it, log it or hand back a replacement, which is what an offline queue does when it flushes a message it stored earlier. Replacing it with an empty string raises |
| `OnAfterReceive: TsgcEETAfterReceiveEvent` | [TsgcEETAfterReceiveEvent](../types/TsgcEETAfterReceiveEvent.md) | `__property TsgcEETAfterReceiveEvent OnAfterReceive;` | `procedure(Sender: TObject; const aResponseXML, aTransactionId: string; aStatusCode: Integer) of object`. Fired as soon as the response has arrived and before it is parsed, so the raw bytes reach the log even when they turn out to be unreadable |
| `OnWarning: TsgcEETCodeEvent` | [TsgcEETCodeEvent](../types/TsgcEETCodeEvent.md) | `__property TsgcEETCodeEvent OnWarning;` | `procedure(Sender: TObject; aCode: Integer; const aText: string) of object`. Fired once per warning in the response. Warnings are not critical and ride along with a perfectly valid acknowledgement. When the service sends no text, the English meaning from `sgcEETWarningText` is supplied |
| `OnError: TsgcEETCodeEvent` | [TsgcEETCodeEvent](../types/TsgcEETCodeEvent.md) | `__property TsgcEETCodeEvent OnError;` | Same signature as `OnWarning`. Fired for an error whose code is **not** 0. Code 0 is the verification mode success, and firing this for it would make verification mode, which is what taxpayers are told to try first, look broken to everybody who tries it |
| `OnHTTPRequest: TsgcSignHTTPRequestEvent` | [TsgcSignHTTPRequestEvent](../types/TsgcSignHTTPRequestEvent.md) | `__property TsgcSignHTTPRequestEvent OnHTTPRequest;` | Replaces the transport completely. Mark the request handled and fill the response in to answer it yourself, with any HTTP stack; leave it unhandled to send normally. The same property and the same signature as TsgcTSAClient and TsgcOCSPClient carry |

## Methods

Delphi

```pascal
function BuildMessage(const aSale: TsgcEETSale): string;
function Send(const aSale: TsgcEETSale): TsgcEETResponse;
function SendRaw(const aEnvelopeXML: string): TsgcEETResponse;
function Resend(const aSale: TsgcEETSale): TsgcEETResponse;
```

C++Builder

```cpp
UnicodeString __fastcall BuildMessage(const TsgcEETSale &aSale);
TsgcEETResponse __fastcall Send(const TsgcEETSale &aSale);
TsgcEETResponse __fastcall SendRaw(const UnicodeString aEnvelopeXML);
TsgcEETResponse __fastcall Resend(const TsgcEETSale &aSale);
```

| Methods | Description |
| --- | --- |
| `BuildMessage` | The complete signed SOAP envelope for the sale, ready to post. Nothing is sent, so this is what an offline queue writes to disk while the line is down. The sale is validated first and the finished envelope is measured against the 12 kB ceiling, 12288 bytes, so a message the tax authority would reject can never reach the wire. The sale record is not modified: verification mode and `uuid_zpravy` are applied to a private copy, and the identifier that was used is reported in `LastMessageUUID` |
| `Send` | Builds, signs and posts the sale and returns the parsed answer |
| `SendRaw` | Posts an envelope built elsewhere, which is how a message queued while the line was down is flushed once it is back. The stored envelope goes out unchanged, its original `uuid_zpravy` and `prvni_zaslani` included, which is what a message that was built but never actually left the machine needs. `LastMessageUUID` stays empty here on purpose: an envelope built elsewhere is an opaque string, and reporting the identifier of some earlier message would be worse than reporting none |
| `Resend` | Replays a sale the tax authority never acknowledged, with a freshly generated `uuid_zpravy` and `prvni_zaslani` set to false, which is the retry the specification describes. It works on a copy, so the caller record still describes the message that went out the first time |

## Method details

### BuildMessage

The complete signed SOAP envelope for the sale, ready to post. Nothing is sent, so this is what an offline queue writes to disk while the line is down. The sale is validated first and the finished envelope is measured against the 12 kB ceiling, 12288 bytes, so a message the tax authority would reject can never reach the wire. The sale record is not modified: verification mode and `uuid_zpravy` are applied to a private copy, and the identifier that was used is reported in `LastMessageUUID`

```pascal
function BuildMessage(const aSale: TsgcEETSale): string;
```

```cpp
UnicodeString __fastcall BuildMessage(const TsgcEETSale &aSale);
```

### Send

Builds, signs and posts the sale and returns the parsed answer

```pascal
function Send(const aSale: TsgcEETSale): TsgcEETResponse;
```

```cpp
TsgcEETResponse __fastcall Send(const TsgcEETSale &aSale);
```

### SendRaw

Posts an envelope built elsewhere, which is how a message queued while the line was down is flushed once it is back. The stored envelope goes out unchanged, its original `uuid_zpravy` and `prvni_zaslani` included, which is what a message that was built but never actually left the machine needs. `LastMessageUUID` stays empty here on purpose: an envelope built elsewhere is an opaque string, and reporting the identifier of some earlier message would be worse than reporting none

```pascal
function SendRaw(const aEnvelopeXML: string): TsgcEETResponse;
```

```cpp
TsgcEETResponse __fastcall SendRaw(const UnicodeString aEnvelopeXML);
```

### Resend

Replays a sale the tax authority never acknowledged, with a freshly generated `uuid_zpravy` and `prvni_zaslani` set to false, which is the retry the specification describes. It works on a copy, so the caller record still describes the message that went out the first time

```pascal
function Resend(const aSale: TsgcEETSale): TsgcEETResponse;
```

```cpp
TsgcEETResponse __fastcall Resend(const TsgcEETSale &aSale);
```

