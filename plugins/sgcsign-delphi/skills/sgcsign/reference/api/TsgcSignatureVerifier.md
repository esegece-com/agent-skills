# TsgcSignatureVerifier

unit: sgcSign_Verifier

Add `sgcSign_Verifier` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_Verifier

Generic verifier for XAdES, plain XML-DSig, PAdES and CAdES signatures. Validates the signature value, chains the signing certificate to the trust anchors you configure, and (optionally) checks revocation status either through embedded long-term values or via a live OCSP responder. Produces a structured ETSI TS 119 102-2 validation report.

XML signatures need no configuration to be verified. Fragment references are resolved by ID attribute (`ID`, `Id`, `wsu:Id`), the enveloped-signature transform is applied when the signature declares it, and the `ec:InclusiveNamespaces` prefix list carried by a canonicalization transform is honoured automatically, because every parameter that shaped the signature travels inside the signature itself. A signature produced by TsgcXMLDSigSigner for SAML or WS-Security verifies through the same `Verify` call as a XAdES invoice.

### Verification Status (TsgcVerificationStatus)

| Value | Description |
| --- | --- |
| vsValid | The signature value is correct and, where those checks were asked for, the certificate was within its validity period and was not revoked. Whether the certificate chains to a trust anchor is a separate question, reported in the verification details and controlled by `RequireTrustedChain`. See Trust Anchors. |
| vsInvalid | The signature value does not match the signed data, or a structural check failed. |
| vsIndeterminate | Verification could not reach a conclusive result (e.g. the trust anchor is unknown, OCSP unavailable). Maps to ETSI INDETERMINATE. |
| vsCertificateExpired | The signing certificate had expired at signing time. |
| vsCertificateRevoked | The signing certificate was revoked at signing time. |
| vsTimestampInvalid | The embedded RFC 3161 timestamp is malformed, expired or its certificate is untrusted. |

### Trust Anchors

An XML signature carries its own signing certificate, in `ds:KeyInfo/ds:X509Data`. Verifying the signature value under that certificate proves that whoever wrote the document also wrote the signature inside it, and nothing more. Turning that into a trust decision needs a certificate the relying party chose in advance, which is what the anchor properties supply.

Anchors come from three places and are merged into one set at the start of every verification call: the certificate files named in **TrustedCertificates**, the Windows store named by **TrustedCertificateStore**, and any certificate handed in from code through **AddTrustedCertificate**. The chain is then built upward from the signing certificate, taking intermediates from the certificates the signature itself carries (`ds:KeyInfo` and `xades:CertificateValues`), and every link is proved cryptographically rather than assumed.

A certificate reaches an anchor in one of two ways: it *is* one of the anchors, matched on the SHA-256 thumbprint, or it was signed by an anchor, proved by verifying its signature under that anchor's public key. **Subject names are never used to match an anchor.** A certificate that merely claims the issuer's distinguished name gets nowhere, which is what makes the check meaningful against a document the caller did not produce.

The anchor set is also where the issuer certificate for a live OCSP query is taken from, together with `xades:CertificateValues`. When no issuer can be resolved the OCSP responder is not queried at all, because a query built without the real issuer cannot produce a matching answer. That outcome is reported in the details, and **RequireCompleteRevocationCheck** decides whether it also changes the verdict.

The outcome of the chain build is reported by **GetVerificationDetails** under `CertificateChain` on every run, whether or not an anchor was configured. Set **RequireTrustedChain** to True to make an unanchored signature return `vsIndeterminate` instead of `vsValid`.

`pathLenConstraint` is not enforced. With **CheckKeyUsage** on, `basicConstraints` `cA` and `keyUsage` are checked at every level, but the maximum number of intermediates a CA certificate declares it will permit below itself is not read.

**Upgrade note.** A verifier with no anchor configured returns the same verdict it always did, so existing code gets the same result from **Verify**, **VerifyLTV**, **VerifyData** and **VerifyPDF**. Two outputs do change. **GetVerificationDetails** now always carries a `CertificateChain` line stating whether the signing certificate was chained to a trust anchor, and **GetValidationReportXML** reports `INDETERMINATE` with the sub-indication `NO_CERTIFICATE_CHAIN_FOUND` in place of `TOTAL-PASSED` when it was not. Anyone archiving those reports, or comparing them against stored fixtures, will see the difference. Configure an anchor, or regenerate the stored reports.

#### Example: Verify Against a Trust Anchor

```pascal
var
  vVerifier: TsgcSignatureVerifier;
  vStatus: TsgcVerificationStatus;
begin
  vVerifier := TsgcSignatureVerifier.Create(nil);
  try
    // one anchor from a file, plus every root the machine already trusts
    vVerifier.TrustedCertificates.Add('C:\sgc\anchors\ca-root.pem');
    vVerifier.TrustedCertificateStore := 'ROOT';

    // an anchor already in memory can be added directly
    vVerifier.AddTrustedCertificate(vRootDER);

    // a signature that does not reach an anchor is now indeterminate
    vVerifier.RequireTrustedChain := True;
    vVerifier.CheckKeyUsage := True;

    vStatus := vVerifier.Verify(vSignedXML);
    memoLog.Lines.Add(Format('Anchors resolved: %d',
      [vVerifier.GetTrustedCertificateCount]));
    memoLog.Lines.Add(vVerifier.GetVerificationDetails);
  finally
    vVerifier.Free;
  end;
end;
```

```cpp
TsgcSignatureVerifier *vVerifier = new TsgcSignatureVerifier(NULL);
try {
    // one anchor from a file, plus every root the machine already trusts
    vVerifier->TrustedCertificates->Add("C:\\sgc\\anchors\\ca-root.pem");
    vVerifier->TrustedCertificateStore = "ROOT";

    // an anchor already in memory can be added directly
    vVerifier->AddTrustedCertificate(vRootDER);

    // a signature that does not reach an anchor is now indeterminate
    vVerifier->RequireTrustedChain = true;
    vVerifier->CheckKeyUsage = true;

    TsgcVerificationStatus vStatus = vVerifier->Verify(vSignedXML);
    memoLog->Lines->Add("Anchors resolved: " +
        IntToStr(vVerifier->GetTrustedCertificateCount()));
    memoLog->Lines->Add(vVerifier->GetVerificationDetails());
}
__finally {
    delete vVerifier;
}
```

### Long-Term Validation (LTV)

Calling **VerifyLTV** instead of **Verify** consumes the `xades:RevocationValues` (OCSP responses, CRLs) and `xades:CertificateValues` (intermediate CA certificates) embedded by a B-LT or B-LTA signer at signing time and pins all validation to the signature's **SigningTime**.

The result is that a signed contract verified once at signing time stays verifiable years later, even if:

- The OCSP responder of the issuing CA goes offline.
- The signing certificate has expired.
- The CA's chain has been re-issued.

This is the recommended mode for any contract that must remain provable past the lifetime of the signing certificate (employment contracts, deeds, court evidence).

Embedded revocation values are verified before they are believed, because `xades:UnsignedSignatureProperties` sits outside the signed area and no reference digest covers it. An `xades:RevocationValues` entry is matched to the signing certificate on the full `CertID`, meaning the serial number together with the issuer name hash and the issuer key hash, and its `BasicOCSPResponse` signature is verified either against the issuer itself or against a delegated responder that the issuer signed and that carries `id-kp-OCSPSigning`. Only a verified `good` or `revoked` counts as the answer. An entry that cannot be verified, or one reporting `unknown`, no longer suppresses the live OCSP query.

The validity window of an embedded response is measured against the signature's own `xades:SigningTime` where it has one, and against the current time otherwise. That is what keeps an archived B-LT signature verifiable long after the `nextUpdate` of the response it carries has passed.

### PDF Verification

**VerifyPDF** reads the PDF from a stream and **VerifyPDFFile** from a file. Both verify every signature and every document timestamp in the document, one after the other. For each signature the verifier checks that:

- The `/ByteRange` covers the signed revision of the file except the `/Contents` value that holds the signature.
- The digest of the signed byte ranges matches the CMS `messageDigest` attribute.
- The CMS signature verifies under the signer certificate.
- The ESS signing certificate attribute names the certificate that signed.
- A signature timestamp covers the signature value, and its TSA certificate carries `id-kp-timeStamping`, was valid at `genTime`, chains to a trust anchor and is not revoked.
- A document timestamp (`/SubFilter /ETSI.RFC3161`) is a valid RFC 3161 token over its byte ranges.
- The signing certificate passes the validity, chain and revocation checks of the other formats. The certificates and OCSP responses of the Document Security Store (DSS) are used first.

Two checks look at the document as a whole. Content added after the last signature is accepted only when it holds DSS/LTV validation data or document timestamps. A certification signature with DocMDP `P=1`, `P=2` or `P=3` is checked against every incremental update made after it, and updates to the Info dictionary and the XMP metadata are allowed at every level.

PDFs that use object streams, cross-reference streams, `FlateDecode` streams and indirect `/Length` values are read. A signature dictionary stored inside a compressed object stream is reported as invalid, because no `/ByteRange` can exclude its `/Contents`.

The verdict follows the rules of the other Verify methods. The document is `vsValid` only when every signature and timestamp is valid. Any hash or signature failure makes it `vsInvalid`. A trust or revocation question that cannot be answered gives `vsIndeterminate` where **RequireTrustedChain** or **RequireCompleteRevocationCheck** asks for that answer. A PDF without any signature is `vsInvalid`, with the detail `No signature found in the PDF document`.

**GetVerificationDetails** lists the checks under the step names below, and every message about one signature starts with `Signature i of n`, followed by the signer name when the signature dictionary carries one. **GetValidationReportXML** reflects the last **VerifyPDF** run.

| Step | Description |
| --- | --- |
| SignatureExtraction | How many signatures the document holds. Invalid when there is none, or when a signature dictionary is stored in a compressed object stream. |
| PDFDSS | The certificates, OCSP responses and CRLs found in the Document Security Store. |
| PDFByteRange | Whether the `/ByteRange` covers the file except the `/Contents` value. |
| PDFCoverage | Whether the signed revision is the whole document, or how many bytes of later incremental updates follow it. |
| PDFSignature | The `/SubFilter` of the signature and the result for that signature. |
| DigestVerification | The digest of the signed byte ranges against the CMS `messageDigest` attribute. |
| SignatureVerification | The CMS signature under the signer certificate. |
| SigningCertificate | The ESS signing certificate attribute against the certificate that signed. |
| SigningTime | The signing time claimed by the signer, if any. |
| SignatureTimeStamp | The signature timestamp over the signature value, or its absence in a PAdES B-B signature. |
| TSACertificate | The TSA certificate: `id-kp-timeStamping` and validity at `genTime`. |
| TSACertificateChain | The chain of the TSA certificate to a trust anchor. |
| PDFDocumentTimestamp | A document timestamp (`/SubFilter /ETSI.RFC3161`) over its byte ranges. |
| PDFIncrementalUpdate | What the bytes after the last signed revision contain: DSS/LTV data only, changes that the DocMDP level allows, or changes that no signature covers, which make the document invalid. |
| PDFDocMDP | The DocMDP level of a certification signature, and every later change that the level does not allow. |
| LTVRevocation | The revocation status read from the OCSP responses of the DSS. |
| OverallResult | The verdict for the whole document. |

The certificate checks shared with the other formats, such as `CertificateChain` and `RevocationCheck`, keep their usual step names.

#### Example: Verify a Signed PDF File

```pascal
var
  vVerifier: TsgcSignatureVerifier;
  vStatus: TsgcVerificationStatus;
begin
  vVerifier := TsgcSignatureVerifier.Create(nil);
  try
    vVerifier.TrustedCertificateStore := 'ROOT';
    vVerifier.CheckCertificateRevocation := True;

    vStatus := vVerifier.VerifyPDFFile('C:\sgc\contract-signed.pdf');
    if vStatus = vsValid then
      memoLog.Lines.Add('Every signature is valid');
    memoLog.Lines.Add(vVerifier.GetVerificationDetails);
    memoReport.Text := vVerifier.GetValidationReportXML;
  finally
    vVerifier.Free;
  end;
end;
```

```cpp
TsgcSignatureVerifier *vVerifier = new TsgcSignatureVerifier(NULL);
try {
    vVerifier->TrustedCertificateStore = "ROOT";
    vVerifier->CheckCertificateRevocation = true;

    TsgcVerificationStatus vStatus = vVerifier->VerifyPDFFile("C:\\sgc\\contract-signed.pdf");
    if (vStatus == vsValid)
        memoLog->Lines->Add("Every signature is valid");
    memoLog->Lines->Add(vVerifier->GetVerificationDetails());
    memoReport->Text = vVerifier->GetValidationReportXML();
}
__finally {
    delete vVerifier;
}
```

### XAdES Signed Properties

The XAdES qualifying properties are where the signing time and the binding to the signing certificate live, so they only mean anything while the signature covers them. The verifier reads them through that coverage rather than by looking for them in the document text. It locates the `ds:Reference` whose `Type` is `http://uri.etsi.org/01903#SignedProperties`, resolves its fragment URI to the element carrying that `Id`, and validates that element and no other. Reaching this point already means every reference in the `ds:SignedInfo` verified, so the properties that are read are the ones the digest covered.

A signature that carries `xades:QualifyingProperties` and `xades:SignedProperties` but no such reference is `vsInvalid`, and so is one where the reference resolves to nothing, to more than one element, or to an element that is not the signed properties. ETSI EN 319 132-1 requires the reference, so a signature without it is not a XAdES signature and its signing time cannot be relied on. A second `xades:QualifyingProperties` block placed ahead of the genuine one in the document changes nothing, because the block is chosen by the reference rather than by position. The check applies only where both elements are present, so a plain XML-DSig signature is untouched and still reports `No XAdES properties found (basic XML-DSig)`.

Whether the properties name the signing certificate is a separate question, and **RequireSigningCertificate** decides how much weight to put on it. `SigningCertificate` or `SigningCertificateV2` is what commits the signature to one certificate rather than to any certificate carrying the same key, and ETSI EN 319 132-1 requires one of them. With the switch off, which is the default, a signature that carries neither is still `vsValid` and the absence is reported as `No SigningCertificate element in XAdES properties`. With it on, that signature is `vsInvalid` and the detail reads `No SigningCertificate or SigningCertificateV2 element in the XAdES SignedProperties, which ETSI EN 319 132-1 requires`. Where the element is present it is checked as before, its certificate digest against the certificate the signature actually used, whatever the switch is set to.

**Upgrade note.** Signatures produced by TsgcXAdESSigner are unaffected, because it has always emitted the reference with its `Type` attribute. What can change is the verdict on a third-party signature: one whose signed properties reference omits the `Type` attribute, or points at the properties by something other than a fragment URI, was accepted before and is now `vsInvalid`. The reason is named in **GetVerificationDetails**. The fix is with whoever produced the signature.

### Canonicalization Compatibility

Signatures produced by older sgcSign versions under inclusive-c14n profiles can differ from the spec-correct canonical form in two places, because the in-context canonical form renders inherited namespace declarations on the apex element:

- The `xades:SignedProperties` reference digest.
- The `ds:SignedInfo` canonical form used to check the `SignatureValue`.

With **StrictCanonicalization** left at its default False, the verifier accepts both legacy forms and reports them distinctly in the verification details:

```
[vsValid] DigestVerification: Reference 1 digest verified using the legacy
canonical form (signature produced by an older sgcSign version, re-sign to update)
[vsValid] SignatureVerification: SignatureValue verified using the legacy
canonical form (signature produced by an older sgcSign version, re-sign to update)
```

Setting the property to True rejects both.

The acceptance never extends to the reference covering the signed document. A signature over tampered content still fails, which is covered by test. The legacy acceptance applies only to the signature's own XAdES property block and to the `SignedInfo` preimage, and each candidate preimage must still pass the RSA or ECDSA check against the certificate's real public key.

In practice, a signature that reports either legacy line is valid and usable. It was produced by an older sgcSign version and should be re-signed with the current one, because a third-party validator applying the specification strictly would reject it.

### ETSI TS 119 102-2 Validation Report

**GetValidationReportXML** returns a structured XML document conforming to ETSI TS 119 102-2 with the following top-level elements:

- `SignatureValidationReport`: root element.
- `SignatureIdentifier`: ID of the signature being reported on.
- `SignersDocument`: the signed data (or a digest reference).
- `SignatureAttributes`: SigningTime, SigningCertificate, signature policy.
- `SignatureValidationProcess`: the validation process applied (basic / LTV / archival).
- `SignatureValidationStatus`: `TOTAL-PASSED`, `TOTAL-FAILED` or `INDETERMINATE` with a detailed sub-indication.

`SignatureValidationStatus` is downgraded to `INDETERMINATE` with the sub-indication `NO_CERTIFICATE_CHAIN_FOUND` whenever the signing certificate was not chained to a configured trust anchor, even where the `Verify` result itself is `vsValid`. The two are meant to disagree in that case: the cryptography checked out, the validation was incomplete. See Trust Anchors.

The report can be archived alongside the signed document for downstream auditors who require an ETSI-conformant validation record.

### Time and Time Zones

The **GetVerificationDetails** log renders certificate validity timestamps in **local time** with an explicit `(local)` label (for example: `NotAfter: 31/12/2026 23:59:59 (local)`). The underlying comparisons against the certificate's `NotBefore` / `NotAfter` are performed in UTC so the verdict is independent of the operator's time zone.

The `<ValidationTime>` element of the ETSI TS 119 102-2 validation report is the UTC time at which the verifier ran (`Z`-suffixed, per spec).

### Example: Sign and Long-Term Verify

```pascal
var
  vSigner: TsgcXAdESSigner;
  vVerifier: TsgcSignatureVerifier;
  vPEM: TsgcPEMKeyProvider;
  vSigned: string;
  vStatus: TsgcVerificationStatus;
begin
  vPEM := TsgcPEMKeyProvider.Create(nil);
  try
    vPEM.CertificateFile := 'cert.pem';
    vPEM.PrivateKeyFile := 'key.pem';
    vPEM.PrivateKeyPassword := 'secret';
    vPEM.LoadFromFile;

    vSigner := TsgcXAdESSigner.Create(nil);
    try
      vSigner.KeyProvider := vPEM;
      vSigner.Profile.LoadProfile(spEmploymentDE);
      vSigned := vSigner.SignXML(vContractXML);
    finally
      vSigner.Free;
    end;

    vVerifier := TsgcSignatureVerifier.Create(nil);
    try
      vVerifier.CheckCertificateRevocation := True;
      vVerifier.UseEmbeddedRevocationInfo := True;
      vStatus := vVerifier.VerifyLTV(vSigned);
      memoLog.Lines.Add('Status: ' + GetEnumName(TypeInfo(TsgcVerificationStatus), Ord(vStatus)));
      memoLog.Lines.Add(vVerifier.GetVerificationDetails);
      memoReport.Text := vVerifier.GetValidationReportXML;
    finally
      vVerifier.Free;
    end;
  finally
    vPEM.Free;
  end;
end;
```

```cpp
TsgcPEMKeyProvider *vPEM = new TsgcPEMKeyProvider(NULL);
try {
    vPEM->CertificateFile = "cert.pem";
    vPEM->PrivateKeyFile = "key.pem";
    vPEM->PrivateKeyPassword = "secret";
    vPEM->LoadFromFile();

    UnicodeString vSigned;
    TsgcXAdESSigner *vSigner = new TsgcXAdESSigner(NULL);
    try {
        vSigner->KeyProvider = vPEM;
        vSigner->Profile->LoadProfile(spEmploymentDE);
        vSigned = vSigner->SignXML(vContractXML);
    }
    __finally {
        delete vSigner;
    }

    TsgcSignatureVerifier *vVerifier = new TsgcSignatureVerifier(NULL);
    try {
        vVerifier->CheckCertificateRevocation = true;
        vVerifier->UseEmbeddedRevocationInfo = true;
        TsgcVerificationStatus vStatus = vVerifier->VerifyLTV(vSigned);
        memoLog->Lines->Add(vVerifier->GetVerificationDetails());
        memoReport->Text = vVerifier->GetValidationReportXML();
    }
    __finally {
        delete vVerifier;
    }
}
__finally {
    delete vPEM;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `CheckCertificateValidity: Boolean` | `Boolean` | `__property bool CheckCertificateValidity;` | When True, the signing certificate validity period is checked against the signing time. Set it to False for self-signed test certificates when only the signature math matters. |
| `StrictCanonicalization: Boolean` | `Boolean` | `__property bool StrictCanonicalization;` | When False, the two legacy canonical forms emitted by older sgcSign versions under inclusive-c14n profiles are accepted (the `xades:SignedProperties` reference digest and the `ds:SignedInfo` preimage), each reported by its own detail line. Set it to True to reject both. The acceptance never covers the reference over the signed document. See Canonicalization compatibility. |
| `CheckCertificateRevocation: Boolean` | `Boolean` | `__property bool CheckCertificateRevocation;` | When True, the verifier consults OCSP / embedded revocation values to confirm the signing certificate was not revoked at signing time. |
| `UseEmbeddedRevocationInfo: Boolean` | `Boolean` | `__property bool UseEmbeddedRevocationInfo;` | When True, the verifier consumes the `xades:RevocationValues` and `xades:CertificateValues` embedded in B-LT / B-LTA signatures. When False, only live OCSP / CRL is considered. |
| `OCSPClient: IsgcOCSPClient` | [IsgcOCSPClient](../types/IsgcOCSPClient.md) | `__property _di_IsgcOCSPClient OCSPClient;` | Optional OCSP client used as a live fallback when no embedded revocation information is available or `UseEmbeddedRevocationInfo` is False. |
| `TrustedCertificates: TStrings` | `TStrings` | `__property TStrings * TrustedCertificates;` | Trust anchors given as certificate file names, one per line. DER and PEM are both accepted and told apart by content. While this list, `TrustedCertificateStore` and `AddTrustedCertificate` are all empty, the signing certificate is only ever checked against itself. See Trust Anchors. |
| `TrustedCertificateStore: string` | `string` | `__property UnicodeString TrustedCertificateStore;` | Name of a Windows certificate store whose certificates join the anchor set, for example `ROOT` or `CA`. Both CurrentUser and LocalMachine are read. Empty adds none. |
| `RequireTrustedChain: Boolean` | `Boolean` | `__property bool RequireTrustedChain;` | When True, a signing certificate that does not chain to one of the anchors returns `vsIndeterminate` instead of `vsValid`. False by default, so an existing integration keeps the verdict it had before there was any anchor to configure. Turn it on, with anchors configured, for a real trust decision. |
| `CheckKeyUsage: Boolean` | `Boolean` | `__property bool CheckKeyUsage;` | When True, `keyUsage` and `basicConstraints` are enforced along the chain: `digitalSignature` or `nonRepudiation` on the signing certificate, `cA=TRUE` and `keyCertSign` on every issuer. A certificate that carries no `keyUsage` extension is unrestricted under RFC 5280 and always passes. |
| `RequireSigningCertificate: Boolean` | `Boolean` | `__property bool RequireSigningCertificate;` | When True, a XAdES signature whose signed properties carry neither `SigningCertificate` nor `SigningCertificateV2` returns `vsInvalid`. ETSI EN 319 132-1 requires the element, and it is what binds the signature to one certificate rather than to any certificate bearing the same key. False by default, so nothing that verifies today stops verifying: the absence is reported as a detail line and the verdict is unchanged. See XAdES Signed Properties. |
| `RequireCompleteRevocationCheck: Boolean` | `Boolean` | `__property bool RequireCompleteRevocationCheck;` | When True, a revocation check that was asked for and could not be completed returns `vsIndeterminate` instead of `vsValid`. That covers the three incomplete cases: no issuer certificate could be resolved, no responder was reachable, or the answer was `unknown`. The incompleteness is reported in the verification details either way. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function Verify(const aSignedXML: string): TsgcVerificationStatus;
function Verify(const aSignedXML: WideString): TsgcVerificationStatus;
function VerifyLTV(const aSignedXML: string): TsgcVerificationStatus;
function GetVerificationDetails: string;
function GetDetailCount: Integer;
function GetDetail(aIndex: Integer): TsgcVerificationDetail;
function GetValidationReportXML: string;
class function VerifyCertificateSignature(const aCert, aIssuer: TsgcX509Certificate): Boolean;
class function VerifyDERSignature(const aSignedBytes, aSignature: TBytes; const aSigAlgOID: string; aSigner: TsgcX509Certificate): Boolean;
class function VerifyDERSignature(const aSignedBytes, aSignature: TBytes; const aSigAlgOID: string; const aSigAlgParams: TBytes; aSigner: TsgcX509Certificate): Boolean;
procedure AddTrustedCertificate(const aCertDER: TBytes);
procedure ClearTrustedCertificates;
function ValidateCertificateChain(const aLeafDER: TBytes; const aExtraCertificates: TsgcCertificateChain; aValidationTime: TDateTime; out aStatus: TsgcCertificateChainStatus; out aMessage: string; out aChain: TsgcCertificateChain): Boolean;
function GetTrustedCertificateCount: Integer;
```

C++Builder

```cpp
TsgcVerificationStatus __fastcall Verify(const UnicodeString aSignedXML);
TsgcVerificationStatus __fastcall Verify(const WideString aSignedXML);
TsgcVerificationStatus __fastcall VerifyLTV(const UnicodeString aSignedXML);
UnicodeString __fastcall GetVerificationDetails();
int __fastcall GetDetailCount();
TsgcVerificationDetail __fastcall GetDetail(int aIndex);
UnicodeString __fastcall GetValidationReportXML();
static bool __fastcall VerifyCertificateSignature(TsgcX509Certificate * const aCert, TsgcX509Certificate * const aIssuer);
static bool __fastcall VerifyDERSignature(const System::DynamicArray<System::Byte> aSignedBytes, const System::DynamicArray<System::Byte> aSignature, const UnicodeString aSigAlgOID, TsgcX509Certificate * aSigner);
static bool __fastcall VerifyDERSignature(const System::DynamicArray<System::Byte> aSignedBytes, const System::DynamicArray<System::Byte> aSignature, const UnicodeString aSigAlgOID, const System::DynamicArray<System::Byte> aSigAlgParams, TsgcX509Certificate * aSigner);
void __fastcall AddTrustedCertificate(const System::DynamicArray<System::Byte> aCertDER);
void __fastcall ClearTrustedCertificates();
bool __fastcall ValidateCertificateChain(const System::DynamicArray<System::Byte> aLeafDER, const TsgcCertificateChain aExtraCertificates, System::TDateTime aValidationTime, TsgcCertificateChainStatus &aStatus, UnicodeString &aMessage, TsgcCertificateChain &aChain);
int __fastcall GetTrustedCertificateCount();
```

| Methods | Description |
| --- | --- |
| `Verify` | Verifies an enveloped or enveloping XAdES signature. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters. |
| `VerifyLTV` | Performs Long-Term Validation: validation is pinned to the signature's signing time and uses embedded revocation values, so it succeeds even after the OCSP responder is offline or the signing certificate has expired. |
| `GetVerificationDetails` | Returns a plain-text log describing every check performed during the most recent verification call. |
| `GetValidationReportXML` | Returns the structured ETSI TS 119 102-2 validation report XML for the most recent verification call. |
| `VerifyDERSignature` | Class function. Cryptographic proof that *aSignature* covers *aSignedBytes* under the public key of *aSigner*, with the digest and scheme named by *aSigAlgOID*. RSA PKCS#1 v1.5 and ECDSA are covered, with SHA-1, SHA-256, SHA-384 or SHA-512; a DER ECDSA-Sig-Value is converted to raw r\|\|s before the check. This is the primitive the library itself uses wherever a signature over DER has to be proved, meaning the certificate chain, an OCSP response, an RFC 3161 timestamp token and a revocation list, so a caller doing any of that by hand gets exactly the same check. The chain, OCSP and revocation list paths call the overload below, which adds RSASSA-PSS. It never raises: it returns False on any parse, import or algorithm failure, and on the non-Windows platforms, where the underlying BCrypt API is not available. No instance is needed and no property affects the result. |
| `AddTrustedCertificate` | Adds a DER-encoded trust anchor from code, for a certificate that is already in memory rather than on disk. It joins whatever `TrustedCertificates` and `TrustedCertificateStore` contribute, and it survives until `ClearTrustedCertificates` is called. |
| `ClearTrustedCertificates` | Empties the whole anchor set: the `TrustedCertificates` list, the `TrustedCertificateStore` name and every certificate added through `AddTrustedCertificate`. |
| `GetTrustedCertificateCount` | Number of anchors resolved by the most recent verification call. The anchor set is rebuilt once per call, so this reads zero until the first `Verify`, and zero afterwards means the signing certificate was not chained to anything. |

## Method details

### Verify

Verifies an enveloped or enveloping XAdES signature. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters.

```pascal
function Verify(const aSignedXML: string): TsgcVerificationStatus;
function Verify(const aSignedXML: WideString): TsgcVerificationStatus;
```

```cpp
TsgcVerificationStatus __fastcall Verify(const UnicodeString aSignedXML);
TsgcVerificationStatus __fastcall Verify(const WideString aSignedXML);
```

**Returns:** TsgcVerificationStatus

### VerifyLTV

Performs Long-Term Validation: validation is pinned to the signature's signing time and uses embedded revocation values, so it succeeds even after the OCSP responder is offline or the signing certificate has expired.

```pascal
function VerifyLTV(const aSignedXML: string): TsgcVerificationStatus;
```

```cpp
TsgcVerificationStatus __fastcall VerifyLTV(const UnicodeString aSignedXML);
```

**Returns:** TsgcVerificationStatus

### GetVerificationDetails

Returns a plain-text log describing every check performed during the most recent verification call.

```pascal
function GetVerificationDetails: string;
```

```cpp
UnicodeString __fastcall GetVerificationDetails();
```

**Returns:** string

### GetValidationReportXML

Returns the structured ETSI TS 119 102-2 validation report XML for the most recent verification call.

```pascal
function GetValidationReportXML: string;
```

```cpp
UnicodeString __fastcall GetValidationReportXML();
```

**Returns:** string

### VerifyDERSignature

Class function. Cryptographic proof that *aSignature* covers *aSignedBytes* under the public key of *aSigner*, with the digest and scheme named by *aSigAlgOID*. RSA PKCS#1 v1.5 and ECDSA are covered, with SHA-1, SHA-256, SHA-384 or SHA-512; a DER ECDSA-Sig-Value is converted to raw r\|\|s before the check. This is the primitive the library itself uses wherever a signature over DER has to be proved, meaning the certificate chain, an OCSP response, an RFC 3161 timestamp token and a revocation list, so a caller doing any of that by hand gets exactly the same check. The chain, OCSP and revocation list paths call the overload below, which adds RSASSA-PSS. It never raises: it returns False on any parse, import or algorithm failure, and on the non-Windows platforms, where the underlying BCrypt API is not available. No instance is needed and no property affects the result.

```pascal
class function VerifyDERSignature(const aSignedBytes, aSignature: TBytes; const aSigAlgOID: string; aSigner: TsgcX509Certificate): Boolean;
class function VerifyDERSignature(const aSignedBytes, aSignature: TBytes; const aSigAlgOID: string; const aSigAlgParams: TBytes; aSigner: TsgcX509Certificate): Boolean;
```

```cpp
static bool __fastcall VerifyDERSignature(const System::DynamicArray<System::Byte> aSignedBytes, const System::DynamicArray<System::Byte> aSignature, const UnicodeString aSigAlgOID, TsgcX509Certificate * aSigner);
static bool __fastcall VerifyDERSignature(const System::DynamicArray<System::Byte> aSignedBytes, const System::DynamicArray<System::Byte> aSignature, const UnicodeString aSigAlgOID, const System::DynamicArray<System::Byte> aSigAlgParams, TsgcX509Certificate * aSigner);
```

**Returns:** Boolean

### AddTrustedCertificate

Adds a DER-encoded trust anchor from code, for a certificate that is already in memory rather than on disk. It joins whatever `TrustedCertificates` and `TrustedCertificateStore` contribute, and it survives until `ClearTrustedCertificates` is called.

```pascal
procedure AddTrustedCertificate(const aCertDER: TBytes);
```

```cpp
void __fastcall AddTrustedCertificate(const System::DynamicArray<System::Byte> aCertDER);
```

### ClearTrustedCertificates

Empties the whole anchor set: the `TrustedCertificates` list, the `TrustedCertificateStore` name and every certificate added through `AddTrustedCertificate`.

```pascal
procedure ClearTrustedCertificates;
```

```cpp
void __fastcall ClearTrustedCertificates();
```

### GetTrustedCertificateCount

Number of anchors resolved by the most recent verification call. The anchor set is rebuilt once per call, so this reads zero until the first `Verify`, and zero afterwards means the signing certificate was not chained to anything.

```pascal
function GetTrustedCertificateCount: Integer;
```

```cpp
int __fastcall GetTrustedCertificateCount();
```

**Returns:** Integer

