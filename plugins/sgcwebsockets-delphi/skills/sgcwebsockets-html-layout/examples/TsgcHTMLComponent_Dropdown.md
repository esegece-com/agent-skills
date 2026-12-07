# TsgcHTMLComponent_Dropdown - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_Dropdown` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Dropdown](../reference/api/TsgcHTMLComponent_Dropdown.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oDrop: TsgcHTMLComponent_Dropdown;

function TWMSPages.BuildUserMenu(const aCtx: TWMSPageCtx): string;
var
  oDrop: TsgcHTMLComponent_Dropdown;
  oItem: TsgcHTMLDropdownItem;
  oWrap: TsgcHTMLContainer;
  oForm: TsgcHTMLForm;
  oBtn: TsgcHTMLButton;
  vName: string;
begin
  vName := aCtx.DisplayName;
  if vName = '' then
    vName := aCtx.Username;

  oWrap := TsgcHTMLContainer.Create('div');
  try
    oWrap.CSSClass := 'd-flex align-items-center gap-2';
    oWrap.AddRaw(TsgcHTMLComponent_Avatar.Build(Copy(UpperCase(vName), 1, 2),
      asSmall, CS_WMS_ACCENT, atOnline));

    oDrop := TsgcHTMLComponent_Dropdown.Create(nil);
    try
      oDrop.DropdownID := 'wmsUserMenu';
      oDrop.ButtonText := vName;
      oDrop.ButtonStyleEnum := bsOutlineSecondary;
      oItem := oDrop.Items.Add;
      oItem.Text := WMSRoleCaption(aCtx.Role);
      oItem.Header := True;
      oItem := oDrop.Items.Add;
      oItem.Text := 'Security and passkeys';
      oItem.Href := '/security';
      oItem := oDrop.Items.Add;
      oItem.Divider := True;
      oWrap.AddRaw(oDrop.HTML);
    finally
      oDrop.Free;
    end;

    // Theme switch + logout are POST forms, so they cannot live inside the
    // Dropdown item collection (which only renders links).
    oForm := TsgcHTMLForm.Create;
    oForm.Method := 'POST';
    oForm.Action := '/theme';
    oForm.CSSClass := 'm-0';
    if SameText(aCtx.Theme, 'dark') then
      oForm.AddHidden('theme', 'light')
    else
      oForm.AddHidden('theme', 'dark');
    oBtn := TsgcHTMLButton.Create('Theme', bsOutlineSecondary);
    oBtn.ButtonType := 'submit';
    oBtn.CSSClass := 'btn-sm';
    oForm.Add(oBtn);
    oWrap.Add(oForm);

    oForm := TsgcHTMLForm.Create;
    oForm.Method := 'POST';
    oForm.Action := '/logout';
    oForm.CSSClass := 'm-0';
    oBtn := TsgcHTMLButton.Create('Sign out', bsOutlineDanger);
    oBtn.ButtonType := 'submit';
    oBtn.CSSClass := 'btn-sm';
    oForm.Add(oBtn);
    oWrap.Add(oForm);

    Result := oWrap.HTML;
  finally
    oWrap.Free;
  end;
end;

```

