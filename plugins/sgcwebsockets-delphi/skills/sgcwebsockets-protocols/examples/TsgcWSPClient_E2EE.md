# TsgcWSPClient_E2EE - Example

Extracted from `uClientE2EE.pas` in the **02.WebSocket_Protocols/12.E2EE** demo: the interface `uses` clause, the `TsgcWSPClient_E2EE` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_E2EE](../reference/api/TsgcWSPClient_E2EE.md)
Source demo: `02.WebSocket_Protocols/12.E2EE` (file `uClientE2EE.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcWebSocket_Classes, sgcWebSocket_Client, sgcWebSocket, StdCtrls,
  ExtCtrls, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Types, sgcBase_Classes, sgcSocket_Classes, sgcTCP_Classes,
  sgcWebSocket_Protocol_Base_Client, sgcWebSocket_Protocol_E2EE_Client,
  sgcWebSocket_Protocols;

    E2EE: TsgcWSPClient_E2EE;

procedure TfrmClientE2EE.btnCreateGroupClick(Sender: TObject);
begin
  E2EE.CreateGroup(txtGroupName.Text);
end;

procedure TfrmClientE2EE.btnDeleteGroupClick(Sender: TObject);
begin
  E2EE.DeleteGroup(txtGroupName.Text);
end;

procedure TfrmClientE2EE.btnJoinGroupClick(Sender: TObject);
begin
  E2EE.JoinGroup(txtGroupName.Text);
end;

procedure TfrmClientE2EE.btnLeaveGroupClick(Sender: TObject);
begin
  E2EE.LeaveGroup(txtGroupName.Text);
end;

procedure TfrmClientE2EE.FormCreate(Sender: TObject);
begin
  Randomize;
  txtUserId.Text := GetRandomUserId;
  E2EE.E2EE_Options.UserId := txtUserId.Text;
end;

procedure TfrmClientE2EE.btnSendDirectMessageClick(Sender: TObject);
begin
  if cboMessageTo.Text <> '' then
  begin
    E2EE.SendDirectMessage(cboMessageTo.Text, txtDirectMessage.Text);
    txtDirectMessage.Text := '';
  end;
end;

procedure TfrmClientE2EE.btnSendGroupMessageClick(Sender: TObject);
begin
  E2EE.SendGroupMessage(txtGroupName.Text, txtGroupMessage.Text);
end;

procedure TfrmClientE2EE.E2EEConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmClientE2EE.E2EEDisconnect(Connection: TsgcWSConnection; Code:
    Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmClientE2EE.E2EEE2EEError(Sender: TObject; const aErrorCode,
    aErrorDescription, aMessage: string);
begin
  DoLog('#error: ' + aErrorCode + ' ' + aErrorDescription)
end;

procedure TfrmClientE2EE.E2EEE2EEGroupCreated(Sender: TObject; const aGroup:
    string);
begin
  DoLog('#group_created: ' + aGroup);
end;

procedure TfrmClientE2EE.E2EEE2EEGroupDeleted(Sender: TObject; const aGroup:
    string);
begin
  DoLog('#group_deleted: ' + aGroup);
end;

procedure TfrmClientE2EE.E2EEE2EEGroupJoin(Sender: TObject; const aGroup,
    aMembers: string);
var
  i: Integer;
  oJSON: TsgcJSON;
  vUserId: string;
begin
  DoLog('#group_join: ' + aGroup);
  cboGroupMembers.Clear;
  oJSON := TsgcJSON.Create(nil);
  Try
    oJSON.Read(aMembers);
    for i := 0 to oJSON.Count - 1 do
    begin
      vUserId := oJSON.Item[i].Node[CS_E2EE_USER_ID].Value;
      if vUserId <> txtUserId.Text then
        cboGroupMembers.AddItem(vUserId, nil);
    end;
  Finally
    oJSON.Free;
  End;
end;

procedure TfrmClientE2EE.E2EEE2EEGroupLeave(Sender: TObject; const aGroup:
    string);
begin
  DoLog('#group_leave: ' + aGroup);
  cboGroupMembers.Clear;
end;

procedure TfrmClientE2EE.E2EEE2EEGroupMemberJoin(Sender: TObject; const aGroup,
    aUserId: string);
begin
  DoLog('#group_member_join: ' + aGroup + ' ' + aUserId);
  cboGroupMembers.AddItem(aUserId, nil);
end;

procedure TfrmClientE2EE.E2EEE2EEGroupMemberLeave(Sender: TObject; const
    aGroup, aUserId: string);
var
  i: Integer;
begin
  for i := 0 to cboGroupMembers.Items.Count - 1 do
  begin
    if cboGroupMembers.Items[i] = aUserId then
    begin
      cboGroupMembers.Items.Delete(i);
      DoLog('#group_member_leave: ' + aGroup + ' ' + aUserId);
      break;
    end;
  end;
end;

procedure TfrmClientE2EE.E2EEE2EEGroupMessageText(Sender: TObject; const
    aGroup, aFrom, aText: string);
begin
  DoLog('#group: ' + aGroup + '. aFrom: ' + aFrom + '. Text: ' + aText);
end;

procedure TfrmClientE2EE.E2EEE2EEMessageAck(Sender: TObject; const aId, aFrom,
    aTo, aState: string);
begin
  DoLog('#ack: ' + aState + ' From: ' + aFrom + ' To: ' + aTo );
end;

procedure TfrmClientE2EE.E2EEE2EEMessageText(Sender: TObject; const aFrom,
    aText: string);
begin
  DoLog('#direct_message: ' + aText);
end;

procedure TfrmClientE2EE.E2EEE2EEUserCreated(Sender: TObject; const aUserId:
    string);
begin
  cboMessageTo.AddItem(aUserId, nil);
end;

procedure TfrmClientE2EE.E2EEE2EEUserDeleted(Sender: TObject; const aUserId:
    string);
var
  i: Integer;
begin
  for i := 0 to cboMessageTo.Items.Count - 1 do
  begin
    if cboMessageTo.Items[i] = aUserId then
    begin
      cboMessageTo.Items.Delete(i);
      break;
    end;
  end;
end;

```

