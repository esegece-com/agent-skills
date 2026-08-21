# TsgcGRPCClient - Example

Extracted from `FGRPCClient.pas` in the **21.GRPC/01.GRPC_Client** demo: the interface `uses` clause, the `TsgcGRPCClient` instance declarations and the routines that use them.

API reference: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md)
Source demo: `21.GRPC/01.GRPC_Client` (file `FGRPCClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls, Grids,
  // sgc
  sgcHTTP2_Client, sgcHTTP, sgcGRPC_Types, sgcGRPC_Client,
  sgcGRPC_Interceptors, sgcGRPC_Retry, sgcGRPC_LoadBalancing,
  sgcGRPC_HealthCheck, sgcGRPC_Reflection, sgcGRPC_OpenTelemetry, sgcProtoBuf,
  sgcWebSocket_Types;

    FGRPCClient: TsgcGRPCClient;

procedure TFrmGRPCClient.FormCreate(Sender: TObject);
begin
  FHTTP2Client := nil;
  FGRPCClient := nil;
  FClientStreamId := 0;
  FBidiStreamId := 0;
  FLogInterceptor := nil;
  FTimeoutInterceptor := nil;
  FMetaInterceptor := nil;
  FLoadBalancer := nil;
  FHealthClient := nil;
  FReflectionClient := nil;
end;

procedure TFrmGRPCClient.FormDestroy(Sender: TObject);
begin
  if Assigned(FHTTP2Client) then
  begin
    FHTTP2Client.Active := False;
  end;
  FreeAndNil(FLoadBalancer);
  FreeAndNil(FHealthClient);
  FreeAndNil(FReflectionClient);
  FreeAndNil(FGRPCClient);
  FreeAndNil(FHTTP2Client);
end;

function TFrmGRPCClient.GetGRPCClient: TsgcGRPCClient;
begin
  if not Assigned(FGRPCClient) then
  begin
    FGRPCClient := TsgcGRPCClient.Create(nil);
    FGRPCClient.Client := GetHTTP2Client;
    FGRPCClient.OnGRPCConnect := OnGRPCConnectEvent;
    FGRPCClient.OnGRPCDisconnect := OnGRPCDisconnectEvent;
    FGRPCClient.OnGRPCResponse := OnGRPCResponseEvent;
    FGRPCClient.OnGRPCStreamMessage := OnGRPCStreamMessageEvent;
    FGRPCClient.OnGRPCStreamEnd := OnGRPCStreamEndEvent;
    FGRPCClient.OnGRPCError := OnGRPCErrorEvent;
    FGRPCClient.OnGRPCException := OnGRPCExceptionEvent;
    FGRPCClient.OnGRPCBeforeRequest := OnGRPCBeforeRequestEvent;
  end;
  Result := FGRPCClient;
end;

```

