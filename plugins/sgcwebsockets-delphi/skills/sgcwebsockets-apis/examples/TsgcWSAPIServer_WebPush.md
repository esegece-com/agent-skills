# TsgcWSAPIServer_WebPush - Example

Extracted from `FWebPush_Server.pas` in the **20.HTTP_Protocol/11.WebPush_Notifications** demo: the interface `uses` clause, the `TsgcWSAPIServer_WebPush` instance declarations and the routines that use them.

API reference: [TsgcWSAPIServer_WebPush](../reference/api/TsgcWSAPIServer_WebPush.md)
Source demo: `20.HTTP_Protocol/11.WebPush_Notifications` (file `FWebPush_Server.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, StrUtils,
  // indy
  IdContext,
  // sgc
  sgcBase_Classes, sgcTCP_Classes, sgcHTTP_Server,
  sgcIdCustomHTTPServer, sgcSocket_Classes, sgcHTTP_Classes, sgcHTTP,
  sgcWebSocket_Server_API_WebPush, sgcWebSocket_Server_APIs,
  sgcHTTP_API_WebPush;

    WebPushServer: TsgcWSAPIServer_WebPush;

procedure TFRMWebPushServer.btnBroadcastClick(Sender: TObject);
var
  oMessage: TsgcWebPushMessage;
begin
  oMessage := TsgcWebPushMessage.Create;
  Try
    oMessage.Title := 'eSeGeCe Notification';
    oMessage.Body := txtBody.Text;
    oMessage.Icon := 'https://www.esegece.com/images/esegece_logo_small.png';
    oMessage.Url := 'https://www.esegece.com';

    WebPushServer.BroadcastNotification(oMessage);
  Finally
    sgcFree(oMessage);
  End;
end;

procedure TFRMWebPushServer.FormCreate(Sender: TObject);
var
  i: Integer;
  oList: TStringList;
  oSubscription: TsgcHTTP_API_WebPush_PushSubscription;
begin
  if FileExists('subscriptions.txt') then
  begin
    Subscriptions.LoadFromFile('subscriptions.txt');

    for i := 0 to Subscriptions.Count - 1 do
    begin
      oList := TStringList.Create;
      Try
        oList.Delimiter := Chr(9);
        oList.StrictDelimiter := True;
        oList.DelimitedText := Subscriptions[i];

        if oList.Count = 3 then
        begin
          oSubscription := TsgcHTTP_API_WebPush_PushSubscription.Create;
          Try
            oSubscription.Endpoint := oList[0];
            oSubscription.PublicKey := oList[1];
            oSubscription.AuthSecret := oList[2];

            WebPushServer.Subscriptions.AddSubscription(oSubscription)
          Finally
            sgcFree(oSubscription);
          End;
        end;
      Finally
        sgcFree(oList);
      End;
    end;
  end;

  btnStart.Click;
end;

procedure TFRMWebPushServer.btnStartClick(Sender: TObject);
begin
  // ... webpush config
  WebPushServer.WebPush.VAPID.PEM.PrivateKey.Text :=
    memoPEMPrivateKey.Lines.Text;
  WebPushServer.WebPush.VAPID.DER.PublicKey := txtDERPublicKey.Text;
  WebPushServer.WebPush.VAPID.DER.PrivateKey := txtDERPrivateKey.Text;

  // ... bindings
  Server.Port := StrToInt(txtDefaultPort.Text);
  Server.Bindings.Clear;
  With Server.Bindings.Add do
  begin
    Port := StrToInt(txtDefaultPort.Text);
    IP := txtHost.Text;
  end;

  // ... active
  Server.Active := True;
end;

procedure TFRMWebPushServer.DoOpenBrowser(const aBrowserName: string);
var
  vHTTP, vPort: string;
begin
  vHTTP := 'http';
  vPort := txtDefaultPort.Text;

{$IFDEF UNICODE}
  ShellExecute(Application.Handle, 'open', PWideChar(aBrowserName),
    PWideChar(vHTTP + '://' + txtHost.Text + ':' + vPort +
    WebPushServer.WebPush.Endpoints.Home.Endpoint), '', 0);
{$ELSE}
  ShellExecute(Application.Handle, 'open', PAnsiChar(aBrowserName),
    PAnsiChar(vHTTP + '://' + txtHost.Text + ':' + vPort +
    WebPushServer.WebPush.Endpoints.Home.Endpoint), '', 0);
{$ENDIF}
end;

procedure TFRMWebPushServer.WebPushServerWebPushSubscription(Sender: TObject;
aSubscription: TsgcHTTP_API_WebPush_PushSubscription;
var ResponseCode: Integer);
var
  oMessage: TsgcWebPushMessage;
begin
  if Subscriptions.AddSubscription(aSubscription) then
  begin
    Subscriptions.SaveToFile('subscriptions.txt');
    oMessage := TsgcWebPushMessage.Create;
    Try
      oMessage.Title := 'eSeGeCe Notification';
      oMessage.Body := 'Subscription Successfully Registered!!!';
      oMessage.Icon := 'https://www.esegece.com/images/esegece_logo_small.png';
      oMessage.Url := 'https://www.esegece.com';

      WebPushServer.SendNotification(aSubscription, oMessage);
    Finally
      sgcFree(oMessage);
    End;
  end;
end;

procedure TFRMWebPushServer.WebPushServerWebPushUnsubscription(Sender: TObject;
aSubscription: TsgcHTTP_API_WebPush_PushSubscription;
var ResponseCode: Integer);
begin
  Subscriptions.RemoveSubscription(aSubscription);
  Subscriptions.SaveToFile('subscriptions.txt');
end;

```

