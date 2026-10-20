# TsgcMapGeocoder

unit: sgcMaps_Geocoding

Add `sgcMaps_Geocoding` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Provider: TsgcMapGeocodingProvider` | [TsgcMapGeocodingProvider](../types/TsgcMapGeocodingProvider.md) | `__property TsgcMapGeocodingProvider Provider;` |
| `NominatimURL: string` | `string` | `__property UnicodeString NominatimURL;` |
| `MaxResults: Integer` | `Integer` | `__property int MaxResults;` |
| `CountryCodes: string` | `string` | `__property UnicodeString CountryCodes;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |
| `Referer: string` | `string` | `__property UnicodeString Referer;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnGeocodeResult: TsgcMapGeocodeResultEvent` | [TsgcMapGeocodeResultEvent](../types/TsgcMapGeocodeResultEvent.md) | `__property TsgcMapGeocodeResultEvent OnGeocodeResult;` |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](../types/TsgcMapServiceErrorEvent.md) | `__property TsgcMapServiceErrorEvent OnError;` |

## Methods

Delphi

```pascal
function Geocode(const aQuery: string; aResults: TsgcMapGeocodingResults): Boolean;
function ReverseGeocode(aLat, aLon: Double; aResults: TsgcMapGeocodingResults): Boolean;
procedure GeocodeAsync(const aQuery: string);
procedure ReverseGeocodeAsync(aLat, aLon: Double);
function BuildURL(const aQuery: string): string;
function BuildReverseURL(aLat, aLon: Double): string;
class procedure ParseResponse(aProvider: TsgcMapGeocodingProvider; const aJSON: string; aResults: TsgcMapGeocodingResults);
class procedure ParseNominatim(const aJSON: string; aResults: TsgcMapGeocodingResults);
class procedure ParseGoogle(const aJSON: string; aResults: TsgcMapGeocodingResults);
class procedure ParseHere(const aJSON: string; aResults: TsgcMapGeocodingResults);
class procedure ParseAzure(const aJSON: string; aResults: TsgcMapGeocodingResults);
class procedure ParseMapBox(const aJSON: string; aResults: TsgcMapGeocodingResults);
class procedure ParseOpenRouteService(const aJSON: string; aResults: TsgcMapGeocodingResults);
class procedure ParseGeoApify(const aJSON: string; aResults: TsgcMapGeocodingResults);
```

C++Builder

```cpp
bool __fastcall Geocode(const UnicodeString aQuery, TsgcMapGeocodingResults * aResults);
bool __fastcall ReverseGeocode(double aLat, double aLon, TsgcMapGeocodingResults * aResults);
void __fastcall GeocodeAsync(const UnicodeString aQuery);
void __fastcall ReverseGeocodeAsync(double aLat, double aLon);
UnicodeString __fastcall BuildURL(const UnicodeString aQuery);
UnicodeString __fastcall BuildReverseURL(double aLat, double aLon);
static void __fastcall ParseResponse(TsgcMapGeocodingProvider aProvider, const UnicodeString aJSON, TsgcMapGeocodingResults * aResults);
static void __fastcall ParseNominatim(const UnicodeString aJSON, TsgcMapGeocodingResults * aResults);
static void __fastcall ParseGoogle(const UnicodeString aJSON, TsgcMapGeocodingResults * aResults);
static void __fastcall ParseHere(const UnicodeString aJSON, TsgcMapGeocodingResults * aResults);
static void __fastcall ParseAzure(const UnicodeString aJSON, TsgcMapGeocodingResults * aResults);
static void __fastcall ParseMapBox(const UnicodeString aJSON, TsgcMapGeocodingResults * aResults);
static void __fastcall ParseOpenRouteService(const UnicodeString aJSON, TsgcMapGeocodingResults * aResults);
static void __fastcall ParseGeoApify(const UnicodeString aJSON, TsgcMapGeocodingResults * aResults);
```

