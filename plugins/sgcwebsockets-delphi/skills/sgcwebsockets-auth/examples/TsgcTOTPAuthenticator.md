# TsgcTOTPAuthenticator - Example

Extracted from `FTOTP.pas` in the **26.Authentication/02.TOTP** demo: the interface `uses` clause, the `TsgcTOTPAuthenticator` instance declarations and the routines that use them.

API reference: [TsgcTOTPAuthenticator](../reference/api/TsgcTOTPAuthenticator.md)
Source demo: `26.Authentication/02.TOTP` (file `FTOTP.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls,
  // sgc
{$IFDEF SGC_HTML}sgcHTML_Component_QRCode, {$ENDIF}
  sgcAuth_TOTP;

    TOTP: TsgcTOTPAuthenticator;

procedure TFRMTOTP.btnGenerateClick(Sender: TObject);
begin
  // ... new random secret (CSPRNG), Base32 without padding
  FSecret := TOTP.GenerateSecret;
  FLastTimeStep := -1;
  txtSecret.Text := FSecret;
  lblVerifyResult.Caption := '';
  memoRecovery.Clear;
  DoUpdateURI;
  DoUpdateCode;
end;

procedure TFRMTOTP.DoUpdateURI;
begin
  TOTP.Issuer := Trim(txtIssuer.Text);
  if Trim(txtAccount.Text) = '' then
    memoURI.Text := ''
  else
    memoURI.Text := TOTP.GetProvisioningURI(Trim(txtAccount.Text), FSecret);
{$IFDEF SGC_HTML}
  // ... the QR code is built locally, the secret never leaves the process
  if memoURI.Text <> '' then
    FQRCode.Encode(memoURI.Text, qrMedium);
{$ENDIF}
  pbQR.Invalidate;
end;

procedure TFRMTOTP.DoUpdateCode;
var
  vNow: Int64;
  vRemaining: Integer;
begin
  if FSecret = '' then
    Exit;
  vNow := GetUnixTime;
  lblCode.Caption := TOTP.GenerateCode(FSecret, vNow);
  vRemaining := TOTP.Period - Integer(vNow mod TOTP.Period);
  lblRemaining.Caption := 'Expires in ' + IntToStr(vRemaining) + ' s';
  pbRemaining.Max := TOTP.Period;
  pbRemaining.Position := vRemaining;
end;

procedure TFRMTOTP.btnVerifyClick(Sender: TObject);
begin
  if FSecret = '' then
    Exit;
  // ... replay protection: only a time step greater than the last
  // ... accepted one is valid, FLastTimeStep is updated on success
  if TOTP.VerifyCode(FSecret, Trim(txtCode.Text), GetUnixTime,
    FLastTimeStep) then
  begin
    lblVerifyResult.Font.Color := clGreen;
    lblVerifyResult.Caption := 'Valid code, time step ' +
      IntToStr(FLastTimeStep) + '. Using it again is rejected.';
  end
  else
  begin
    lblVerifyResult.Font.Color := clRed;
    lblVerifyResult.Caption := 'Invalid code, expired or already used.';
  end;
end;

procedure TFRMTOTP.btnRecoveryClick(Sender: TObject);
begin
  // ... show them once, store only a hash of each code on the server
  TOTP.GenerateRecoveryCodes(memoRecovery.Lines, 10);
end;

```

