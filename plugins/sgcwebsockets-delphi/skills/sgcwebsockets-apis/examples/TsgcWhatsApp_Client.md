# TsgcWhatsApp_Client - Example

Extracted from `FWhatsApp.pas` in the **50.Other/05.WhatsApp** demo: the interface `uses` clause, the `TsgcWhatsApp_Client` instance declarations and the routines that use them.

API reference: [TsgcWhatsApp_Client](../reference/api/TsgcWhatsApp_Client.md)
Source demo: `50.Other/05.WhatsApp` (file `FWhatsApp.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, Vcl.StdCtrls, sgcBase_Classes, sgcLib_WhatsApp_Client, sgcLibs,
  Vcl.ExtCtrls, sgcLib_Whatsapp;

    whatsapp: TsgcWhatsApp_Client;

procedure TFRMWhatsApp.FormCreate(Sender: TObject);
begin
  DoLoadSettings;

  // ... using neAsynchronous to update the memo control
  // ... in production set the value neNoSync
  whatsapp.NotifyEvents := neAsynchronous;
end;

procedure TFRMWhatsApp.btnSendMessageClick(Sender: TObject);
begin
  whatsapp.WhatsappOptions.PhoneNumberId := txtPhoneNumberId.Text;
  whatsapp.WhatsappOptions.Token := txtToken.Text;

  DoLog('Message Sent: ' + whatsapp.SendMessageLocation(txtMessagePhone.Text,
    '10', '2', 'My Address', 'C/ La Pau 79 Manresa'));

  txtMessageText.Text := '';
end;

procedure TFRMWhatsApp.btnStartServerClick(Sender: TObject);
begin
  whatsapp.ServerOptions.IP := txtServerIP.Text;
  whatsapp.ServerOptions.Port := StrToInt(txtServerPort.Text);
  whatsapp.ServerOptions.SSL := chkServerSSL.Checked;
  if whatsapp.ServerOptions.SSL then
  begin
    whatsapp.ServerOptions.SSLOptions.CertFile := txtServerCertificate.Text;
    whatsapp.ServerOptions.SSLOptions.KeyFile := txtServerKeyFile.Text;
    whatsapp.ServerOptions.SSLOptions.Port := StrToInt(txtServerPort.Text);
  end;
  whatsapp.ServerOptions.WebhookOptions.Endpoint :=
    txtServerWebhookEndpoint.Text;
  whatsapp.ServerOptions.WebhookOptions.Token := txtServerWebhookToken.Text;

  whatsapp.WhatsappOptions.PhoneNumberId := txtPhoneNumberId.Text;
  whatsapp.WhatsappOptions.Token := txtToken.Text;

  whatsapp.StartServer;
end;

procedure TFRMWhatsApp.btnStopServerClick(Sender: TObject);
begin
  whatsapp.StopServer;
end;

procedure TFRMWhatsApp.DoWhatsApp_ButtonReply(const aTo: string;
  const aButtonReply
  : TsgcWhatsApp_Receive_Message_Message_Interactive_ButtonReply);
begin
  if aButtonReply.Id = 'Delphi' then
    whatsapp.SendMessageText(aTo,
      sgcDecodeJSON('\ud83d\udc4d\ud83d\udc4d\ud83d\udc4d'))
  else if aButtonReply.Id = 'C++' then
    whatsapp.SendMessageText(aTo,
      sgcDecodeJSON('\ud83d\udc4f\ud83d\udc4f\ud83d\udc4f'))
  else
    whatsapp.SendMessageText(aTo,
      sgcDecodeJSON('\ud83d\ude31\ud83d\ude31\ud83d\ude31'));
end;

procedure TFRMWhatsApp.DoWhatsApp_Echo(const aTo, aText: string);
begin
  whatsapp.SendMessageText(aTo, 'ECHO ==> ' + aText);
end;

procedure TFRMWhatsApp.DoWhatsApp_ListReply(const aTo: string;
  const aListReply: TsgcWhatsApp_Receive_Message_Message_Interactive_ListReply);
begin
  if aListReply.Id = 'receive_message_text' then
    whatsapp.SendMessageText(aTo, 'Sample Message Sent by eSeGeCe Bot')
  else if aListReply.Id = 'receive_message_image' then
    whatsapp.SendMessageImage(aTo,
      'https://www.esegece.com/images/esegece.png', 'Logo')
  else if aListReply.Id = 'receive_message_document' then
    whatsapp.SendMessageDocument(aTo,
      'https://www.esegece.com/manual/sgcWebSockets/delphi', 'Document',
      'sgcWebSockets.pdf')
  else if aListReply.Id = 'receive_message_contact' then
    whatsapp.SendMessageContact(aTo, 'eSeGeCe', '34613057691',
      'info@esegece.com')
  else if aListReply.Id = 'receive_message_button' then
    whatsapp.SendMessageInteractiveButtons(aTo, 'eSeGeCe',
      'Which is your favourite programming language?',
      'Powered by sgcWebSockets', 'Options', ['Delphi', 'C++', 'Other']);
end;

procedure TFRMWhatsApp.DoWhatsApp_Message(const aTo, aText: string);
begin
  whatsapp.SendMessageText(aTo, aText);
end;

procedure TFRMWhatsApp.DoWhatsApp_Welcome(const aTo: string);
var
  oMessage: TsgcWhatsapp_Send_Message_Interactive;
begin
  oMessage := TsgcWhatsapp_Send_Message_Interactive.Create;
  Try

    oMessage.InteractiveType := wapitList;
    oMessage.Header._Type := waphtText;
    oMessage.Header.Text := 'eSeGeCe';
    oMessage.Body.Text :=
      'Welcome to eSeGeCe!!! This message demonstrates your ability to send a message notification from WhatsApp Business Platform''s Cloud API using sgcWebSockets Component. '
      + 'Next Text Messages will be echoed to you. Find below a list of options to test the eSeGeCe Bot.';
    oMessage.Footer.Text := 'Powered by sgcWebSockets';
    oMessage.Action.Button := 'Options';
    oMessage.Action.Sections.Section1.Title := 'Receive Messages';
    oMessage.Action.Sections.Section1.Rows.Row1.Id := 'receive_message_text';
    oMessage.Action.Sections.Section1.Rows.Row1.Title := 'Text';
    oMessage.Action.Sections.Section1.Rows.Row1.Description :=
      'Receive a sample text message.';
    oMessage.Action.Sections.Section1.Rows.Row2.Id := 'receive_message_image';
    oMessage.Action.Sections.Section1.Rows.Row2.Title := 'Image';
    oMessage.Action.Sections.Section1.Rows.Row2.Description :=
      'Receive a sample Image message.';
    oMessage.Action.Sections.Section1.Rows.Row3.Id :=
      'receive_message_document';
    oMessage.Action.Sections.Section1.Rows.Row3.Title := 'Document';
    oMessage.Action.Sections.Section1.Rows.Row3.Description :=
      'Receive a sample Document message.';
    oMessage.Action.Sections.Section1.Rows.Row4.Id := 'receive_message_contact';
    oMessage.Action.Sections.Section1.Rows.Row4.Title := 'Contact';
    oMessage.Action.Sections.Section1.Rows.Row4.Description :=
      'Receive a sample Contact message.';
    oMessage.Action.Sections.Section1.Rows.Row5.Id := 'receive_message_button';
    oMessage.Action.Sections.Section1.Rows.Row5.Title := 'Buttons';
    oMessage.Action.Sections.Section1.Rows.Row5.Description :=
      'Receive a sample Interactive Buttons message.';

    whatsapp.SendMessage(aTo, oMessage);
  Finally
    sgcFree(oMessage);
  End;
end;

{ ... truncated, see the full demo at 50.Other/05.WhatsApp/FWhatsApp.pas }
```

