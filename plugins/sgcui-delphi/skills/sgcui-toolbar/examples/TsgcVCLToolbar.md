# TsgcVCLToolbar - Example

Extracted from `ERP_Main.pas` in the **Suite/Delphi/ERP** demo: the interface `uses` clause, the `TsgcVCLToolbar` instance declarations and the routines that use them.

API reference: [TsgcVCLToolbar](../reference/api/TsgcVCLToolbar.md)
Source demo: `Suite/Delphi/ERP` (file `ERP_Main.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Menus, ImgList, Math, Winapi.Dwmapi, Vcl.Imaging.pngimage,
  System.Generics.Collections,
  // sgc
  sgcUICore_Theme, sgcNavigation_Model, sgcNavigation_VCL, sgcToolbar_Model,
  sgcToolbar_VCL, sgcEditors_Types, sgcEditors_Date, sgcPlanner_DateUtils,
  // demo
  ERP_Module, ERP_Data, ERP_Wizard_NewCustomer;

    Toolbar: TsgcVCLToolbar;

{ ... truncated, see the full demo at Suite/Delphi/ERP/ERP_Main.pas }
```

