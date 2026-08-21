# TsgcWSPServer_Presence - Example

Extracted from `FPresenceServer.pas` in the **02.WebSocket_Protocols/03.Presence_Protocol** demo: the interface `uses` clause, the `TsgcWSPServer_Presence` instance declarations and the routines that use them.

API reference: [TsgcWSPServer_Presence](../reference/api/TsgcWSPServer_Presence.md)
Source demo: `02.WebSocket_Protocols/03.Presence_Protocol` (file `FPresenceServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, sgcWebSocket_Classes, sgcWebSocket_Protocol_Base_Server,
  sgcWebSocket_Protocol_Presence_Server, sgcWebSocket_Protocols,
  sgcWebSocket_Classes_Indy, sgcWebSocket_Server, sgcWebSocket,
  sgcWebSocket_Protocol_Presence_Message, HTTPApp, HTTPProd, IdContext, IdCustomHTTPServer,
  sgcBase_Classes, sgcTCP_Classes;

    Presence: TsgcWSPServer_Presence;

procedure TForm16.btnStartClick(Sender: TObject);
begin
  Presence.EncodeBase64 := chkBase64.Checked;
  Server.Port := StrToInt(txtPort.Text);
  Server.Active := True;
end;

procedure TForm16.pagePresenceHTMLTag(Sender: TObject; Tag: TTag; const
    TagString: string; TagParams: TStrings; var ReplaceText: string);
begin
  if TagString = 'port' then
    ReplaceText := txtPort.Text
  else if TagString = 'host' then
    ReplaceText := txtHost.Text
  else if TagString = 'b64' then
  begin
    if Presence.EncodeBase64 then
      ReplaceText := 'true'
    else
      ReplaceText := 'false';
  end;
end;

procedure TForm16.PresenceNewMember(aConnection: TsgcWSConnection; const
    aMember: TsgcWSPresenceMember);
begin
  listBox1.Items.Add(aMember.Name);
end;

procedure TForm16.PresenceRemoveMember(aConnection: TsgcWSConnection; aMember:
    TsgcWSPresenceMember);
begin
  listBox1.Items.Delete(listBox1.Items.IndexOf(aMember.Name));
end;

```

