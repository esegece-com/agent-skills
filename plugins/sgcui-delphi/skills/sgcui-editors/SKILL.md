---
name: sgcui-editors
description: Use for the eSeGeCe sgcEditors input controls in Delphi or C++Builder: date, time and month calendar pickers, range slider, rating, check and radio groups, spin, color, token, button, search, mask, currency, lookup and memo edits, and their data-aware DB variants.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcEditors

sgcEditors is the set of input controls for a form: calendar, date and time
pickers, range slider, colour picker, token edit, rating, check and radio
groups, spin, button, search, masked, currency and lookup edits and a memo.
Each of the seventeen controls exists for VCL and for FireMonkey with the
same properties and events, and twelve of them have a data-aware variant.

## When to use this skill

- Build a data entry form with modern pickers instead of `TDateTimePicker`,
  `TSpinEdit`, `TMaskEdit` or a plain `TEdit`
- Bind input controls to dataset fields (`TsgcVCLDB*`, `TsgcFMXDB*`)
- Pick dates, times, ranges, colours, ratings or tags
- Enter currency with grouping while typing, or masked values such as phones
- Offer a multi column lookup that filters as you type
- Validate the form and show the errors next to each field

The validator itself lives in `sgcui-core`; the editors only add their own
checks to it. For the grid that uses these controls as cell editors load
`sgcui-grid`.

## Install and uses clause

The controls are on the SGC Editors palette page. One unit per family:

| Unit (VCL) | Unit (FMX) | Controls |
| --- | --- | --- |
| `sgcEditors_VCL_Date` | `sgcEditors_FMX_Date` | month calendar, date, time, date and time pickers |
| `sgcEditors_VCL_Value` | `sgcEditors_FMX_Value` | spin edit, range slider, rating |
| `sgcEditors_VCL_Color` | `sgcEditors_FMX_Color` | colour picker |
| `sgcEditors_VCL_Token` | `sgcEditors_FMX_Token` | token edit |
| `sgcEditors_VCL_Button` | `sgcEditors_FMX_Button` | button edit, search edit |
| `sgcEditors_VCL_Mask` | `sgcEditors_FMX_Mask` | masked edit, currency edit |
| `sgcEditors_VCL_Lookup` | `sgcEditors_FMX_Lookup` | lookup edit |
| `sgcEditors_VCL_Memo` | `sgcEditors_FMX_Memo` | memo |
| `sgcEditors_VCL_CheckGroup`, `_RadioGroup` | `sgcEditors_FMX_CheckGroup`, `_RadioGroup` | check group, radio group |
| `sgcEditors_VCL_DB` | `sgcEditors_FMX_DB` | the data-aware controls |

`sgcEditors_Types` holds the shared enumerations (`ecpHex`, `emmContains` ...).

## Before you start, ask the developer

1. **VCL or FireMonkey?** FireMonkey needs Delphi XE6 or later.
2. **Bound to a dataset or not?** The data-aware controls are Registered
   only. In Community the `sgcEditors_*_DB` units compile empty, and a form
   that contains one does not load.
3. **Can the value be empty?** The pickers, the spin edit and the currency
   edit only show an empty value with `AllowEmpty := True` (default on the
   data-aware ones). Check `IsEmpty` before reading `Date` or `Value`.
4. **Which Community limits matter?** No HSV square or alpha bar in the
   colour picker, no token auto-complete list, one thumb on the range slider.

## Components in this skill

| VCL | Use it for |
| --- | --- |
| `TsgcVCLMonthCalendar` | Drawn calendar, single date or range, week numbers |
| `TsgcVCLDatePicker`, `TsgcVCLTimePicker`, `TsgcVCLDateTimePicker` | Native edit plus a drop-down calendar or time list |
| `TsgcVCLSpinEdit` | Number with limits, steps and `Units` text |
| `TsgcVCLRangeSlider` | One or two thumbs, ticks and labels |
| `TsgcVCLRating` | Stars, hearts, circles, half or exact values |
| `TsgcVCLColorPicker` | Swatches, HSV, alpha and a hex edit |
| `TsgcVCLTokenEdit` | Chips with auto-complete |
| `TsgcVCLCheckGroup`, `TsgcVCLRadioGroup` | Drawn groups read and written as one value |
| `TsgcVCLButtonEdit`, `TsgcVCLSearchEdit` | Edit with buttons, search delay and history |
| `TsgcVCLMaskEdit`, `TsgcVCLCurrencyEdit` | Input mask, currency with symbol or ISO code |
| `TsgcVCLLookupEdit` | Multi column drop-down filtered as you type |
| `TsgcVCLMemo` | Memo with placeholder, counter and auto height |
| `TsgcVCLDB*` | Data-aware variants with `DataSource`, `DataField` and `Field` |

Every VCL class has a `TsgcFMX*` twin.

## Quickstart, a booking form

Set the limits of a spin edit before its `Value`, or the value is clamped to
the old limits.

```pascal
uses
  SysUtils, Classes, Controls, Forms,
  sgcEditors_VCL_Date, sgcEditors_VCL_Value, sgcEditors_VCL_Mask,
  sgcEditors_VCL_Lookup;

procedure CreateBookingEditors(aForm: TForm);
var
  oArrival: TsgcVCLDatePicker;
  oGuests: TsgcVCLSpinEdit;
  oDeposit: TsgcVCLCurrencyEdit;
  oCountry: TsgcVCLLookupEdit;
begin
  oArrival := TsgcVCLDatePicker.Create(aForm);
  oArrival.Parent := aForm;
  oArrival.SetBounds(16, 16, 160, 28);
  oArrival.MinDate := Date;
  oArrival.Date := Date + 1;
  // the limits first; MinValue = MaxValue means no limit
  oGuests := TsgcVCLSpinEdit.Create(aForm);
  oGuests.Parent := aForm;
  oGuests.SetBounds(16, 56, 120, 28);
  oGuests.MinValue := 1;
  oGuests.MaxValue := 12;
  oGuests.Value := 2;
  oGuests.Units := 'guests';
  oDeposit := TsgcVCLCurrencyEdit.Create(aForm);
  oDeposit.Parent := aForm;
  oDeposit.SetBounds(16, 96, 160, 28);
  oDeposit.CurrencyCode := 'EUR';
  oDeposit.Value := 250;
  // one row per line, cells split by ColumnDelimiter ('|')
  oCountry := TsgcVCLLookupEdit.Create(aForm);
  oCountry.Parent := aForm;
  oCountry.SetBounds(16, 136, 240, 28);
  oCountry.Items.Add('DE|Germany');
  oCountry.Items.Add('ES|Spain');
  oCountry.Items.Add('IT|Italy');
  oCountry.KeyColumn := 0;
  oCountry.DisplayColumn := 1;
  oCountry.KeyValue := 'ES';
end;
```

`OnChange` fires for every new value, typed, picked or stepped. The range
slider also has `OnChangeComplete`, which fires once when a drag ends.

FireMonkey uses the same names:

```pascal
uses
  SysUtils, Classes, FMX.Forms,
  sgcEditors_Types, sgcEditors_FMX_Date, sgcEditors_FMX_Value,
  sgcEditors_FMX_Color;

procedure CreateFiltersFMX(aForm: TForm);
var
  oDay: TsgcFMXDatePicker;
  oPrice: TsgcFMXRangeSlider;
  oColour: TsgcFMXColorPicker;
begin
  oDay := TsgcFMXDatePicker.Create(aForm);
  oDay.Parent := aForm;
  oDay.SetBounds(16, 16, 180, 32);
  oDay.Date := Date;
  oPrice := TsgcFMXRangeSlider.Create(aForm);
  oPrice.Parent := aForm;
  oPrice.SetBounds(16, 64, 320, 56);
  oPrice.Min := 0;
  oPrice.Max := 500;
  oPrice.RangeMode := True; // two thumbs: Value and EndValue
  oPrice.Step := 10;
  oPrice.Value := 100;
  oPrice.EndValue := 300;
  oColour := TsgcFMXColorPicker.Create(aForm);
  oColour.Parent := aForm;
  oColour.SetBounds(16, 136, 240, 120);
  oColour.Parts := [ecpSwatches, ecpHex];
  oColour.SelectedColor := $FF2A78D6; // ARGB
end;
```

## Binding to a dataset

The data-aware controls work like `TDBEdit`: set `DataSource` and
`DataField`. A user change puts the dataset in edit mode; Enter or leaving
the control writes the field, Escape restores it.

```pascal
uses
  SysUtils, Classes, Controls, Forms, DB,
  sgcEditors_VCL_DB;

procedure CreateDataEditors(aForm: TForm; aSource: TDataSource);
var
  oCheckIn: TsgcVCLDBDatePicker;
  oNights: TsgcVCLDBSpinEdit;
  oScore: TsgcVCLDBRating;
  oBudget: TsgcVCLDBRangeSlider;
begin
  oCheckIn := TsgcVCLDBDatePicker.Create(aForm);
  oCheckIn.Parent := aForm;
  oCheckIn.SetBounds(16, 16, 160, 28);
  oCheckIn.DataSource := aSource;
  oCheckIn.DataField := 'CheckIn';
  oNights := TsgcVCLDBSpinEdit.Create(aForm);
  oNights.Parent := aForm;
  oNights.SetBounds(16, 56, 120, 28);
  oNights.DataSource := aSource;
  oNights.DataField := 'Nights';
  oScore := TsgcVCLDBRating.Create(aForm);
  oScore.Parent := aForm;
  oScore.SetBounds(16, 96, 160, 28);
  oScore.DataSource := aSource;
  oScore.DataField := 'Score';
  // range mode: DataField is the low thumb, EndDataField the high one
  oBudget := TsgcVCLDBRangeSlider.Create(aForm);
  oBudget.Parent := aForm;
  oBudget.SetBounds(16, 136, 320, 48);
  oBudget.RangeMode := True;
  oBudget.DataSource := aSource;
  oBudget.DataField := 'BudgetFrom';
  oBudget.EndDataField := 'BudgetTo';
end;
```

`TsgcVCLDBLookupEdit` also takes `ListSource`, `KeyField` and `ListField`
for the list dataset. A required field (`TField.Required`) that is empty
makes the text controls invalid for a validator.

## Things that catch people out

- Setting `Value` or `Date` in code on a data-aware control counts as a user
  change and puts the dataset in edit mode.
- `AccentColor`, `SelectedColor` and the other colours are ARGB
  `TsgcUIColor` values (`$FF2A78D6`), not VCL `TColor`. 0 means the theme
  accent. `Theme = utDefault` follows the application theme.
- The text controls host a native inner edit (`InnerEdit`), so IME and
  clipboard behave natively, but the frame is drawn by the control.
- In FireMonkey, Tab moves the focus before a control sees it, so the range
  slider and the colour picker use Ctrl with the arrow keys between parts.
- The validator of `sgcui-core` reads canonical values: a date as
  `2026-10-20`, a number with a `.` decimal separator. Write `uvrRange`
  bounds in that form.
- Code that sets Registered only members (`AutoCompleteItems`,
  `AutoCompleteMatch`, the DB controls) must sit inside
  `{$IFDEF SGC_EDITORS_ADVANCED}` if it also has to build in Community.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form.
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

