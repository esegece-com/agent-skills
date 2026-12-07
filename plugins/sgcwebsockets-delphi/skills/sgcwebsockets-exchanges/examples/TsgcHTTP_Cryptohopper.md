# TsgcHTTP_Cryptohopper - Example

Extracted from `FCryptohopper.pas` in the **50.Other/03.Cryptohopper** demo: the interface `uses` clause, the `TsgcHTTP_Cryptohopper` instance declarations and the routines that use them.

API reference: [TsgcHTTP_Cryptohopper](../reference/api/TsgcHTTP_Cryptohopper.md)
Source demo: `50.Other/03.Cryptohopper` (file `FCryptohopper.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, StdCtrls, ComCtrls, sgcBase_Classes, sgcHTTP_Classes,
  sgcHTTP_API, sgcHTTP_API_Cryptohopper, sgcLibs, sgcWebSocket_Types;

    cryptohopper: TsgcHTTP_Cryptohopper;

procedure TFRMCryptohopper.cboSignalSendClick(Sender: TObject);
var
  oSignal: TsgcHTTPCTHSignal;
begin
  oSignal := TsgcHTTPCTHSignal.Create;
  Try
    oSignal.API_Key := txtSignalApiKey.Text;
    oSignal.API_Secret := txtSignalApiSecret.Text;
    oSignal.SignalId := txtSignalId.Text;
    oSignal.Exchange := txtSignalExchange.Text;
    oSignal.Market := txtSignalMarket.Text;
    case cboSignalType.ItemIndex of
      0: oSignal._Type := cthosBuy;
      1: oSignal._Type := cthosSell;
    end;

    DoLog(cryptohopper.SendSignal(oSignal));
  Finally
    oSignal.Free;
  End;
end;

procedure TFRMCryptohopper.cboSignalSendTestClick(Sender: TObject);
var
  oSignal: TsgcHTTPCTHSignal;
begin
  oSignal := TsgcHTTPCTHSignal.Create;
  Try
    oSignal.API_Key := txtSignalApiKey.Text;
    oSignal.API_Secret := txtSignalApiSecret.Text;
    oSignal.SignalId := txtSignalId.Text;
    oSignal.Exchange := txtSignalExchange.Text;
    oSignal.Market := txtSignalMarket.Text;
    case cboSignalType.ItemIndex of
      0: oSignal._Type := cthosBuy;
      1: oSignal._Type := cthosSell;
    end;

    DoLog(cryptohopper.SendTestSignal(oSignal));
  Finally
    oSignal.Free;
  End;
end;

procedure TFRMCryptohopper.cryptohopperWebhook(Sender: TObject; const aBody,
    aSignature: string);
begin
  DoLog(aBody);
end;

function TFRMCryptohopper.GetCryptohopper: TsgcHTTP_Cryptohopper;
begin
  cryptohopper.CryptohopperOptions.OAuth2.ClientId := txtClientId.Text;
  cryptohopper.CryptohopperOptions.OAuth2.ClientSecret := txtClientSecret.Text;
  cryptohopper.CryptohopperOptions.OAuth2.LocalIP := txtLocalIP.Text;
  cryptohopper.CryptohopperOptions.OAuth2.LocalPort :=
    StrToInt(txtLocalPort.Text);

  cryptohopper.TLSOptions.IOHandler := iohNativeTLS;
  cryptohopper.CryptohopperOptions.Webhook.Enabled := chkWebhook.Checked;
  cryptohopper.CryptohopperOptions.Webhook.Host := txtHost.Text;
  cryptohopper.CryptohopperOptions.Webhook.Port := StrToInt(txtPort.Text);
  cryptohopper.CryptohopperOptions.Webhook.ValidationCode := txtValidationCode.Text;
  cryptohopper.CryptohopperOptions.Webhook.SSLOptions.CertFile := txtCertificate.Text;
  cryptohopper.CryptohopperOptions.Webhook.SSLOptions.KeyFile := txtCertificate.Text;
  cryptohopper.CryptohopperOptions.Webhook.SSLOptions.RootCertFile := txtCertificate.Text;
  cryptohopper.CryptohopperOptions.Webhook.SSLOptions.Password := txtPassword.Text;

  Result := cryptohopper;
end;

```

