# TsgcVCLWizardSummary

kind: class
unit: sgcWizard_VCL

## Overview

**Unit:** sgcWizard_VCL (TsgcVCLWizardSummary, TsgcVCLWizardSummaryPage), sgcWizard_FMX (TsgcFMXWizardSummary, TsgcFMXWizardSummaryPage)

**TsgcVCLWizardSummary** and **TsgcFMXWizardSummary** are the owner drawn controls that show the summary of a wizard: the title, one section per visited page with its answers, and an Edit link per section. They fill the generated summary page, **TsgcVCLWizardSummaryPage** or **TsgcFMXWizardSummaryPage**, a page class that the wizard creates while ShowSummary is True. The page is owned by the wizard, never stored in the form file and always the last page. The application does not create these classes: it reaches them through the SummaryPage property of the wizard. See Summary page.

### Summary page

| Property | Type | Description |
| --- | --- | --- |
| Summary | summary class | Public, read only. The summary control that fills the page. |

The summary page is a TsgcVCLWizardPage or TsgcFMXWizardPage, so Caption (the SummaryCaption of the wizard), Description and the other page members work as on any page.

### Summary control

| Member | Type | Description |
| --- | --- | --- |
| Model | TsgcWizardSummaryModel | Public, read only. The sections, their answers, the layout and the scroll position. |
| Wizard | wizard class | Public, read only. The wizard of the summary. |
| EditAt(X, Y) | Integer | The index of the section whose Edit link is under the point, -1 when none. X and Y are Integer in VCL and Single in FMX. |
| EditSection(aIndex) | Boolean | Uses the Edit link of the section aIndex, the same as a click: it calls SummaryEdit of the wizard with the page of that section. |
| SummaryChanged |  | Repaints the control and tells screen readers that the sections changed. Call it after a change of the model by code. |

The control takes the focus. Up, Down, Home and End move the focus between the Edit links, Page Up and Page Down scroll, Space and Enter use the focused link, and the mouse wheel scrolls. It follows the theme, the high contrast colours and the right to left layout of the wizard.

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Model: TsgcWizardSummaryModel (read-only)` | `TsgcWizardSummaryModel` | Public, read only. The sections, their answers, the layout and the scroll position. |
| `Wizard: TsgcVCLWizard (read-only)` | `TsgcVCLWizard` | Public, read only. The wizard of the summary. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `MaxFPS: Integer` | `Integer` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Methods

```pascal
function EditAt(X, Y: Integer): Integer;
function EditSection(aIndex: Integer): Boolean;
procedure SummaryChanged;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

| Methods | Description |
| --- | --- |
| `EditAt` | The index of the section whose Edit link is under the point, -1 when none. X and Y are Integer in VCL and Single in FMX. |
| `EditSection` | Uses the Edit link of the section aIndex, the same as a click: it calls SummaryEdit of the wizard with the page of that section. |
| `SummaryChanged` | Repaints the control and tells screen readers that the sections changed. Call it after a change of the model by code. |

## Method details

### EditAt

The index of the section whose Edit link is under the point, -1 when none. X and Y are Integer in VCL and Single in FMX.

```pascal
function EditAt(X, Y: Integer): Integer;
```

```cpp
int __fastcall EditAt(int X, int Y);
```

### EditSection

Uses the Edit link of the section aIndex, the same as a click: it calls SummaryEdit of the wizard with the page of that section.

```pascal
function EditSection(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall EditSection(int aIndex);
```

### SummaryChanged

Repaints the control and tells screen readers that the sections changed. Call it after a change of the model by code.

```pascal
procedure SummaryChanged;
```

```cpp
void __fastcall SummaryChanged();
```

