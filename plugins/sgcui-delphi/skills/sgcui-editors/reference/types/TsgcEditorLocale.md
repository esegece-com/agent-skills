# TsgcEditorLocale

kind: class
unit: sgcEditors_Date

## Properties

| Delphi | Type |
| --- | --- |
| `ShortDayNames[aDay: TsgcEditorWeekDay]: string` | `string` |
| `LongDayNames[aDay: TsgcEditorWeekDay]: string` | `string` |
| `ShortMonthNames[aMonth: Integer]: string` | `string` |
| `LongMonthNames[aMonth: Integer]: string` | `string` |
| `ShortDateFormat: string` | `string` |
| `LongDateFormat: string` | `string` |
| `ShortTimeFormat: string` | `string` |
| `LongTimeFormat: string` | `string` |
| `TimeAMString: string` | `string` |
| `TimePMString: string` | `string` |
| `DateSeparator: Char` | `Char` |
| `TimeSeparator: Char` | `Char` |
| `FirstDayOfWeek: TsgcEditorWeekDay` | `TsgcEditorWeekDay` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Capture;
procedure CaptureSettings(const aSettings: TFormatSettings);
```

