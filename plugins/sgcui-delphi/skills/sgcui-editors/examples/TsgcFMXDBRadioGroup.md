# TsgcFMXDBRadioGroup - Example

Extracted from `frmMain.pas` in the **Editors/FMX/DataAware** demo: the interface `uses` clause, the `TsgcFMXDBRadioGroup` instance declarations and the routines that use them.

API reference: [TsgcFMXDBRadioGroup](../reference/api/TsgcFMXDBRadioGroup.md)
Source demo: `Editors/FMX/DataAware` (file `frmMain.pas`)

```pascal
uses
  System.Types, System.UITypes, FMX.Types, FMX.Dialogs,
  FMX.Controls.Presentation, FMX.Layouts, FMX.Memo, FMX.ScrollBox,
  FMX.Memo.Types, FMX.Grid.Style, System.Rtti, System.SysUtils,
  System.Variants, System.Classes, FMX.Graphics, FMX.Controls, FMX.Forms,
  FMX.StdCtrls, FMX.Edit, System.Math, Data.DB, FMX.Grid,
  FireDAC.Stan.Intf, FireDAC.Stan.Option, FireDAC.Stan.Param,
  FireDAC.Stan.Error, FireDAC.DatS, FireDAC.Phys.Intf, FireDAC.DApt.Intf,
  FireDAC.Comp.DataSet, FireDAC.Comp.Client,
{$IFDEF MSWINDOWS}Winapi.Windows, {$ENDIF}
{$IFDEF MSWINDOWS}Winapi.Messages, {$ENDIF}
  // sgc
  sgcEditors_Types, sgcEditors_Button, sgcEditors_FMX, sgcEditors_FMX_Date,
  sgcEditors_FMX_Value, sgcEditors_FMX_DB, sgcUICore_Validation_FMX;

    dbrRoom: TsgcFMXDBRadioGroup;

```

