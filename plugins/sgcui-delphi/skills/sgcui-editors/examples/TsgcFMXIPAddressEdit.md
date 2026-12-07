# TsgcFMXIPAddressEdit - Example

Extracted from `frmMain.pas` in the **Editors/FMX/IPAddress** demo: the interface `uses` clause, the `TsgcFMXIPAddressEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXIPAddressEdit](../reference/api/TsgcFMXIPAddressEdit.md)
Source demo: `Editors/FMX/IPAddress` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Objects,
  FMX.Layouts, FMX.ListBox, FMX.Graphics, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcEditors_IPAddress, sgcEditors_FMX,
  sgcEditors_FMX_IPAddress;

    FAddress: TsgcFMXIPAddressEdit;
    FMask: TsgcFMXIPAddressEdit;
    FGateway: TsgcFMXIPAddressEdit;
    FDns1: TsgcFMXIPAddressEdit;
    FDns2: TsgcFMXIPAddressEdit;
    FIPv6: TsgcFMXIPAddressEdit;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FCount := 0;
  FCommitted := '(nothing yet)';
  FUpdating := True;
  try
    // IPv4: four octet fields, the IP address is Required
    FAddress := DoAddEdit('IP address', 44, 220, ipmIPv4);
    FAddress.Required := True;
    FMask := DoAddEdit('Subnet mask', 84, 220, ipmIPv4);
    FGateway := DoAddEdit('Default gateway', 124, 220, ipmIPv4);
    FDns1 := DoAddEdit('Preferred DNS server', 164, 220, ipmIPv4);
    FDns2 := DoAddEdit('Alternate DNS server', 204, 220, ipmIPv4);
    // IPv6: one text, written in the canonical form when committed
    FIPv6 := DoAddEdit('IPv6 address', 280, 380, ipmIPv6);
    // everything but the IP address, which shows the Required frame
    FMask.Address := '255.255.255.0';
    FGateway.Address := '192.168.1.1';
    FDns1.Address := '1.1.1.1';
    FDns2.Address := '8.8.8.8';
    FIPv6.Address := '2001:db8::20';
  finally
    FUpdating := False;
  end;
  cbTheme.ItemIndex := 1;
  DoApplyTheme(utLight);
  lblStatus.Text := 'IP address: (empty), IsValid = ' +
    DoBool(FAddress.IsValid) +
    '. Type it, or press Fill sample values.';
end;

function TFormMain.DoAddEdit(const aName: string; aTop, aWidth: Single;
  aMode: TsgcIPAddressMode): TsgcFMXIPAddressEdit;
begin
  Result := TsgcFMXIPAddressEdit.Create(Self);
  Result.Parent := rctCard;
  Result.Mode := aMode;
  Result.SetBounds(200, aTop, aWidth, 28);
  Result.Tag := FCount;
  Result.TabOrder := FCount;
  Result.OnChange := OnEditChange;
  Result.OnExit := OnEditExit;
  FEdits[FCount] := Result;
  FNames[FCount] := aName;
  Inc(FCount);
end;

procedure TFormMain.DoStatus(aEdit: TsgcFMXIPAddressEdit; aCommitted: Boolean);
var
  vText: string;
begin
  vText := aEdit.Address;
  if vText = '' then
    vText := '(empty)';
  if aCommitted then
    FCommitted := FNames[aEdit.Tag] + ' = ' + vText;
  lblStatus.Text := FNames[aEdit.Tag] + ': ' + vText + ', IsValid = ' +
    DoBool(aEdit.IsValid) + '.   Last committed: ' + FCommitted;
end;

procedure TFormMain.btnSampleClick(Sender: TObject);
begin
  // Address set from code: the value is checked and shown at once
  FUpdating := True;
  try
    FAddress.Address := '192.168.1.20';
    FMask.Address := '255.255.255.0';
    FGateway.Address := '192.168.1.1';
    FDns1.Address := '1.1.1.1';
    FDns2.Address := '8.8.8.8';
    FIPv6.Address := '2001:db8:0:1::20';
  finally
    FUpdating := False;
  end;
  DoStatus(FAddress, True);
end;

procedure TFormMain.btnClearClick(Sender: TObject);
var
  i: Integer;
begin
  FUpdating := True;
  try
    for i := 0 to FCount - 1 do
      FEdits[i].Clear;
  finally
    FUpdating := False;
  end;
  lblStatus.Text := 'Every field cleared. IP address IsValid = ' +
    DoBool(FAddress.IsValid) + ', Required shows the error frame.';
end;

procedure TFormMain.OnEditChange(Sender: TObject);
begin
  if FUpdating then
    Exit;
  DoStatus(Sender as TsgcFMXIPAddressEdit, False);
end;

procedure TFormMain.OnEditExit(Sender: TObject);
begin
  // runs after the edit committed its value (Commit on the focus loss)
  DoStatus(Sender as TsgcFMXIPAddressEdit, True);
end;

```

