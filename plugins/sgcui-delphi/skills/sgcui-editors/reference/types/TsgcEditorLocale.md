# TsgcEditorLocale

kind: class
unit: sgcEditors_Date

## Overview

**Unit:** sgcEditors_Date

**TsgcEditorLocale** holds the day and month names, the date and time formats, the separators and the first day of the week that the date models use to draw and to parse. A control keeps a locale of its own and fills it from its FormatSettings, so on a form you set FormatSettings, see Localisation. Use TsgcEditorLocale with a model you create yourself, such as a headless TsgcCalendarModel, and with the date functions of the unit.

TsgcCalendarModel and TsgcDatePickerModel have a Locale property. The model does not own the locale, and nil (default) uses sgcEditorDefaultLocale, a shared locale captured from the user locale on first use. Fill the locale first and assign it afterwards, because the model draws again when Locale is assigned, not when a property of the locale changes.

### Functions

| Function | Returns | Description |
| --- | --- | --- |
| sgcEditorDefaultLocale | TsgcEditorLocale | The shared locale the models use when their Locale is nil. Do not free it. |
| sgcEditorFormatDateTime(aDateTime, aFormat, aLocale = nil) | string | Writes a date and time with a DisplayFormat and the names of a locale. |
| sgcEditorParseDateTime(aText, aFormat, aReference, out aDateTime, aLocale = nil) | Boolean | The lenient parse of the pickers. The fields the text lacks come from aReference. |
| sgcEditorFirstDayOf(aFirstDay, aLocale = nil) | TsgcEditorWeekDay | Resolves a TsgcEditorFirstDayOfWeek, so efdLocale gives the FirstDayOfWeek of the locale. |

**Events**

TsgcEditorLocale has no events.

### Example: A German calendar on a server

```pascal
uses
  SysUtils, Classes,
  sgcEditors_Types, sgcEditors_Date, sgcEditors_Calendar;

procedure RenderGermanCalendar(const aFileName: string);
var
  oLocale: TsgcEditorLocale;
  oCalendar: TsgcCalendarModel;
begin
  // a locale of its own; the shared default locale stays as it is
  oLocale := TsgcEditorLocale.Create;
  try
    oLocale.CaptureSettings(TFormatSettings.Create('de-DE'));
    // CaptureSettings keeps the first day of the week, so set it
    oLocale.FirstDayOfWeek := ewdMonday;
    oCalendar := TsgcCalendarModel.Create;
    try
      // fill the locale first, then assign it; the model does not own it
      oCalendar.Locale := oLocale;
      oCalendar.ShowWeekNumbers := True;
      oCalendar.DisplayMonth := EncodeDate(2026, 10, 1);
      oCalendar.SaveToPNG(aFileName, 280, 240);
    finally
      oCalendar.Free;
    end;
  finally
    oLocale.Free;
  end;
end;

function GermanDateText(const aDate: TDateTime): string;
var
  oLocale: TsgcEditorLocale;
begin
  oLocale := TsgcEditorLocale.Create;
  try
    oLocale.CaptureSettings(TFormatSettings.Create('de-DE'));
    // the long day and month names of the locale
    Result := sgcEditorFormatDateTime(aDate, 'dddd, d. mmmm yyyy', oLocale);
  finally
    oLocale.Free;
  end;
end;
```

C++Builder: The calendar in C++Builder:

```cpp
#include <vcl.h>
#include "sgcEditors_Types.hpp"
#include "sgcEditors_Date.hpp"
#include "sgcEditors_Calendar.hpp"

void __fastcall RenderGermanCalendar(const String FileName)
{
  TsgcEditorLocale *Locale = new TsgcEditorLocale();
  try
  {
    Locale->CaptureSettings(TFormatSettings::Create("de-DE"));
    // CaptureSettings keeps the first day of the week, so set it
    Locale->FirstDayOfWeek = ewdMonday;
    TsgcCalendarModel *Calendar = new TsgcCalendarModel();
    try
    {
      // fill the locale first, then assign it; the model does not own it
      Calendar->Locale = Locale;
      Calendar->ShowWeekNumbers = true;
      Calendar->DisplayMonth = EncodeDate(2026, 10, 1);
      Calendar->SaveToPNG(FileName, 280, 240, 1.0);
    }
    __finally
    {
      delete Calendar;
    }
  }
  __finally
  {
    delete Locale;
  }
}
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `ShortDayNames[aDay: TsgcEditorWeekDay]: string` | `string` | The names of a TsgcEditorWeekDay, ewdMonday to ewdSunday. |
| `LongDayNames[aDay: TsgcEditorWeekDay]: string` | `string` | The names of a TsgcEditorWeekDay, ewdMonday to ewdSunday. |
| `ShortMonthNames[aMonth: Integer]: string` | `string` | The names of a month, 1 to 12. |
| `LongMonthNames[aMonth: Integer]: string` | `string` | The names of a month, 1 to 12. |
| `ShortDateFormat: string` | `string` | The date formats. An empty DisplayFormat of a date picker uses ShortDateFormat. |
| `LongDateFormat: string` | `string` | The date formats. An empty DisplayFormat of a date picker uses ShortDateFormat. |
| `ShortTimeFormat: string` | `string` | The time formats. An empty DisplayFormat of a time picker uses ShortTimeFormat. |
| `LongTimeFormat: string` | `string` | The time formats. An empty DisplayFormat of a time picker uses ShortTimeFormat. |
| `TimeAMString: string` | `string` | The AM and PM texts of a 12 hour format. |
| `TimePMString: string` | `string` | The AM and PM texts of a 12 hour format. |
| `DateSeparator: Char` | `Char` | Written where a format has / and :. |
| `TimeSeparator: Char` | `Char` | Written where a format has / and :. |
| `FirstDayOfWeek: TsgcEditorWeekDay` | `TsgcEditorWeekDay` | The first day of the week that efdLocale stands for. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Capture;
procedure CaptureSettings(const aSettings: TFormatSettings);
```

| Methods | Description |
| --- | --- |
| `Assign` | Copies another locale. |
| `Capture` | Takes the names, the formats and the separators from the RTL, and the first day of the week from the operating system, Monday when it has none. |
| `CaptureSettings` | Takes the names, the formats and the separators from aSettings, such as TFormatSettings.Create('de-DE'). FirstDayOfWeek is kept. |

## Method details

### Assign

Copies another locale.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### Capture

Takes the names, the formats and the separators from the RTL, and the first day of the week from the operating system, Monday when it has none.

```pascal
procedure Capture;
```

```cpp
void __fastcall Capture();
```

### CaptureSettings

Takes the names, the formats and the separators from aSettings, such as TFormatSettings.Create('de-DE'). FirstDayOfWeek is kept.

```pascal
procedure CaptureSettings(const aSettings: TFormatSettings);
```

```cpp
void __fastcall CaptureSettings(const TFormatSettings &aSettings);
```

