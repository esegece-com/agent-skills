# TsgcFMXPropertyGrid - Example

Extracted from `frmMain.pas` in the **Editors/FMX/PropertyGrid** demo: the interface `uses` clause, the `TsgcFMXPropertyGrid` instance declarations and the routines that use them.

API reference: [TsgcFMXPropertyGrid](../reference/api/TsgcFMXPropertyGrid.md)
Source demo: `Editors/FMX/PropertyGrid` (file `frmMain.pas`)

```pascal
uses
{$IFDEF MSWINDOWS}
  Winapi.Windows,
{$ENDIF}
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Layouts, FMX.ListBox, FMX.Objects, FMX.Edit,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  // sgc
  sgcUICore_Theme, sgcEditors_FMX, sgcEditors_FMX_Value,
  sgcEditors_PropertyGrid, sgcEditors_FMX_PropertyGrid;

    pgMain: TsgcFMXPropertyGrid;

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
end;

procedure TFormMain.chkReadOnlyChange(Sender: TObject);
begin
  pgMain.ReadOnly := chkReadOnly.IsChecked;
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
    aRows.Add('Bounds', 'Layout', egkText, FormatFloat('0',
      oControl.Position.X) + ', ' + FormatFloat('0', oControl.Position.Y) +
      ', ' + FormatFloat('0', oControl.Width) + ', ' + FormatFloat('0',
      oControl.Height), True);
  end;
end;

procedure TFormMain.pgMainPropertyChanged(Sender: TObject;
  aRow: TsgcPropertyGridRow);
begin
  lblStatus.Text := aRow.Path + ' changed to ' + aRow.Value;
end;

```

