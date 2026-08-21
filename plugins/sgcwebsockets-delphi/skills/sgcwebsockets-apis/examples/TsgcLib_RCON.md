# TsgcLib_RCON - Example

Extracted from `FRCON.pas` in the **50.Other/02.RCON** demo: the interface `uses` clause, the `TsgcLib_RCON` instance declarations and the routines that use them.

API reference: [TsgcLib_RCON](../reference/api/TsgcLib_RCON.md)
Source demo: `50.Other/02.RCON` (file `FRCON.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, sgcBase_Classes, sgcLib_RCON_Client,
  sgcLibs;

    RCON: TsgcLib_RCON;

procedure TFRMRCON.btnConnectClick(Sender: TObject);
begin
  RCON.RCON_Options.Host := txtHost.text;
  RCON.RCON_Options.Port := StrToInt(txtPort.text);
  RCON.RCON_Options.Password := txtPassword.text;

  RCON.Active := True;
end;

procedure TFRMRCON.btnDisconnectClick(Sender: TObject);
begin
  RCON.Active := False;
end;

procedure TFRMRCON.btnExecCommandClick(Sender: TObject);
begin
  RCON.ExecCommand(txtCommand.Text);
end;

procedure TFRMRCON.RCONAuthenticate(Sender: TObject; Authenticated: Boolean;
    const aPacket: TsgcRCON_Packet);
begin
  if Authenticated then
    DoLog('#authenticated')
  else
    DoLog('#not authenticated');
end;

procedure TFRMRCON.RCONConnect(Sender: TObject);
begin
  DoLog('#connected');
end;

procedure TFRMRCON.RCONDisconnect(Sender: TObject);
begin
  DoLog('#disconnected');
end;

procedure TFRMRCON.RCONException(Sender: TObject; E: Exception);
begin
  DoLog('#exception: ' + E.message);
end;

procedure TFRMRCON.RCONResponse(Sender: TObject; const aResponse: string; const
    aPacket: TsgcRCON_Packet);
begin
  DoLog(aResponse);
end;

```

