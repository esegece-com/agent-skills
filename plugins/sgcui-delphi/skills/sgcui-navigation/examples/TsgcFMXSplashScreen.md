# TsgcFMXSplashScreen - Example

Extracted from `frmMain.pas` in the **Navigation/FMX/Dialogs** demo: the interface `uses` clause, the `TsgcFMXSplashScreen` instance declarations and the routines that use them.

API reference: [TsgcFMXSplashScreen](../reference/api/TsgcFMXSplashScreen.md)
Source demo: `Navigation/FMX/Dialogs` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Layouts, FMX.ListBox, FMX.Edit, FMX.Memo,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_ISA101, sgcUICore_Lang,
  sgcNavigation_Dialog, sgcNavigation_Dialog_FMX, sgcNavigation_Busy,
  sgcNavigation_Busy_FMX;

    splMain: TsgcFMXSplashScreen;

procedure TFormMain.btnSplashClick(Sender: TObject);
begin
  splMain.Message := 'Loading the modules';
  splMain.Show;
  // Hide waits MinimumTime since Show, then fades out
  splMain.Hide;
  DoLog('Splash screen: shown');
end;

```

