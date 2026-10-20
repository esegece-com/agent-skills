---
name: sgcui
description: Index of the eSeGeCe sgcUI visual component suite for Delphi and C++Builder (VCL and FireMonkey). Use to find which sgcUI product and component does a job, or to read what changed in a release. Routes to the specialist sgcui-* skills that carry the detailed API.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcUI

sgcUI is the eSeGeCe suite of visual components for Delphi and C++Builder:
grids, editors, charts, gauges, dashboards, planners, diagrams, maps, PDF,
reports and rich text. This skill is the map of the suite. It tells you which
product does a job, which skill holds its API, and how the shared layer
(sgcUICore) works, because themes, fonts, languages, accessibility and
printing are set once for the whole application, not per product.

## When to use this skill

- Decide which sgcUI product and component fits a task
- Set up a new application that uses several sgcUI products
- Choose the look of every sgcUI control at once: light, dark, Classic or Fluent
- Set the application font or the language of every sgcUI text
- Find out which edition or licence bundle includes a product
- Read what changed in a release (`reference/history.md`)

The API of a component lives in its product skill, not here. Once you know the
product, load that skill. For the shared functions themselves (theme presets,
accent, high contrast, validator, printing, PDF export, smart paste, AI query
bar) load `sgcui-core`.

## Which skill to load

| Product | Skill | Main VCL / FMX classes |
| --- | --- | --- |
| sgcUICore (shared layer) | `sgcui-core` | `TsgcVCLValidator` / `TsgcFMXValidator`, smart paste, AI query bar |
| sgcGrid | `sgcui-grid` | `TsgcVCLGrid` / `TsgcFMXGrid` |
| sgcEditors | `sgcui-editors` | `TsgcVCLDatePicker`, `TsgcVCLSpinEdit`, `TsgcVCLLookupEdit` and 14 more, plus `TsgcVCLDB*` |
| sgcNavigation | `sgcui-navigation` | `TsgcVCLNavigationBar`, `TsgcVCLNavigationTabs`, `TsgcVCLCommandPalette` |
| sgcToolbar | `sgcui-toolbar` | `TsgcVCLToolbar`, `TsgcVCLStatusBar`, `TsgcVCLRibbon` |
| sgcCharts | `sgcui-charts` | `TsgcVCLChart` / `TsgcFMXChart` |
| sgcGauges | `sgcui-gauges` | `TsgcVCLRadialGauge`, `TsgcVCLLinearGauge` and 8 more |
| sgcDashboard | `sgcui-dashboard` | `TsgcVCLDashboard`, `TsgcVCLKPICard` |
| sgcPivotGrid | `sgcui-pivotgrid` | `TsgcVCLPivotGrid`, `TsgcVCLPivotFieldList` |
| sgcPlanner | `sgcui-planner` | `TsgcVCLScheduler`, `TsgcVCLGantt`, `TsgcVCLKanban` |
| sgcDiagram | `sgcui-diagram` | `TsgcVCLDiagramView`, `TsgcVCLDiagramPalette` |
| sgcWizard | `sgcui-wizard` | `TsgcVCLWizard`, `TsgcVCLStepper` |
| sgcMaps | `sgcui-maps` | `TsgcVCLMap` / `TsgcFMXMap` |
| sgcPDF | `sgcui-pdf` | `TsgcPDFDocument`, `TsgcPDFViewerControl` / `TsgcPDFViewerFMX` |
| sgcReports | `sgcui-reports` | `TsgcReport`, `TsgcReportPreviewVCL` / `TsgcReportPreviewFMX` |
| sgcRichEdit | `sgcui-richedit` | `TsgcVCLRichEdit` / `TsgcFMXRichEdit` |

Every product has VCL controls (`TsgcVCL*`) and FireMonkey controls
(`TsgcFMX*`, or the `...FMX` suffix in sgcPDF and sgcReports) with the same
properties and events. Swap the prefix and the unit (`..._VCL` to `..._FMX`)
to port a form. `reference/components-index.md` lists every component with
its unit and its skill.

## Install and uses clause

One installer installs every product the licence covers and compiles the
packages for each IDE. Each product has a framework neutral runtime package
(`sgc<Product>`), a VCL one (`sgc<Product>VCL`), a FireMonkey one
(`sgc<Product>FMX`) and the design packages. Nothing compiles until the
component's unit is in your `uses` clause; the product skill gives it on
every API page.

## Before you start, ask the developer

1. **VCL or FireMonkey?** The class names and units differ. FireMonkey needs
   Delphi XE6 or later; VCL works from Delphi 7.
2. **Which products does the licence own, and which edition?** Standard holds
   Grid, Navigation, Toolbar and Editors. Professional adds Charts, Dashboard
   and Gauges. Enterprise adds PivotGrid, Planner, Diagram, Wizard, Maps, PDF,
   Reports and RichEdit. The Community edition leaves out features per
   product (grid editing, data-aware editors, PDF export, the sgcWebSockets
   bridges). Do not write code for a product they do not have.
3. **Classic or Fluent?** Classic is the look of the earlier versions, Fluent
   the Windows 11 look. Changing it later restyles every control at once, so
   it is cheap, but ask before you pick fonts or colours by hand.
4. **Follow Windows light and dark, or a fixed theme?**
5. **Which languages must the UI texts show?**

## Shared concepts (sgcUICore)

| Concept | How | Unit |
| --- | --- | --- |
| Light or dark | `sgcUISetApplicationTheme(utDark, True)` pins it; `sgcUISetApplicationThemeFollow(utfSystem, True)` follows Windows. `True` also themes the standard controls of the forms | `sgcUICore_Theme` |
| Preset | `sgcUISetApplicationThemePreset(CS_UI_THEME_FLUENT)`; `CS_UI_THEME_CLASSIC` is the default | `sgcUICore_Theme` |
| Per control | Every control has `Theme` (`utDefault` follows the application) and `AccentColor` (`$AARRGGBB`, 0 = theme accent) | the control's unit |
| Default font | `sgcUISetDefaultFontName('Segoe UI')`, `sgcUIResetDefaultFont` | `sgcUICore_Font` |
| Language | `sgcUISetLanguage('auto')` or one of `en br de es fr it ja ko nl pl tr zh` | `sgcUICore_Lang` |
| Accessibility | On by default (UI Automation); `AccessibleName`, `AccessibleDescription` on every control; `sgcUISetAccessibilityEnabled(False)` switches it off | `sgcUICore_Access` |
| Right to left | `sgcUISetApplicationBiDiMode(bdRightToLeft)` | `sgcUICore_Theme` |
| Printing | `Print`, `ShowPrintPreview`, `ExportToPDF`, `PrintSettings` on every printable control | `sgcUICore_Print` |
| Data binding | Each product binds a `TDataSet`: `TsgcGridSource_DataSet`, `TsgcPivotSource_DataSet`, `TsgcPlannerSource_DataSet`, `TsgcChartDataSource_DataSet`, and the `TsgcVCLDB*` editors with `DataSource` and `DataField` | the product skill |

## Quickstart, application setup

Call this once from the main form's `OnCreate` (or the project file) before
the forms are shown. It needs no component on the form.

```pascal
uses
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_Font, sgcUICore_Lang;

procedure SetupApplicationLook;
begin
  // Fluent: Windows 11 shapes and colours, Windows accent, Segoe UI
  sgcUISetApplicationThemePreset(CS_UI_THEME_FLUENT);
  // light or dark as Windows says; True also themes the standard controls
  sgcUISetApplicationThemeFollow(utfSystem, True);
  // optional: one font for every sgcUI control, False when not installed
  if not sgcUISetDefaultFontName('Segoe UI') then
    sgcUIResetDefaultFont;
  // menus, dialogs, print preview and validation texts in the OS language
  sgcUISetLanguage('auto');
end;
```

FireMonkey is the same call with the FireMonkey theme unit:

```pascal
uses
  FMX.Forms, sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_Lang;

procedure SetupApplicationLookFMX;
begin
  sgcUISetApplicationThemePreset(CS_UI_THEME_FLUENT);
  sgcUISetApplicationTheme(utDark, True);
  sgcUISetLanguage('de');
end;
```

## Printing and PDF export across products

The grid, chart, pivot grid, planner, diagram, gauges, dashboard and map
controls print the same way: set `PrintSettings`, then call `Print(True)`
(dialog), `ShowPrintPreview` or `ExportToPDF('out.pdf')`. Printing and the
preview are in every edition. `ExportToPDF` needs a licensed sgcPDF and the
unit `sgcUIPDF_Export` in any `uses` clause of the project; without it the
call raises `EsgcUIPDFExportUnavailable`. `sgcui-core` has the full example.

## Things that catch people out

- The application functions (`sgcUISetApplicationTheme`, `sgcUISetLanguage`,
  `sgcUISetDefaultFontName` ...) are main thread only.
- A control with an explicit `Theme := utDark` stops following the
  application theme. Leave `utDefault` unless one control must differ.
- Windows high contrast wins over every preset for controls on `utDefault`.
- sgcPDF, sgcReports and sgcMaps do not build on sgcUICore. The map has its
  own `Theme`, the PDF viewer follows the application theme only with
  `UseUITheme := True`, and the report preview has no theme.
- `AccentColor` and every sgcUI colour is an ARGB `TsgcUIColor`
  (`$FF2A78D6`), not a VCL `TColor`. `sgcUIARGB(A, R, G, B)` builds one.
- Code that uses a Registered only feature must compile in Community too if
  you ship both: guard it with the product define, for example
  `{$IFDEF SGC_GRID_EDIT}` or `{$IFDEF SGC_EDITORS_ADVANCED}` after
  `{$I sgcVer.inc}`.

## Routing

- **Find a component**: `reference/components-index.md` lists every component, its `unit`, its edition, and the `skill` that documents it.
- **Then load that skill**: the API page, the option / enum / event type pages and the examples for a component live in the skill named in its row, not here.
- **Uses clause**: add the component's `unit:` value to your `uses` clause. Nothing compiles without it.
- **Editions**: `concepts/editions-and-features.md` groups every component by the minimum edition that includes it.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

