---
name: sgcui-dotnet-pdf
description: Use for the eSeGeCe sgcPDF components in C# or .NET: create, edit and view PDF documents, text and image extraction, export, optimization, digital signatures and verification, redaction, and the WinForms, WPF and Avalonia PDF viewers.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcPDF .NET

sgcPDF for .NET creates, reads, edits, signs and displays PDF files in fully
managed code, with no native DLL. `TsgcPDFDocument` writes new files and loads
existing ones; the viewer controls show them in Windows Forms, WPF and
Avalonia. The API keeps the Delphi names, so `TsgcPDFDocument`, `TsgcPDFPage`
and `TsgcPDFEditor` are the same classes in C#.

## When to use this skill

- Create a PDF in code: text, TrueType fonts, lines, images
- Load a PDF and extract its text, fill AcroForm fields, save it again
- Merge files, stamp pages, flatten forms
- Sign with a PFX certificate, redact text and areas for real
- Show a PDF in a window with search, thumbnails and bookmarks
- Bind the file shown to a view model property (WPF, Avalonia)

For banded reports with data load `sgcui-dotnet-reports`, which writes its PDF
through sgcPDF. For a rich text editor that exports PDF load
`sgcui-dotnet-richedit`.

## Install

| Package | Contents | Target frameworks |
| --- | --- | --- |
| `esegece.sgcPDF` | Document model, parser, writer, editor, forms, signatures, encryption, extraction, PDF/A, tagged PDF, raster renderer | netstandard2.0, net472, net6.0, net8.0, net9.0, net10.0 |
| `esegece.sgcPDF.WinForms` | `TsgcPDFViewerControl`, `TsgcPDFThumbnailView`, `TsgcPDFOutlineView`, `TsgcPDFCommentsView`, GDI renderer | net472, net8.0-windows |
| `esegece.sgcPDF.Wpf` | `TsgcWpfPDFViewer`, `TsgcWpfPDFThumbnailView`, `TsgcWpfPDFOutlineView` | net472, net8.0-windows, net9.0-windows, net10.0-windows |
| `esegece.sgcPDF.Avalonia` | `TsgcAvaloniaPDFViewer`, `TsgcAvaloniaPDFThumbnailView`, `TsgcAvaloniaPDFOutlineView` (Avalonia 12) | net8.0, net9.0, net10.0 |
| `esegece.sgcPDF.sgcSign` | `TsgcPDFPAdESSigner`, PAdES B-B to B-LTA through sgcSign | as `esegece.sgcPDF` |

```
dotnet add package esegece.sgcPDF
dotnet add package esegece.sgcPDF.Wpf
```

Community: the same ids with `.Community` (`esegece.sgcPDF.Community`). Both
editions have the same features; Community shows a one time startup notice
and is licensed for small teams. Reference one edition only.

Everything is in the namespace `esegece.sgcPDF`. XAML namespace for WPF and
Avalonia: `xmlns:sgc="https://www.esegece.com/sgcui"`.

## Before you start, ask the developer

1. **Which host for the viewer?** WinForms `TsgcPDFViewerControl`, WPF
   `TsgcWpfPDFViewer`, Avalonia `TsgcAvaloniaPDFViewer`. Creating and reading
   files needs only `esegece.sgcPDF`, also in a console app or a service.
2. **Create, modify or only show?** `TsgcPDFDocument` creates and loads,
   `TsgcPDFEditor` changes a loaded file, the viewers display.
3. **Which characters?** The 14 standard fonts cover WinAnsi only and are not
   embedded. Other scripts, PDF/A and PDF/UA need a TrueType font.
4. **Which platform?** `AddTrueTypeFont("Arial", ...)` looks in the Windows
   font folder; on Linux and macOS use `AddTrueTypeFontFromFile`. Signing
   with the Windows certificate store needs Windows.
5. **Encrypted input?** Call `SetPassword` before `LoadFromFile`.

## Components in this skill

| Class | Use it for |
| --- | --- |
| `TsgcPDFDocument` | Create, load, save, extract text, forms (`AcroForm`) |
| `TsgcPDFEditor` | Stamp text, flatten forms; `sgcPDF_Editor.sgcPDFMergeFiles` merges files |
| `TsgcPDFSignatureHandler` | Sign with a PFX file |
| `TsgcPDFRedactor` | True redaction of text and areas |
| `TsgcPDFRendererRaster` | Pages to images on every platform |
| `TsgcPDFViewerControl` | WinForms viewer, with form filling, annotation editing and `Print` |
| `TsgcWpfPDFViewer` / `TsgcAvaloniaPDFViewer` | WPF and Avalonia viewers, file in the `Source` property |
| `...ThumbnailView`, `...OutlineView` | Side panels: set their `Viewer` |

The classes implement `IDisposable`: use `using` where Delphi code calls `Free`.

## Quickstart, create a PDF

Coordinates are points (1/72 inch) from the bottom left corner of the page.

```csharp
using esegece.sgcPDF;

namespace PdfDemo
{
    public static class TCreateSample
    {
        public static void CreateInvoice(string aFileName)
        {
            using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
            {
                oPDF.Info.Title = "Invoice 1024";
                TsgcPDFPage oPage = oPDF.AddPage(595, 842); // A4 portrait
                // standard font: WinAnsi only, not embedded
                oPage.DrawText("Invoice 1024", 50, 780, TsgcPDFStandardFont.sfHelveticaBold, 20);
                // TrueType font: embedded, any Unicode text
                int vFont = oPDF.AddTrueTypeFont("Arial", false, false);
                oPage.DrawTextTT("Cliente: Jos\u00e9 N\u00fa\u00f1ez", 50, 750, vFont, 12);
                oPage.DrawLine(50, 740, 545, 740, 1.0);
                oPDF.SaveToFile(aFileName);
            }
        }
    }
}
```

## Read, extract, fill and merge

```csharp
using System.Text;
using esegece.sgcPDF;

namespace PdfDemo
{
    public static class TReadSample
    {
        public static string FillForm(string aInput, string aOutput)
        {
            StringBuilder oText = new StringBuilder();
            using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
            {
                // oPDF.SetPassword("secret"); // before LoadFromFile for an encrypted file
                oPDF.LoadFromFile(aInput);
                for (int i = 0; i < oPDF.PageCount(); i++) // PageCount is a method
                    oText.AppendLine(oPDF.ExtractTextW(i));
                oPDF.AcroForm.FillField("name", "John Smith");
                oPDF.AcroForm.SetCheckBox("subscribe", true);
                oPDF.SaveToFile(aOutput);
            }
            return oText.ToString();
        }

        public static void Merge(string aOutput, params string[] aInputs)
        {
            sgcPDF_Editor.sgcPDFMergeFiles(aInputs, aOutput);
        }
    }
}
```

The global functions of a Delphi unit are static members of a class named
after the unit (`sgcPDF_Editor.sgcPDFMergeFiles`). Enum members are qualified
(`TsgcPDFStandardFont.sfHelvetica`), and sets are `[Flags]` enums
(`TsgcPDFPermissions.ppPrint | TsgcPDFPermissions.ppCopy`).

## Signing and redaction

```csharp
using esegece.sgcPDF;

namespace PdfDemo
{
    public static class TSecuritySample
    {
        public static void Sign(string aInput, string aOutput)
        {
            using (TsgcPDFSignatureHandler oSigner = new TsgcPDFSignatureHandler())
            {
                oSigner.LoadCertificateFromPFX("signer.pfx", "password");
                oSigner.Reason = "Approved";
                oSigner.Location = "Barcelona";
                // visible field on page 0: left, bottom, right, top
                oSigner.SetField("Signature1", 0, 50, 50, 250, 100);
                oSigner.SignDocument(aInput, aOutput);
            }
        }

        public static void Redact(string aInput, string aOutput)
        {
            using (TsgcPDFRedactor oRedactor = new TsgcPDFRedactor())
            {
                oRedactor.AddText("John Smith"); // every match on every page
                oRedactor.AddArea(0, 45, 735, 300, 752); // page 0, points
                TsgcPDFRedactionOptions vOptions = oRedactor.Options; // a struct: copy, change, assign
                vOptions.OverlayText = "REDACTED";
                vOptions.RemoveMetadata = true;
                oRedactor.Options = vOptions;
                oRedactor.Apply(aInput, aOutput); // always a new file
            }
        }
    }
}
```

## Viewer, WinForms

```csharp
using System.Windows.Forms;
using esegece.sgcPDF;

namespace PdfDemo
{
    public sealed class TViewerForm : Form
    {
        private readonly TsgcPDFViewerControl FViewer = new TsgcPDFViewerControl();
        private readonly TsgcPDFThumbnailView FThumbnails = new TsgcPDFThumbnailView();
        private readonly TsgcPDFOutlineView FOutline = new TsgcPDFOutlineView();

        public TViewerForm(string aFileName)
        {
            Width = 1200;
            Height = 800;
            FViewer.Dock = DockStyle.Fill;
            FThumbnails.Dock = DockStyle.Left;
            FThumbnails.Width = 160;
            FOutline.Dock = DockStyle.Right;
            FOutline.Width = 220;
            Controls.Add(FViewer);
            Controls.Add(FThumbnails);
            Controls.Add(FOutline);

            FViewer.ZoomMode = TsgcPDFViewerZoomMode.zmFitWidth;
            FViewer.ViewMode = TsgcPDFViewerViewMode.pvmContinuous;
            FViewer.FormFilling = true;
            FViewer.OnPageChange += aSender => Text = $"Page {FViewer.PageIndex + 1}";
            FThumbnails.Viewer = FViewer;
            FOutline.Viewer = FViewer;
            FViewer.LoadFromFile(aFileName);
        }

        public void PrintAll()
        {
            FViewer.Print(0, -1, "Invoice"); // zero based range, -1 is the last page
        }
    }
}
```

## Viewer, WPF with MVVM

`Source` is a string dependency property: setting it loads the file, null
closes it. `PageIndex`, `Zoom` and `ZoomMode` are dependency properties too.

```xml
<Window x:Class="PdfDemo.TViewerWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="PDF" Width="1200" Height="800">
  <DockPanel>
    <sgc:TsgcWpfPDFThumbnailView DockPanel.Dock="Left" Width="160"
                                 Viewer="{Binding ElementName=Viewer}" />
    <sgc:TsgcWpfPDFOutlineView DockPanel.Dock="Right" Width="220"
                               Viewer="{Binding ElementName=Viewer}" />
    <sgc:TsgcWpfPDFViewer x:Name="Viewer" Source="{Binding FileName}"
                          ZoomMode="zmFitWidth" ViewMode="pvmContinuous" />
  </DockPanel>
</Window>
```

```csharp
using System.ComponentModel;
using System.Windows;

namespace PdfDemo
{
    public sealed class TViewerModel : INotifyPropertyChanged
    {
        private string FFileName;
        public event PropertyChangedEventHandler PropertyChanged;

        public string FileName
        {
            get => FFileName;
            set { FFileName = value; PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(FileName))); }
        }
    }

    public partial class TViewerWindow : Window
    {
        public TViewerWindow()
        {
            InitializeComponent();
            DataContext = new TViewerModel { FileName = "invoice.pdf" };
            Viewer.OnPageChange += aSender => Title = $"Page {Viewer.PageIndex + 1} of {Viewer.PageCount}";
        }
    }
}
```

## Viewer, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        x:Class="PdfDemo.TViewerWindowAvalonia"
        Title="PDF" Width="1200" Height="800">
  <DockPanel>
    <sgc:TsgcAvaloniaPDFThumbnailView DockPanel.Dock="Left" Width="160"
                                      Viewer="{Binding #Viewer}" />
    <sgc:TsgcAvaloniaPDFViewer x:Name="Viewer" ZoomMode="zmFitWidth" />
  </DockPanel>
</Window>
```

```csharp
using Avalonia.Controls;

namespace PdfDemo
{
    public partial class TViewerWindowAvalonia : Window
    {
        public TViewerWindowAvalonia()
        {
            InitializeComponent();
            Viewer.OnPageChange += aSender => Title = $"Page {Viewer.PageIndex + 1} of {Viewer.PageCount}";
            Viewer.LoadFromFile("invoice.pdf");
        }
    }
}
```

## A large file without freezing the window

Parse on a worker thread, then hand the document to the viewer on the UI
thread. A document assigned to `Document` stays yours: dispose it after the
viewer no longer shows it.

```csharp
using System.Threading.Tasks;
using esegece.sgcPDF;

namespace PdfDemo
{
    public static class TLoadSample
    {
        public static async Task ShowAsync(TsgcWpfPDFViewer aViewer, string aFileName)
        {
            TsgcPDFDocument oDocument = await Task.Run(() =>
            {
                TsgcPDFDocument oPDF = new TsgcPDFDocument();
                oPDF.LoadFromFile(aFileName);
                return oPDF;
            });
            // back on the UI thread after the await
            TsgcPDFDocument oOld = aViewer.Document;
            aViewer.Document = oDocument;
            oOld?.Dispose();
        }
    }
}
```

The viewers render pages in the background into a page cache (`CacheSize`)
anyway, so this is only needed for the parse of a big file.

## Things that catch people out

- Y grows upwards from the bottom of the page; rectangles are left, bottom,
  right, top.
- Delphi functions without parameters are methods in C#: `PageCount()` on
  the document. On the viewers `PageCount` is a property.
- The document and the WinForms viewer keep the Delphi event style: events are
  delegate properties (`OnPageChange`). The handler's first parameter is the
  sender, and `var` parameters become `ref`.
- Text drawn with a standard font is not embedded, so PDF/A and PDF/UA saves
  fail. Use `AddTrueTypeFont` or `AddTrueTypeFontFromFile` with `DrawTextTT`.
- A black rectangle over text does not hide it. Use `TsgcPDFRedactor`.
- `TsgcPDFRedactionOptions` is a struct: read `Options`, change the copy,
  assign it back.
- After changing the rotation or a page box of a loaded document in code,
  call `RefreshLayout` on the viewer.
- `UseUITheme` on the viewers needs the package `esegece.sgcUICore.sgcPDF`
  (Registered only); without it the property changes nothing.
- There are no FireMonkey classes in .NET.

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
