# TsgcVCLSplashScreen - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/Dialogs** demo: the interface `uses` clause, the `TsgcVCLSplashScreen` instance declarations and the routines that use them.

API reference: [TsgcVCLSplashScreen](../reference/api/TsgcVCLSplashScreen.md)
Source demo: `Navigation/Delphi/Dialogs` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_ISA101, sgcUICore_Lang, sgcNavigation_Dialog,
  sgcNavigation_Dialog_VCL, sgcNavigation_Busy, sgcNavigation_Busy_VCL;

    splMain: TsgcVCLSplashScreen;

procedure TFormMain.btnSplashClick(Sender: TObject);
begin
  // Hide waits MinimumTime, then fades the splash out
  splMain.Message := 'Shown again from the button';
  splMain.Show;
  splMain.Hide;
  DoLog('Splash screen: Show, then Hide after MinimumTime.');
end;

```

