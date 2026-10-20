# TsgcVCLActionListCommandSource - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/NavigationShell** demo: the interface `uses` clause, the `TsgcVCLActionListCommandSource` instance declarations and the routines that use them.

API reference: [TsgcVCLActionListCommandSource](../reference/api/TsgcVCLActionListCommandSource.md)
Source demo: `Navigation/Delphi/NavigationShell` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ActnList, ImgList,
{$IF CompilerVersion >= 20}
  PngImage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_Commands,
  sgcNavigation_Model, sgcNavigation_VCL, sgcNavigation_Tabs,
  sgcNavigation_Tabs_VCL, sgcNavigation_Palette, sgcNavigation_Palette_VCL,
  sgcToolbar_Ribbon_Model, sgcToolbar_Ribbon_VCL;

    cmdActions: TsgcVCLActionListCommandSource;

```

