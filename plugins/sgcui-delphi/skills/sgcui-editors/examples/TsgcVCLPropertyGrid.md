# TsgcVCLPropertyGrid - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/PropertyGrid** demo: the interface `uses` clause, the `TsgcVCLPropertyGrid` instance declarations and the routines that use them.

API reference: [TsgcVCLPropertyGrid](../reference/api/TsgcVCLPropertyGrid.md)
Source demo: `Editors/Delphi/PropertyGrid` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, ComCtrls,
  // sgc
  sgcUICore_Theme, sgcEditors_VCL, sgcEditors_VCL_Value, sgcEditors_VCL_Color,
  sgcEditors_PropertyGrid, sgcEditors_VCL_PropertyGrid;

    pgMain: TsgcVCLPropertyGrid;

procedure TFormMain.FormDestroy(Sender: TObject);
begin
  pgMain.ClearObjects;
  FSelection.Free;
end;

procedure TFormMain.DoSelect(aSample: TPersistent; aAdd: Boolean);
var
  vObjects: array of TPersistent;
  i: Integer;
begin
{$IFDEF SGC_EDITORS_ADVANCED}
  // Registered: Ctrl+click adds the sample to the selection
  if not aAdd then
    FSelection.Clear;
{$ELSE}
  // Community: the grid inspects one object
  FSelection.Clear;
{$ENDIF}
  if FSelection.IndexOf(aSample) < 0 then
    FSelection.Add(aSample);
  SetLength(vObjects, FSelection.Count);
  for i := 0 to FSelection.Count - 1 do
    vObjects[i] := TPersistent(FSelection[i]);
  pgMain.SelectObjects(vObjects);
end;

procedure TFormMain.cbThemeChange(Sender: TObject);
var
  vTheme: TsgcUITheme;
begin
  case cbTheme.ItemIndex of
    1:
      vTheme := utLight;
    2:
      vTheme := utDark;
    3:
      vTheme := utHighContrast;
  else
    vTheme := utDefault;
  end;
  pgMain.Theme := vTheme;
  spnSample.Theme := vTheme;
  clpSample.Theme := vTheme;
end;

procedure TFormMain.chkReadOnlyClick(Sender: TObject);
begin
  pgMain.ReadOnly := chkReadOnly.Checked;
end;

procedure TFormMain.pgMainGetCustomRows(Sender: TObject; aObject: TObject;
  aRows: TsgcPropertyGridCustomRows);
var
  oControl: TControl;
begin
  // Bounds is not a published property: a custom row, read only
  if aObject is TControl then
  begin
    oControl := TControl(aObject);
    aRows.Add('Bounds', 'Layout', egkText, Format('%d, %d, %d, %d',
      [oControl.Left, oControl.Top, oControl.Width, oControl.Height]), True);
  end;
end;

procedure TFormMain.pgMainPropertyChanged(Sender: TObject;
  aRow: TsgcPropertyGridRow);
begin
  lblStatus.Caption := aRow.Path + ' changed to ' + aRow.Value;
end;

```

