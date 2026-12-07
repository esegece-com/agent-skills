# TsgcWSAPIKeyManager - Example

Extracted from `uAPIKeyManagerDemo.pas` in the **04.WebSocket_Other_Samples/16.APIKeyManager** demo: the interface `uses` clause, the `TsgcWSAPIKeyManager` instance declarations and the routines that use them.

API reference: [TsgcWSAPIKeyManager](../reference/api/TsgcWSAPIKeyManager.md)
Source demo: `04.WebSocket_Other_Samples/16.APIKeyManager` (file `uAPIKeyManagerDemo.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls, Spin, Clipbrd,
  // sgc
  sgcBase_Classes,
  sgcWebSocket_Classes, sgcWebSocket_Types,
  sgcWebSocket, sgcWebSocket_Server,
  sgcWebSocket_Server_APIKeyManager, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Client_Base, sgcWebSocket_Client, sgcSocket_Classes,
  sgcTCP_Classes;

    APIKeyManager: TsgcWSAPIKeyManager;

procedure TfrmAPIKeyManagerDemo.FormCreate(Sender: TObject);
begin
  FKeyCache := TStringList.Create;
  PageControl1.ActivePageIndex := 0;
  // ... attach the API key manager to the HTTP server (server property wiring)
  Server.APIKeyManager := APIKeyManager;
  DoLog('Demo ready. Server.APIKeyManager := APIKeyManager (attached).');
  DoLog('Server auto-validates API keys via Server.APIKeyManager := APIKeyManager.');
  DoLog('      until the server auto-wires header parsing in a future release.');
  DoLog('Start the server, issue a key, then try the Connect buttons.');
end;

procedure TfrmAPIKeyManagerDemo.btnStartServerClick(Sender: TObject);
begin
  Server.Port := StrToIntDef(txtPort.Text, 5555);
  Server.APIKeyManager := APIKeyManager;
  Server.Active := True;
  lblServerStatus.Caption := 'Running on port ' + IntToStr(Server.Port);
  lblServerStatus.Font.Color := clGreen;
  DoLog('[Server] started on port ' + IntToStr(Server.Port));
end;

procedure TfrmAPIKeyManagerDemo.btnIssueKeyClick(Sender: TObject);
var
  vKey: string;
  vScopes: TsgcAPIKeyScopes;
begin
  vScopes := ParseScopes(txtScopes.Text);
  vKey := APIKeyManager.IssueKey(txtOwner.Text, vScopes, seTTL.Value);
  txtIssuedKey.Text := vKey;
  AddKeyToList(vKey, txtOwner.Text, ScopesToCSV(vScopes));
  DoLog('Key issued owner=' + txtOwner.Text +
    ' (SAVE it - it will NOT be shown again)');
end;

procedure TfrmAPIKeyManagerDemo.btnRevokeSelectedClick(Sender: TObject);
var
  vKey: string;
begin
  vKey := GetSelectedPlaintextKey;
  if vKey = '' then
  begin
    DoLog('No key selected');
    Exit;
  end;
  if APIKeyManager.RevokeKey(vKey, 'user request') then
  begin
    UpdateKeyStatus(KeyPrefix(vKey), 'Revoked');
    DoLog('Revoked ' + KeyPrefix(vKey));
  end
  else
    DoLog('Revoke failed for ' + KeyPrefix(vKey));
end;

procedure TfrmAPIKeyManagerDemo.btnRotateSelectedClick(Sender: TObject);
var
  vOldKey, vNewKey: string;
  vOwner, vScopes: string;
begin
  vOldKey := GetSelectedPlaintextKey;
  if vOldKey = '' then
  begin
    DoLog('No key selected');
    Exit;
  end;
  vOwner := '';
  vScopes := '';
  if (lvKeys.Selected <> nil) and (lvKeys.Selected.SubItems.Count >= 2) then
  begin
    vOwner := lvKeys.Selected.SubItems[0];
    vScopes := lvKeys.Selected.SubItems[1];
  end;
  if APIKeyManager.RotateKey(vOldKey, vNewKey) then
  begin
    UpdateKeyStatus(KeyPrefix(vOldKey), 'Rotated');
    txtIssuedKey.Text := vNewKey;
    AddKeyToList(vNewKey, vOwner, vScopes);
    DoLog('Rotated - old kept in grace period. New key shown in Issued key.');
  end
  else
    DoLog('Rotate failed');
end;

procedure TfrmAPIKeyManagerDemo.btnRefreshKeysClick(Sender: TObject);
var
  i: Integer;
  vPrefix, vPlain: string;
  vInfo: TsgcAPIKeyInfo;
begin
  for i := 0 to lvKeys.Items.Count - 1 do
  begin
    vPrefix := lvKeys.Items[i].Caption;
    vPlain := FKeyCache.Values[vPrefix];
    if vPlain = '' then
      Continue;
    vInfo := APIKeyManager.GetKeyInfo(vPlain);
    if lvKeys.Items[i].SubItems.Count >= 3 then
      lvKeys.Items[i].SubItems[2] := StatusToStr(vInfo.Status);
  end;
  DoLog('Key list refreshed (' + IntToStr(lvKeys.Items.Count) + ' keys)');
end;

procedure TfrmAPIKeyManagerDemo.btnRefreshAuditClick(Sender: TObject);
var
  vEntries: TsgcAPIKeyAuditEntries;
  i: Integer;
  vItem: TListItem;
begin
  lvAudit.Items.BeginUpdate;
  try
    lvAudit.Items.Clear;
    vEntries := APIKeyManager.GetAuditLog('', 200);
    for i := 0 to High(vEntries) do
    begin
      vItem := lvAudit.Items.Add;
      vItem.Caption := FormatDateTime('yyyy-mm-dd hh:nn:ss',
        vEntries[i].Timestamp);
      vItem.SubItems.Add(vEntries[i].KeyPrefix);
      vItem.SubItems.Add(ActionToStr(vEntries[i].Action));
      vItem.SubItems.Add(vEntries[i].Details);
    end;
  finally
    lvAudit.Items.EndUpdate;
  end;
end;

procedure TfrmAPIKeyManagerDemo.btnClearAuditClick(Sender: TObject);
begin
  APIKeyManager.ClearAuditLog('');
  lvAudit.Items.Clear;
  DoLog('Audit log cleared');
end;

procedure TfrmAPIKeyManagerDemo.tmrStatsTimer(Sender: TObject);
begin
  if Assigned(APIKeyManager) and Assigned(APIKeyManager.Stats) then
  begin
    lblStatTotalKeys.Caption := 'Total Keys: ' +
      IntToStr(APIKeyManager.Stats.TotalKeys);
    lblStatActiveKeys.Caption := 'Active Keys: ' +
      IntToStr(APIKeyManager.Stats.ActiveKeys);
    lblStatRevokedKeys.Caption := 'Revoked Keys: ' +
      IntToStr(APIKeyManager.Stats.RevokedKeys);
    lblStatTotalValidations.Caption := 'Total Validations: ' +
      IntToStr(APIKeyManager.Stats.TotalValidations);
    lblStatTotalFailures.Caption := 'Total Validation Failures: ' +
      IntToStr(APIKeyManager.Stats.TotalValidationFailures);
  end;
end;

procedure TfrmAPIKeyManagerDemo.APIKeyManagerKeyIssued(Sender: TObject;
  const aOwner, aKey: string; const aScopes: TsgcAPIKeyScopes);
begin
  DoLog('[OnKeyIssued] owner=' + aOwner + ' scopes=[' + ScopesToCSV(aScopes) +
    '] prefix=' + KeyPrefix(aKey));
end;

procedure TfrmAPIKeyManagerDemo.APIKeyManagerKeyValidated(Sender: TObject;
  const aKey: string; aValid: Boolean; const aReason: string);
begin
  if aValid then
    DoLog('[OnKeyValidated] OK prefix=' + KeyPrefix(aKey))
  else
    DoLog('[OnKeyValidated] FAIL prefix=' + KeyPrefix(aKey) + ' reason='
      + aReason);
end;

procedure TfrmAPIKeyManagerDemo.APIKeyManagerKeyRevoked(Sender: TObject;
  const aKey, aReason: string);
begin
  DoLog('[OnKeyRevoked] prefix=' + KeyPrefix(aKey) + ' reason=' + aReason);
end;

procedure TfrmAPIKeyManagerDemo.APIKeyManagerKeyRotated(Sender: TObject;
  const aOldKey, aNewKey: string);
begin
  DoLog('[OnKeyRotated] old=' + KeyPrefix(aOldKey) + ' new=' +
    KeyPrefix(aNewKey));
end;

```

