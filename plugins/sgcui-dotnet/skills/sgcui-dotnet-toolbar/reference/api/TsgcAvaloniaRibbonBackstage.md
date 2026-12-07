# TsgcAvaloniaRibbonBackstage

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Avalonia
host: Avalonia
delphi: TsgcVCLRibbonBackstage, TsgcFMXRibbonBackstage (unit sgcToolbar_Ribbon_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_Ribbon_VCL

**TsgcVCLRibbonBackstage** is the backstage of a TsgcVCLRibbon: a full form view opened by the application button, with a strip of commands at the left and one page at a time on the right. Drop it on the form, assign it to the **Backstage** property of the ribbon and add **TsgcVCLRibbonBackstagePage** pages to it at design time, like the sheets of a TPageControl. It is hidden until **ShowBackstage**, then it covers the client area of the form and is brought to the front. See Backstage.

The backstage is form-level only: it must be a child of the form, not of a panel, because it covers the form with BringToFront.

### TsgcVCLRibbonBackstage

| Member | Type | Description |
| --- | --- | --- |
| ActivePage | TsgcVCLRibbonBackstagePage | The page shown (published). |
| ActivePageIndex | Integer | Index of the page shown (public). |
| Pages[Index] | TsgcVCLRibbonBackstagePage | The pages, in creation order (public, read-only). |
| PageCount | Integer | Number of pages (public, read-only). |
| Ribbon | TsgcVCLRibbon | The ribbon that uses it (public, read-only). |
| Nav | TsgcVCLRibbonBackstageNav | The left strip, with the back button and the commands (public, read-only). |
| ExecuteCommand(aIndex) | method | Runs command aIndex of the ribbon BackstageCommands: an rbkPage command selects Pages[PageIndex], an rbkCommand fires OnBackstageCommand and closes the backstage. |
| Color, Font, ParentFont, Visible |  | Published. Color is clWindow and Visible is False by default. |

### TsgcVCLRibbonBackstagePage

A TCustomPanel that accepts controls, streamed in the form file. **PageIndex** is its position in the backstage. Color, Font, ParentColor and ParentFont are published.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaRibbonBackstage x:Name="AvaloniaRibbonBackstage1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int FocusedCommand { get; set; }` | `int` | |
| `TsgcAvaloniaRibbonBackstageNav Nav { get; }` | `TsgcAvaloniaRibbonBackstageNav` | The left strip, with the back button and the commands (public, read-only). |
| `TsgcAvaloniaRibbonBackstagePage Page { get; }` | `TsgcAvaloniaRibbonBackstagePage` | |
| `Border PageHost { get; }` | `Border` | |
| `int PageIndex { get; set; }` | `int` | |
| `IList<TsgcAvaloniaRibbonBackstagePage> Pages { get; }` | `IList<TsgcAvaloniaRibbonBackstagePage>` | The pages, in creation order (public, read-only). |
| `int SelectedCommand { get; }` | `int` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClickCommand(int aIndex)` | `void` | |
| `int CommandAtPos(double X, double Y)` | `int` | |
| `double NavWidth()` | `double` | |
| `void SelectPage(int aIndex)` | `void` | |

