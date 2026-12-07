# TsgcXMLDSigSigner

unit: sgcSign_XMLDSig

Add `sgcSign_XMLDSig` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_XMLDSig

Signs XML documents with plain XML-DSig, the W3C XML Signature Recommendation. The signature it produces contains `ds:SignedInfo`, `ds:SignatureValue` and `ds:KeyInfo`, and nothing else. No ETSI qualifying properties are emitted, which is what separates it from TsgcXAdESSigner.

This is **one generic component driven entirely by configuration**. It is not a SAML component and it is not a SOAP component. SAML 2.0 and SOAP WS-Security are simply two configurations of it: same class, same properties, different values. Anything else that specifies bare XMLDSig is a third configuration, and you write it the same way, by describing what to reference, what to put in `ds:KeyInfo`, and where the `ds:Signature` element goes.

### XML-DSig or XAdES?

Both formats produce a `ds:Signature` element, so the choice is made by the standard you have to satisfy.

- **TsgcXAdESSigner**: adds the ETSI qualifying properties (signing certificate reference, signing time, signature policy, timestamps, revocation values). Use it for e-invoicing and fiscal reporting (VeriFactu, TicketBAI, FatturaPA, KSeF, Factur-X) and for anything that must remain provable years later through long-term validation.
- **TsgcXMLDSigSigner**: emits the bare W3C signature. Use it for SAML 2.0 assertions, SOAP WS-Security headers, and any other protocol whose schema specifies plain XMLDSig. Those standards validate the signature against their own schema, and an unexpected `xades:QualifyingProperties` block is rejected.

Both signers share the same key providers, the same canonicalization engine and the same verifier, so moving between them is a configuration change rather than a rewrite.

### Options

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| HashAlgorithm | TsgcHashAlgorithm | haSHA256 | Digest algorithm of every `ds:Reference` and the hash half of `ds:SignatureMethod`. The key algorithm half comes from the key provider: with an RSA key the declared method follows this property, with an ECDSA key it is the method the provider reports. The value is also pushed into the PFX, PEM and Windows Certificate Store providers so they hash with the algorithm the signature declares. A provider that exposes no hash setting, which is every cloud and PKCS#11 provider, always hashes with SHA-256, so any other value raises an error naming the provider rather than declaring a digest the signature was not made with. Some SAML deployments still require `haSHA1`, which is what produces `rsa-sha1` with an RSA key and `ecdsa-sha1` with an EC key, and which therefore needs a local provider. |
| C14NMethod | TsgcC14NMethod | cmExcC14N | Canonicalization applied to `ds:SignedInfo` and to every reference whose `TransformC14N` is True. `cmExcC14N` (exclusive) is what SAML and WS-Security expect, because the signed subtree travels between documents. Use `cmC14N10` only when the counterparty asks for inclusive canonicalization. |
| References | TsgcXMLDSigReferences | empty | Collection of references. Each item becomes one `ds:Reference`. At least one item is required, `SignXML` raises an exception when the collection is empty. |
| KeyInfo | TsgcXMLDSigKeyInfoOptions | — | Content emitted inside `ds:KeyInfo`. |
| Placement | TsgcXMLDSigPlacement | — | Where the `ds:Signature` element is inserted in the document. |
| SignatureId | string | '' (empty) | Value of the `Id` attribute of `ds:Signature`. Empty emits no attribute at all, which is what strict SAML profiles want. |
| SignatureValueId | string | '' (empty) | Value of the `Id` attribute of `ds:SignatureValue`. Empty emits no attribute. WS-Security signature confirmation needs it, most other profiles do not. |
| ReplaceExistingSignature | Boolean | False | When True, signing a document that the same certificate already signed replaces that earlier signature instead of adding a second one, so the result holds one valid signature. Only signatures made with the signing certificate and placed under the same parent element as the new signature are removed. Signatures of other signers, and signatures that carry no certificate in `ds:KeyInfo`, are always kept. Also reachable as `TsgcDocumentSigner.XMLDSig.ReplaceExistingSignature`. |

### Options.References

Every item of the collection produces one `ds:Reference`. The reference target is resolved in this order: an explicit **URI** wins, otherwise **ElementName** is looked up and its ID attribute becomes the URI, and when both are empty the reference covers the whole document and `URI=""` is emitted.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| URI | string | '' (empty) | Explicit reference URI. Only same-document fragments are supported, so the value must start with `#`. Any other URI raises an exception. Leave it empty to use `ElementName`, or to sign the whole document. |
| ElementName | string | '' (empty) | Element to sign, qualified (`saml2:Assertion`) or unqualified (`Assertion`, which matches the element under any prefix). The value of its ID attribute becomes `URI="#value"`. |
| IdAttribute | string | 'ID,Id,wsu:Id' | Comma-separated list of candidate ID attribute names, tried in order. The default covers the three names in common use. Set a single explicit name when the target standard pins one. |
| GenerateIdIfMissing | Boolean | False | When the element carries no ID attribute, add one before digesting, using the *first* name of the candidate list and a generated value. When False, a missing ID attribute raises an exception instead. The attribute is written into the document that is signed and returned. |
| Enveloped | Boolean | True | Emit the enveloped-signature transform and exclude the `ds:Signature` element from the digested content. Keep it True when the signature ends up inside the referenced element (SAML), set it False when the signature lives elsewhere in the document (WS-Security, where the signature is in the header and the reference covers the body). |
| TransformC14N | Boolean | True | Emit the canonicalization transform declaring `C14NMethod`. Leave it True unless the counterparty explicitly expects a reference with no c14n transform. |
| InclusiveNamespacesPrefixList | string | '' (empty) | Space-separated namespace prefixes that exclusive canonicalization must keep declared, emitted as the `ec:InclusiveNamespaces PrefixList` parameter of the c14n transform. Empty omits the child element and makes the transform self-closing. See InclusiveNamespacesPrefixList below, this is the property that decides whether the counterparty accepts the signature. |

### Options.KeyInfo

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| Enabled | Boolean | True | When False, no `ds:KeyInfo` element is emitted. Only useful when the verifier already knows the key out of band. |
| Items | TsgcXMLKeyInfoItems | [kiX509Certificate] | Set of contents emitted inside `ds:KeyInfo`. An empty set emits nothing. |
| Id | string | '' (empty) | Value of the `Id` attribute of `ds:KeyInfo`. Empty emits no attribute. |

The **Items** set accepts these values:

- **kiX509Certificate**: the base64 DER signing certificate inside `ds:X509Data/ds:X509Certificate`. This is the default and what almost every counterparty expects.
- **kiX509SubjectName**: the certificate subject DN inside `ds:X509SubjectName`.
- **kiX509IssuerSerial**: issuer DN plus decimal serial number inside `ds:X509IssuerSerial`.
- **kiKeyValue**: the raw public key as `ds:RSAKeyValue` (modulus and exponent), emitted as a sibling of `ds:X509Data`. RSA certificates only, an ECDSA certificate raises an exception.

### Options.Placement

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| ParentElement | string | '' (empty) | Element that will host the `ds:Signature`. Empty means the document root element. Qualified or unqualified names are both accepted. |
| Position | TsgcXMLSignaturePosition | spLastChild | Position of the signature inside the parent element. |
| RelativeElement | string | '' (empty) | Sibling anchor used by `spAfterElement` and `spBeforeElement`. It is searched inside the parent element only, and it is required by those two positions, otherwise signing raises an exception. |

The **Position** property accepts these values:

- **spLastChild**: append the signature as the last child of the parent element. The default and the usual choice for a plain document.
- **spFirstChild**: insert the signature as the first child. This is what a WS-Security header needs.
- **spAfterElement**: insert the signature right after the element named by `RelativeElement`.
- **spBeforeElement**: insert the signature right before the element named by `RelativeElement`.

### Signing a Whole Document

The simplest configuration: one reference with no URI and no element name, the enveloped transform on, and the signature appended to the document root. This produces `URI=""`, the reference covers the entire document, and the `ds:Signature` element itself is excluded from the digest by the enveloped-signature transform.

```pascal
var
  oPFX: TsgcPFXKeyProvider;
  oSigner: TsgcXMLDSigSigner;
  oRef: TsgcXMLDSigReferenceItem;
  vKeyProvider: IsgcKeyProvider;
begin
  oPFX := TsgcPFXKeyProvider.Create(nil);
  oSigner := TsgcXMLDSigSigner.Create(nil);
  try
    oPFX.FileName := 'certificate.pfx';
    oPFX.Password := 'secret';
    oPFX.LoadFromFile;

    // Kept in a variable so the interface reference is released BEFORE the
    // provider component is destroyed.
    vKeyProvider := oPFX as IsgcKeyProvider;
    oSigner.KeyProvider := vKeyProvider;

    oSigner.HashAlgorithm := haSHA256;
    oSigner.C14NMethod := cmExcC14N;

    oSigner.Options.References.Clear;
    oRef := oSigner.Options.References.Add;
    oRef.URI := '';          // whole document
    oRef.ElementName := '';  // no element lookup
    oRef.Enveloped := True;
    oRef.TransformC14N := True;

    oSigner.Options.KeyInfo.Enabled := True;
    oSigner.Options.KeyInfo.Items := [kiX509Certificate];

    oSigner.Options.Placement.ParentElement := ''; // document root
    oSigner.Options.Placement.Position := spLastChild;

    memoSigned.Text := oSigner.SignXML(memoXML.Text);
  finally
    oSigner.Free;
    vKeyProvider := nil;
    oPFX.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *oPFX = new TsgcPFXKeyProvider(NULL);
TsgcXMLDSigSigner *oSigner = new TsgcXMLDSigSigner(NULL);
try {
    oPFX->FileName = "certificate.pfx";
    oPFX->Password = "secret";
    oPFX->LoadFromFile();
    oSigner->KeyProvider = oPFX;

    oSigner->HashAlgorithm = haSHA256;
    oSigner->C14NMethod = cmExcC14N;

    oSigner->Options->References->Clear();
    TsgcXMLDSigReferenceItem *oRef = oSigner->Options->References->Add();
    oRef->URI = "";          // whole document
    oRef->ElementName = "";  // no element lookup
    oRef->Enveloped = true;
    oRef->TransformC14N = true;

    oSigner->Options->KeyInfo->Enabled = true;
    oSigner->Options->KeyInfo->Items = TsgcXMLKeyInfoItems() << kiX509Certificate;

    oSigner->Options->Placement->ParentElement = ""; // document root
    oSigner->Options->Placement->Position = spLastChild;

    memoSigned->Text = oSigner->SignXML(memoXML->Text);
}
__finally {
    delete oSigner;
    delete oPFX;
}
```

### Signing an Element by its ID Attribute

Most protocols do not sign the whole document, they sign one element and identify it by an ID attribute. Set **ElementName** to that element, and the signer looks up its ID attribute value and emits a same-document fragment reference:

```
<saml2:Assertion ID="_11111111-2222-3333-4444-555555555555" ...>

  becomes

<ds:Reference URI="#_11111111-2222-3333-4444-555555555555">
```

The catch is that the *name* of the ID attribute is decided by each standard, and the names are not interchangeable:

| Standard | Signed element | ID attribute |
| --- | --- | --- |
| SAML 2.0 | `saml2:Assertion` | `ID` |
| SOAP WS-Security | `soap:Body`, `wsu:Timestamp` | `wsu:Id` |
| XAdES | invoice root, `xades:SignedProperties` | `Id` |

The default `IdAttribute` value `'ID,Id,wsu:Id'` tries all three in order, which is enough for a document you did not author. Pin a single name when the standard requires it, because an element can legitimately carry more than one of them and the wrong pick produces a reference the counterparty cannot resolve.

When the element has no ID attribute at all, set **GenerateIdIfMissing** to True. The signer adds one using the first name of the candidate list, which is why `IdAttribute` should be set to `'wsu:Id'` and not left at the default when signing a SOAP body: the generated attribute has to be the one WS-Security expects. Remember that the attribute is added to the document that gets signed and returned, so the returned XML is the only valid copy from that point on.

### InclusiveNamespacesPrefixList

This property exists because of a rule in exclusive canonicalization that surprises almost everybody the first time. Exclusive c14n keeps a namespace declaration only when the prefix is *visibly utilized* in the subtree being canonicalized, and "visibly utilized" means the prefix appears in an element name or in an attribute name. A prefix that appears only inside an attribute *value* does not count.

The classic case is `xsi:type`, which SAML attribute values use constantly:

```
<saml2:AttributeValue xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                      xsi:type="xs:string">SampleOrg</saml2:AttributeValue>
```

The prefix `xs` is used only inside the value `"xs:string"`. Exclusive canonicalization therefore considers it unused, drops the `xmlns:xs` declaration from the canonical form, and the digest is computed over a document that no longer declares it. The counterparty canonicalizes the same subtree with its own toolkit, which may keep the declaration, and the two digests differ.

Listing the prefix keeps its declaration in the canonical form:

```
oRef.InclusiveNamespacesPrefixList := 'xs';
```

which emits the parameter inside the transform:

```
<ds:Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#">
  <ec:InclusiveNamespaces
      xmlns:ec="http://www.w3.org/2001/10/xml-exc-c14n#" PrefixList="xs"/>
</ds:Transform>
```

Getting this wrong is the usual cause of "the signature verifies on my side but the counterparty rejects it". Both sides are doing exactly what they were told, they were simply told different things about one namespace declaration. Use several prefixes separated by spaces when more than one is involved (`'xs xsi soap'`). The parameter is part of the signature, so a verifier reads it back out and reproduces the same canonical form without being configured.

### Signature Placement

Schemas rarely accept a signature wherever it lands. A SAML 2.0 assertion is a sequence, and its schema requires `ds:Signature` to sit between `saml2:Issuer` and `saml2:Subject`. Appending it as the last child produces a signature that is cryptographically perfect and schema-invalid, so identity providers reject it before they ever check the math. The configuration for that rule is:

```
oSigner.Options.Placement.ParentElement := 'saml2:Assertion';
oSigner.Options.Placement.Position := spAfterElement;
oSigner.Options.Placement.RelativeElement := 'saml2:Issuer';
```

WS-Security is the other common case. There the signature is not a child of what it signs at all: it goes inside the `wsse:Security` header, as its first child, while the reference points at the body. That is `ParentElement := 'wsse:Security'` with `Position := spFirstChild`, and it is the reason the WS-Security reference sets `Enveloped := False`.

### Example: SAML 2.0 Assertion

Signs the assertion by its `ID` attribute, keeps the `xs` prefix declared through exclusive canonicalization, and places the signature where the SAML schema demands. SHA-1 is used because many deployed identity providers still require it. No Id attribute is emitted on `ds:Signature` or `ds:SignatureValue`, since strict SAML profiles reject unexpected attributes.

```pascal
var
  oPFX: TsgcPFXKeyProvider;
  oSigner: TsgcXMLDSigSigner;
  oRef: TsgcXMLDSigReferenceItem;
  vKeyProvider: IsgcKeyProvider;
begin
  oPFX := TsgcPFXKeyProvider.Create(nil);
  oSigner := TsgcXMLDSigSigner.Create(nil);
  try
    oPFX.FileName := 'certificate.pfx';
    oPFX.Password := 'secret';
    oPFX.LoadFromFile;

    vKeyProvider := oPFX as IsgcKeyProvider;
    oSigner.KeyProvider := vKeyProvider;

    oSigner.HashAlgorithm := haSHA1;
    oSigner.C14NMethod := cmExcC14N;

    oSigner.Options.References.Clear;
    oRef := oSigner.Options.References.Add;
    oRef.ElementName := 'saml2:Assertion';
    oRef.IdAttribute := 'ID';
    oRef.GenerateIdIfMissing := False;
    oRef.Enveloped := True;
    oRef.TransformC14N := True;
    // xsi:type="xs:string" uses xs only inside an attribute value
    oRef.InclusiveNamespacesPrefixList := 'xs';

    oSigner.Options.KeyInfo.Enabled := True;
    oSigner.Options.KeyInfo.Items := [kiX509Certificate];

    // The SAML schema requires ds:Signature between saml2:Issuer
    // and saml2:Subject.
    oSigner.Options.Placement.ParentElement := 'saml2:Assertion';
    oSigner.Options.Placement.Position := spAfterElement;
    oSigner.Options.Placement.RelativeElement := 'saml2:Issuer';

    oSigner.Options.SignatureId := '';
    oSigner.Options.SignatureValueId := '';

    memoSigned.Text := oSigner.SignXML(memoAssertion.Text);
  finally
    oSigner.Free;
    vKeyProvider := nil;
    oPFX.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *oPFX = new TsgcPFXKeyProvider(NULL);
TsgcXMLDSigSigner *oSigner = new TsgcXMLDSigSigner(NULL);
try {
    oPFX->FileName = "certificate.pfx";
    oPFX->Password = "secret";
    oPFX->LoadFromFile();
    oSigner->KeyProvider = oPFX;

    oSigner->HashAlgorithm = haSHA1;
    oSigner->C14NMethod = cmExcC14N;

    oSigner->Options->References->Clear();
    TsgcXMLDSigReferenceItem *oRef = oSigner->Options->References->Add();
    oRef->ElementName = "saml2:Assertion";
    oRef->IdAttribute = "ID";
    oRef->GenerateIdIfMissing = false;
    oRef->Enveloped = true;
    oRef->TransformC14N = true;
    // xsi:type="xs:string" uses xs only inside an attribute value
    oRef->InclusiveNamespacesPrefixList = "xs";

    oSigner->Options->KeyInfo->Enabled = true;
    oSigner->Options->KeyInfo->Items = TsgcXMLKeyInfoItems() << kiX509Certificate;

    // The SAML schema requires ds:Signature between saml2:Issuer
    // and saml2:Subject.
    oSigner->Options->Placement->ParentElement = "saml2:Assertion";
    oSigner->Options->Placement->Position = spAfterElement;
    oSigner->Options->Placement->RelativeElement = "saml2:Issuer";

    oSigner->Options->SignatureId = "";
    oSigner->Options->SignatureValueId = "";

    memoSigned->Text = oSigner->SignXML(memoAssertion->Text);
}
__finally {
    delete oSigner;
    delete oPFX;
}
```

### Example: SOAP WS-Security

Same component, different values. The body is referenced by its `wsu:Id`, generated when the message does not carry one, and the signature is inserted as the first child of the `wsse:Security` header. The signature is not inside the referenced element this time, so the enveloped transform is switched off.

```pascal
var
  oPFX: TsgcPFXKeyProvider;
  oSigner: TsgcXMLDSigSigner;
  oRef: TsgcXMLDSigReferenceItem;
  vKeyProvider: IsgcKeyProvider;
begin
  oPFX := TsgcPFXKeyProvider.Create(nil);
  oSigner := TsgcXMLDSigSigner.Create(nil);
  try
    oPFX.FileName := 'certificate.pfx';
    oPFX.Password := 'secret';
    oPFX.LoadFromFile;

    vKeyProvider := oPFX as IsgcKeyProvider;
    oSigner.KeyProvider := vKeyProvider;

    oSigner.HashAlgorithm := haSHA256;
    oSigner.C14NMethod := cmExcC14N;

    oSigner.Options.References.Clear;
    oRef := oSigner.Options.References.Add;
    oRef.ElementName := 'soap:Body';
    oRef.IdAttribute := 'wsu:Id';
    oRef.GenerateIdIfMissing := True;
    // The signature is NOT inside soap:Body, so no enveloped transform.
    oRef.Enveloped := False;
    oRef.TransformC14N := True;
    oRef.InclusiveNamespacesPrefixList := '';

    oSigner.Options.KeyInfo.Enabled := True;
    oSigner.Options.KeyInfo.Items := [kiX509Certificate];

    oSigner.Options.Placement.ParentElement := 'wsse:Security';
    oSigner.Options.Placement.Position := spFirstChild;
    oSigner.Options.Placement.RelativeElement := '';

    oSigner.Options.SignatureId := 'SIG-1';
    oSigner.Options.SignatureValueId := '';

    memoSigned.Text := oSigner.SignXML(memoEnvelope.Text);
  finally
    oSigner.Free;
    vKeyProvider := nil;
    oPFX.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *oPFX = new TsgcPFXKeyProvider(NULL);
TsgcXMLDSigSigner *oSigner = new TsgcXMLDSigSigner(NULL);
try {
    oPFX->FileName = "certificate.pfx";
    oPFX->Password = "secret";
    oPFX->LoadFromFile();
    oSigner->KeyProvider = oPFX;

    oSigner->HashAlgorithm = haSHA256;
    oSigner->C14NMethod = cmExcC14N;

    oSigner->Options->References->Clear();
    TsgcXMLDSigReferenceItem *oRef = oSigner->Options->References->Add();
    oRef->ElementName = "soap:Body";
    oRef->IdAttribute = "wsu:Id";
    oRef->GenerateIdIfMissing = true;
    // The signature is NOT inside soap:Body, so no enveloped transform.
    oRef->Enveloped = false;
    oRef->TransformC14N = true;
    oRef->InclusiveNamespacesPrefixList = "";

    oSigner->Options->KeyInfo->Enabled = true;
    oSigner->Options->KeyInfo->Items = TsgcXMLKeyInfoItems() << kiX509Certificate;

    oSigner->Options->Placement->ParentElement = "wsse:Security";
    oSigner->Options->Placement->Position = spFirstChild;
    oSigner->Options->Placement->RelativeElement = "";

    oSigner->Options->SignatureId = "SIG-1";
    oSigner->Options->SignatureValueId = "";

    memoSigned->Text = oSigner->SignXML(memoEnvelope->Text);
}
__finally {
    delete oSigner;
    delete oPFX;
}
```

The `Demos/Delphi/XMLDSig` demo ships these two configurations plus the whole-document one behind a single combo box, with a sample document for each, so you can sign and verify all three without writing a line of code.

### Verification

Signatures produced here are verified by TsgcSignatureVerifier, and there is nothing to configure. The verifier resolves fragment references by ID attribute, applies the enveloped-signature transform when the signature declares it, and honours the `InclusiveNamespaces` prefix list found inside the transform. Every parameter that shaped the signature is carried inside the signature itself, so the verifier reads it back rather than being told.

### Canonicalization Compatibility

TsgcSignatureVerifier exposes a **StrictCanonicalization** property (Boolean, default False) that concerns older signatures only. Signatures produced by earlier sgcSign versions under inclusive-c14n profiles differ from the spec-correct form in two places, because the in-context canonical form renders inherited namespace declarations on the apex element: the `xades:SignedProperties` reference digest, and the `ds:SignedInfo` canonical form used to check the signature value. With the default False the verifier accepts both legacy forms and reports each one distinctly in the verification details, so the signature stays usable while telling you it should be re-signed. Setting the property to True rejects both.

The acceptance never extends to the reference covering the signed document, so a signature over tampered content still fails. It applies only to the signature's own XAdES property block and to the `SignedInfo` preimage, and each candidate preimage must still pass the RSA or ECDSA check against the certificate's real public key. See Canonicalization compatibility in the verifier topic for the exact detail lines.

### Using TsgcDocumentSigner

The same signer is reachable from the high-level TsgcDocumentSigner. Set `Format := sfXMLDSig` and configure its **XMLDSig** property, which is the same `TsgcXMLDSigOptions` object described above, hash algorithm and canonicalization included. Nothing comes from the `Profile` in this format, so every configuration shown in this topic can be written through `XMLDSig`, the SAML one with `XMLDSig.HashAlgorithm := haSHA1` among them. Both routes produce the same signature.

```pascal
var
  oSigner: TsgcDocumentSigner;
  oRef: TsgcXMLDSigReferenceItem;
begin
  oSigner := TsgcDocumentSigner.Create(nil);
  try
    oSigner.KeyProvider := vKeyProvider;
    oSigner.Format := sfXMLDSig;
    oSigner.XMLDSig.HashAlgorithm := haSHA256;
    oSigner.XMLDSig.C14NMethod := cmExcC14N;

    oRef := oSigner.XMLDSig.References.Add;
    oRef.ElementName := 'soap:Body';
    oRef.IdAttribute := 'wsu:Id';
    oRef.GenerateIdIfMissing := True;
    oRef.Enveloped := False;

    oSigner.XMLDSig.Placement.ParentElement := 'wsse:Security';
    oSigner.XMLDSig.Placement.Position := spFirstChild;

    memoSigned.Text := oSigner.SignXML(memoEnvelope.Text);
  finally
    oSigner.Free;
  end;
end;
```

```cpp
TsgcDocumentSigner *oSigner = new TsgcDocumentSigner(NULL);
try {
    oSigner->KeyProvider = vKeyProvider;
    oSigner->Format = sfXMLDSig;
    oSigner->XMLDSig->HashAlgorithm = haSHA256;
    oSigner->XMLDSig->C14NMethod = cmExcC14N;

    TsgcXMLDSigReferenceItem *oRef = oSigner->XMLDSig->References->Add();
    oRef->ElementName = "soap:Body";
    oRef->IdAttribute = "wsu:Id";
    oRef->GenerateIdIfMissing = true;
    oRef->Enveloped = false;

    oSigner->XMLDSig->Placement->ParentElement = "wsse:Security";
    oSigner->XMLDSig->Placement->Position = spFirstChild;

    memoSigned->Text = oSigner->SignXML(memoEnvelope->Text);
}
__finally {
    delete oSigner;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Key provider for signing operations. Assign any component that implements IsgcKeyProvider (PFX, PEM, Windows Certificate Store, PKCS#11, cloud KMS). The signing certificate is read from it and emitted in `ds:KeyInfo`. |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` | Convenience alias of `Options.HashAlgorithm`, the same single value read and written through the component. Set it either way. |
| `C14NMethod: TsgcC14NMethod` | [TsgcC14NMethod](../types/TsgcC14NMethod.md) | `__property TsgcC14NMethod C14NMethod;` | Convenience alias of `Options.C14NMethod`, the same single value read and written through the component. Set it either way. |
| `Options: TsgcXMLDSigOptions` | [TsgcXMLDSigOptions](../types/TsgcXMLDSigOptions.md) | `__property TsgcXMLDSigOptions * Options;` | The whole configuration of the signature: hash algorithm, canonicalization, which elements are referenced, what goes inside `ds:KeyInfo`, where the signature is inserted, and the optional Id attributes. Everything the signer needs lives here, which is why TsgcDocumentSigner can expose the whole feature set through a single `XMLDSig` property. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function SignXML(const aSourceXML: string): string;
function SignXML(const aSourceXML: WideString): WideString;
```

C++Builder

```cpp
UnicodeString __fastcall SignXML(const UnicodeString aSourceXML);
WideString __fastcall SignXML(const WideString aSourceXML);
```

| Methods | Description |
| --- | --- |
| `SignXML` | Signs the document and returns it with the `ds:Signature` inserted at the configured position. Any ID attributes generated by `GenerateIdIfMissing` are part of the returned document, so it is the returned XML that must be sent and archived, never the original input. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters. |

## Method details

### SignXML

Signs the document and returns it with the `ds:Signature` inserted at the configured position. Any ID attributes generated by `GenerateIdIfMissing` are part of the returned document, so it is the returned XML that must be sent and archived, never the original input. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters.

```pascal
function SignXML(const aSourceXML: string): string;
function SignXML(const aSourceXML: WideString): WideString;
```

```cpp
UnicodeString __fastcall SignXML(const UnicodeString aSourceXML);
WideString __fastcall SignXML(const WideString aSourceXML);
```

**Returns:** string

