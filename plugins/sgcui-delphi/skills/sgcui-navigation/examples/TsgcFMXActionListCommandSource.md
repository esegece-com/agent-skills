# TsgcFMXActionListCommandSource - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/DockingShellFMX** demo: the interface `uses` clause, the `TsgcFMXActionListCommandSource` instance declarations and the routines that use them.

API reference: [TsgcFMXActionListCommandSource](../reference/api/TsgcFMXActionListCommandSource.md)
Source demo: `Navigation/Delphi/DockingShellFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Actions, System.IOUtils,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Objects, FMX.Layouts, FMX.ActnList, FMX.Memo, FMX.ListBox,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_Commands,
  sgcNavigation_Model, sgcNavigation_FMX, sgcNavigation_Tabs,
  sgcNavigation_Dock, sgcNavigation_Dock_FMX, sgcNavigation_Palette,
  sgcNavigation_Palette_FMX;

    cmdActions: TsgcFMXActionListCommandSource;

```

