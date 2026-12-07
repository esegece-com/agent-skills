# TsgcVCLIPAddressEdit - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/IPAddress** demo: the interface `uses` clause, the `TsgcVCLIPAddressEdit` instance declarations and the routines that use them.

API reference: [TsgcVCLIPAddressEdit](../reference/api/TsgcVCLIPAddressEdit.md)
Source demo: `Editors/Delphi/IPAddress` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_IPAddress, sgcEditors_VCL,
  sgcEditors_VCL_IPAddress;

    FAddress: TsgcVCLIPAddressEdit;
    FMask: TsgcVCLIPAddressEdit;
    FGateway: TsgcVCLIPAddressEdit;
    FDns1: TsgcVCLIPAddressEdit;
    FDns2: TsgcVCLIPAddressEdit;
    FIPv6: TsgcVCLIPAddressEdit;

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
  lblStatus.Caption := 'IP address: (empty), IsValid = ' +
    DoBool(FAddress.IsValid) +
    '. Type it, or press Fill sample values.';
end;

function TFormMain.DoAddEdit(const aName: string; aTop, aWidth: Integer;
  aMode: TsgcIPAddressMode): TsgcVCLIPAddressEdit;
begin
  Result := TsgcVCLIPAddressEdit.Create(Self);
  Result.Parent := pnlCard;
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

procedure TFormMain.DoStatus(aEdit: TsgcVCLIPAddressEdit; aCommitted: Boolean);
var
  vText: string;
begin
  vText := aEdit.Address;
  if vText = '' then
    vText := '(empty)';
  if aCommitted then
    FCommitted := FNames[aEdit.Tag] + ' = ' + vText;
  lblStatus.Caption := FNames[aEdit.Tag] + ': ' + vText + ', IsValid = ' +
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
  lblStatus.Caption := 'Every field cleared. IP address IsValid = ' +
    DoBool(FAddress.IsValid) + ', Required shows the error frame.';
end;

procedure TFormMain.OnEditChange(Sender: TObject);
begin
  if FUpdating then
    Exit;
  DoStatus(Sender as TsgcVCLIPAddressEdit, False);
end;

procedure TFormMain.OnEditExit(Sender: TObject);
begin
  // runs after the edit committed its value (Commit on the focus loss)
  DoStatus(Sender as TsgcVCLIPAddressEdit, True);
end;

```

