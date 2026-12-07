# TsgcFMXNavigationBar - Example

Extracted from `uNavHello.pas` in the **Navigation/FMX/00.QuickStart/01.NavHello** demo: the interface `uses` clause, the `TsgcFMXNavigationBar` instance declarations and the routines that use them.

API reference: [TsgcFMXNavigationBar](../reference/api/TsgcFMXNavigationBar.md)
Source demo: `Navigation/FMX/00.QuickStart/01.NavHello` (file `uNavHello.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.Controls.Presentation, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcNavigation_Model, sgcNavigation_FMX;

    Nav: TsgcFMXNavigationBar;

procedure TfrmNavHello.NavItemClick(Sender: TObject; aItem: TsgcNavigationItem);
begin
  { aItem is the TsgcNavigationItem that was clicked: one entry of
    Nav.Items, with the Caption set in the Object Inspector. A real
    application would show the page of that item here. }
  lblPage.Text := aItem.Caption;
end;

```

