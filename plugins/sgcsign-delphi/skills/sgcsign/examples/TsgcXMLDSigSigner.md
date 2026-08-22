# TsgcXMLDSigSigner - Example

Extracted from `frmMain.pas` in the **XMLDSig** demo: the interface `uses` clause, the `TsgcXMLDSigSigner` instance declarations and the routines that use them.

API reference: [TsgcXMLDSigSigner](../reference/api/TsgcXMLDSigSigner.md)
Source demo: `XMLDSig` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgcSign
  sgcSign_Types, sgcSign_Interfaces, sgcSign_Classes,
  sgcSign_KeyProvider_PFX, sgcSign_XMLDSig, sgcSign_Verifier;

  oSigner: TsgcXMLDSigSigner;

procedure TFormMain.ConfigureSigner(aSigner: TsgcXMLDSigSigner);
var
  oRef: TsgcXMLDSigReferenceItem;
begin
  aSigner.Options.References.Clear;
  oRef := aSigner.Options.References.Add;

  case cboPreset.ItemIndex of
    cPresetSOAP:
      begin
        // WS-Security: the body is referenced by its wsu:Id and the
        // signature goes into the wsse:Security header.
        aSigner.HashAlgorithm := haSHA256;
        aSigner.C14NMethod := cmExcC14N;

        oRef.ElementName := 'soap:Body';
        oRef.IdAttribute := 'wsu:Id';
        oRef.GenerateIdIfMissing := True;
        // The signature is NOT inside soap:Body, so no enveloped transform.
        oRef.Enveloped := False;
        oRef.TransformC14N := True;
        oRef.InclusiveNamespacesPrefixList := '';

        aSigner.Options.KeyInfo.Enabled := True;
        aSigner.Options.KeyInfo.Items := [kiX509Certificate];

        aSigner.Options.Placement.ParentElement := 'wsse:Security';
        aSigner.Options.Placement.Position := spFirstChild;
        aSigner.Options.Placement.RelativeElement := '';

        aSigner.Options.SignatureId := 'SIG-1';
        aSigner.Options.SignatureValueId := '';
      end;

    cPresetDocument:
      begin
        // Plain enveloped signature over the whole document.
        aSigner.HashAlgorithm := haSHA256;
        aSigner.C14NMethod := cmExcC14N;

        oRef.ElementName := '';
        oRef.URI := '';
        oRef.GenerateIdIfMissing := False;
        oRef.Enveloped := True;
        oRef.TransformC14N := True;
        oRef.InclusiveNamespacesPrefixList := '';

        aSigner.Options.KeyInfo.Enabled := True;
        aSigner.Options.KeyInfo.Items := [kiX509Certificate];

        // Empty parent = document root, appended as its last child.
        aSigner.Options.Placement.ParentElement := '';
        aSigner.Options.Placement.Position := spLastChild;
        aSigner.Options.Placement.RelativeElement := '';

        aSigner.Options.SignatureId := '';
        aSigner.Options.SignatureValueId := '';
      end;

  else
    begin
      // SAML 2.0: the assertion is referenced by its ID, the signature is
      // inserted right after saml2:Issuer as the schema requires, and the
      // xs prefix is kept visible through exclusive canonicalization.
      aSigner.HashAlgorithm := haSHA1;
      aSigner.C14NMethod := cmExcC14N;

      oRef.ElementName := 'saml2:Assertion';
      oRef.IdAttribute := 'ID';
      oRef.GenerateIdIfMissing := False;
      oRef.Enveloped := True;
      oRef.TransformC14N := True;
      oRef.InclusiveNamespacesPrefixList := 'xs';

      aSigner.Options.KeyInfo.Enabled := True;
      aSigner.Options.KeyInfo.Items := [kiX509Certificate];

      aSigner.Options.Placement.ParentElement := 'saml2:Assertion';
      aSigner.Options.Placement.Position := spAfterElement;
      aSigner.Options.Placement.RelativeElement := 'saml2:Issuer';

      // SAML profiles reject unexpected Id attributes on the signature.
      aSigner.Options.SignatureId := '';
      aSigner.Options.SignatureValueId := '';
    end;
  end;
end;

procedure TFormMain.btnSignClick(Sender: TObject);
var
  oSigner: TsgcXMLDSigSigner;
  oPFX: TsgcPFXKeyProvider;
  vKeyProvider: IsgcKeyProvider;
  vSignedXML: string;
begin
  oPFX := TsgcPFXKeyProvider.Create(nil);
  oSigner := TsgcXMLDSigSigner.Create(nil);
  try
    try
      // The key comes first: if the certificate is missing or unreadable the
      // demo stops right here and no signature is ever attempted.
      LoadKeyProvider(oPFX);
      Log('Certificate loaded: ' + oPFX.Certificate.Subject);

      if Trim(memoData.Lines.Text) = '' then
        raise Exception.Create('There is no XML to sign.');

      Log('Signing with preset: ' + cboPreset.Text);

      // Held in an explicit variable so the reference can be dropped BEFORE
      // the provider component is destroyed. TComponent interfaces are not
      // reference counted, so a temporary left alive past oPFX.Free would be
      // released against freed memory.
      vKeyProvider := oPFX as IsgcKeyProvider;
      oSigner.KeyProvider := vKeyProvider;
      ConfigureSigner(oSigner);

      vSignedXML := oSigner.SignXML(memoData.Lines.Text);
      memoSignature.Lines.Text := vSignedXML;

      Log('SUCCESS: plain XML-DSig signature created (' +
        IntToStr(Length(vSignedXML)) + ' chars)');
    except
      on E: Exception do
        Log('ERROR: ' + E.Message);
    end;
  finally
    oSigner.Free;
    vKeyProvider := nil;
    oPFX.Free;
  end;
end;

```

