# TsgcVCLDashboard - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/Basic** demo: the interface `uses` clause, the `TsgcVCLDashboard` instance declarations and the routines that use them.

API reference: [TsgcVCLDashboard](../reference/api/TsgcVCLDashboard.md)
Source demo: `Dashboard/Delphi/Basic` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcDashboard_KPI,
  sgcDashboard_KPI_VCL, sgcDashboard_VCL;

    Dashboard: TsgcVCLDashboard;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
begin
  Dashboard.Theme := aTheme;
  // the toolbar follows the theme too
  sgcUIApplyThemeVCL(pnlTop, aTheme, False);
end;

```

