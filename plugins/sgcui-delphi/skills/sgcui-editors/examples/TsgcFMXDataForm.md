# TsgcFMXDataForm - Example

Extracted from `uEditorContactsApp.pas` in the **Editors/FMX/00.QuickStart/05.EditorContactsApp** demo: the interface `uses` clause, the `TsgcFMXDataForm` instance declarations and the routines that use them.

API reference: [TsgcFMXDataForm](../reference/api/TsgcFMXDataForm.md)
Source demo: `Editors/FMX/00.QuickStart/05.EditorContactsApp` (file `uEditorContactsApp.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.StdCtrls, FMX.Controls.Presentation, FMX.Grid.Style,
  FMX.ScrollBox, System.Rtti, System.SysUtils, System.Classes, FMX.Controls,
  FMX.Forms, FMX.Grid, Data.DB,
  FireDAC.Stan.Intf, FireDAC.Stan.Option, FireDAC.Stan.Param,
  FireDAC.Stan.Error, FireDAC.DatS, FireDAC.Phys.Intf, FireDAC.DApt.Intf,
  FireDAC.Comp.DataSet, FireDAC.Comp.Client,
  // sgc
  sgcEditors_Layout, sgcEditors_FMX_Layout, sgcEditors_DataForm,
  sgcEditors_FMX_DataForm;

    dfContact: TsgcFMXDataForm;

```

