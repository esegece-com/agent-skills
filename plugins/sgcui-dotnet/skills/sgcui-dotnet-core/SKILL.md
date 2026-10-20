---
name: sgcui-dotnet-core
description: Use for the sgcUICore shared layer of eSeGeCe sgcUI in C# or .NET (WinForms, WPF, Avalonia): themes, the AI event and chat providers, the AI query bar, smart paste, and the validator and validation summary.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcUI Core .NET

sgcUICore is the shared layer under the sgcUI .NET products. It holds the
application wide settings (theme, preset, accent, font, language, direction,
high contrast, accessibility), the printing and PDF export pipeline, and a
few components that work with any window: the validator, smart paste and the
AI query bar. Most of it is static members of `sgcUIApplication`,
`sgcUIFont` and `sgcUILang`, so one call at start up changes every sgcUI
control of the application, on WinForms, WPF and Avalonia alike.

## When to use this skill

- Switch every sgcUI control between light and dark, follow the UI framework
  or the operating system, or pin a theme
- Pick the Classic or Fluent preset, register your own preset, set the accent
- Set the font of every sgcUI control
- Show the sgcUI texts in another language, or load your own translation
- Name controls for screen readers, handle high contrast, switch
  accessibility off
- Print, preview or export any printable sgcUI control to PDF
- Validate the input controls of a window with rules and show the errors
- Fill a form from pasted text (smart paste) or query a control in plain
  language (AI query bar)

For the controls themselves load the product skill: `sgcui-dotnet-grid`,
`sgcui-dotnet-editors` and so on. `sgcui-dotnet` has the routing table.

## Install

The sgcUICore packages are dependencies of every product built on it, so
NuGet restores them with the product package: `esegece.sgcUICore`,
`.Rendering`, `.WinForms`, `.Wpf`, `.Avalonia` (Community: `.Community`
suffix). Two packages are opt in and Registered only:

| Package | Gives you |
| --- | --- |
| `esegece.sgcUICore.sgcPDF` | the PDF exporter behind `ExportToPDF` (references `esegece.sgcPDF`) |
| `esegece.sgcUICore.sgcWebSockets` | `TsgcUIAIChatProvider`, an AI provider over the sgcWebSockets `TsgcAIChat` |

Everything is in the namespace `esegece.sgcUICore`. The host helpers are
static classes per host: `sgcUICore_Theme_WinForms`, `sgcUICore_Theme_Wpf`,
`sgcUICore_Theme_Avalonia` (theme the standard controls of a window) and
`TsgcUIPrintWinForms`, `TsgcUIPrintWpf`, `TsgcUIPrintAvalonia` (print a page
source). In XAML the components are under `xmlns:sgc="https://www.esegece.com/sgcui"`.

## Before you start, ask the developer

1. **WinForms, WPF or Avalonia?** The validator, the summary, smart paste and
   the AI query bar have one class per host.
2. **Follow the host, the operating system, or a fixed theme?**
   `ThemeFollow = utfHost` (default) follows WPF `ThemeMode`, the WinForms
   colour mode or the Avalonia `ActualThemeVariant`. WPF and WinForms report
   it on .NET 9 or later only.
3. **Do they need PDF export?** It needs the Registered package
   `esegece.sgcUICore.sgcPDF`. Community prints and previews, without PDF.
4. **Which AI backend, if any?** `TsgcUIAIEventProvider` lets them answer the
   request in an event with any service. `TsgcUIAIChatProvider` is Registered
   only.

## Components in this skill

| Class (WinForms / WPF / Avalonia) | Use it for |
| --- | --- |
| `TsgcWinFormsValidator` / `TsgcWpfValidator` / `TsgcAvaloniaValidator` | Rules (required, range, length, regex, email, compare, custom) over the controls of a container |
| `TsgcWinFormsValidationSummary` / `TsgcWpfValidationSummary` / `TsgcAvaloniaValidationSummary` | Clickable list of the current errors |
| `TsgcWinFormsSmartPaste` / `TsgcWpfSmartPaste` / `TsgcAvaloniaSmartPaste` | Fills the fields of a form from free text through an AI provider |
| `TsgcWinFormsSmartPasteButton` / `TsgcWpfSmartPasteButton` / `TsgcAvaloniaSmartPasteButton` | Button that runs a smart paste |
| `TsgcWinFormsAIQueryBar` / `TsgcWpfAIQueryBar` / `TsgcAvaloniaAIQueryBar` | Plain language query box for a grid, pivot grid or dashboard |
| `TsgcUIAIEventProvider` | AI provider whose request you answer in an event |
| `TsgcUIAIChatProvider` | AI provider over sgcWebSockets (Registered) |
| `TsgcUIPrintPreviewWinForms` / `TsgcUIPrintPreviewWpf` / `TsgcUIPrintPreviewAvalonia` | A print preview you place in your own window |

## Quickstart, your own preset and accent

A preset is a light and a dark `TsgcUIThemeDef`. Start from a built in one
and change the fields you need:

```csharp
using esegece.sgcUICore;

public static class TBrandLook
{
    public static void UseSquarePreset()
    {
        TsgcUIThemeDef vLight, vDark;
        // start from a built in preset and change only the fields you need
        if (!sgcUIApplication.TryGetThemePreset(sgcUICore_Theme.CS_UI_THEME_FLUENT, out vLight, out vDark))
            return;
        // square editor frames, 96 dpi pixels
        vLight.RadiusSmall = 0;
        vDark.RadiusSmall = 0;
        sgcUIApplication.RegisterThemePreset("Square", vLight, vDark);
        sgcUIApplication.ThemePreset = "Square";
        // a fixed brand accent, $AARRGGBB; 0 gives it back to the host or the preset
        sgcUIApplication.AccentColor = 0xFF0F7B0F;
        // pins dark for every control whose Theme is utDefault; SetTheme(utDefault) unpins it
        sgcUIApplication.SetTheme(TsgcUITheme.utDark);
    }
}
```

`sgcUIApplication.Theme` always returns the concrete theme in use (`utLight`
or `utDark` while it follows), `ThemePinned` tells whether `SetTheme` pinned
it, and `HostTheme` and `HostAccentColor` are what the framework reported.
The `Changed` event fires on every application change.

## Validating a form

WinForms, with the standard text boxes of a form:

```csharp
using System.Windows.Forms;
using esegece.sgcUICore;

public static class TCustomerValidation
{
    public static TsgcWinFormsValidator Create(Form aForm, TextBox aName, TextBox aEmail)
    {
        // the field name in a message is the linked label, else the placeholder, else Name
        aName.PlaceholderText = "Name";
        aEmail.PlaceholderText = "E-mail";
        TsgcWinFormsValidator oValidator = new TsgcWinFormsValidator();
        oValidator.Container = aForm;
        oValidator.Rules.Add(new TsgcWinFormsValidationRule
        {
            Control = aName,
            Kind = TsgcUIValidationRuleKind.uvrRequired
        });
        oValidator.Rules.Add(new TsgcWinFormsValidationRule
        {
            Control = aEmail,
            Kind = TsgcUIValidationRuleKind.uvrEmail
        });
        // check a field when the focus leaves it
        oValidator.Trigger = TsgcUIValidationTrigger.uvtExit;
        return oValidator;
    }

    public static void Save(TsgcWinFormsValidator aValidator)
    {
        // checks every rule, shows the errors and focuses the first invalid control
        if (!aValidator.Validate())
            MessageBox.Show(aValidator.ErrorCount + " fields need attention");
        else
            aValidator.ClearErrors();
    }
}
```

Avalonia, with the error messages set per rule (`%s` in a message is the
field name):

```csharp
using Avalonia.Controls;
using esegece.sgcUICore;

public static class TCustomerValidationAvalonia
{
    public static TsgcAvaloniaValidator Create(Panel aPage, TextBox aName, TextBox aEmail)
    {
        TsgcAvaloniaValidator oValidator = new TsgcAvaloniaValidator();
        oValidator.Container = aPage;
        oValidator.Trigger = TsgcUIValidationTrigger.uvtManual;
        oValidator.Rules.Add(new TsgcAvaloniaValidationRule
        {
            Control = aName,
            Kind = TsgcUIValidationRuleKind.uvrRequired,
            ErrorMessage = "Enter the customer name"
        });
        oValidator.Rules.Add(new TsgcAvaloniaValidationRule
        {
            Control = aEmail,
            Kind = TsgcUIValidationRuleKind.uvrEmail,
            ErrorMessage = "Enter a valid e-mail address"
        });
        // a clickable list of the current errors
        TsgcAvaloniaValidationSummary oSummary = new TsgcAvaloniaValidationSummary();
        oSummary.Validator = oValidator;
        aPage.Children.Add(oSummary);
        return oValidator;
    }
}
```

The WPF validator is a plain class (`new TsgcWpfValidator { Container = panel }`
in code, or a resource in XAML whose rules name their controls with
`ControlName`); its summary references it. The validators of the three hosts
also show the errors of the bound items (`INotifyDataErrorInfo`,
`IDataErrorInfo`), and the sgcEditors controls add their own checks (an
incomplete masked edit, a lookup value not in the list). `SetError(control,
"Taken")` shows an error from a server check. The validator events are C#
events (`+=`).

## Printing, preview and PDF export

Every printable control (grid, chart, pivot grid, planner, diagram, gauges,
dashboard, map) has `PrintSettings`, `Print`, `ShowPrintPreview`,
`ExportToPDF` and `CreatePrintSource`, with the same names on the three
hosts. One `TsgcUIPageSettings` drives the printer, the preview and the PDF,
so the preview shows what the PDF gets:

```csharp
using esegece.sgcGrid;
using esegece.sgcUICore;

public static class TOrdersPrinting
{
    public static void Print(TsgcWinFormsGrid aGrid, bool aPreview)
    {
        aGrid.PrintSettings.Title = "Open orders";
        aGrid.PrintSettings.Paper = TsgcUIPaperKind.upkA4;
        aGrid.PrintSettings.Orientation = TsgcUIPageOrientation.upoLandscape;
        // millimetres
        aGrid.PrintSettings.MarginLeft = 10;
        aGrid.PrintSettings.MarginRight = 10;
        // every column on one page across
        aGrid.PrintSettings.Scaling = TsgcUIPageScaling.upsFitWidth;
        // left|center|right
        aGrid.PrintSettings.HeaderText = "[Title]||[Date]";
        aGrid.PrintSettings.FooterText = "Page [Page] of [Pages]";
        if (aPreview)
            aGrid.ShowPrintPreview();
        else
            aGrid.Print(true); // true shows the print dialog
    }

    public static void ExportArchive(TsgcWinFormsGrid aGrid, string aFileName)
    {
        TsgcUIPDFOptions oOptions = new TsgcUIPDFOptions();
        oOptions.Title = "Open orders";
        oOptions.Author = "Sales";
        oOptions.Language = "en-US";
        // tagged PDF/UA, plus PDF/A-2a for the archive
        oOptions.PDFUA = true;
        oOptions.PDFALevel = TsgcUIPDFALevel.uplA2a;
        TsgcUIPageSource oSource = aGrid.CreatePrintSource();
        // raises EsgcUIPDFExportUnavailable without the esegece.sgcUICore.sgcPDF package
        TsgcUIPrint.ExportPDF(oSource, aGrid.PrintSettings, oOptions, aFileName);
    }
}
```

`aGrid.ExportToPDF(aFileName)` is enough for the defaults (tagged PDF/UA).
Referencing `esegece.sgcUICore.sgcPDF` is all the setup: the exporter
registers itself on first use, and `TsgcUIPrint.PDFExportAvailable` tells
whether it is there. To print a page source yourself use
`TsgcUIPrintWinForms.Print`, `TsgcUIPrintWpf.Print` or
`TsgcUIPrintAvalonia.Print`, and their `ShowPrintPreview` and
`ShowPageSetup`. Avalonia prints through the operating system.

## Languages

```csharp
using System.IO;
using esegece.sgcUICore;

public static class TTranslations
{
    public static void Use(string aFileName)
    {
        // "auto" is the OS language; en br de es fr it ja ko nl pl tr zh are embedded
        sgcUILang.SetLanguage("auto");
        // a flat UTF-8 JSON pack overrides the embedded texts
        if (File.Exists(aFileName))
            sgcUILang.LoadFile(aFileName);
        else
            // every key known so far with its English text: the start of a new translation
            sgcUILang.SaveTemplate(aFileName);
    }

    // your own texts go through the same packs; the placeholders are the Delphi ones (%s, %d)
    public static string Greeting(string aName)
    {
        return sgcUILang.TFmt("myapp.greeting", "Hello %s", aName);
    }
}
```

Each product exposes its texts through a generated class (for example
`sgcGrid_Strings`) that calls `sgcUILang.T`, and registers its embedded packs
on first use. `sgcUILang.OnTranslate` is a hook called first for every key;
setting it does not refresh open controls, call
`sgcUIApplication.NotifyChange(TsgcUIApplicationChange.uacLanguage)` after it.

## Accessibility

Every sgcUI control serves UI Automation on Windows (grids with the Grid and
Table patterns, charts as lists of series and points). The controls add no
name property of their own:

```csharp
using System.Windows.Automation;
using esegece.sgcGrid;

public static class TAccessibleOrders
{
    public static void Describe(TsgcWpfGrid aGrid)
    {
        // the controls read the standard name and help text of their framework:
        // AutomationProperties on WPF and Avalonia, AccessibleName on WinForms
        AutomationProperties.SetName(aGrid, "Open orders");
        AutomationProperties.SetHelpText(aGrid, "One row per order, Enter opens the order");
    }
}
```

On WinForms set `AccessibleName` and `AccessibleDescription` on the control.
`sgcUIApplication.AccessibilityEnabled = false` disconnects every provider.

## Things that catch people out

- The static members are UI thread only. They notify every registered
  control, which relayouts and repaints on the calling thread.
- `ThemePreset` raises `ArgumentException` on an unknown name, and the
  Classic preset cannot be replaced by `RegisterThemePreset`.
- `SetTheme(theme, true)` (`aApplyToForms`) also themes the standard
  controls of the open windows. Without it only the sgcUI controls change.
- Under Classic the host colours never apply; with Fluent and `utfHost`, WPF
  on .NET 9 and Avalonia with `FluentTheme` hand the framework colours to the
  sgcUI controls (`HostColorsActive`). `ThemeFollow = utfNone` restores the
  light only behaviour of earlier versions.
- Windows high contrast replaces every preset colour for controls on
  `utDefault`. `HighContrastMode = TsgcUIHighContrastMode.uhmOff` ignores it,
  which is rarely what users who turned it on want.
- `sgcUIFont.SetDefaultFontName` returns false, and changes nothing, when the
  family is not installed. The application font wins over the preset font.
- Printing and PDF export use the normal theme even under high contrast;
  `SaveToPNG` and `SaveToSVG` keep the theme shown on screen.
- A `TsgcUIPageSource` from `CreatePrintSource` is not `IDisposable`; there
  is nothing to free.
- The validator skips hidden and disabled controls, and an empty value passes
  every rule except `uvrRequired`. Range bounds are canonical text: a date as
  `2026-10-20`, a number with a `.` decimal separator.

## Routing

- **API detail**: `reference/api/<Component>.md` has the properties, events and methods, each with its C# signature.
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
