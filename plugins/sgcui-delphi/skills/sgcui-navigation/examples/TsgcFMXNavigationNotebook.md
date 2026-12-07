# TsgcFMXNavigationNotebook - Example

Extracted from `frmMain.pas` in the **Navigation/FMX/Notebook** demo: the interface `uses` clause, the `TsgcFMXNavigationNotebook` instance declarations and the routines that use them.

API reference: [TsgcFMXNavigationNotebook](../reference/api/TsgcFMXNavigationNotebook.md)
Source demo: `Navigation/FMX/Notebook` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.Dialogs,
  FMX.StdCtrls, FMX.Edit, FMX.ListBox, FMX.Memo, FMX.Layouts,
  FMX.Controls.Presentation,
  // sgc
  sgcNavigation_Tabs, sgcNavigation_Tabs_FMX;

    Notebook: TsgcFMXNavigationNotebook;

procedure TFormMain.DoShowActivePage;
begin
  if Notebook.ActivePage = nil then
    DoStatus('No active page')
  else
    DoStatus(Format('Active page: %s (%d of %d)', [Notebook.ActivePage.Caption,
      Notebook.ActivePageIndex + 1, Notebook.PageCount]));
end;

procedure TFormMain.rbTabPositionChange(Sender: TObject);
var
  oRadio: TRadioButton;
begin
  // OnChange fires for the button that is unchecked too
  oRadio := Sender as TRadioButton;
  if not DoIsReady or not oRadio.IsChecked then
    Exit;
  // TOvcNotebook.TabOrientation: the tabs on the top, bottom, left or right;
  // the Tag of each radio button is the TsgcNavigationTabPosition value
  Notebook.TabPosition := TsgcNavigationTabPosition(oRadio.Tag);
  // TabTextOrientation only applies to a strip on the left or right edge
  grpTabTextOrientation.Enabled := Notebook.TabPosition in [ntpLeft, ntpRight];
  DoStatus('TabPosition: ' + oRadio.Text);
end;

procedure TFormMain.rbTabTextOrientationChange(Sender: TObject);
var
  oRadio: TRadioButton;
begin
  oRadio := Sender as TRadioButton;
  if not DoIsReady or not oRadio.IsChecked then
    Exit;
  Notebook.TabTextOrientation := TsgcNavigationTabTextOrientation(oRadio.Tag);
  DoStatus('TabTextOrientation: ' + oRadio.Text);
end;

procedure TFormMain.chkMultiLineChange(Sender: TObject);
begin
  if not DoIsReady then
    Exit;
  // TOvcNotebook.TabRowCount: MultiLine wraps the tabs into as many rows
  // as they need
  Notebook.MultiLine := chkMultiLine.IsChecked;
  if Notebook.MultiLine then
    DoStatus('MultiLine on: add pages or narrow the window to see the rows')
  else
    DoStatus('MultiLine off');
end;

procedure TFormMain.chkPageUsesTabColorChange(Sender: TObject);
begin
  if not DoIsReady then
    Exit;
  Notebook.PageUsesTabColor := chkPageUsesTabColor.IsChecked;
end;

procedure TFormMain.chkActiveTabBoldChange(Sender: TObject);
begin
  if not DoIsReady then
    Exit;
  Notebook.ActiveTabFont.Bold := chkActiveTabBold.IsChecked;
end;

procedure TFormMain.cbTabHeightChange(Sender: TObject);
begin
  if not DoIsReady or (cbTabHeight.ItemIndex < 0) then
    Exit;
  Notebook.TabHeight := StrToIntDef(cbTabHeight.Items[cbTabHeight.ItemIndex],
    Notebook.TabHeight);
  DoStatus(Format('TabHeight: %d', [Notebook.TabHeight]));
end;

procedure TFormMain.NotebookPageChanging(Sender: TObject;
  aOldIndex, aNewIndex: Integer; var aAllow: Boolean);
begin
  if not DoIsReady then
    Exit;
  // TOvcNotebook.OnPageChange with AllowChange = False: the Customer page
  // cannot be left while it is locked and Name is empty
  if chkLockCustomer.IsChecked and (pgCustomer <> nil) and (edtName <> nil) and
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
  oPage: TsgcFMXNavigationNotebookPage;
  oLabel: TLabel;
begin
  // the only page made in code: create it and assign its Notebook
  Inc(FAddedPages);
  oPage := TsgcFMXNavigationNotebookPage.Create(Self);
  oPage.Caption := Format('Page %d', [FAddedPages]);
  oPage.Notebook := Notebook;
  oLabel := TLabel.Create(oPage);
  oLabel.Parent := oPage;
  oLabel.Position.X := 24;
  oLabel.Position.Y := 24;
  oLabel.Width := 460;
  oLabel.Text := oPage.Caption + ' was added at runtime by the Add page button.';
  Notebook.ActivePage := oPage;
end;

procedure TFormMain.btnRemovePageClick(Sender: TObject);
var
  oPage: TsgcFMXNavigationNotebookPage;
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
    chkLockCustomer.IsChecked := False;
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

