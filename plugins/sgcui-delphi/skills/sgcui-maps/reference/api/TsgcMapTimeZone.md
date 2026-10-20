# TsgcMapTimeZone

unit: sgcMaps_TimeZone

Add `sgcMaps_TimeZone` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Provider: TsgcMapTimeZoneProvider` | [TsgcMapTimeZoneProvider](../types/TsgcMapTimeZoneProvider.md) | `__property TsgcMapTimeZoneProvider Provider;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |
| `Referer: string` | `string` | `__property UnicodeString Referer;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnTimeZoneResult: TsgcMapTimeZoneResultEvent` | [TsgcMapTimeZoneResultEvent](../types/TsgcMapTimeZoneResultEvent.md) | `__property TsgcMapTimeZoneResultEvent OnTimeZoneResult;` |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](../types/TsgcMapServiceErrorEvent.md) | `__property TsgcMapServiceErrorEvent OnError;` |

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

