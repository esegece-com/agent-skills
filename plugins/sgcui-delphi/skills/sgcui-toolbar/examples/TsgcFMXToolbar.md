# TsgcFMXToolbar - Example

Extracted from `ERP_Main.pas` in the **Suite/FMX/ERP** demo: the interface `uses` clause, the `TsgcFMXToolbar` instance declarations and the routines that use them.

API reference: [TsgcFMXToolbar](../reference/api/TsgcFMXToolbar.md)
Source demo: `Suite/FMX/ERP` (file `ERP_Main.pas`)

```pascal
uses
{$IFDEF MSWINDOWS}Winapi.Windows, Winapi.Messages, {$ENDIF}
  System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Controls.Presentation, FMX.Edit, FMX.Objects, System.ImageList,
  System.SysUtils, System.Classes, FMX.Graphics, FMX.Controls, FMX.Forms,
  FMX.Dialogs, FMX.StdCtrls, FMX.Menus, FMX.ImgList, FMX.MultiResBitmap,
  System.Math,
  System.Generics.Collections, ERP_Module, ERP_Data, ERP_Wizard_NewCustomer,
  // sgc
  sgcUICore_Font,
  sgcUICore_Theme, sgcNavigation_Model, sgcNavigation_FMX, sgcToolbar_Model,
  sgcToolbar_FMX, sgcEditors_Types, sgcEditors_Date, sgcPlanner_DateUtils;

    Toolbar: TsgcFMXToolbar;

{ ... truncated, see the full demo at Suite/FMX/ERP/ERP_Main.pas }
```

