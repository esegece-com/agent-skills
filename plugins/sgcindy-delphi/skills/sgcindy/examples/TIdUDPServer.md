# TIdUDPServer - Example

Extracted from `fUDPClientServer.pas` in the **UDPClientServer** demo: the interface `uses` clause, the `TIdUDPServer` instance declarations and the routines that use them.

API reference: [TIdUDPServer](../reference/api/TIdUDPServer.md)
Source demo: `UDPClientServer` (file `fUDPClientServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls,
  IdBaseComponent, IdComponent, IdUDPBase, IdUDPClient, IdUDPServer,
  IdGlobal, IdSocketHandle;

    FUDPServer: TIdUDPServer;

procedure TfrmUDPClientServer.FormCreate(Sender: TObject);
begin
  FUDPServer := TIdUDPServer.Create(nil);
  FUDPServer.OnUDPRead := OnUDPRead;

  FUDPClient := TIdUDPClient.Create(nil);
end;

procedure TfrmUDPClientServer.FormDestroy(Sender: TObject);
begin
  FUDPClient.Free;
  FUDPServer.Active := False;
  FUDPServer.Free;
end;

procedure TfrmUDPClientServer.btnStartServerClick(Sender: TObject);
begin
  try
    FUDPServer.DefaultPort := StrToInt(txtServerPort.Text);
    FUDPServer.Active := True;
    DoLog('Server started on port ' + txtServerPort.Text);
  except
    on E: Exception do
      DoLog('Error starting server: ' + E.Message);
  end;
end;

procedure TfrmUDPClientServer.btnStopServerClick(Sender: TObject);
begin
  try
    FUDPServer.Active := False;
    DoLog('Server stopped');
  except
    on E: Exception do
      DoLog('Error stopping server: ' + E.Message);
  end;
end;

```

