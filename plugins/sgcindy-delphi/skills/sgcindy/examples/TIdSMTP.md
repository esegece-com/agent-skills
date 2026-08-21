# TIdSMTP - Example

Extracted from `fSmtpClient.pas` in the **SmtpClient** demo: the interface `uses` clause, the `TIdSMTP` instance declarations and the routines that use them.

API reference: [TIdSMTP](../reference/api/TIdSMTP.md)
Source demo: `SmtpClient` (file `fSmtpClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, IdIOHandlerSocket,
  IdIOHandlerStack, IdSSLOpenSSL, IdSMTP, IdMessage, IdIOHandler,
  IdExplicitTLSClientServerBase, Web.HTTPApp, Web.HTTPProd, IdMessageBuilder,
  IdComponent, IdTCPConnection, IdTCPClient, IdMessageClient, IdSMTPBase,
  IdBaseComponent, IdSSL, IdSSLOpenSSLHeaders, ExtCtrls, ComCtrls,
  IdSASL, IdSASLXOAUTH2
  {$IFDEF SGC_WEBSOCKETS}
  ,sgcBase_Classes, sgcHTTP_Classes, sgcHTTP_OAuth_Client,
  sgcHTTP_OAuth2_Client, sgcHTTP, sgcHTTP_OAuth_Types
  {$ENDIF};

    smtp: TIdSMTP;

procedure TfrmsmtpClient.btnSendEmailClick(Sender: TObject);
begin
  if txtEmailTo.Text = '' then
    raise Exception.Create('Mail To is required!!!');

  smtp.Host := txtHost.Text;
  smtp.Port := StrToInt(txtPort.Text);
  smtp.Username := txtUsername.Text;
  smtp.Password := txtPassword.Text;
  smtp.IOHandler := openssl;
  smtp.UseTLS := utUseExplicitTLS;

  openssl.SSLOptions.Mode := sslmUnassigned;
  openssl.SSLOptions.VerifyMode := [];
  openssl.SSLOptions.VerifyDepth := 0;

  case cboOpenSSLAPI.ItemIndex of
    0: openssl.SSLOptions.APIVersion := sslvAPI_1_0;
    1: openssl.SSLOptions.APIVersion := sslvAPI_1_1;
    2: openssl.SSLOptions.APIVersion := sslvAPI_3_0;
  end;

  case cboTLSVersion.ItemIndex of
    0,1: openssl.SSLOptions.Method := sslvTLSv1;
    2: openssl.SSLOptions.Method := sslvTLSv1_1;
    3: openssl.SSLOptions.Method := sslvTLSv1_2;
    4: openssl.SSLOptions.Method := sslvTLSv1_3;
  end;

  case PageControl1.ActivePageIndex of
    0:
      begin
        if txtUsername.Text = '' then
          raise Exception.Create('Username is required!!!');
        if txtPassword.Text = '' then
          raise Exception.Create('Password is required!!!');

        smtp.AuthType := satDefault;

        DoSendEmail(txtEmailTo.text, 'sgcIndy SMTP', 'Test Message');
      end;
    1:
      begin
        if txtXOAuth2User.Text = '' then
          raise Exception.Create('Username is required!!!');
        {$IFNDEF SGC_WEBSOCKETS}
        if memoXOAuth2Token.Text = '' then
          raise Exception.Create('Token is required!!!');
        {$ENDIF}

        smtp.AuthType := satSASL;
        smtp.SASLMechanisms.Clear;
        smtp.SASLMechanisms.Add.SASL := xoauth2;

        {$IFDEF SGC_WEBSOCKETS}
        DoGetOAuth2Token;
        {$ELSE}
        DoSendEmail(txtEmailTo.text, 'sgcIndy SMTP XOAuth2', 'Test Message');
        {$ENDIF}
      end;
  end;
end;

procedure TfrmsmtpClient.DoSendEmail(const aTo, aSubject, aMessage: string);
var
  oMessage: TIdMessage;
  oHTML: TIdMessageBuilderHtml;
begin
  oHTML := TIdMessageBuilderHtml.Create;
  Try
    oHTML.Html.Text := aMessage;

    oHTML.HtmlCharSet := 'utf-8';
    oMessage := oHTML.NewMessage(nil);

    oMessage.Recipients.Add;
    oMessage.Recipients[0].Address := aTo;
    oMessage.from.Address := txtUsername.Text;
    oMessage.Subject := aSubject;

    if not SMTP.connected then
      SMTP.Connect;
    SMTP.Send(oMessage);
    try
      SMTP.Disconnect(false);
    except
    end;
  Finally
    FreeAndNil(oHTML);
  End;
end;

```

