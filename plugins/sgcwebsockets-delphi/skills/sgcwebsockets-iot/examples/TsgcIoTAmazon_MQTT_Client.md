# TsgcIoTAmazon_MQTT_Client - Example

Extracted from `FsgcClientIoT.pas` in the **10.IoT_Clients** demo: the interface `uses` clause, the `TsgcIoTAmazon_MQTT_Client` instance declarations and the routines that use them.

API reference: [TsgcIoTAmazon_MQTT_Client](../reference/api/TsgcIoTAmazon_MQTT_Client.md)
Source demo: `10.IoT_Clients` (file `FsgcClientIoT.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ComCtrls, ExtCtrls,
  // sgc
  sgcBase_Classes, sgcIoT_Classes,
  sgcIoT_Client, sgcIoT_MQTT_Client, sgcIoT_Amazon_MQTT_Client, sgcIoT,
  sgcWebSocket_Classes, sgcWebSocket_Types, sgcWebSocket_Protocol_MQTT_Message,
  sgcIoT_Azure_MQTT_Client, sgcTCP_Classes, sgcSocket_Classes,
  sgcIoT_Azure_HTTP_Client;

    AmazonIoT: TsgcIoTAmazon_MQTT_Client;

procedure TFRMSGCClientIoT.AmazonIoTConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected Socket');
end;

procedure TFRMSGCClientIoT.AmazonIoTDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected Socket');
end;

procedure TFRMSGCClientIoT.AmazonIoTMQTTConnect(Connection: TsgcWSConnection;
  const Session: Boolean; const ReasonCode: Integer; const ReasonName: string;
  const ConnectProperties: TsgcWSMQTTCONNACKProperties);
begin
  DoLog('#connected AWS IoT Broker');
end;

procedure TFRMSGCClientIoT.AmazonIoTMQTTDisconnect(Connection: TsgcWSConnection;
  ReasonCode: Integer; const ReasonName: string;
  DisconnectProperties: TsgcWSMQTTDISCONNECTProperties);
begin
  DoLog('#disconnected AWS IoT Broker');
end;

procedure TFRMSGCClientIoT.AmazonIoTMQTTPublish(Connection: TsgcWSConnection;
  aTopic, aText: string; PublishProperties: TsgcWSMQTTPublishProperties);
begin
  DoLog('Received Message: ' + aTopic + ' ' + aText);
end;

procedure TFRMSGCClientIoT.AmazonIoTMQTTSubscribe(Connection: TsgcWSConnection;
  aPacketIdentifier: Word; aCodes: TsgcWSSUBACKS;
  SubscribeProperties: TsgcWSMQTTSUBACKProperties);
begin
  DoLog('#subscribed');
end;

procedure TFRMSGCClientIoT.AmazonIoTMQTTUnSubscribe
  (Connection: TsgcWSConnection; aPacketIdentifier: Word;
  aCodes: TsgcWSUNSUBACKS; UnsubscribeProperties: TsgcWSMQTTUNSUBACKProperties);
begin
  DoLog('#unsubscribed');
end;

procedure TFRMSGCClientIoT.btnAmazonConnectClick(Sender: TObject);
begin
  AmazonIoT.Amazon.Endpoint := txtAmazonEndpoint.Text;
  AmazonIoT.Amazon.ClientId := txtAmazonClientId.Text;

  AmazonIoT.Certificate.Enabled := False;
  AmazonIoT.SignatureV4.Enabled := False;
  AmazonIoT.CustomAuthentication.Enabled := False;
  case cboAmazonAuthentication.ItemIndex of
    0:
      begin
        AmazonIoT.Certificate.Enabled := True;
        AmazonIoT.Certificate.CertFile := txtAmazonCertfile.Text;
        AmazonIoT.Certificate.KeyFile := txtAmazonKeyFile.Text;
      end;
    1:
      begin
        AmazonIoT.SignatureV4.Enabled := True;
        AmazonIoT.SignatureV4.Region := txtAmazonRegion.Text;
        AmazonIoT.SignatureV4.AccessKey := txtAmazonAccessKey.Text;
        AmazonIoT.SignatureV4.SecretKey := txtAmazonSecretKey.Text;
        AmazonIoT.SignatureV4.SessionToken := txtAmazonSessionToken.Text;
      end;
    2:
      begin
        AmazonIoT.CustomAuthentication.Enabled := True;
        AmazonIoT.CustomAuthentication.Parameters := txtAmazonParameters.Text;
        AmazonIoT.CustomAuthentication.Headers.Text := txtAmazonHeaders.Text;
        AmazonIoT.CustomAuthentication.WebSockets :=
          chkAmazonWebSockets.Checked;
      end;
  end;
  AmazonIoT.Active := True;
end;

procedure TFRMSGCClientIoT.btnAmazonDisconnectClick(Sender: TObject);
begin
  AmazonIoT.Active := False;
end;

procedure TFRMSGCClientIoT.btnPublishAmazonClick(Sender: TObject);
begin
  case cboQoSAmazon.ItemIndex of
    0:
      AmazonIoT.Publish(txtPublishChannelAmazon.Text,
        txtPublishMessageAmazon.Text, awsIoTQoS0);
    1:
      AmazonIoT.Publish(txtPublishChannelAmazon.Text,
        txtPublishMessageAmazon.Text, awsIoTQoS1);
  end;
end;

procedure TFRMSGCClientIoT.btnSubscribeAmazonClick(Sender: TObject);
begin
  AmazonIoT.Subscribe(txtChannelAmazon.Text);
end;

procedure TFRMSGCClientIoT.btnSubscribeAmazonClientConnectedClick
  (Sender: TObject);
begin
  AmazonIoT.Subscribe_ClientConnected(txtAmazonClientIdEvents.Text);
end;

procedure TFRMSGCClientIoT.btnSubscribeAmazonClientDisconnectedClick
  (Sender: TObject);
begin
  AmazonIoT.Subscribe_ClientDisconnected(txtAmazonClientIdEvents.Text);
end;

procedure TFRMSGCClientIoT.btnSubscribeAmazonClientSubscribedClick
  (Sender: TObject);
begin
  AmazonIoT.Subscribe_ClientSubscribed(txtAmazonClientIdEvents.Text);
end;

procedure TFRMSGCClientIoT.btnSubscribeAmazonClientUnSubscribedClick
  (Sender: TObject);
begin
  AmazonIoT.Subscribe_ClientUnSubscribed(txtAmazonClientIdEvents.Text);
end;

procedure TFRMSGCClientIoT.btnUnsubscribeAmazonClick(Sender: TObject);
begin
  AmazonIoT.UnSubscribe(txtChannelAmazon.Text);
end;

procedure TFRMSGCClientIoT.btnCreateCertificateFromCsrAmazonClick
  (Sender: TObject);
begin
  AmazonIoT.CreateCertificateFromCsr(txtCertificateSigningRequestAmazon.Text);
end;

procedure TFRMSGCClientIoT.btnCreateKeysAndCertificateAmazonClick(Sender:
    TObject);
begin
  AmazonIoT.CreateKeysAndCertificate;
end;

procedure TFRMSGCClientIoT.btnRegisterThingAmazonClick(Sender: TObject);
begin
  AmazonIoT.RegisterThing(txtRegisterThingTemplateAmazon.Text,
    Format('{"certificateOwnershipToken": "%s"}',
    [memoRegisterThingPayloadAmazon.Lines.Text]));
end;

procedure TFRMSGCClientIoT.btnSubscribeCreateCertificateFromCsrClick(Sender:
    TObject);
begin
  AmazonIoT.SubscribeCreateCertificateFromCsrResponse;
  AmazonIoT.SubscribeCreateCertificateFromCsrError;
end;

procedure TFRMSGCClientIoT.btnSubscribeCreateKeysAndCertificateAmazonClick(
    Sender: TObject);
begin
  AmazonIoT.SubscribeCreateKeysAndCertificateResponse;
  AmazonIoT.SubscribeCreateKeysAndCertificateError;
end;

procedure TFRMSGCClientIoT.btnSubscribeRegisterThingAmazonClick(Sender:
    TObject);
begin
  AmazonIoT.SubscribeRegisterThingResponse(txtRegisterThingTemplateAmazon.Text);
  AmazonIoT.SubscribeRegisterThingError(txtRegisterThingTemplateAmazon.Text);
end;

```

