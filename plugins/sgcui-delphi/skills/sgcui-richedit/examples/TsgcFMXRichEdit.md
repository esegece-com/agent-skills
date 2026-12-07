# TsgcFMXRichEdit - Example

Extracted from `uHelloRichEdit.pas` in the **RichEdit/FMX/00.QuickStart/01.HelloRichEdit** demo: the interface `uses` clause, the `TsgcFMXRichEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXRichEdit](../reference/api/TsgcFMXRichEdit.md)
Source demo: `RichEdit/FMX/00.QuickStart/01.HelloRichEdit` (file `uHelloRichEdit.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.StdCtrls, FMX.Controls.Presentation,
  System.Classes, FMX.Controls, FMX.Forms,
  // sgc
  sgcRichEdit_Formats, sgcRichEdit_FMX, sgcRichEdit_HTML;

    Editor: TsgcFMXRichEdit;

procedure TfrmHelloRichEdit.FormCreate(Sender: TObject);
begin
  { refHTML tells the editor which reader to use. refAuto (the default)
    detects the format from the text itself. }
  Editor.LoadFromString('<h1>Hello, sgcRichEdit</h1>' +
    '<p>This is a <b>rich text editor</b> for Delphi. The text can be ' +
    '<b>bold</b>, <i>italic</i>, <u>underlined</u>, ' +
    '<span style="color:#c0392b">red</span>, ' +
    '<span style="background-color:#fff59d">highlighted</span> or ' +
    '<span style="font-size:16pt">larger</span>.</p>' + '<h2>Try it now</h2>' +
    '<ul>' + '<li>Click anywhere in this text and start typing.</li>' +
    '<li>Select a word and press <b>Ctrl+B</b>, <i>Ctrl+I</i> or ' +
    '<u>Ctrl+U</u>.</li>' +
    '<li>Press <b>Ctrl+Z</b> to undo and <b>Ctrl+Y</b> to redo.</li>' + '</ul>'
    + '<p style="text-align:center"><i>The whole document was loaded from ' +
    'one HTML string with LoadFromString.</i></p>', refHTML);
  { a freshly loaded document is not a change made by the user }
  Editor.Modified := False;
end;

```

