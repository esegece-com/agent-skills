# TsgcMapTimeZone

unit: sgcMaps_TimeZone

Add `sgcMaps_TimeZone` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_TimeZone

Returns the time zone of a coordinate: its IANA identifier, the offset from UTC and the local time.

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Key |
| --- | --- | --- |
| mtzTimeAPI | TimeAPI (timeapi.io). The default. | No |
| mtzGeoNames | GeoNames. ApiKey is the GeoNames user name. | User name |
| mtzGoogle | Google Time Zone API | Yes |
| mtzAzure | Azure Maps Timezone | Yes |

The optional **aUtcTime** parameter (0 means now) is honored by Google and Azure. TimeAPI and GeoNames always answer for the current time.

### Results

TsgcMapTimeZoneInfo has **TimeZoneId** ('Europe/Madrid'), **Name** (the display name when the provider returns one, otherwise the TimeZoneId), **UtcOffsetSeconds** (standard plus daylight saving), **DstOffsetSeconds** (the daylight saving part), **IsDst** and **LocalTime** (ISO 8601 without offset).

### Example: Time zone of a coordinate

```pascal
procedure TForm1.btnTimeZoneClick(Sender: TObject);
var
  oInfo: TsgcMapTimeZoneInfo;
begin
  sgcMapTimeZone1.Provider := mtzTimeAPI;
  oInfo := TsgcMapTimeZoneInfo.Create;
  try
    if sgcMapTimeZone1.GetTimeZone(35.6762, 139.6503, oInfo) then
      memoLog.Lines.Add(Format('%s, UTC offset %d s, local time %s',
        [oInfo.TimeZoneId, oInfo.UtcOffsetSeconds, oInfo.LocalTime]))
    else
      memoLog.Lines.Add('Time zone failed: ' + sgcMapTimeZone1.LastError);
  finally
    oInfo.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Provider: TsgcMapTimeZoneProvider` | [TsgcMapTimeZoneProvider](../types/TsgcMapTimeZoneProvider.md) | `__property TsgcMapTimeZoneProvider Provider;` | The time zone service. |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` |  |
| `Language: string` | `string` | `__property UnicodeString Language;` |  |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |  |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |  |
| `Referer: string` | `string` | `__property UnicodeString Referer;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnTimeZoneResult: TsgcMapTimeZoneResultEvent` | [TsgcMapTimeZoneResultEvent](../types/TsgcMapTimeZoneResultEvent.md) | `__property TsgcMapTimeZoneResultEvent OnTimeZoneResult;` | The answer of an asynchronous request, in the main thread. The object is freed when the event returns. |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](../types/TsgcMapServiceErrorEvent.md) | `__property TsgcMapServiceErrorEvent OnError;` |  |

## Methods

Delphi

```pascal
function GetTimeZone(aLat, aLon: Double; aInfo: TsgcMapTimeZoneInfo; aUtcTime: TDateTime = 0): Boolean;
procedure GetTimeZoneAsync(aLat, aLon: Double; aUtcTime: TDateTime = 0);
function BuildURL(aLat, aLon: Double; aUtcTime: TDateTime): string;
class function UtcNow: TDateTime;
class procedure ParseResponse(aProvider: TsgcMapTimeZoneProvider; const aJSON: string; aInfo: TsgcMapTimeZoneInfo; aUtcTime: TDateTime);
class procedure ParseTimeAPI(const aJSON: string; aInfo: TsgcMapTimeZoneInfo);
class procedure ParseGeoNames(const aJSON: string; aInfo: TsgcMapTimeZoneInfo; aUtcTime: TDateTime);
class procedure ParseGoogle(const aJSON: string; aInfo: TsgcMapTimeZoneInfo; aUtcTime: TDateTime);
class procedure ParseAzure(const aJSON: string; aInfo: TsgcMapTimeZoneInfo);
```

C++Builder

```cpp
bool __fastcall GetTimeZone(double aLat, double aLon, TsgcMapTimeZoneInfo * aInfo, System::TDateTime aUtcTime = 0);
void __fastcall GetTimeZoneAsync(double aLat, double aLon, System::TDateTime aUtcTime = 0);
UnicodeString __fastcall BuildURL(double aLat, double aLon, System::TDateTime aUtcTime);
static System::TDateTime __fastcall UtcNow();
static void __fastcall ParseResponse(TsgcMapTimeZoneProvider aProvider, const UnicodeString aJSON, TsgcMapTimeZoneInfo * aInfo, System::TDateTime aUtcTime);
static void __fastcall ParseTimeAPI(const UnicodeString aJSON, TsgcMapTimeZoneInfo * aInfo);
static void __fastcall ParseGeoNames(const UnicodeString aJSON, TsgcMapTimeZoneInfo * aInfo, System::TDateTime aUtcTime);
static void __fastcall ParseGoogle(const UnicodeString aJSON, TsgcMapTimeZoneInfo * aInfo, System::TDateTime aUtcTime);
static void __fastcall ParseAzure(const UnicodeString aJSON, TsgcMapTimeZoneInfo * aInfo);
```

| Methods | Description |
| --- | --- |
| `GetTimeZone` | Fills aInfo with the time zone of the coordinate. |
| `GetTimeZoneAsync` | Asynchronous GetTimeZone. The answer arrives in OnTimeZoneResult. |
| `UtcNow` | Class function: the current UTC time. |

## Method details

### GetTimeZone

Fills aInfo with the time zone of the coordinate.

```pascal
function GetTimeZone(aLat, aLon: Double; aInfo: TsgcMapTimeZoneInfo; aUtcTime: TDateTime = 0): Boolean;
```

```cpp
bool __fastcall GetTimeZone(double aLat, double aLon, TsgcMapTimeZoneInfo * aInfo, System::TDateTime aUtcTime = 0);
```

### GetTimeZoneAsync

Asynchronous GetTimeZone. The answer arrives in OnTimeZoneResult.

```pascal
procedure GetTimeZoneAsync(aLat, aLon: Double; aUtcTime: TDateTime = 0);
```

```cpp
void __fastcall GetTimeZoneAsync(double aLat, double aLon, System::TDateTime aUtcTime = 0);
```

### UtcNow

Class function: the current UTC time.

```pascal
class function UtcNow: TDateTime;
```

```cpp
static System::TDateTime __fastcall UtcNow();
```

