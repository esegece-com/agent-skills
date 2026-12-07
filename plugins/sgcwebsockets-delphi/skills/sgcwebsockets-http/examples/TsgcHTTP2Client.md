# TsgcHTTP2Client - Example

Extracted from `FHTTP2_Client.pas` in the **20.HTTP_Protocol/01.HTTP2_Server_And_Client** demo: the interface `uses` clause, the `TsgcHTTP2Client` instance declarations and the routines that use them.

API reference: [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)
Source demo: `20.HTTP_Protocol/01.HTTP2_Server_And_Client` (file `FHTTP2_Client.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls,
  sgcIdHTTP, sgcHTTP, sgcHTTP2_Client, sgcBase_Classes, sgcTCP_Classes,
  sgcTCP_Client, sgcHTTP2_Types, sgcIdAuthentication, sgcWebSocket_Classes,
  sgcWebSocket_Classes_Indy, sgcWebSocket_Server, sgcWebSocket,
  sgcBase_Helpers, sgcHTTP2_Frame, sgcWebSocket_Types, Menus, Threading,
  sgcSocket_Classes;

    FClient_Request: TsgcHTTP2Client;
    FClient_Performance: TsgcHTTP2Client;
    FClient_Latency: TsgcHTTP2Client;
    FClient_HTTPBIN: TsgcHTTP2Client;

procedure TFRMHTTP2_Client.btnExecuteRequestClick(Sender: TObject);
var
  oSource: TStringStream;
begin
  if not Assigned(FClient_Request) then
  begin
    FClient_Request := TsgcHTTP2Client.Create(self);
    FClient_Request.TLSOptions.IOHandler := iohNativeTLS;
    FClient_Request.OnHTTP2Connect := OnHTTP2ConnectEvent;
    FClient_Request.OnHTTP2Disconnect := OnHTTP2DisconnectEvent;
    FClient_Request.OnHTTP2Exception := OnHTTP2ExceptionEvent;
    FClient_Request.OnHTTP2Response := OnHTTP2ResponseEvent;
  end;

  // wait the client has disconnected to avoid thread error
  While FClient_Request.Active do
    sleep(1);

  case cboMethod.ItemIndex of
    0:
      begin
        memoResponseBody.Lines.Text := FClient_Request.Get(txtURL.Text);
        memoResponseHeaders.Lines.Text := FClient_Request.Response.Headers.Text;
        FClient_Request.Disconnect;
      end;
    1:
      begin
        oSource := TStringStream.Create(memoRequest.Lines.Text);
        Try
          memoResponseBody.Lines.Text := FClient_Request.Post(txtURL.Text, oSource);
          memoResponseHeaders.Lines.Text := FClient_Request.Response.Headers.Text;
          FClient_Request.Disconnect;
        Finally
          oSource.Free;
          memoRequest.Lines.Clear;
        end;
      end;
    2:
      begin
        oSource := TStringStream.Create(memoRequest.Lines.Text);
        Try
          memoResponseBody.Lines.Text := FClient_Request.Put(txtURL.Text, oSource);
          memoResponseHeaders.Lines.Text := FClient_Request.Response.Headers.Text;
          FClient_Request.Disconnect;
        Finally
          oSource.Free;
          memoRequest.Lines.Clear;
        end;
      end;
    3: FClient_Request.Delete(txtURL.Text);
    4:
      begin
        oSource := TStringStream.Create(memoRequest.Lines.Text);
        Try
          memoResponseBody.Lines.Text := FClient_Request.Patch(txtURL.Text, oSource);
          memoResponseHeaders.Lines.Text := FClient_Request.Response.Headers.Text;
          FClient_Request.Disconnect;
        Finally
          oSource.Free;
          memoRequest.Lines.Clear;
        end;
      end;
  end;

  memoRequest.Lines.Clear;
end;

procedure TFRMHTTP2_Client.DoGoLatencyHTTP2(const aLatency: Integer);
var
  x, y: Integer;
  vCachebust: string;
begin
  imgGophertiles.Picture.Graphic := nil;
  if Assigned(FClient_Latency) then
    FClient_Latency.Active := False;
  FClient_Latency := TsgcHTTP2Client.Create(self);
  FClient_Latency.TLSOptions.IOHandler := iohNativeTLS;
  FClient_Latency.OnHTTP2Response := OnLatencyHTTP2ResponseEvent;
  FClient_Latency.OnHTTP2PendingRequests := OnLatencyHTTP2PendingRequests;
  FClient_Latency.Request.Accept := 'image/*,*/*;q=0.8';
  FClient_Latency.WatchDog.Enabled := True;
  vCacheBust := FormatDateTime('yyyymmddhhnnsszzz', Now);
  for y := 0 to 11 do
  begin
    for x := 0 to 14 do
      FClient_Latency.GetAsync(GetLatencyServerURL + '/gophertiles?x=' + IntToStr(x) + '&y=' + IntToStr(y) + '&cachebust=' + vCachebust + '&latency=' + IntToStr(aLatency));
  end;
end;

procedure TFRMHTTP2_Client.DoTestPerformance;
var
  oHTTP1: THTTP1_Thread;
  i: integer;
begin
  // ... http1
  oHTTP1 := THTTP1_Thread.Create(True);
  oHTTP1.URL := GetPerformanceServerURL;
  oHTTP1.FreeOnTerminate := True;
  oHTTP1.Start;

  // ... http2
  imgHTTP2.Picture.Graphic := nil;
  FreeAndNil(FClient_Performance);
  FClient_Performance := TsgcHTTP2Client.Create(self);
  FClient_Performance.TLSOptions.IOHandler := iohNativeTLS;
  FClient_Performance.OnHTTP2Response := OnPerformanceHTTP2ResponseEvent;
  FClient_Performance.OnHTTP2PendingRequests := OnPerformanceHTTP2PendingRequestsEvent;
  FClient_Performance.Request.Accept := 'image/*,*/*;q=0.8';
  for i := 1 to 100 do
    FClient_Performance.GetAsync(GetPerformanceServerURL + '/demo/img/http_test/h_' + Format('%.2d', [i]) + '.jpg');
end;

function TFRMHTTP2_Client.GetClientHTTPBIN: TsgcHTTP2Client;
begin
  if not Assigned(FClient_HTTPBIN) then
  begin
    FClient_HTTPBIN := TsgcHTTP2Client.Create(self);
    FClient_HTTPBIN.TLSOptions.IOHandler := iohNativeTLS;
    FClient_HTTPBIN.OnHTTP2Response := OnHTTP2HTTPBinResponseEvent;
    FClient_HTTPBIN.OnHTTP2Authorization := OnHTTP2HTTPBINAuthorizationEvent;
  end;
  Result := FClient_HTTPBIN;
end;

procedure TFRMHTTP2_Client.h2specd1Click(Sender: TObject);
var
  oClient: TsgcHTTP2Client;
  i: Integer;
begin
  for i := 30000 to 30056 do
  begin
    oClient := TsgcHTTP2Client.Create(self);
    oClient.TLSOptions.IOHandler := iohNativeTLS;
    Try
      oClient.NotifyEvents := neNoSync;
      oClient.GetAsync('https://127.0.0.1:' + IntToStr(i) + '/');
    Finally
//      oClient.Free;
    End;
  end;
end;

```

