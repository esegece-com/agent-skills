---
name: sgcui-core
description: Use for the sgcUICore shared layer of eSeGeCe sgcUI in Delphi or C++Builder: themes, the AI event and chat providers, the AI query bar, smart paste, and the validator and validation summary components used by every sgcUI product.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcUI Core

sgcUICore is the shared layer under the sgcUI products. It holds the
application wide settings (theme, preset, accent, font, language, direction,
accessibility), the printing and PDF export pipeline, and a few components
that work with any form: the validator, smart paste and the AI query bar.
Most of it is global functions, not components, so a single call at start up
changes every sgcUI control of the application.

## When to use this skill

- Switch every sgcUI control between light and dark, or follow Windows
- Pick the Classic or Fluent preset, register your own preset, set the accent
- Set the font of every sgcUI control
- Show the sgcUI texts in another language, or load your own translation
- Control accessibility (UI Automation names, high contrast, the global switch)
- Print, preview or export any printable sgcUI control to PDF
- Validate the input controls of a form with rules and show the errors
- Fill a form from pasted text (smart paste) or query a control in plain
  language (AI query bar)

For the controls themselves load the product skill: `sgcui-grid`,
`sgcui-editors`, `sgcui-charts` and so on. `sgcui` has the routing table.

## Install and uses clause

sgcUICore is installed with any product built on it and has no design
package of its own (its components register through the product packages).
The units you name in `uses`:

| Unit | Gives you |
| --- | --- |
| `sgcUICore_Theme` | `TsgcUITheme`, presets, accent, high contrast, direction |
| `sgcUICore_Theme_VCL` / `sgcUICore_Theme_FMX` | theming of the standard controls of a form |
| `sgcUICore_Font` | `sgcUISetDefaultFontName`, `sgcUISetDefaultFontFiles` |
| `sgcUICore_Lang` | `sgcUISetLanguage`, language files |
| `sgcUICore_Access` | `sgcUISetAccessibilityEnabled` |
| `sgcUICore_Print` | `TsgcUIPageSettings`, `TsgcUIPageSource`, `TsgcUIPDFOptions`, `sgcUIExportPDF` |
| `sgcUICore_Print_VCL` / `sgcUICore_Print_FMX` | `sgcUIPrint`, `sgcUIShowPrintPreview`, `sgcUIShowPageSetup` |
| `sgcUIPDF_Export` | registers the PDF exporter (needs a licensed sgcPDF) |
| `sgcUICore_Validation`, `sgcUICore_Validation_VCL` / `_FMX` | the validator and its rules |

## Before you start, ask the developer

1. **VCL or FireMonkey?** The theme, print and validation units have a VCL
   and an FMX variant. FireMonkey needs Delphi XE6 or later.
2. **Fixed theme or follow Windows?** `sgcUISetApplicationTheme` pins it,
   `sgcUISetApplicationThemeFollow(utfSystem)` follows Windows,
   `utfHost` follows the active VCL style (Delphi XE2 and later).
3. **Do they need PDF export?** It needs a licensed sgcPDF and the
   `sgcUIPDF_Export` unit. The Community edition prints and previews but has
   no PDF export.
4. **Which AI backend, if any?** `TsgcUIAIEventProvider` lets them call any
   service from an event. `TsgcUIAIChatProvider` uses the `TsgcAIChat` of
   sgcWebSockets and is Registered only.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLValidator` / `TsgcFMXValidator` | Rules (required, range, length, regex, email, compare, custom) over the controls of a container |
| `TsgcVCLValidationSummary` / `TsgcFMXValidationSummary` | Clickable list of the current errors |
| `TsgcVCLSmartPaste` / `TsgcFMXSmartPaste` | Fills the fields of a form from free text through an AI provider |
| `TsgcVCLSmartPasteButton` / `TsgcFMXSmartPasteButton` | Button that runs a smart paste |
| `TsgcVCLAIQueryBar` / `TsgcFMXAIQueryBar` | Plain language query box for a grid, pivot grid or dashboard |
| `TsgcUIAIEventProvider` | AI provider whose request you answer in an event |
| `TsgcUIAIChatProvider` | AI provider over the sgcWebSockets `TsgcAIChat` (unit `sgcUICoreWS_AI`) |

## Quickstart, your own preset and accent

Classic is the default and the look of the earlier versions; Fluent is the
Windows 11 look. A preset is a light and a dark `TsgcUIThemeDef`. Start from a
built in one and change the fields you need:

```pascal
uses
  sgcUICore_Theme, sgcUICore_Theme_VCL;

procedure UseSquarePreset;
var
  vLight, vDark: TsgcUIThemeDef;
begin
  vLight := sgcUIFluentThemeDef(False);
  vDark := sgcUIFluentThemeDef(True);
  // square editor frames and pop ups, 96 dpi pixels
  vLight.RadiusSmall := 0;
  vDark.RadiusSmall := 0;
  vLight.RadiusOverlay := 0;
  vDark.RadiusOverlay := 0;
  sgcUIRegisterThemePreset('Square', vLight, vDark);
  sgcUISetApplicationThemePreset('Square');
  // a fixed accent instead of the Windows one, $AARRGGBB
  sgcUISetApplicationAccentColor($FF0F7B0F);
  sgcUISetApplicationTheme(utDark, True);
end;
```

`sgcUIThemeDef(utDark)` returns the resolved definition the controls use now,
which is what your own painting should read.

## Quickstart, validating a form

```pascal
uses
  SysUtils, Classes, Controls, StdCtrls, Forms, Dialogs,
  sgcUICore_Validation, sgcUICore_Validation_VCL;

function CreateValidator(aForm: TForm; aName, aEmail: TEdit): TsgcVCLValidator;
var
  oRule: TsgcVCLValidationRule;
begin
  // the field name in a message is the linked label, else TextHint, else Name
  aName.TextHint := 'Name';
  aEmail.TextHint := 'E-mail';
  Result := TsgcVCLValidator.Create(aForm);
  Result.Container := aForm;
  oRule := TsgcVCLValidationRule(Result.Rules.Add);
  oRule.Control := aName;
  oRule.Kind := uvrRequired;
  oRule := TsgcVCLValidationRule(Result.Rules.Add);
  oRule.Control := aEmail;
  oRule.Kind := uvrEmail;
  // check a field when the focus leaves it
  Result.Trigger := uvtExit;
end;

procedure SaveClick(aValidator: TsgcVCLValidator);
begin
  // checks every control, shows the errors, focuses the first invalid one
  if not aValidator.Validate then
    ShowMessage(Format('%d fields need attention', [aValidator.ErrorCount]))
  else
    aValidator.ClearErrors;
end;
```

The sgcEditors controls take part with their own checks (an incomplete masked
edit, a lookup value not in the list). `SetError(aControl, 'Taken')` shows an
error from a server check. FireMonkey is the same with `TsgcFMXValidator`:

```pascal
uses
  System.Classes, FMX.Forms, FMX.Edit,
  sgcUICore_Validation, sgcUICore_Validation_FMX;

function CreateValidatorFMX(aForm: TForm; aEmail: TEdit): TsgcFMXValidator;
var
  oRule: TsgcFMXValidationRule;
begin
  Result := TsgcFMXValidator.Create(aForm);
  Result.Container := aForm;
  oRule := TsgcFMXValidationRule(Result.Rules.Add);
  oRule.Control := aEmail;
  oRule.Kind := uvrEmail;
end;
```

## Printing, preview and PDF export

Every printable control (grid, chart, pivot grid, planner, diagram, gauges,
dashboard, map) has `PrintSettings`, `Print`, `ShowPrintPreview`,
`ExportToPDF` and `CreatePrintSource`. One `TsgcUIPageSettings` drives the
printer, the preview and the PDF, so the preview shows what the PDF gets.

```pascal
uses
  SysUtils, sgcUICore_Print, sgcUICore_Print_VCL, sgcUIPDF_Export, sgcGrid_VCL;

procedure PrintOrders(aGrid: TsgcVCLGrid; aPreview: Boolean);
begin
  aGrid.PrintSettings.Title := 'Open orders';
  aGrid.PrintSettings.Paper := upkA4;
  aGrid.PrintSettings.Orientation := upoLandscape;
  aGrid.PrintSettings.Scaling := upsFitWidth;
  // left|center|right
  aGrid.PrintSettings.HeaderText := '[Title]||[Date]';
  aGrid.PrintSettings.FooterText := 'Page [Page] of [Pages]';
  if aPreview then
    aGrid.ShowPrintPreview
  else
    aGrid.Print(True); // True shows the print dialog
end;

procedure ExportOrders(aGrid: TsgcVCLGrid; const aFileName: string);
var
  oSource: TsgcUIPageSource;
  oOptions: TsgcUIPDFOptions;
begin
  // False when sgcUIPDF_Export is not linked into the project
  if not sgcUIPDFExportAvailable then
    raise Exception.Create('PDF export is not available');
  oSource := aGrid.CreatePrintSource;
  oOptions := TsgcUIPDFOptions.Create;
  try
    oOptions.Author := 'Sales';
    oOptions.Language := 'en-US';
    // tagged PDF/UA by default (PDFUA True)
    sgcUIExportPDF(oSource, aGrid.PrintSettings, oOptions, aFileName);
  finally
    oOptions.Free;
    oSource.Free;
  end;
end;
```

For the defaults, `aGrid.ExportToPDF(aFileName)` is enough.

## Languages

```pascal
uses
  SysUtils, sgcUICore_Lang;

procedure UseTranslation(const aFileName: string);
begin
  // 'auto' is the OS language; en br de es fr it ja ko nl pl tr zh are built in
  sgcUISetLanguage('auto');
  // a flat UTF-8 JSON pack overrides the embedded texts of every language
  if FileExists(aFileName) then
    sgcUILoadLanguageFile(aFileName)
  else
    // every key with its English text, the start of a new translation
    sgcUISaveLanguageTemplate(aFileName);
end;
```

## Things that catch people out

- The global functions are main thread only. They notify every registered
  control, which relayouts and repaints on the calling thread.
- `sgcUISetApplicationThemePreset` raises on an unknown name, and the
  Classic preset cannot be replaced by `sgcUIRegisterThemePreset`.
- `aApplyToForms = True` is what themes the standard VCL or FMX controls of
  the forms. Without it only the sgcUI controls change.
- Windows high contrast replaces every preset colour for controls on
  `utDefault`. `sgcUISetHighContrastMode(uhmOff)` ignores it, which is
  rarely what users who turned it on want.
- An application font set with `sgcUISetDefaultFontName` wins over the
  preset font. It returns False, and changes nothing, when the family is not
  installed.
- Printing and PDF export use the normal theme even under high contrast.
  `SaveToPNG` and `SaveToSVG` keep the theme shown on screen.
- `sgcUIExportPDF` raises `EsgcUIPDFExportUnavailable` until `sgcUIPDF_Export`
  is in a `uses` clause; the print preview then also hides its PDF button.
- The validator skips hidden and disabled controls, and an empty value
  passes every rule except `uvrRequired`. Automatic triggers run when the
  application is idle and not while `Active` is False.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form.
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

