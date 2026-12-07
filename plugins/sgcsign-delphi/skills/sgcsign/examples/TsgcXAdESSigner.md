# TsgcXAdESSigner - Example

Extracted from `frmMain.pas` in the **EU_Employment** demo: the interface `uses` clause, the `TsgcXAdESSigner` instance declarations and the routines that use them.

API reference: [TsgcXAdESSigner](../reference/api/TsgcXAdESSigner.md)
Source demo: `EU_Employment` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes,
  Graphics, Controls, Forms, Dialogs, FileCtrl,
  StdCtrls, ExtCtrls, ComCtrls, Mask,
  // sgcSign
  sgcSign_Types, sgcSign_Interfaces, sgcSign_Classes,
  sgcSign_KeyProvider_PEM, sgcSign_KeyProvider_PFX,
  sgcSign_KeyProvider_WinCertStore, sgcSign_KeyProvider_CSC,
  sgcSign_XAdES, sgcSign_TSA, sgcSign_ASiC, sgcSign_Verifier,
  sgcSign_TrustList;

  vSigner: TsgcXAdESSigner;

procedure TFormMain.btnSignClick(Sender: TObject);
var
  vKp: IsgcKeyProvider;
  vOwned: TComponent;
  vSigner: TsgcXAdESSigner;
  vTSA: TsgcTSAClient;
  vSourceXML, vSignedXML: string;
  vDocs: TsgcASiCDocumentArray;
  vUTF8: UTF8String;
  vAttachUTF8: UTF8String;
  vIdx: Integer;
  vCC: string;
begin
  if Trim(memoSource.Lines.Text) = '' then
  begin
    Log('Source XML is empty - load template first.');
    Exit;
  end;
  vSourceXML := memoSource.Lines.Text;
  vCC := CountryISOCode(cbCountry.ItemIndex);

  Log('Building key provider...');
  try
    vKp := MakeKeyProvider(vOwned);
  except
    on E: Exception do
    begin
      Log('Provider error: ' + E.Message);
      Exit;
    end;
  end;

  vSigner := TsgcXAdESSigner.Create(nil);
  vTSA := TsgcTSAClient.Create(nil);
  try
    try
      vSigner.KeyProvider := vKp;
      vSigner.Profile.LoadProfile(CountryToProfile(cbCountry.ItemIndex));
      vSigner.XAdESType := xtEnveloped;
      // B-LT profiles (DE/IT/AT/BE/PT) require a TSA plus revocation data;
      // for B-T profiles the TSA supplies the xades:SignatureTimeStamp.
      vTSA.URL := cTSAURL;
      vSigner.TSAClient := vTSA;
      vSigner.AdditionalCertificates.Add(TestCertsPath + cLtRootCertName);
      vSigner.CRLFiles.Add(TestCertsPath + cLtRootCRLName);
      Log('Signing with ' + vCC + ' employment profile...');
      vSignedXML := vSigner.SignXML(vSourceXML);
      FLastSignedXML := vSignedXML;

      vIdx := cbContainer.ItemIndex;
      case vIdx of
        0:
          begin
            // Plain XAdES
            vUTF8 := UTF8Encode(vSignedXML);
            SetLength(FLastSignedBytes, Length(vUTF8));
            if Length(vUTF8) > 0 then
              Move(vUTF8[1], FLastSignedBytes[0], Length(vUTF8));
            FLastSignedKind := lskXML;
            memoSource.Lines.Text := vSignedXML;
            Log('SUCCESS: signed (plain XAdES, ' + IntToStr(Length(vSignedXML))
              + ' chars).');
          end;
        1:
          begin
            // ASiC-S
            vUTF8 := UTF8Encode(vSourceXML);
            SetLength(vDocs, 1);
            vDocs[0].Name := 'employment_contract.xml';
            SetLength(vDocs[0].Data, Length(vUTF8));
            if Length(vUTF8) > 0 then
              Move(vUTF8[1], vDocs[0].Data[0], Length(vUTF8));
            FLastSignedBytes := TsgcASiCContainer.BuildXAdES(apASiCS, vDocs,
              vSignedXML);
            FLastSignedKind := lskASiCS;
            Log('SUCCESS: signed (ASiC-S, ' + IntToStr(Length(FLastSignedBytes))
              + ' bytes).');
          end;
        2:
          begin
            // ASiC-E with attachment
            vUTF8 := UTF8Encode(vSourceXML);
            vAttachUTF8 := UTF8Encode(cAttachmentText);
            SetLength(vDocs, 2);
            vDocs[0].Name := 'employment_contract.xml';
            SetLength(vDocs[0].Data, Length(vUTF8));
            if Length(vUTF8) > 0 then
              Move(vUTF8[1], vDocs[0].Data[0], Length(vUTF8));
            vDocs[1].Name := 'attachment_terms.txt';
            SetLength(vDocs[1].Data, Length(vAttachUTF8));
            if Length(vAttachUTF8) > 0 then
              Move(vAttachUTF8[1], vDocs[1].Data[0], Length(vAttachUTF8));
            FLastSignedBytes := TsgcASiCContainer.BuildXAdES(apASiCE, vDocs,
              vSignedXML);
            FLastSignedKind := lskASiCE;
            Log('SUCCESS: signed (ASiC-E, ' + IntToStr(Length(FLastSignedBytes))
              + ' bytes, +1 attachment).');
          end;
      end;
    except
      on E: Exception do
        Log('SIGN ERROR: ' + E.Message);
    end;
  finally
    vSigner.Free;
    vTSA.Free;
    vKp := nil;
    if vOwned <> nil then
      vOwned.Free;
  end;
end;

```

