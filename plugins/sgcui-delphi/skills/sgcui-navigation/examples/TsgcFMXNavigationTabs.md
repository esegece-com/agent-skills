# TsgcFMXNavigationTabs - Example

Extracted from `uNavDocTabs.pas` in the **Navigation/FMX/00.QuickStart/03.NavDocTabs** demo: the interface `uses` clause, the `TsgcFMXNavigationTabs` instance declarations and the routines that use them.

API reference: [TsgcFMXNavigationTabs](../reference/api/TsgcFMXNavigationTabs.md)
Source demo: `Navigation/FMX/00.QuickStart/03.NavDocTabs` (file `uNavDocTabs.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.Controls.Presentation, FMX.Memo, FMX.ScrollBox,
  FMX.Memo.Types, System.SysUtils, System.Classes, FMX.Controls, FMX.Forms,
  FMX.StdCtrls,
  // sgc
  sgcNavigation_Tabs, sgcNavigation_Tabs_FMX;

    Tabs: TsgcFMXNavigationTabs;

procedure TfrmNavDocTabs.TabsTabChange(Sender: TObject);
begin
  if Tabs.ActiveIndex >= 0 then
    lblStatus.Text := 'Active tab: ' + Tabs.Tabs[Tabs.ActiveIndex].Caption +
      '   (' + IntToStr(Tabs.Tabs.Count) + ' open)';
end;

procedure TfrmNavDocTabs.TabsNewTab(Sender: TObject);
var
  oMemo: TMemo;
  oTab: TsgcNavigationTab;
begin
  { the page of the new tab: a memo created in code, like the three of the
    FMX }
  oMemo := TMemo.Create(Self);
  oMemo.Parent := Self;
  oMemo.Align := TAlignLayout.Client;
  begin
  end;
  begin
  end;
  oMemo.OnChange := MemoChange;

  Inc(FCount);
  oTab := Tabs.Tabs.AddTab('Untitled ' + IntToStr(FCount));
  oTab.Control := oMemo;
  { activating the tab shows its memo and fires OnTabChange }
  Tabs.ActiveIndex := oTab.Index;
  oMemo.SetFocus;
end;

procedure TfrmNavDocTabs.TabsTabClose(Sender: TObject; aIndex: Integer;
  var aAllow: Boolean);
var
  oControl: TComponent;
begin
  { keep at least one document open }
  aAllow := Tabs.Tabs.Count > 1;
  if not aAllow then
  begin
    lblStatus.Text := 'The last tab stays open.';
    Exit;
  end;
  { the strip removes the tab, the memo of the tab is freed here }
  oControl := Tabs.Tabs[aIndex].Control;
  Tabs.Tabs[aIndex].Control := nil;
  oControl.Free;
end;

procedure TfrmNavDocTabs.MemoChange(Sender: TObject);
var
  i: Integer;
begin
  { the memo that changed is the Control of one tab: mark that tab }
  for i := 0 to Tabs.Tabs.Count - 1 do
    if Tabs.Tabs[i].Control = Sender then
      Tabs.Tabs[i].Modified := True;
end;

```

