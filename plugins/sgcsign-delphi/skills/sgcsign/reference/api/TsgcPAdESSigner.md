# TsgcPAdESSigner

unit: sgcSign_PAdES

Add `sgcSign_PAdES` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_PAdES

Signs PDF documents with PAdES embedded signatures. The signature is stored inside the PDF file itself, making the signed document self-contained and verifiable by standard PDF readers. To verify a signed PDF from code, see TsgcSignatureVerifier.VerifyPDF.

### Hash Algorithm

The digest comes from `Profile.HashAlgorithm`, which takes `haSHA1`, `haSHA256`, `haSHA384` or `haSHA512` and defaults to `haSHA256`. It is applied at every digest site of the signature: the ByteRange digest of the document, the SignerInfo `digestAlgorithm`, the SignedData `digestAlgorithms` set, the certificate hash inside `SigningCertificateV2`, the RFC 3161 timestamp request for PAdES-T, and the archive timestamp of the PAdES-LTA long-term profile. Loading a profile with `Profile.Profile` sets this along with the rest of that profile's configuration, so a country profile that mandates a particular digest gets it.

An ECDSA signature is labelled with the `signatureAlgorithm` OID matching the digest actually used, `ecdsa-with-SHA1` (1.2.840.10045.4.1), `ecdsa-with-SHA256`, `ecdsa-with-SHA384` or `ecdsa-with-SHA512`, rather than always the SHA-256 one. The `parameters` field of that identifier is left out, which is what RFC 3279 requires for the SHA-1 identifier and RFC 5758 3.2 for the other three. The digest identifiers keep their NULL, which is a different rule, RFC 5754.

**Upgrade note.** Earlier versions encoded an explicit NULL in the ECDSA `signatureAlgorithm`, which a strict verifier is entitled to reject. **A PDF already signed with an EC key does not have to be signed again to stay verifiable**, because that field sits outside the signed attributes and never entered the digest, so the signature is still correct and both shapes are read. It does have to be signed again to be conformant for a verifier that enforces the absent field. RSA output is unchanged, byte for byte, and EC output is two bytes shorter per SignerInfo.

**Upgrade note.** Earlier versions labelled an ECDSA signature made with a SHA-1 profile `ecdsa-with-SHA256`, so no verifier accepted it. A PDF signed that way has to be signed again with this version.

The signer pushes its digest into the key provider immediately before signing and restores the previous value afterwards. That matters when one provider component is shared between several signers on the same form, since some profiles sign with SHA-1: the PAdES signer neither inherits a setting another signer left behind nor leaves its own behind for whoever signs next. A provider that exposes no hash setting, the cloud key providers among them, always hashes with SHA-256, so a profile asking for anything else raises rather than write a PDF whose declared digest does not match the signature.

### Example: Sign a PDF File

```pascal
var
  vSigner: TsgcPAdESSigner;
  vWinCert: TsgcWindowsCertStoreProvider;
begin
  vWinCert := TsgcWindowsCertStoreProvider.Create(nil);
  try
    vWinCert.SelectCertificateBySubject('My Company');

    vSigner := TsgcPAdESSigner.Create(nil);
    try
      vSigner.KeyProvider := vWinCert;
      vSigner.Reason := 'Invoice approval';
      vSigner.Location := 'Madrid, Spain';
      vSigner.SignerName := 'Finance Department';
      vSigner.SignPDFFile('invoice.pdf', 'invoice_signed.pdf');
    finally
      vSigner.Free;
    end;
  finally
    vWinCert.Free;
  end;
end;
```

```cpp
TsgcWindowsCertStoreProvider *vWinCert = new TsgcWindowsCertStoreProvider(NULL);
try {
    vWinCert->SelectCertificateBySubject("My Company");

    TsgcPAdESSigner *vSigner = new TsgcPAdESSigner(NULL);
    try {
        vSigner->KeyProvider = vWinCert;
        vSigner->Reason = "Invoice approval";
        vSigner->Location = "Madrid, Spain";
        vSigner->SignerName = "Finance Department";
        vSigner->SignPDFFile("invoice.pdf", "invoice_signed.pdf");
    }
    __finally {
        delete vSigner;
    }
}
__finally {
    delete vWinCert;
}
```

### Example: Visible Signature

```pascal
var
  vSigner: TsgcPAdESSigner;
begin
  vSigner := TsgcPAdESSigner.Create(nil);
  try
    vSigner.KeyProvider := vWinCert;
    vSigner.VisibleSignature.Enabled := True;
    vSigner.VisibleSignature.Page := 1;
    vSigner.VisibleSignature.Left := 72;
    vSigner.VisibleSignature.Bottom := 72;
    vSigner.VisibleSignature.Right := 288;
    vSigner.VisibleSignature.Top := 144;
    vSigner.VisibleSignature.SignerName := 'Alice Doe';
    vSigner.VisibleSignature.Reason := 'Contract approval';
    vSigner.VisibleSignature.Location := 'Berlin, DE';
    vSigner.VisibleSignature.ShowSigningTime := True;
    vSigner.VisibleSignature.FontSize := 9;
    vSigner.SignPDFFile('contract.pdf', 'contract_signed.pdf');
  finally
    vSigner.Free;
  end;
end;
```

```cpp
TsgcPAdESSigner *vSigner = new TsgcPAdESSigner(NULL);
try {
    vSigner->KeyProvider = vWinCert;
    vSigner->VisibleSignature->Enabled = true;
    vSigner->VisibleSignature->Page = 1;
    vSigner->VisibleSignature->Left = 72;
    vSigner->VisibleSignature->Bottom = 72;
    vSigner->VisibleSignature->Right = 288;
    vSigner->VisibleSignature->Top = 144;
    vSigner->VisibleSignature->SignerName = "Alice Doe";
    vSigner->VisibleSignature->Reason = "Contract approval";
    vSigner->VisibleSignature->Location = "Berlin, DE";
    vSigner->VisibleSignature->ShowSigningTime = true;
    vSigner->VisibleSignature->FontSize = 9;
    vSigner->SignPDFFile("contract.pdf", "contract_signed.pdf");
}
__finally {
    delete vSigner;
}
```

### Example: Custom Stamp with Logo and QR Code

A stamp in the style Brazilian documents use: on the last page, anchored to the bottom-right corner, with Portuguese labels, a day-first date with its UTC offset, a transparent background, a logo on the left and a QR code pointing to the ITI validation service on the right. With an anchor, `Left`, `Bottom`, `Right` and `Top` only give the size of the stamp, 260 x 80 points here.

```pascal
var
  vSigner: TsgcPAdESSigner;
begin
  vSigner := TsgcPAdESSigner.Create(nil);
  try
    vSigner.KeyProvider := vWinCert;
    vSigner.VisibleSignature.Enabled := True;
    vSigner.VisibleSignature.Page := -1;
    vSigner.VisibleSignature.Anchor := psaBottomRight;
    vSigner.VisibleSignature.Left := 0;
    vSigner.VisibleSignature.Bottom := 0;
    vSigner.VisibleSignature.Right := 260;
    vSigner.VisibleSignature.Top := 80;
    vSigner.VisibleSignature.SignerName := 'Joao da Silva';
    vSigner.VisibleSignature.Reason := 'Aprovacao do contrato';
    vSigner.VisibleSignature.Location := 'Sao Paulo, SP';
    vSigner.VisibleSignature.Text.Add('Assinado digitalmente por {SIGNER}');
    vSigner.VisibleSignature.Text.Add('Motivo: {REASON}');
    vSigner.VisibleSignature.Text.Add('Local: {LOCATION}');
    vSigner.VisibleSignature.Text.Add('Data: {DATE}');
    vSigner.VisibleSignature.DateFormat := 'dd/mm/yyyy hh:nn:ss';
    vSigner.VisibleSignature.TimeZone := pdzOffset;
    vSigner.VisibleSignature.Transparent := True;
    vSigner.VisibleSignature.FontSize := 7;
    vSigner.VisibleSignature.ImageFile := 'logo.png';
    vSigner.VisibleSignature.ImagePosition := pipLeft;
    vSigner.VisibleSignature.QRCode := 'https://validar.iti.gov.br/';
    vSigner.VisibleSignature.QRCodePosition := pqpRight;
    vSigner.SignPDFFile('contrato.pdf', 'contrato_assinado.pdf');
  finally
    vSigner.Free;
  end;
end;
```

```cpp
TsgcPAdESSigner *vSigner = new TsgcPAdESSigner(NULL);
try {
    vSigner->KeyProvider = vWinCert;
    vSigner->VisibleSignature->Enabled = true;
    vSigner->VisibleSignature->Page = -1;
    vSigner->VisibleSignature->Anchor = psaBottomRight;
    vSigner->VisibleSignature->Left = 0;
    vSigner->VisibleSignature->Bottom = 0;
    vSigner->VisibleSignature->Right = 260;
    vSigner->VisibleSignature->Top = 80;
    vSigner->VisibleSignature->SignerName = "Joao da Silva";
    vSigner->VisibleSignature->Reason = "Aprovacao do contrato";
    vSigner->VisibleSignature->Location = "Sao Paulo, SP";
    vSigner->VisibleSignature->Text->Add("Assinado digitalmente por {SIGNER}");
    vSigner->VisibleSignature->Text->Add("Motivo: {REASON}");
    vSigner->VisibleSignature->Text->Add("Local: {LOCATION}");
    vSigner->VisibleSignature->Text->Add("Data: {DATE}");
    vSigner->VisibleSignature->DateFormat = "dd/mm/yyyy hh:nn:ss";
    vSigner->VisibleSignature->TimeZone = pdzOffset;
    vSigner->VisibleSignature->Transparent = true;
    vSigner->VisibleSignature->FontSize = 7;
    vSigner->VisibleSignature->ImageFile = "logo.png";
    vSigner->VisibleSignature->ImagePosition = pipLeft;
    vSigner->VisibleSignature->QRCode = "https://validar.iti.gov.br/";
    vSigner->VisibleSignature->QRCodePosition = pqpRight;
    vSigner->SignPDFFile("contrato.pdf", "contrato_assinado.pdf");
}
__finally {
    delete vSigner;
}
```

The stamp reads, for instance, `Data: 30/09/2026 14:25:03 -03:00` on its last line. The date is the signing time written into `/M`, so the stamp and the Signatures panel of the reader agree. The logo can also come from memory with `LoadImageFromStream` or `LoadImageFromBytes`, which take precedence over `ImageFile`.

### Example: Initials on Every Page

With `Pages` set to `all`, one signature gets a small widget on every page of the document, here a stamp of 110 x 30 points in the bottom-right corner of each page.

```pascal
vSigner.VisibleSignature.Enabled := True;
vSigner.VisibleSignature.Pages := 'all';
vSigner.VisibleSignature.Anchor := psaBottomRight;
vSigner.VisibleSignature.Left := 0;
vSigner.VisibleSignature.Bottom := 0;
vSigner.VisibleSignature.Right := 110;
vSigner.VisibleSignature.Top := 30;
vSigner.VisibleSignature.MarginY := 18;
vSigner.VisibleSignature.ShowSigningTime := False;
vSigner.VisibleSignature.FontSize := 7;
vSigner.VisibleSignature.Text.Add('Rubrica: {SIGNER}');
vSigner.SignPDFFile('contrato.pdf', 'contrato_rubricado.pdf');
```

```cpp
vSigner->VisibleSignature->Enabled = true;
vSigner->VisibleSignature->Pages = "all";
vSigner->VisibleSignature->Anchor = psaBottomRight;
vSigner->VisibleSignature->Left = 0;
vSigner->VisibleSignature->Bottom = 0;
vSigner->VisibleSignature->Right = 110;
vSigner->VisibleSignature->Top = 30;
vSigner->VisibleSignature->MarginY = 18;
vSigner->VisibleSignature->ShowSigningTime = false;
vSigner->VisibleSignature->FontSize = 7;
vSigner->VisibleSignature->Text->Add("Rubrica: {SIGNER}");
vSigner->SignPDFFile("contrato.pdf", "contrato_rubricado.pdf");
```

To stamp only some pages, list them instead, for example `1,-1` for the first and the last page.

### Example: Sign an Existing Signature Field

When the PDF was prepared with an empty signature field, name it in `SignatureFieldName` and the signature goes into that field, on its page and in its rectangle; the placement properties are not used. If the field `Assinatura` is already signed, the signature is added as a new field named `Assinatura_2`.

```pascal
vSigner.SignatureFieldName := 'Assinatura';
vSigner.VisibleSignature.Enabled := True;
vSigner.VisibleSignature.Reason := 'De acordo';
vSigner.VisibleSignature.Location := 'Brasilia, DF';
vSigner.SignPDFFile('formulario.pdf', 'formulario_assinado.pdf');
```

```cpp
vSigner->SignatureFieldName = "Assinatura";
vSigner->VisibleSignature->Enabled = true;
vSigner->VisibleSignature->Reason = "De acordo";
vSigner->VisibleSignature->Location = "Brasilia, DF";
vSigner->SignPDFFile("formulario.pdf", "formulario_assinado.pdf");
```

### Long-Term Validation (PAdES-LT) and Archive Timestamps (PAdES-LTA)

Assigning `TSAClient` alone produces a PAdES-T signature: an RFC 3161 timestamp over the signature value, with no revocation data. Assigning `OCSPClient` as well upgrades the result to PAdES-LT, provided the issuer certificate of the signing certificate is available, either set explicitly through `IssuerCertificate` or resolved automatically (see Automatic Issuer Resolution below). After signing, a second incremental update adds a `/DSS` (Document Security Store) that embeds the signing certificate's OCSP revocation status, so the signature stays verifiable without contacting the OCSP responder again. This is what lets Adobe Acrobat show the signature as LTV-enabled instead of reporting that it does not support long-term validation.

Setting `Profile.SignatureLevel` to `slBLTA`, either directly or through the `spPAdESDocumentArchive` profile, adds a third, document-level update: an archive timestamp (`/DocTimeStamp`, subfilter `ETSI.RFC3161`) covering the whole document including its revocation data, so the file stays checkable even after the original timestamp's own validity window has passed. This is PAdES-LTA. It requires `TSAClient` to be assigned and requires the LT layer above to already be configured through `OCSPClient` and an issuer certificate, whether that certificate was set explicitly or resolved automatically; signing raises an exception rather than silently producing less than requested when either is missing. In Adobe Acrobat, the archive timestamp shows as a distinct second entry in the Signatures panel, labeled "document time stamp signature".

### Validation Data in the DSS

A PDF reader reports a signature as LTV-enabled only when it can validate everything from the document itself, which means every certificate of the signing certificate's path *and* of every timestamp's path, plus revocation data for each of them except the trust anchor. Embedding only the signing certificate, its issuer and one OCSP response is not enough: Adobe Acrobat then reports that the signature contains an embedded timestamp that could not be verified, and that the signature does not support LTV.

The `/DSS` update therefore carries, on top of the signing certificate's OCSP response:

- The signing certificate's whole path, obtained from the key provider through `GetCertificateChain`.
- The timestamp's whole path, read out of the RFC 3161 token itself. This matters because a token normally embeds only the timestamping certificate, so without the certificate that issued it no reader can build the path at all.
- The CRL covering each of those certificates, downloaded from the distribution point the certificate publishes.

A path with a missing link is completed through the `caIssuers` address the certificate publishes in its Authority Information Access extension, and a downloaded certificate is accepted only once its signature over the certificate below it verifies. Collection is best-effort: an unreachable address means less material is embedded, it never fails the signing operation.

What cannot be discovered is a CA that publishes neither an AIA nor a distribution point, and whose revocation lives in the CRL issued by its own root. Several qualified CAs are in that position. Supply that CRL through `CRLFiles`; unlike the collected ones, a file listed there and not readable is reported as an error rather than skipped.

### Automatic Issuer Resolution

Both the `/DSS` update and the OCSP request need the certificate of the CA that issued the signing certificate. Setting `IssuerCertificate` yourself is still supported and takes precedence: the value is used exactly as given, so existing code keeps producing the same output.

When `OCSPClient` is assigned and `IssuerCertificate` is left empty, the signer resolves the issuer on its own, in this order:

1. The certificate files listed in `AdditionalCertificates`, each read as PEM or DER.
2. The assigned `KeyProvider`, through its `GetIssuerCertificate` method. TsgcPFXKeyProvider answers from the certificates bundled inside the loaded .pfx file, TsgcWindowsCertStoreProvider from the `CA` and `ROOT` system stores, and TsgcPKCS11Provider from the certificate objects the token itself carries, for USB tokens that ship their chain alongside the signing certificate. A provider that cannot resolve an issuer, a cloud KMS provider for instance, simply reports nothing found.

A candidate is accepted only when its signature over the signing certificate verifies, so a CA that has rolled its signing key is not confused with an older certificate carrying the same subject name. There is deliberately no looser fallback: an OCSP CertID hashes the issuer public key (RFC 6960 4.1.1), so an issuer picked by name alone would build a request the responder answers "unknown" to. When nothing resolves, the PAdES-LT / PAdES-LTA error described above fires with its usual message instead.

The resolved certificate is used for that signing operation only. It is never written back to `IssuerCertificate`, which keeps whatever value the caller gave it.

### Example: PAdES-LT (Timestamp + Revocation Data)

```pascal
var
  vSigner: TsgcPAdESSigner;
  vWinCert: TsgcWindowsCertStoreProvider;
  vTSA: TsgcTSAClient;
  vOCSP: TsgcOCSPClient;
begin
  vWinCert := TsgcWindowsCertStoreProvider.Create(nil);
  vTSA := TsgcTSAClient.Create(nil);
  vOCSP := TsgcOCSPClient.Create(nil);
  try
    vWinCert.SelectCertificateBySubject('My Company');

    vTSA.URL := 'http://timestamp.digicert.com';
    vTSA.HashAlgorithm := haSHA256;

    vSigner := TsgcPAdESSigner.Create(nil);
    try
      vSigner.KeyProvider := vWinCert;
      vSigner.Profile.Profile := spPAdESLTV;
      vSigner.TSAClient := vTSA;
      vSigner.OCSPClient := vOCSP;
      // Option A: pin the issuer certificate explicitly
      vSigner.IssuerCertificate := TFile.ReadAllBytes('issuer.cer');
      // Option B: leave IssuerCertificate unset and let the signer find it,
      // in AdditionalCertificates or through the key provider
      // vSigner.AdditionalCertificates.Add('ca-bundle.pem');
      vSigner.SignPDFFile('invoice.pdf', 'invoice_signed.pdf');
    finally
      vSigner.Free;
    end;
  finally
    vOCSP.Free;
    vTSA.Free;
    vWinCert.Free;
  end;
end;
```

```cpp
TsgcWindowsCertStoreProvider *vWinCert = new TsgcWindowsCertStoreProvider(NULL);
TsgcTSAClient *vTSA = new TsgcTSAClient(NULL);
TsgcOCSPClient *vOCSP = new TsgcOCSPClient(NULL);
try {
    vWinCert->SelectCertificateBySubject("My Company");

    vTSA->URL = "http://timestamp.digicert.com";
    vTSA->HashAlgorithm = haSHA256;

    TsgcPAdESSigner *vSigner = new TsgcPAdESSigner(NULL);
    try {
        vSigner->KeyProvider = vWinCert;
        vSigner->Profile->Profile = spPAdESLTV;
        vSigner->TSAClient = vTSA;
        vSigner->OCSPClient = vOCSP;
        // Option A: pin the issuer certificate explicitly
        vSigner->IssuerCertificate = TFile::ReadAllBytes("issuer.cer");
        // Option B: leave IssuerCertificate unset and let the signer find it,
        // in AdditionalCertificates or through the key provider
        // vSigner->AdditionalCertificates->Add("ca-bundle.pem");
        vSigner->SignPDFFile("invoice.pdf", "invoice_signed.pdf");
    }
    __finally {
        delete vSigner;
    }
}
__finally {
    delete vOCSP;
    delete vTSA;
    delete vWinCert;
}
```

### Example: PAdES-LTA (Archive Timestamp)

```pascal
var
  vSigner: TsgcPAdESSigner;
  vWinCert: TsgcWindowsCertStoreProvider;
  vTSA: TsgcTSAClient;
  vOCSP: TsgcOCSPClient;
begin
  vWinCert := TsgcWindowsCertStoreProvider.Create(nil);
  vTSA := TsgcTSAClient.Create(nil);
  vOCSP := TsgcOCSPClient.Create(nil);
  try
    vWinCert.SelectCertificateBySubject('My Company');

    vTSA.URL := 'http://timestamp.digicert.com';
    vTSA.HashAlgorithm := haSHA256;

    vSigner := TsgcPAdESSigner.Create(nil);
    try
      vSigner.KeyProvider := vWinCert;
      // spPAdESDocumentArchive sets Profile.SignatureLevel := slBLTA
      vSigner.Profile.Profile := spPAdESDocumentArchive;
      vSigner.TSAClient := vTSA;
      vSigner.OCSPClient := vOCSP;
      // IssuerCertificate is deliberately left unset here: the signer resolves
      // it from AdditionalCertificates, or from the key provider, on its own.
      // Assign vSigner.IssuerCertificate to pin one explicitly instead.
      vSigner.AdditionalCertificates.Add('ca-bundle.pem');
      // Signing now appends THREE updates: the signature, the /DSS revocation
      // data, and the /DocTimeStamp archive timestamp
      vSigner.SignPDFFile('invoice.pdf', 'invoice_signed_lta.pdf');
    finally
      vSigner.Free;
    end;
  finally
    vOCSP.Free;
    vTSA.Free;
    vWinCert.Free;
  end;
end;
```

```cpp
TsgcWindowsCertStoreProvider *vWinCert = new TsgcWindowsCertStoreProvider(NULL);
TsgcTSAClient *vTSA = new TsgcTSAClient(NULL);
TsgcOCSPClient *vOCSP = new TsgcOCSPClient(NULL);
try {
    vWinCert->SelectCertificateBySubject("My Company");

    vTSA->URL = "http://timestamp.digicert.com";
    vTSA->HashAlgorithm = haSHA256;

    TsgcPAdESSigner *vSigner = new TsgcPAdESSigner(NULL);
    try {
        vSigner->KeyProvider = vWinCert;
        // spPAdESDocumentArchive sets Profile->SignatureLevel = slBLTA
        vSigner->Profile->Profile = spPAdESDocumentArchive;
        vSigner->TSAClient = vTSA;
        vSigner->OCSPClient = vOCSP;
        // IssuerCertificate is deliberately left unset here: the signer resolves
        // it from AdditionalCertificates, or from the key provider, on its own.
        // Assign vSigner->IssuerCertificate to pin one explicitly instead.
        vSigner->AdditionalCertificates->Add("ca-bundle.pem");
        // Signing now appends THREE updates: the signature, the /DSS revocation
        // data, and the /DocTimeStamp archive timestamp
        vSigner->SignPDFFile("invoice.pdf", "invoice_signed_lta.pdf");
    }
    __finally {
        delete vSigner;
    }
}
__finally {
    delete vOCSP;
    delete vTSA;
    delete vWinCert;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Key provider for signing operations. |
| `Profile: TsgcSignProfileConfig` | [TsgcSignProfileConfig](../types/TsgcSignProfileConfig.md) | `__property TsgcSignProfileConfig * Profile;` | Profile configuration for country-specific requirements. Assigning `Profile.Profile` applies that profile's full configuration immediately, including signature level, whether a timestamp/OCSP is included, and hash algorithm, overwriting any of those settings made beforehand. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | Optional timestamp authority client. When assigned, an RFC 3161 timestamp from this TSA is embedded in the signature (PAdES-T). |
| `OCSPClient: IsgcOCSPClient` | [IsgcOCSPClient](../types/IsgcOCSPClient.md) | `__property _di_IsgcOCSPClient OCSPClient;` | Optional OCSP client used together with `IssuerCertificate` to embed revocation data for the signing certificate. When both are assigned, signing appends a second incremental update adding a `/DSS` (Document Security Store) with the certificate's OCSP response, producing a PAdES-LT (long-term validation) signature that PDF readers can validate without going back online. |
| `IssuerCertificate: TBytes` | `TBytes` | `__property System::DynamicArray<System::Byte> IssuerCertificate;` | DER-encoded bytes of the certificate that issued the signing certificate. Required together with `OCSPClient` to produce the `/DSS` update described above. Leaving it empty no longer means "not available": the signer then resolves it automatically, see Automatic Issuer Resolution. Setting it explicitly still wins, and the value is used exactly as given. |
| `AdditionalCertificates: TStrings` | `TStrings` | `__property TStrings * AdditionalCertificates;` | File paths, PEM or DER, of the CA / chain certificates the signer may search when it has to find the issuer certificate on its own. Only consulted when `OCSPClient` is assigned and `IssuerCertificate` was left empty. See Automatic Issuer Resolution. |
| `CRLFiles: TStrings` | `TStrings` | `__property TStrings * CRLFiles;` | File paths, PEM or DER, of CRLs embedded in the `/DSS` alongside the ones collected automatically. For the CA that publishes no distribution point of its own, see Validation Data in the DSS. |
| `Reason: string` | `string` | `__property UnicodeString Reason;` | The reason for signing (e.g. "Invoice approval"). |
| `Location: string` | `string` | `__property UnicodeString Location;` | The location where the document was signed (e.g. "Madrid, Spain"). |
| `ContactInfo: string` | `string` | `__property UnicodeString ContactInfo;` | Contact information for the signer. |
| `SignerName: string` | `string` | `__property UnicodeString SignerName;` | Display name of the signer shown in PDF readers. |
| `SignatureFieldName: string` | `string` | `__property UnicodeString SignatureFieldName;` | Name of the PDF signature field; an empty value means `Signature1`. When the document already holds an unsigned signature field with this name, the signer signs into that field: it uses the field's own page and rectangle, and the placement properties of `VisibleSignature` (`Page`, `Pages`, `Anchor`, `Left`, `Bottom`, `Right`, `Top`) are ignored. An appearance is built for it whenever its rectangle is not empty, even when `VisibleSignature.Enabled` is False. When the field with this name is already signed, a new field is created under the next free name instead, so `Signature1` becomes `Signature2` and a name without a trailing number gets `_2` appended (`Approval` becomes `Approval_2`). Otherwise a new field with this name is created. |
| `VisibleSignature: TsgcPAdESVisibleSignature` | [TsgcPAdESVisibleSignature](../types/TsgcPAdESVisibleSignature.md) | `__property TsgcPAdESVisibleSignature * VisibleSignature;` | Visible signature configuration. When `VisibleSignature.Enabled` is True, the PDF signature dictionary fields (`/Reason`, `/Location`, `/Name`, `/M`, `/ContactInfo`) are populated and the widget annotation's `/Rect` is set to match the configured rectangle. A Form XObject appearance stream is built for that rectangle and referenced from the widget's `/AP` entry: it fills the rectangle with `BackgroundColor`, strokes a one point border in `TextColor`, and draws the signer information as Helvetica text at `FontSize`. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
procedure SignPDF(aInput: TStream; aOutput: TStream);
procedure SignPDFFile(const aInputFile, aOutputFile: string);
function SignPDFBytes(const aInputPDF: TBytes): TBytes;
```

C++Builder

```cpp
void __fastcall SignPDF(TStream * aInput, TStream * aOutput);
void __fastcall SignPDFFile(const UnicodeString aInputFile, const UnicodeString aOutputFile);
System::DynamicArray<System::Byte> __fastcall SignPDFBytes(const System::DynamicArray<System::Byte> aInputPDF);
```

| Methods | Description |
| --- | --- |
| `SignPDF` | Signs a PDF document from an input stream and writes the signed result to an output stream. |
| `SignPDFFile` | Signs a PDF file and saves the signed result to a new file. |
| `SignPDFBytes` | Signs PDF data provided as a byte array and returns the signed result as a byte array. |

## Method details

### SignPDF

Signs a PDF document from an input stream and writes the signed result to an output stream.

```pascal
procedure SignPDF(aInput: TStream; aOutput: TStream);
```

```cpp
void __fastcall SignPDF(TStream * aInput, TStream * aOutput);
```

### SignPDFFile

Signs a PDF file and saves the signed result to a new file.

```pascal
procedure SignPDFFile(const aInputFile, aOutputFile: string);
```

```cpp
void __fastcall SignPDFFile(const UnicodeString aInputFile, const UnicodeString aOutputFile);
```

### SignPDFBytes

Signs PDF data provided as a byte array and returns the signed result as a byte array.

```pascal
function SignPDFBytes(const aInputPDF: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignPDFBytes(const System::DynamicArray<System::Byte> aInputPDF);
```

