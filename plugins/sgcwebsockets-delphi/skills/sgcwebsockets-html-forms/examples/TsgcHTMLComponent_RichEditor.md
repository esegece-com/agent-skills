# TsgcHTMLComponent_RichEditor - Example

Extracted from `sgcWorkbenchDemo_Pages.pas` in the **60.HTML/01.RunTime/27.Workbench** demo: the interface `uses` clause, the `TsgcHTMLComponent_RichEditor` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_RichEditor](../reference/api/TsgcHTMLComponent_RichEditor.md)
Source demo: `60.HTML/01.RunTime/27.Workbench` (file `sgcWorkbenchDemo_Pages.pas`)

```pascal
uses
  SysUtils, Classes, SyncObjs,
  // sgc
  sgcHTML_Enums, sgcHTML_Component, sgcHTML_Component_Site,
  sgcHTML_Template_Bootstrap, sgcHTML_Component_FileUpload,
  sgcHTML_Component_RichEditor, sgcHTML_Component_Diagram,
  sgcHTML_Component_Map, sgcHTML_Component_Grid,
  sgcHTML_Component_ContextMenu;

    FRichEditor1: TsgcHTMLComponent_RichEditor;

destructor TsgcWorkbenchDemoPages.Destroy;
begin
  // unregister from the engine before the components are freed
  SetHTMXEngine(nil);
  // the linked components go after the ones that reference them
  FreeAndNil(FRichEditor1);
  FreeAndNil(FImageUpload1);
  FreeAndNil(FFileUpload1);
  FreeAndNil(FGrid1);
  FreeAndNil(FGridMenu1);
  FreeAndNil(FDiagram1);
  FreeAndNil(FMap1);
  FreeAndNil(FActions1);
  FreeAndNil(FLock);
  inherited Destroy;
end;

procedure TsgcWorkbenchDemoPages.CreateEditor;
begin
  FRichEditor1 := TsgcHTMLComponent_RichEditor.Create(Self);
  FRichEditor1.Name := 'RichEditor1';
  FRichEditor1.EditorID := 'wbEditor';
  // the hidden input wbEditor_input, posted by the Save button
  FRichEditor1.ElementName := 'content';
  FRichEditor1.Toolbar := rtStandard;
  FRichEditor1.CSSHeight := '240px';
  FRichEditor1.Placeholder := 'Write a note, type @ to mention someone';
  FRichEditor1.ImageUpload := FImageUpload1;
  FRichEditor1.MaxLength := 1000;
  // the static mentions, filtered in the browser and on the server
  FRichEditor1.Mentions.Add('laura=Laura Diaz');
  FRichEditor1.Mentions.Add('marc=Marc Puig');
  FRichEditor1.Mentions.Add('ana=Ana Ruiz');
  FRichEditor1.Mentions.Add('peter=Peter Brown');
  FRichEditor1.OnMentionSearch := DoMentionSearch;
  FRichEditor1.Content := '<p>Welcome to the <strong>workbench</strong>. ' +
    'Type <em>@</em> to mention a teammate.</p>';
end;

procedure TsgcWorkbenchDemoPages.SetHTMXEngine(const Value: TComponent);
begin
  FHTMXEngine := Value;
  if Assigned(FActions1) then
    FActions1.HTMXEngine := Value;
  if Assigned(FFileUpload1) then
    FFileUpload1.HTMXEngine := Value;
  if Assigned(FImageUpload1) then
    FImageUpload1.HTMXEngine := Value;
  if Assigned(FRichEditor1) then
    FRichEditor1.HTMXEngine := Value;
  if Assigned(FDiagram1) then
    FDiagram1.HTMXEngine := Value;
  if Assigned(FMap1) then
    FMap1.HTMXEngine := Value;
  if Assigned(FGridMenu1) then
    FGridMenu1.HTMXEngine := Value;
  if Assigned(FGrid1) then
    FGrid1.HTMXEngine := Value;
end;

function TsgcWorkbenchDemoPages.BuildSavedHTML(aOOB: Boolean): string;
begin
  // called inside FLock
  if FSavedHTML = '' then
    Result := '<p class="small text-muted mb-0">Press Save: the server ' +
      'sanitizes the note with GetSanitizedValue and shows it here.</p>'
  else
    Result := '<p class="small mb-1"><b>Stored HTML</b> (' +
      IntToStr(FRichEditor1.GetPlainTextLength(FSavedHTML)) +
      ' characters)</p><pre class="small border rounded p-2 bg-light" ' +
      'style="white-space:pre-wrap">' + sgcHTMLEncode(FSavedHTML) +
      '</pre><p class="small mb-1"><b>Preview</b></p><div class="border ' +
      'rounded p-2">' + FSavedHTML + '</div>';
  Result := '<div id="' + CS_SAVED_ID + '"' + OOBAttr(aOOB) + '>' + Result
    + '</div>';
end;

procedure TsgcWorkbenchDemoPages.DoAction(Sender: TObject; const aEvent: string;
  const aParams: TStrings; var aResponse: string);
var
  vHTML: string;
  oBus: TsgcHTMLMapMarker;
begin
  if aEvent = 'uploads' then
    aResponse := BuildUploadsHTML(True)
  else if aEvent = 'save' then
  begin
    // the posted HTML is never trusted: GetSanitizedValue keeps only the
    // tags and attributes the editor produces
    vHTML := FRichEditor1.GetSanitizedValue(aParams.Values['content']);
    if Trim(vHTML) = '' then
      aResponse := '<div id="' + CS_SAVED_ID + '" hx-swap-oob="true">' +
        '<p class="small text-danger mb-0">Type something in the editor ' +
        'first.</p></div>'
    else if not FRichEditor1.IsWithinMaxLength(vHTML) then
      aResponse := '<div id="' + CS_SAVED_ID + '" hx-swap-oob="true">' +
        '<p class="small text-danger mb-0">' +
        sgcHTMLEncode(FRichEditor1.GetMaxLengthError) + '</p></div>'
    else
    begin
      FLock.Acquire;
      try
        // the saved note is also the content of the editor for the next
        // visitor
        FSavedHTML := vHTML;
        FRichEditor1.Content := vHTML;
        aResponse := BuildSavedHTML(True);
      finally
        FLock.Release;
      end;
    end;
  end
  else if aEvent = 'movebus' then
  begin
    FLock.Acquire;
    try
      FBusStop := (FBusStop + 1) mod CN_BUS_STOPS;
      oBus := GetBusMarker;
      if Assigned(oBus) then
      begin
        // the model, for the pages rendered later
        oBus.Latitude := CA_BUS_LAT[FBusStop];
        oBus.Longitude := CA_BUS_LNG[FBusStop];
      end;
      // the open pages: the marker moves and the status follows
      vHTML := FMap1.GetMarkerMoveFragmentHTML(CS_BUS_ID, CA_BUS_LAT[FBusStop],
        CA_BUS_LNG[FBusStop]) + GetMapStatusHTML(True);
    finally
      FLock.Release;
    end;
    Broadcast(vHTML);
{$IFNDEF SGC_EDT_PRO}
    // no WebSocket below the Professional edition: only the author sees it
    aResponse := vHTML;
{$ENDIF}
  end;
end;

function TsgcWorkbenchDemoPages.BuildEditorBody: string;
var
  vEditor, vSaved, vContent, vTry: string;
begin
  FLock.Acquire;
  try
    vEditor := FRichEditor1.HTML;
    vSaved := BuildSavedHTML(False);
  finally
    FLock.Release;
  end;
  // ImageUpload1 is hidden: the image button of the toolbar uses it
  vContent := Card('Note', vEditor + '<div class="mt-3">' +
    FActions1.GetButtonHTML('save', 'Save', 'btn btn-primary',
    '#wbEditor_input') + '</div><div class="d-none">' + FImageUpload1.HTML +
    '</div>', ' mb-4') + Card('Saved on the server', vSaved, '');
  vTry := '<ul class="mb-0"><li>Type <b>@a</b> and pick a person; type ' +
    '<b>@sup</b>: the Support team comes from the server.</li><li>Press ' +
    'the image button and choose a picture: it is uploaded and inserted.' +
    '</li><li>Paste a long text: the counter stops at 1000 characters.</li>' +
    '<li>Press <b>Save</b> and compare the stored HTML.</li></ul>';
  Result := WrapBody('Rich editor', 'RichEditor1 uses the standard toolbar, ' +
    'uploads its images through a hidden FileUpload, searches mentions on ' +
    'the server and limits the text to 1000 characters.', vContent, vTry);
end;

{ ... truncated, see the full demo at 60.HTML/01.RunTime/27.Workbench/sgcWorkbenchDemo_Pages.pas }
```

