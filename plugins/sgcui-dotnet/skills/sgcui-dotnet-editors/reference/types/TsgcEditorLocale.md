# TsgcEditorLocale

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `char DateSeparator { get; set; }` | `char` | Written where a format has / and :. |
| `TsgcEditorWeekDay FirstDayOfWeek { get; set; }` | `TsgcEditorWeekDay` | The first day of the week that efdLocale stands for. |
| `string LongDateFormat { get; set; }` | `string` | The date formats. An empty DisplayFormat of a date picker uses ShortDateFormat. |
| `TsgcEditorLocaleDayNames LongDayNames { get; }` | `TsgcEditorLocaleDayNames` | The names of a TsgcEditorWeekDay, ewdMonday to ewdSunday. |
| `TsgcEditorLocaleMonthNames LongMonthNames { get; }` | `TsgcEditorLocaleMonthNames` | The names of a month, 1 to 12. |
| `string LongTimeFormat { get; set; }` | `string` | The time formats. An empty DisplayFormat of a time picker uses ShortTimeFormat. |
| `string ShortDateFormat { get; set; }` | `string` | The date formats. An empty DisplayFormat of a date picker uses ShortDateFormat. |
| `TsgcEditorLocaleDayNames ShortDayNames { get; }` | `TsgcEditorLocaleDayNames` | The names of a TsgcEditorWeekDay, ewdMonday to ewdSunday. |
| `TsgcEditorLocaleMonthNames ShortMonthNames { get; }` | `TsgcEditorLocaleMonthNames` | The names of a month, 1 to 12. |
| `string ShortTimeFormat { get; set; }` | `string` | The time formats. An empty DisplayFormat of a time picker uses ShortTimeFormat. |
| `string TimeAMString { get; set; }` | `string` | The AM and PM texts of a 12 hour format. |
| `string TimePMString { get; set; }` | `string` | The AM and PM texts of a 12 hour format. |
| `char TimeSeparator { get; set; }` | `char` | Written where a format has / and :. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | Copies another locale. |
| `void Capture()` | `void` | Takes the names, the formats and the separators from the RTL, and the first day of the week from the operating system, Monday when it has none. |
| `void CaptureSettings(TsgcEditorFormatSettings aSettings)` | `void` | Takes the names, the formats and the separators from aSettings, such as TFormatSettings.Create('de-DE'). FirstDayOfWeek is kept. |

