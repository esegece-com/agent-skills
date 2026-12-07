---
name: sgcui-richedit
description: Use for the eSeGeCe sgcRichEdit rich text editor in Delphi or C++Builder: TsgcVCLRichEdit and the data-aware TsgcVCLDBRichEdit.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcRichEdit

sgcRichEdit is a rich text editor control for VCL and FireMonkey with its own
document model, layout and font engine. It reads and writes native JSON,
HTML, RTF, Markdown and plain text, exports DOCX, PDF and PNG, and prints
with page breaks. Data-aware versions edit a document stored in a database
field.

## When to use this skill

- Put a word processor style editor in a form: fonts, styles, lists,
  tables, images, links, find and replace, undo and redo
- Load and save HTML, RTF, Markdown, plain text or the native JSON format
- Export a document to DOCX, PDF (tagged by default) or PNG pages
- Edit a memo or BLOB field in place with a data-aware control
- Build or convert documents with no control, for example RTF to PDF on a
  server
- Drive the editor from toolbar buttons, actions or code commands

For PDF files that are not rich text documents, load `sgcui-pdf`. For
banded reports with data, load `sgcui-reports`, whose rich text items use
their own markup.

## Install and uses clause

sgcRichEdit needs sgcUICore, and PDF export needs sgcPDF with the sgcUIPDF
bridge. The readers and writers register themselves when their unit is
linked; the controls always link JSON, plain text, HTML and RTF. List the
other formats you use:

```pascal
uses
  sgcRichEdit_Types, sgcRichEdit_Formats, sgcRichEdit_Commands,
  sgcRichEdit_VCL, sgcRichEdit_Markdown, sgcRichEdit_DOCX,
  sgcUIPDF_Export;
```

FireMonkey uses `sgcRichEdit_FMX`; the data-aware controls are in
`sgcRichEdit_VCL_DB` and `sgcRichEdit_FMX_DB`, with their field encoding
enumeration in `sgcRichEdit_Data`.

## Before you start, ask the developer

1. **Which format is stored?** Native JSON keeps everything. HTML, RTF and
   Markdown are for exchange; DOCX and PDF are export only.
2. **VCL or FireMonkey?** VCL runs on Delphi 7 to 13, FireMonkey needs XE6.
   The framework neutral model and exports also build on Linux64 (10.2+).
3. **Is there a database field?** Use the DB control and set `FieldFormat`
   to the format the field holds.
4. **Is PDF export needed?** Then `sgcUIPDF_Export` must be in a uses clause.
5. **Which fonts?** The editor draws with its own font engine and reads
   TrueType outlines only. On Linux servers ship the fonts.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLRichEdit` | VCL editor control |
| `TsgcVCLDBRichEdit` | VCL editor bound to a field through DataSource and DataField |
| `TsgcFMXRichEdit` | FireMonkey editor control, with `TouchMode` for touch screens |
| `TsgcFMXDBRichEdit` | FireMonkey data-aware editor |

`TsgcRichDocument` (unit `sgcRichEdit_Model`) is the document every control
edits, also usable on its own. The VCL and FMX actions live in
`sgcRichEdit_VCL_Actions` and `sgcRichEdit_FMX_Actions`.

## Quickstart, VCL

```pascal
procedure TForm1.SetupEditor;
begin
  FEditor := TsgcVCLRichEdit.Create(Self);
  FEditor.Parent := Self;
  FEditor.Align := alClient;
  FEditor.LoadFromString('<h1>Welcome</h1><p>This is <b>rich</b> text.</p>',
    refHTML);
  FEditor.OnChange := EditorChange;
end;

procedure TForm1.BoldClick(Sender: TObject);
begin
  // toggles bold on the selection, or on the next typed text
  FEditor.ExecuteCommand(recBold);
end;

procedure TForm1.SaveClick(Sender: TObject);
begin
  FEditor.SaveToFile('notes.rtf', refRTF);
  FEditor.SaveToFile('notes.docx', refDOCX); // export only
  FEditor.ExportToPDF('notes.pdf'); // needs sgcUIPDF_Export in the uses
  FEditor.Modified := False;
end;
```

## Quickstart, FireMonkey

```pascal
FEditor := TsgcFMXRichEdit.Create(Self);
FEditor.Parent := Self;
FEditor.Align := TAlignLayout.Client;
FEditor.TouchMode := True; // selection handles on touch screens
// FMX has no LoadFromString: load a file or a stream
FEditor.LoadFromFile('welcome.md', refMarkdown);
FEditor.ExecuteCommand(recBold);
FEditor.SaveToFile('notes.md', refMarkdown);
FEditor.ExportToPDF('notes.pdf');
```

## A note field in a database

```pascal
FNotes := TsgcVCLDBRichEdit.Create(Self);
FNotes.Parent := Self;
FNotes.Align := alBottom;
FNotes.DataSource := aDataSource;
FNotes.DataField := 'NOTES';
FNotes.FieldFormat := refRTF; // the format the field is stored in
FNotes.FieldEncoding := rfeAuto;
```

The document is written to the field once, when the control loses the focus
or the dataset posts, not on every key stroke. Escape reloads the field and
discards the changes. Set `AutoDisplay := False` for large BLOBs: the user
then loads the document with a double click or Enter.

## Changing the document from code

Changes through the editing session are one undo step each and keep the view
in sync:

```pascal
oOps := FEditor.Controller.Ops;
oOps.BeginUpdate('Insert greeting');
try
  // offset 0 of the first top level block
  oOps.InsertText(sgcRichPos(sgcRichPath([0]), 0), 'Hello ');
finally
  oOps.EndUpdate;
end;
```

Without a control, build a `TsgcRichDocument` and save it with
`sgcRichSaveToFile`:

```pascal
oDoc := TsgcRichDocument.Create;
try
  oDoc.Properties.Title := 'Quarterly report';
  oDoc.Properties.Language := 'en-US';
  oPara := oDoc.Blocks.AddParagraph('Heading 1');
  oPara.AppendText('Quarterly report');
  oPara := oDoc.Blocks.AddParagraph;
  oPara.AppendText('Sales grew in every region.');
  sgcRichSaveToFile(oDoc, aFileName, refJSON);
finally
  oDoc.Free;
end;
```

## Things that catch people out

- `ExportToPDF` raises `EsgcUIPDFExportUnavailable` when `sgcUIPDF_Export`
  is not linked (C++Builder: `#pragma link "sgcUIPDF_Export"`).
- A format whose unit is not linked is not registered. Saving Markdown or
  DOCX needs `sgcRichEdit_Markdown` or `sgcRichEdit_DOCX` in a uses clause.
- `refAuto` on a DB field detects JSON, RTF and HTML. Markdown is read as
  plain text, and a plain note that starts with `<` can be taken for HTML.
  Set `FieldFormat` explicitly.
- `LoadFromString` exists on the VCL control only; on FireMonkey use
  `LoadFromFile` or `LoadFromStream`.
- Text offsets in the model are UTF-16 code units. A document changed
  outside `Controller.Ops` needs `DocumentChanged` on the control.
- Only TrueType outlines are used. Most .otf (CFF) fonts are skipped and
  the text falls back to an alias or to the embedded Roboto. Add fonts with
  `FontRegistry.AddFontFile` and map families with `AddAlias`.
- sgcRichEdit has no Community edition.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

