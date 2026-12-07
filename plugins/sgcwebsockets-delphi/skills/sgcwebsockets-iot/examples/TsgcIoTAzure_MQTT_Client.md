# TsgcIoTAzure_MQTT_Client - Example

Extracted from `FsgcClientIoT.pas` in the **10.IoT_Clients** demo: the interface `uses` clause, the `TsgcIoTAzure_MQTT_Client` instance declarations and the routines that use them.

API reference: [TsgcIoTAzure_MQTT_Client](../reference/api/TsgcIoTAzure_MQTT_Client.md)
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

    AzureIoT: TsgcIoTAzure_MQTT_Client;

procedure TFRMSGCClientIoT.AzureIoTConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected Socket');
end;

procedure TFRMSGCClientIoT.AzureIoTDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected Socket');
end;

procedure TFRMSGCClientIoT.AzureIoTMQTTConnect(Connection: TsgcWSConnection;
  const Session: Boolean; const ReasonCode: Integer; const ReasonName: string;
  const ConnectProperties: TsgcWSMQTTCONNACKProperties);
begin
  DoLog('#connected Azure IoT Broker');
end;

procedure TFRMSGCClientIoT.AzureIoTMQTTDisconnect(Connection: TsgcWSConnection;
  ReasonCode: Integer; const ReasonName: string;
  DisconnectProperties: TsgcWSMQTTDISCONNECTProperties);
begin
  DoLog('#disconnected Azure IoT Broker');
end;

procedure TFRMSGCClientIoT.AzureIoTMQTTPublish(Connection: TsgcWSConnection;
  aTopic, aText: string; PublishProperties: TsgcWSMQTTPublishProperties);
begin
  DoLog('Received Message: ' + aTopic + ' ' + aText);
end;

procedure TFRMSGCClientIoT.AzureIoTMQTTSubscribe(Connection: TsgcWSConnection;
  aPacketIdentifier: Word; aCodes: TsgcWSSUBACKS;
  SubscribeProperties: TsgcWSMQTTSUBACKProperties);
begin
  DoLog('#subscribed');
end;

procedure TFRMSGCClientIoT.AzureIoTMQTTUnSubscribe(Connection: TsgcWSConnection;
  aPacketIdentifier: Word; aCodes: TsgcWSUNSUBACKS;
  UnsubscribeProperties: TsgcWSMQTTUNSUBACKProperties);
begin
  DoLog('#unsubscribed');
end;

procedure TFRMSGCClientIoT.btnAzureConnectClick(Sender: TObject);
begin
  DoInitialize;

  AzureIoT.Active := True;
end;

procedure TFRMSGCClientIoT.btnAzureDisconnectClick(Sender: TObject);
begin
  AzureIoT.Active := False;
end;

procedure TFRMSGCClientIoT.btnAzureFileUploadClick(Sender: TObject);
var
  oDialog: TOpenDialog;
begin
  DoInitialize;

  oDialog := TOpenDialog.Create(nil);
  Try
    if oDialog.Execute then
    begin
      AzureIoT.UploadFile(oDialog.FileName);
      DoLog('#upload file: ' + oDialog.FileName);
    end;
  Finally
    oDialog.Free;
  End;
end;

procedure TFRMSGCClientIoT.btnAzureSendDeviceToCloudClick(Sender: TObject);
begin
  case cboQoSAzure.ItemIndex of
    0:
      AzureIoT.Send_DeviceToCloud(txtPublishMessageAzure.Text, azuIoTQoS0);
    1:
      AzureIoT.Send_DeviceToCloud(txtPublishMessageAzure.Text, azuIoTQoS1);
  end;
end;

procedure TFRMSGCClientIoT.btnAzureSubscribeCloudToDeviceClick(Sender: TObject);
begin
  AzureIoT.Subscribe_CloudToDevice;
end;

procedure TFRMSGCClientIoT.btnAzureSubscribeDeviceTwinsClick(Sender: TObject);
begin
  AzureIoT.Subscribe_DeviceTwins;
end;

procedure TFRMSGCClientIoT.btnAzureUnsubscribeCloudToDeviceClick
  (Sender: TObject);
begin
  AzureIoT.UnSubscribe_CloudToDevice;
end;

procedure TFRMSGCClientIoT.btnAzureUnSubscribeDeviceTwinsClick(Sender: TObject);
begin
  AzureIoT.UnSubscribe_DeviceTwins;
end;

procedure TFRMSGCClientIoT.btnAzureGetDeviceTwinsPropertiesClick
  (Sender: TObject);
begin
  AzureIoT.Get_DeviceTwinsProperties('GetDeviceTwinsProperties');
end;

procedure TFRMSGCClientIoT.btnAzureRespondPublicMethodClick(Sender: TObject);
begin
  AzureIoT.RespondPublicMethod(txtAzureRespondPublicMethodRequestId.Text,
    StrToInt(txtAzureRespondPublicMethodStatus.Text),
    txtAzureRespondPublicMethodText.Text);
end;

procedure TFRMSGCClientIoT.btnAzureSetDeviceTwinsPropertiesClick
  (Sender: TObject);
begin
  AzureIoT.Set_DeviceTwinsProperties('SetDeviceTwinsProperties',
    txtAzureSetDeviceTwinsProperties.Text);
end;

procedure TFRMSGCClientIoT.btnAzureSubscribeDirectMethodClick(Sender: TObject);
begin
  AzureIoT.Subscribe_DirectMethod;
end;

procedure TFRMSGCClientIoT.btnAzureUnSubscribeDirectMethodClick
  (Sender: TObject);
begin
  AzureIoT.UnSubscribe_DirectMethod;
end;

procedure TFRMSGCClientIoT.btnAzureProvisioningDeviceClientRegisterClick
  (Sender: TObject);
var
  oResponse: TsgcIoT_Azure_OperationRegistrationState;
begin
  DoInitialize;

  oResponse := TsgcIoT_Azure_OperationRegistrationState.Create;
  Try
    if AzureIoT.ProvisioningDeviceClient_Register
      (txtAzureProvisioningScopeId.Text,
      txtAzureProvisioningRegistrationId.Text, oResponse) then
      DoLog('#Provisioning Register OK: ' + oResponse.Status + ' Hub: ' +
        oResponse.AssignedHub + ' DeviceId: ' + oResponse.DeviceId)
    else
      DoLog('#Provisioning Register Error: ' + oResponse.Status);
  Finally
    FreeAndNil(oResponse);
  End;
end;

procedure TFRMSGCClientIoT.cboAzureAuthenticationChange(Sender: TObject);
begin
  AzureIoT.SAS.Enabled := False;
  AzureIoT.Certificate.Enabled := False;

  txtAzureSecretKey.Enabled := False;
  txtAzureCertfile.Enabled := False;
  txtAzureKeyFile.Enabled := False;

  case cboAzureAuthentication.ItemIndex of
    0:
      begin
        txtAzureSecretKey.Enabled := True;
        AzureIoT.SAS.Enabled := True;
      end;
    1:
      begin
        txtAzureCertfile.Enabled := True;
        txtAzureKeyFile.Enabled := True;
        AzureIoT.Certificate.Enabled := True;
      end;
  end;
end;

procedure TFRMSGCClientIoT.DoInitialize;
begin
  AzureIoT.Azure.IoTHub := txtAzureIoTHub.Text;
  AzureIoT.Azure.DeviceId := txtAzureDeviceId.Text;

  AzureIoT.Certificate.CertFile := txtAzureCertfile.Text;
  AzureIoT.Certificate.KeyFile := txtAzureKeyFile.Text;
  AzureIoT.Certificate.Password := '';

  AzureIoT.SAS.SecretKey := txtAzureSecretKey.Text;
  AzureIoT.SAS.KeyName := txtAzureKeyName.Text;
end;

```

