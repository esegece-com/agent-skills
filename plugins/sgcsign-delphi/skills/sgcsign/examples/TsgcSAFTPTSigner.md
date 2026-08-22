# TsgcSAFTPTSigner - Example

Extracted from `frmMain.pas` in the **SAFTPT** demo: the interface `uses` clause, the `TsgcSAFTPTSigner` instance declarations and the routines that use them.

API reference: [TsgcSAFTPTSigner](../reference/api/TsgcSAFTPTSigner.md)
Source demo: `SAFTPT` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgcSign
  sgcSign_Types, sgcSign_Interfaces, sgcSign_Classes,
  sgcSign_DocumentSigner, sgcSign_KeyProvider_WinCertStore,
  sgcSign_KeyProvider_PEM, sgcSign_KeyProvider_PFX,
  sgcSign_Verifier;

  oSigner: TsgcSAFTPTSigner;

procedure TFormMain.btnSignInvoiceClick(Sender: TObject);
var
  vKeyProvider: TComponent;
  vProviderIntf: IsgcKeyProvider;
  vText: string;
  vSignature: string;
  oSigner: TsgcSAFTPTSigner;
begin
  vKeyProvider := CreateKeyProvider;
  if vKeyProvider = nil then
    Exit;

  oSigner := TsgcSAFTPTSigner.Create(nil);
  try
    try
      if vKeyProvider is TsgcPFXKeyProvider then
        TsgcPFXKeyProvider(vKeyProvider).LoadFromFile
      else if vKeyProvider is TsgcPEMKeyProvider then
        TsgcPEMKeyProvider(vKeyProvider).LoadFromFile;

      // Hold the interface in an explicit local: an inline "as" cast
      // would leave a compiler-generated interface temporary alive in
      // this stack frame until the routine returns, i.e. past
      // vKeyProvider.Free, and releasing it would touch freed memory.
      vProviderIntf := vKeyProvider as IsgcKeyProvider;
      oSigner.KeyProvider := vProviderIntf;

      vText := TsgcSAFTPTSigner.BuildStringToSign(edInvoiceDate.Text,
        edSystemEntryDate.Text, edInvoiceNo.Text, edGrossTotal.Text,
        edPreviousHash.Text);
      memoSAFT.Lines.Add('String to sign: ' + vText);

      vSignature := oSigner.SignInvoice(edInvoiceDate.Text,
        edSystemEntryDate.Text, edInvoiceNo.Text, edGrossTotal.Text,
        edPreviousHash.Text);
      memoSAFT.Lines.Add('Signature (Base64): ' + vSignature);
      memoSAFT.Lines.Add('Printable characters (1,11,21,31): ' +
        TsgcSAFTPTSigner.GetPrintableCharacters(vSignature));

      Log('SUCCESS: Invoice signed per Portaria 363/2010');
    except
      on E: Exception do
        memoSAFT.Lines.Add('ERROR: ' + E.Message);
    end;
  finally
    oSigner.Free;
    vProviderIntf := nil;
    vKeyProvider.Free;
  end;
end;

```

