# TsgcTURNClient - Example

Extracted from `FTURNClient.pas` in the **35.P2P/03.TURN** demo: the interface `uses` clause, the `TsgcTURNClient` instance declarations and the routines that use them.

API reference: [TsgcTURNClient](../reference/api/TsgcTURNClient.md)
Source demo: `35.P2P/03.TURN` (file `FTURNClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls,
  // sgc
  sgcBase_Classes, sgcP2P, sgcP2P_STUN_Types,
  sgcP2P_STUN_Classes, sgcP2P_STUN_Client, sgcP2P_TURN_Client,
  sgcP2P_TURN_Classes, sgcSocket_Classes;

    turn_client: TsgcTURNClient;

procedure TFRMSTUNClient.btnSTUNRequestBindingClick(Sender: TObject);
begin
  DoInitialize;
  // send request binding
  turn_client.SendRequest;
end;

procedure TFRMSTUNClient.btnTURNAllocateClick(Sender: TObject);
begin
  DoInitialize;
  turn_client.Allocate;
end;

procedure TFRMSTUNClient.btnTURNChannelBindClick(Sender: TObject);
begin
  DoInitialize;
  turn_client.ChannelBind(txtTURNChannelBindPeerAddress.Text,
    StrToInt(txtTURNChannelBindPeerPort.Text));
end;

procedure TFRMSTUNClient.btnTURNCreatePermissionClick(Sender: TObject);
begin
  DoInitialize;
  turn_client.CreatePermission(txtTURNCreatePermissionPeer.Text);
end;

procedure TFRMSTUNClient.btnTURNRefreshClick(Sender: TObject);
begin
  DoInitialize;
  turn_client.Refresh(StrToInt(txtTURNRefreshLifetime.Text));
end;

procedure TFRMSTUNClient.btnTURNSendChannelDataClick(Sender: TObject);
begin
  DoInitialize;
  turn_client.SendChannelData(StrToInt(txtTURNSendChannelDataChannelId.Text),
    txtTURNSendChannelDataChannelData.Text);
end;

procedure TFRMSTUNClient.btnTURNSendIndicationClick(Sender: TObject);
begin
  DoInitialize;
  turn_client.SendIndication(txtTURNSendIndicationPeerAddress.Text,
    StrToInt(txtTURNSendIndicationPeerPort.Text),
    txtTURNSendIndicationData.Text);
end;

procedure TFRMSTUNClient.DoInitialize;
begin
  // turn server
  turn_client.Host := txtHost.Text;
  turn_client.Port := StrToInt(txtPort.Text);
  // retransmissions
  turn_client.RetransmissionOptions.Enabled := chkRetransmissions.Checked;
  turn_client.RetransmissionOptions.RTO := StrToInt(txtRTO.Text);
  turn_client.RetransmissionOptions.MaxRetries := StrToInt(txtMaxRetries.Text);
  // stun
  turn_client.STUNOptions.Authentication.Credentials := stauNone;
  // turn
  if chkLongTermCredentials.Checked then
  begin
    turn_client.TURNOptions.Authentication.Credentials :=
      stauLongTermCredential;
    turn_client.TURNOptions.Fingerprint := True;
  end
  else
  begin
    turn_client.TURNOptions.Authentication.Credentials := stauNone;
    turn_client.TURNOptions.Fingerprint := False;
  end;
  turn_client.TURNOptions.Authentication.Username := txtUsername.Text;
  turn_client.TURNOptions.Authentication.Password := txtPassword.Text;
end;

procedure TFRMSTUNClient.turn_clientSTUNException(Sender: TObject;
  E: Exception);
begin
  DoLog('#exception: ' + E.Message);
end;

procedure TFRMSTUNClient.turn_clientSTUNResponseError(Sender: TObject; const
    aSocket: TsgcSocketConnection; const aMessage: TsgcSTUN_Message; const
    aError: TsgcSTUN_ResponseError);
begin
  DoLog('#error: ' + IntToStr(aError.Code) + ' ' + aError.Reason);
end;

procedure TFRMSTUNClient.turn_clientSTUNResponseSuccess(Sender: TObject; const
    aSocket: TsgcSocketConnection; const aMessage: TsgcSTUN_Message; const
    aBinding: TsgcSTUN_ResponseBinding);
var
  i: Integer;
begin
  DoLog('#binding: ' + aBinding.RemoteIP + ':' + IntToStr(aBinding.RemotePort));

  for i := 0 to aMessage.Attributes.Count - 1 do
  begin
    case TsgcSTUN_Attribute(aMessage.Attributes.Items[i]).AttributeType of
      stmaFingerprint:
        DoLog('#fingerprint: ' + IntToStr(TsgcSTUN_Attribute_FINGERPRINT
          (aMessage.Attributes.Items[i]).Fingerprint));
      stmaSoftware:
        DoLog('#software: ' + TsgcSTUN_Attribute_SOFTWARE
          (aMessage.Attributes.Items[i]).Software);
      stmaResponse_Origin:
        DoLog('#response_origin: ' + TsgcSTUN_Attribute_RESPONSE_ORIGIN
          (aMessage.Attributes.Items[i]).Address + ':' +
          IntToStr(TsgcSTUN_Attribute_RESPONSE_ORIGIN(aMessage.Attributes.Items
          [i]).Port));
      stmaOther_Address:
        DoLog('#other_address: ' + TsgcSTUN_Attribute_OTHER_ADDRESS
          (aMessage.Attributes.Items[i]).Address + ':' +
          IntToStr(TsgcSTUN_Attribute_OTHER_ADDRESS(aMessage.Attributes.Items
          [i]).Port));
      stmaSource_Address:
        DoLog('#source_address: ' + TsgcSTUN_Attribute_SOURCE_ADDRESS
          (aMessage.Attributes.Items[i]).Address + ':' +
          IntToStr(TsgcSTUN_Attribute_SOURCE_ADDRESS(aMessage.Attributes.Items
          [i]).Port));
      stmaChanged_Address:
        DoLog('#changed_address: ' + TsgcSTUN_Attribute_CHANGED_ADDRESS
          (aMessage.Attributes.Items[i]).Address + ':' +
          IntToStr(TsgcSTUN_Attribute_CHANGED_ADDRESS(aMessage.Attributes.Items
          [i]).Port));
    end;
  end;
end;

procedure TFRMSTUNClient.turn_clientTURNAllocate(Sender: TObject;
  const aSocket: TsgcSocketConnection; const aMessage: TsgcSTUN_Message;
  const aAllocation: TsgcTURN_ResponseAllocation);
begin
  DoLog('#Allocate: ' + aAllocation.RelayedIP + ':' +
    IntToStr(aAllocation.RelayedPort));
end;

procedure TFRMSTUNClient.turn_clientTURNChannelBind(Sender: TObject;
  const aSocket: TsgcSocketConnection; const aMessage: TsgcSTUN_Message;
  const aChannelBind: TsgcTURN_ResponseChannelBind);
begin
  DoLog('#Channel Bind: ' + IntToStr(aChannelBind.Channel));
end;

procedure TFRMSTUNClient.turn_clientTURNChannelData(Sender: TObject;
  const aSocket: TsgcSocketConnection; const aChannelData: TsgcTURNChannelData);
begin
  DoLog('#Channel Data: [' + IntToStr(aChannelData.ChannelID) + '] ' +
    sgcGetStringFromBytes(aChannelData.Data));
end;

procedure TFRMSTUNClient.turn_clientTURNCreatePermission(Sender: TObject;
  const aSocket: TsgcSocketConnection; const aMessage: TsgcSTUN_Message;
  const aCreatePermission: TsgcTURN_ResponseCreatePermission);
begin
  DoLog('#Create Permission: ' + aCreatePermission.IPAddresses.Text);
end;

procedure TFRMSTUNClient.turn_clientTURNDataIndication(Sender: TObject;
  const aSocket: TsgcSocketConnection; const aMessage: TsgcSTUN_Message;
  const aDataIndication: TsgcTURN_ResponseDataIndication);
begin
  DoLog('#Data Indication: [' + aDataIndication.PeerIP + ':' +
    IntToStr(aDataIndication.PeerPort) + '] ' + sgcGetStringFromBytes
    (aDataIndication.Data));
end;

procedure TFRMSTUNClient.turn_clientTURNRefresh(Sender: TObject;
  const aSocket: TsgcSocketConnection; const aMessage: TsgcSTUN_Message;
  const aRefresh: TsgcTURN_ResponseRefresh);
begin
  DoLog('#Refresh: ' + IntToStr(aRefresh.Lifetime));
end;

```

