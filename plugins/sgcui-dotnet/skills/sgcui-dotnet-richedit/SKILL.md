---
name: sgcui-dotnet-richedit
description: Use for the eSeGeCe sgcRichEdit rich text editor in C# or .NET: TsgcWinFormsRichEdit, TsgcWpfRichEdit and TsgcAvaloniaRichEdit.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcRichEdit .NET

sgcRichEdit is a rich text editor control for Windows Forms, WPF and Avalonia,
with its own document model, layout and font engine. It reads and writes the
native JSON format, HTML, RTF, Markdown and plain text, exports DOCX, PDF and
PNG, and prints with page breaks. `DocumentText` binds the document to a view
model or a data source as text.

sgcRichEdit is Registered only: there is no Community package.

## When to use this skill

- Put a word processor style editor in a window: fonts, styles, lists,
  tables, images, links, find and replace, undo and redo
- Load and save HTML, RTF, Markdown, plain text or native JSON
- Export a document to DOCX, PDF (tagged by default) or PNG pages
- Bind a notes field of a view model or a data row to the editor
- Build or convert documents with no control, for example RTF to DOCX on a server
- Drive the editor from buttons, `ICommand` bindings or code

For PDF files that are not rich text documents load `sgcui-dotnet-pdf`. For
banded reports load `sgcui-dotnet-reports`.

## Install

| Package | Contents | Target frameworks |
| --- | --- | --- |
| `esegece.sgcRichEdit` | Document model, formats, commands, layout | netstandard2.0, net472, net6.0, net8.0, net9.0, net10.0 |
| `esegece.sgcRichEdit.WinForms` | `TsgcWinFormsRichEdit`, Visual Studio designer support | net472, net8.0-windows to net10.0-windows |
| `esegece.sgcRichEdit.Wpf` | `TsgcWpfRichEdit` | net472, net8.0-windows to net10.0-windows |
| `esegece.sgcRichEdit.Avalonia` | `TsgcAvaloniaRichEdit` (Avalonia 12) | net8.0, net9.0, net10.0 |
| `esegece.sgcRichEdit.Rendering` | Rendering with no window | net8.0, net9.0, net10.0 |
| `esegece.sgcUICore.sgcPDF` | The PDF exporter behind `ExportToPDF` | |

```
dotnet add package esegece.sgcRichEdit.Wpf
dotnet add package esegece.sgcUICore.sgcPDF
```

All formats are registered by the library itself; no extra reference is
needed for Markdown or DOCX. Namespace `esegece.sgcRichEdit`; XAML namespace
for WPF and Avalonia: `xmlns:sgc="https://www.esegece.com/sgcui"`.

## Before you start, ask the developer

1. **Which host?** WinForms, WPF or Avalonia. The three controls share the
   method names (`LoadFromString`, `SaveToFile`, `ExecuteCommand`, `ExportToPDF`).
2. **Which format is stored?** Native JSON keeps everything; HTML, RTF and
   Markdown are for exchange; DOCX and PDF are export only.
3. **Bound or loaded by code?** `DocumentText` plus `DocumentFormat` for MVVM
   and WinForms data binding, or `LoadFromFile` and `SaveToFile`.
4. **Is PDF export needed?** Then reference `esegece.sgcUICore.sgcPDF`.
5. **Which fonts?** The editor reads TrueType outlines only. On Linux ship
   the fonts with the application.

## Components in this skill

| Class | Use it for |
| --- | --- |
| `TsgcWinFormsRichEdit` | WinForms editor; also `DataSource`, `DataMember`, `DataField` |
| `TsgcWpfRichEdit` | WPF editor, `DocumentText` dependency property, `AsCommand` |
| `TsgcAvaloniaRichEdit` | Avalonia editor, `DocumentText` styled property |
| `TsgcRichDocument` | The document, also usable with no control |
| `sgcRichEdit_Formats` | `sgcRichSaveToFile` and the other load and save functions |
| `TsgcRichEditCommand` | The commands: `recBold`, `recItalic`, `recUnderline`, ... |

## Quickstart, WinForms

```csharp
using System.Windows.Forms;
using esegece.sgcRichEdit;
using esegece.sgcUICore;

namespace RichEditDemo
{
    public sealed class TEditorForm : Form
    {
        private readonly TsgcWinFormsRichEdit FEditor = new TsgcWinFormsRichEdit();

        public TEditorForm()
        {
            Width = 900;
            Height = 700;
            Button oBold = new Button { Text = "Bold", Dock = DockStyle.Top };
            Button oSave = new Button { Text = "Save", Dock = DockStyle.Top };
            FEditor.Dock = DockStyle.Fill;
            Controls.Add(FEditor);
            Controls.Add(oSave);
            Controls.Add(oBold);

            FEditor.LoadFromString("<h1>Welcome</h1><p>This is <b>rich</b> text.</p>",
                TsgcRichEditFormat.refHTML);
            // toggles bold on the selection, or on the next typed text
            oBold.Click += (s, e) => FEditor.ExecuteCommand(TsgcRichEditCommand.recBold);
            oSave.Click += (s, e) => Save();
        }

        private void Save()
        {
            FEditor.SaveToFile("notes.rtf", TsgcRichEditFormat.refRTF);
            FEditor.SaveToFile("notes.docx", TsgcRichEditFormat.refDOCX); // export only
            TsgcUIPDFExporter.Register(); // once per process, from esegece.sgcUICore.sgcPDF
            FEditor.ExportToPDF("notes.pdf"); // tagged PDF by default
            FEditor.Modified = false;
        }
    }
}
```

## Quickstart, WPF with MVVM

`DocumentText` holds the document in `DocumentFormat` (`refJSON` by default)
and binds two way. It writes the source when the focus leaves the editor, not
on every key stroke, so undo and the caret survive. `AsCommand` gives an
`ICommand` for a button.

```xml
<Window x:Class="RichEditDemo.TEditorWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Notes" Width="900" Height="700">
  <DockPanel>
    <ToolBar DockPanel.Dock="Top">
      <Button x:Name="BoldButton" Content="Bold" />
      <Button x:Name="ItalicButton" Content="Italic" />
    </ToolBar>
    <sgc:TsgcWpfRichEdit x:Name="Editor" DocumentFormat="refHTML"
                         DocumentText="{Binding Notes}" />
  </DockPanel>
</Window>
```

```csharp
using System.ComponentModel;
using System.Windows;
using esegece.sgcRichEdit;

namespace RichEditDemo
{
    public sealed class TNoteModel : INotifyPropertyChanged
    {
        private string FNotes = "<p>First <b>note</b>.</p>";
        public event PropertyChangedEventHandler PropertyChanged;

        // HTML, as DocumentFormat says
        public string Notes
        {
            get => FNotes;
            set { FNotes = value; PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Notes))); }
        }
    }

    public partial class TEditorWindow : Window
    {
        public TEditorWindow()
        {
            InitializeComponent();
            DataContext = new TNoteModel();
            BoldButton.Command = Editor.AsCommand(TsgcRichEditCommand.recBold);
            ItalicButton.Command = Editor.AsCommand(TsgcRichEditCommand.recItalic);
        }
    }
}
```

## Quickstart, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        x:Class="RichEditDemo.TEditorWindowAvalonia"
        Title="Notes" Width="900" Height="700">
  <DockPanel>
    <Button x:Name="BoldButton" DockPanel.Dock="Top" Content="Bold" />
    <sgc:TsgcAvaloniaRichEdit x:Name="Editor" DocumentFormat="refMarkdown" />
  </DockPanel>
</Window>
```

```csharp
using Avalonia.Controls;
using esegece.sgcRichEdit;

namespace RichEditDemo
{
    public partial class TEditorWindowAvalonia : Window
    {
        public TEditorWindowAvalonia()
        {
            InitializeComponent();
            Editor.DocumentText = "# Welcome\n\nThis is **rich** text.";
            BoldButton.Click += (s, e) => Editor.ExecuteCommand(TsgcRichEditCommand.recBold);
            Editor.OnDocumentTextChanged = aSender => Title = "Notes (saved)";
        }
    }
}
```

`DocumentText="{Binding Notes}"` works in Avalonia as in WPF.

## A notes field in a data row (WinForms)

`DataSource`, `DataMember` and `DataField` bind the document to a member of
the current row. The editor reads the member on every row change and writes it
back when it loses the focus or validates; Escape reverts.

```csharp
using System.Collections.Generic;
using System.Windows.Forms;
using esegece.sgcRichEdit;

namespace RichEditDemo
{
    public sealed class TCustomer
    {
        public string Name { get; set; } = "";
        public string Notes { get; set; } = ""; // RTF text
    }

    public sealed class TCustomerForm : Form
    {
        private readonly BindingSource FCustomers = new BindingSource();
        private readonly TsgcWinFormsRichEdit FNotes = new TsgcWinFormsRichEdit();

        public TCustomerForm(List<TCustomer> aCustomers)
        {
            FCustomers.DataSource = aCustomers;
            ListBox oList = new ListBox { Dock = DockStyle.Left, Width = 200, DataSource = FCustomers,
                DisplayMember = "Name" };
            FNotes.Dock = DockStyle.Fill;
            Controls.Add(FNotes);
            Controls.Add(oList);

            FNotes.DataSource = FCustomers;
            FNotes.DataField = "Notes";
            FNotes.FieldFormat = TsgcRichEditFormat.refRTF; // the format the member holds
        }
    }
}
```

The simple binding works too:
`FNotes.DataBindings.Add("DocumentText", FCustomers, "Notes", true, DataSourceUpdateMode.OnValidation)`,
with `DocumentFormat` set to the format of the member.

## Changing the document from code

Changes through the controller's `Ops` are one undo step each and keep the
view in sync. With no control, build a `TsgcRichDocument` and save it:

```csharp
using esegece.sgcRichEdit;

namespace RichEditDemo
{
    public static class TCodeSample
    {
        public static void InsertGreeting(TsgcWpfRichEdit aEditor)
        {
            TsgcRichEditOps oOps = aEditor.Controller.Ops;
            oOps.BeginUpdate("Insert greeting");
            try
            {
                // offset 0 of the first top level block
                oOps.InsertText(sgcRichEdit_Types.sgcRichPos(sgcRichEdit_Types.sgcRichPath(0), 0), "Hello ");
            }
            finally
            {
                oOps.EndUpdate();
            }
        }

        public static void WriteReport(string aFileName)
        {
            TsgcRichDocument oDoc = new TsgcRichDocument();
            oDoc.Properties.Title = "Quarterly report";
            oDoc.Properties.Language = "en-US";
            oDoc.Blocks.AddParagraph("Heading 1").AppendText("Quarterly report");
            oDoc.Blocks.AddParagraph().AppendText("Sales grew in every region.");
            // the extension picks the format: .docx, .rtf, .html, .md, .json
            sgcRichEdit_Formats.sgcRichSaveToFile(oDoc, aFileName);
        }
    }
}
```

## Things that catch people out

- `ExportToPDF` raises `EsgcUIPDFExportUnavailable` when no PDF exporter is
  registered: reference `esegece.sgcUICore.sgcPDF` and call
  `TsgcUIPDFExporter.Register()` once.
- DOCX and PDF are export only; loading them is not supported.
- `refAuto` detects JSON, RTF and HTML. Markdown is read as plain text, and a
  plain note that starts with `<` can be taken for HTML. Set the format.
- The bound `DocumentText` is written when the focus leaves the editor. Save
  commands in a toolbar that takes no focus should read `DocumentText` or
  call `SaveToString` themselves.
- Text offsets are UTF-16 code units. A document changed outside
  `Controller.Ops` needs `DocumentChanged()` on the control.
- Only TrueType outlines are used. Most .otf (CFF) fonts are skipped and the
  text falls back to an alias or to the embedded font.
- Change the document on the UI thread only. Build a separate
  `TsgcRichDocument` on a worker thread and load its saved text on the UI thread.
- There is no Community edition of sgcRichEdit.

## Routing

- **API detail**: `reference/api/<Component>.md` has the properties, events and methods, each with its C# signature and, where the help documents it, a description. A documented component also has an `## Overview` section and a `## Method details` section with each method's parameters, return value, remarks and C# example.
- **Option / enum / delegate types**: property and event types link to `reference/types/<TypeName>.md`.
- **Examples**: `examples/<Component>.md` is a trimmed snippet from the shipped demo; `examples/index.md` maps every component to its demo.
- **Getting started**: `concepts/overview.md` covers the packages, the namespaces, the host naming rule and XAML.

## What is documented

Public instance properties, events and methods declared anywhere in the
library's own class chain. Members inherited from the .NET base classes are
left out, as are internals, so a page shows the surface a caller writes
against and nothing else.

If a component you need is not here, read `concepts/coverage.md` in the
`sgcui-dotnet` skill before assuming a different name for it.
The .NET assemblies carry fewer components than the Delphi library, and saying
so is more useful than guessing an API that does not exist.
