# TsgcVSIXSigner - Example

Extracted from `frmMain.pas` in the **VSIX** demo: the interface `uses` clause, the `TsgcVSIXSigner` instance declarations and the routines that use them.

API reference: [TsgcVSIXSigner](../reference/api/TsgcVSIXSigner.md)
Source demo: `VSIX` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls,
  // sgcSign
  sgcSign_Types, sgcSign_Interfaces,
  sgcSign_VSIX,
  sgcSign_KeyProvider_WinCertStore, sgcSign_KeyProvider_PFX,
  sgcSign_TSA;

  oSigner: TsgcVSIXSigner;

procedure TFormMain.btnSignClick(Sender: TObject);
var
  oSigner: TsgcVSIXSigner;
  oTSA: TsgcTSAClient;
  oKeyOwner: TComponent;
  vKey: IsgcKeyProvider;
  vIn, vOut: string;
  vOK: Boolean;
begin
  vIn := Trim(edInput.Text);
  vOut := Trim(edOutput.Text);
  if vIn = '' then
  begin
    Log('ERROR: Please select an input .vsix file');
    Exit;
  end;
  if vOut = '' then
  begin
    Log('ERROR: Please specify an output path');
    Exit;
  end;
  if not FileExists(vIn) then
  begin
    Log('ERROR: Input file does not exist: ' + vIn);
    Exit;
  end;

  oSigner := nil;
  oTSA := nil;
  oKeyOwner := nil;
  try
    try
      vKey := CreateKeyProvider(oKeyOwner);

      oSigner := TsgcVSIXSigner.Create(nil);
      oSigner.KeyProvider := vKey;
      oSigner.Hash := MapHash;

      if Trim(edTSA.Text) <> '' then
      begin
        oTSA := TsgcTSAClient.Create(nil);
        oTSA.URL := edTSA.Text;
        oSigner.TSAClient := oTSA;
        Log('Using TSA: ' + edTSA.Text);
      end
      else
        Log('WARNING: No TSA URL set - signature will not be timestamped');

      Log('Signing package...');
      vOK := oSigner.SignPackageFile(vIn, vOut);
      if vOK then
        Log('SUCCESS: Signed package written to ' + vOut)
      else
        Log('FAILED: SignPackageFile returned False');
    except
      on E: Exception do
        Log('ERROR: ' + E.Message);
    end;
  finally
    oSigner.Free;
    oTSA.Free;
    // release the interface first, then free the provider object it points to
    vKey := nil;
    oKeyOwner.Free;
  end;
end;

```

