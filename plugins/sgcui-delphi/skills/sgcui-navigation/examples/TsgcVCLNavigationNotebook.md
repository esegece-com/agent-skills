# TsgcVCLNavigationNotebook - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/Notebook** demo: the interface `uses` clause, the `TsgcVCLNavigationNotebook` instance declarations and the routines that use them.

API reference: [TsgcVCLNavigationNotebook](../reference/api/TsgcVCLNavigationNotebook.md)
Source demo: `Navigation/Delphi/Notebook` (file `frmMain.pas`)

```pascal
uses
  SysUtils, Classes, Graphics, Controls, Forms, StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcNavigation_Tabs, sgcNavigation_Tabs_VCL;

    Notebook: TsgcVCLNavigationNotebook;

procedure TFormMain.DoShowActivePage;
begin
  if Notebook.ActivePage = nil then
    DoStatus('No active page')
  else
    DoStatus(Format('Active page: %s (%d of %d)', [Notebook.ActivePage.Caption,
      Notebook.ActivePageIndex + 1, Notebook.PageCount]));
end;

procedure TFormMain.rgTabPositionClick(Sender: TObject);
begin
  if rgTabPosition.ItemIndex < 0 then
    Exit;
  // TOvcNotebook.TabOrientation: the tabs on the top, bottom, left or right
  Notebook.TabPosition := TsgcNavigationTabPosition(rgTabPosition.ItemIndex);
  // TabTextOrientation only applies to a strip on the left or right edge
  rgTabTextOrientation.Enabled := Notebook.TabPosition in [ntpLeft, ntpRight];
  DoStatus('TabPosition: ' + rgTabPosition.Items[rgTabPosition.ItemIndex]);
end;

procedure TFormMain.rgTabTextOrientationClick(Sender: TObject);
begin
  if rgTabTextOrientation.ItemIndex < 0 then
    Exit;
  Notebook.TabTextOrientation := TsgcNavigationTabTextOrientation
    (rgTabTextOrientation.ItemIndex);
  DoStatus('TabTextOrientation: ' + rgTabTextOrientation.Items
    [rgTabTextOrientation.ItemIndex]);
end;

procedure TFormMain.chkMultiLineClick(Sender: TObject);
begin
  // TOvcNotebook.TabRowCount: MultiLine wraps the tabs into as many rows
  // as they need
  Notebook.MultiLine := chkMultiLine.Checked;
  if Notebook.MultiLine then
    DoStatus('MultiLine on: add pages or narrow the window to see the rows')
  else
    DoStatus('MultiLine off');
end;

procedure TFormMain.chkPageUsesTabColorClick(Sender: TObject);
begin
  Notebook.PageUsesTabColor := chkPageUsesTabColor.Checked;
end;

procedure TFormMain.chkActiveTabBoldClick(Sender: TObject);
begin
  Notebook.ActiveTabFont.Bold := chkActiveTabBold.Checked;
end;

procedure TFormMain.cbTabHeightChange(Sender: TObject);
begin
  if cbTabHeight.ItemIndex < 0 then
    Exit;
  Notebook.TabHeight := StrToIntDef(cbTabHeight.Items[cbTabHeight.ItemIndex],
    Notebook.TabHeight);
  DoStatus(Format('TabHeight: %d', [Notebook.TabHeight]));
end;

procedure TFormMain.NotebookPageChanging(Sender: TObject;
  aOldIndex, aNewIndex: Integer; var aAllow: Boolean);
begin
  // TOvcNotebook.OnPageChange with AllowChange = False: the Customer page
  // cannot be left while it is locked and Name is empty
  if chkLockCustomer.Checked and (pgCustomer <> nil) and (edtName <> nil) and
    (aOldIndex >= 0) and (aOldIndex < Notebook.PageCount) and
    (Notebook.Pages[aOldIndex] = pgCustomer) and (Trim(edtName.Text) = '') then
  begin
    aAllow := False;
    DoStatus('The Customer page is locked: type a Name before leaving it');
  end;
end;

procedure TFormMain.NotebookPageChange(Sender: TObject);
begin
  DoShowActivePage;
end;

procedure TFormMain.btnAddPageClick(Sender: TObject);
var
  oPage: TsgcVCLNavigationNotebookPage;
  oLabel: TLabel;
begin
  // the only page made in code: create it and assign its Notebook
  Inc(FAddedPages);
  oPage := TsgcVCLNavigationNotebookPage.Create(Self);
  oPage.Caption := Format('Page %d', [FAddedPages]);
  oPage.Notebook := Notebook;
  oLabel := TLabel.Create(oPage);
  oLabel.Parent := oPage;
  oLabel.Left := 24;
  oLabel.Top := 24;
  oLabel.Transparent := True;
  oLabel.Caption := oPage.Caption +
    ' was added at runtime by the Add page button.';
  Notebook.ActivePage := oPage;
end;

procedure TFormMain.btnRemovePageClick(Sender: TObject);
var
  oPage: TsgcVCLNavigationNotebookPage;
  vCaption: string;
begin
  oPage := Notebook.ActivePage;
  if oPage = nil then
  begin
    DoStatus('There is no page to remove');
    Exit;
  end;
  vCaption := oPage.Caption;
  if oPage = pgCustomer then
  begin
    // the lock option works on the Customer page, it goes away with it
    chkLockCustomer.Checked := False;
    chkLockCustomer.Enabled := False;
    pgCustomer := nil;
    edtName := nil;
  end;
  // freeing a page removes it from the notebook and activates the next one
  oPage.Free;
  DoStatus(Format('Page "%s" removed, %d left', [vCaption,
    Notebook.PageCount]));
end;

```

