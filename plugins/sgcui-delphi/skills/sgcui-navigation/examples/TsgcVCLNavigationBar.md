# TsgcVCLNavigationBar - Example

Extracted from `uNavHello.pas` in the **Navigation/Delphi/00.QuickStart/01.NavHello** demo: the interface `uses` clause, the `TsgcVCLNavigationBar` instance declarations and the routines that use them.

API reference: [TsgcVCLNavigationBar](../reference/api/TsgcVCLNavigationBar.md)
Source demo: `Navigation/Delphi/00.QuickStart/01.NavHello` (file `uNavHello.pas`)

```pascal
uses
  Classes, Controls, Forms, StdCtrls,
  // sgc
  sgcNavigation_Model, sgcNavigation_VCL;

    Nav: TsgcVCLNavigationBar;

procedure TfrmNavHello.NavItemClick(Sender: TObject;
  aItem: TsgcNavigationItem);
begin
  { aItem is the TsgcNavigationItem that was clicked: one entry of
    Nav.Items, with the Caption set in the Object Inspector. A real
    application would show the page of that item here. }
  lblPage.Caption := aItem.Caption;
end;

```

