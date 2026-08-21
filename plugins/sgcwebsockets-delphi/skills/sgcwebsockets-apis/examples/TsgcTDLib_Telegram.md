# TsgcTDLib_Telegram - Example

Extracted from `FSGCTelegram.pas` in the **50.Other/01.Telegram_Client** demo: the interface `uses` clause, the `TsgcTDLib_Telegram` instance declarations and the routines that use them.

API reference: [TsgcTDLib_Telegram](../reference/api/TsgcTDLib_Telegram.md)
Source demo: `50.Other/01.Telegram_Client` (file `FSGCTelegram.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, sgcBase_Classes, sgcLib_Telegram_Client,
  ExtCtrls, ComCtrls, Menus, sgcLibs;

    sgcTelegram: TsgcTDLib_Telegram;

procedure TFRMSGCTelegram.AddChatMember1Click(Sender: TObject);
begin
  sgcTelegram.AddChatMember(InputBox('AddChatMember', 'Chat Id', FChatId),
    StrToInt(InputBox('AddChatMember', 'User Id', '0')));
end;

procedure TFRMSGCTelegram.btnSendMessageClick(Sender: TObject);
begin
  if txtMessage.Text <> '' then
  begin
    sgcTelegram.SendRichTextMessage(GetChatId, txtMessage.Text);
    txtMessage.Text := '';
  end;
end;

procedure TFRMSGCTelegram.btnStartClick(Sender: TObject);
begin
  sgcTelegram.Telegram.API.ApiHash := txtApiHash.Text;
  sgcTelegram.Telegram.API.ApiId := txtApiId.Text;
  sgcTelegram.Telegram.PhoneNumber := '';
  sgcTelegram.Telegram.BotToken := '';
  if chkLoginBot.Checked then
    sgcTelegram.Telegram.BotToken := txtBotToken.Text
  else
    sgcTelegram.Telegram.PhoneNumber := txtPhoneNumber.Text;

  sgcTelegram.Active := True;
end;

procedure TFRMSGCTelegram.btnStopClick(Sender: TObject);
begin
  DoStatus('');
  DoLog('');
  listChats.Clear;
  Chats.Clear;
  sgcTelegram.Active := False;
end;

procedure TFRMSGCTelegram.BasicGroupsCreate1Click(Sender: TObject);
begin
  sgcTelegram.CreateNewBasicGroupChat
    ([StrToInt(InputBox('User Id', 'First User Id', '0')),
    StrToInt(InputBox('User Id', 'Second User Id', '0'))],
    InputBox('Basic Group', 'Title Group', 'Basic Group Telegram'));
end;

procedure TFRMSGCTelegram.btnSendFileClick(Sender: TObject);
var
  oDialog: TOpenDialog;
begin
  oDialog := TOpenDialog.Create(nil);
  Try
    if oDialog.Execute then
      sgcTelegram.SendDocumentMessage(GetChatId, oDialog.FileName);
  Finally
    oDialog.Free;
  End;
end;

procedure TFRMSGCTelegram.Disable1Click(Sender: TObject);
begin
  sgcTelegram.DisableProxy;
end;

procedure TFRMSGCTelegram.Enable1Click(Sender: TObject);
begin
  sgcTelegram.EnableProxy(StrToInt(InputBox('Enable',
    'Set Id Proxy to Enable', '')));
end;

procedure TFRMSGCTelegram.GetChat1Click(Sender: TObject);
begin
  listChats.Clear;
  Chats.Clear;
  sgcTelegram.GetChat(GetChatId);
end;

procedure TFRMSGCTelegram.GetChats1Click(Sender: TObject);
begin
  listChats.Clear;
  Chats.Clear;
  sgcTelegram.GetChats;
end;

procedure TFRMSGCTelegram.GetMembers1Click(Sender: TObject);
begin
  sgcTelegram.GetSupergroupMembers(StrToInt(InputBox('SuperGroup Id',
    'Set SuperGroup Id', '0')));
end;

procedure TFRMSGCTelegram.GetProxies1Click(Sender: TObject);
begin
  sgcTelegram.GetProxies;
end;

procedure TFRMSGCTelegram.HTTP1Click(Sender: TObject);
begin
  sgcTelegram.AddProxyHTTP(InputBox('Server', 'Set Server IP', ''),
    StrToInt(InputBox('Port', 'Set Server Port', '')),
    InputBox('Username', 'Set Username', ''),
    InputBox('Password', 'Set Password', ''), True);
end;

procedure TFRMSGCTelegram.JoinChatByInviteLink1Click(Sender: TObject);
begin
  sgcTelegram.JoinChatByInviteLink(InputBox('Join Chat By Invite Link',
    'Invite Link', ''));
end;

procedure TFRMSGCTelegram.Logout1Click(Sender: TObject);
begin
  sgcTelegram.LogOut;
end;

procedure TFRMSGCTelegram.MTProto1Click(Sender: TObject);
begin
  sgcTelegram.AddProxyMTProto(InputBox('Server', 'Set Server IP', ''),
    StrToInt(InputBox('Port', 'Set Server Port', '')),
    InputBox('Secret', 'Set Secret', ''));
end;

procedure TFRMSGCTelegram.PrivateChatCreate1Click(Sender: TObject);
begin
  sgcTelegram.CreatePrivateChat(StrToInt(InputBox('New Private Chat',
    'User Id', '0')));
end;

procedure TFRMSGCTelegram.Remove1Click(Sender: TObject);
begin
  sgcTelegram.RemoveProxy(StrToInt(InputBox('Remove',
    'Set Id Proxy to Remove', '')));
end;

procedure TFRMSGCTelegram.SecretChatCreate1Click(Sender: TObject);
begin
  sgcTelegram.CreateNewSecretChat(StrToInt(InputBox('New Secret Chat',
    'User Id', '0')));
end;

procedure TFRMSGCTelegram.sgcTelegramAuthenticationCode(Sender: TObject;
  var Code: string);
begin
  Code := InputBox('Telegram', 'Introduce Telegram Code', '');
end;

procedure TFRMSGCTelegram.sgcTelegramAuthenticationPassword(Sender: TObject;
  var Password: string);
begin
  Password := InputBox('Telegram', 'Introduce Telegram Password', '');
end;

procedure TFRMSGCTelegram.sgcTelegramAuthorizationStatus(Sender: TObject;
  const Status: string);
begin
  if Status = 'authorizationStateReady' then
  begin
    if not chkLoginBot.Checked then
      sgcTelegram.GetChats;
  end;
end;

procedure TFRMSGCTelegram.sgcTelegramBeforeReadEvent(Sender: TObject;
  const Text: string; var Handled: Boolean);
begin
  DoLog(Text);
end;

procedure TFRMSGCTelegram.sgcTelegramConnectionStatus(Sender: TObject;
  const Status: string);
begin
  DoStatus(Status);
  if Status = 'connectionStateReady' then
  begin
    if not chkLoginBot.Checked then
      sgcTelegram.GetChats;
  end;
end;

procedure TFRMSGCTelegram.sgcTelegramException(Sender: TObject; E: Exception);
begin
  DoLog(E.Message);
end;

procedure TFRMSGCTelegram.sgcTelegramMessageDocument(Sender: TObject;
  MessageDocument: TsgcTelegramMessageDocument);
begin
  DoLogMessage(MessageDocument.ChatId, IntToStr(MessageDocument.SenderUserId),
    'New Document: ' + MessageDocument.FileName);
end;

procedure TFRMSGCTelegram.sgcTelegramMessagePhoto(Sender: TObject;
  MessagePhoto: TsgcTelegramMessagePhoto);
begin
  DoLogMessage(MessagePhoto.ChatId, IntToStr(MessagePhoto.SenderUserId),
    'New Photo: ' + MessagePhoto.PhotoId);
end;

procedure TFRMSGCTelegram.sgcTelegramMessageText(Sender: TObject;
  MessageText: TsgcTelegramMessageText);
begin
  DoLogMessage(MessageText.ChatId, IntToStr(MessageText.SenderUserId),
    MessageText.Text);
end;

procedure TFRMSGCTelegram.sgcTelegramMessageVideo(Sender: TObject;
  MessageVideo: TsgcTelegramMessageVideo);
begin
  DoLogMessage(MessageVideo.ChatId, IntToStr(MessageVideo.SenderUserId),
    MessageVideo.VideoId);
end;

procedure TFRMSGCTelegram.sgcTelegramNewChat(Sender: TObject;
  Chat: TsgcTelegramChat);
begin
  Chats.Add(Chat.Title + '=' + Chat.ChatId);
  listChats.AddItem(Chat.Title, nil);
end;

procedure TFRMSGCTelegram.Socks51Click(Sender: TObject);
begin
  sgcTelegram.AddProxySocks5(InputBox('Server', 'Set Server IP', ''),
    StrToInt(InputBox('Port', 'Set Server Port', '')),
    InputBox('Username', 'Set Username', ''),
    InputBox('Password', 'Set Password', ''));
end;

procedure TFRMSGCTelegram.SuperGroupDelete1Click(Sender: TObject);
begin
  sgcTelegram.DeleteSupergroup(StrToInt(InputBox('Delete Super Group',
    'Group Id', '0')));
end;

procedure TFRMSGCTelegram.SuperGroupsCreate1Click(Sender: TObject);
begin
  sgcTelegram.CreateNewSupergroupChat(InputBox('Create Super Group',
    'Title Group', 'Super Group Telegram'));
end;

```

