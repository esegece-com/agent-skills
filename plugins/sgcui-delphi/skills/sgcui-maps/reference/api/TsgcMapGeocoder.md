# TsgcMapGeocoder

unit: sgcMaps_Geocoding

Add `sgcMaps_Geocoding` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_Geocoding

Turns an address or a place name into coordinates (geocoding), and coordinates into an address (reverse geocoding).

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Key |
| --- | --- | --- |
| mgpNominatim | Nominatim (OpenStreetMap). The default. NominatimURL points to a self-hosted instance. | No |
| mgpGoogle | Google Geocoding API | Yes |
| mgpHere | HERE Geocoding and Search | Yes |
| mgpAzure | Azure Maps Search | Yes |
| mgpMapBox | Mapbox Geocoding | Yes |
| mgpOpenRouteService | OpenRouteService Geocode | Yes |
| mgpGeoApify | Geoapify Geocoding | Yes |

### Results

Each result is a TsgcMapGeocodingResult with **Latitude**, **Longitude**, **DisplayName**, **Street**, **HouseNumber**, **PostalCode**, **City**, **State**, **Country**, **CountryCode** (ISO alpha-2 when the provider returns it, alpha-3 for HERE), **Confidence** (0 to 1, 0 when unknown) and the bounding box **BoundsNorth**, **BoundsSouth**, **BoundsEast** and **BoundsWest** (see HasBounds). The same result classes are used by TsgcMapOfflineGeocoder.

### Example: Geocoding and reverse geocoding

```pascal
procedure TForm1.btnGeocodeClick(Sender: TObject);
var
  oResults: TsgcMapGeocodingResults;
begin
  sgcMapGeocoder1.Provider := mgpNominatim;
  sgcMapGeocoder1.MaxResults := 3;
  oResults := TsgcMapGeocodingResults.Create;
  try
    if sgcMapGeocoder1.Geocode('Plaza Mayor, Madrid', oResults) then
    begin
      sgcVCLMap1.SetCenter(oResults[0].Latitude, oResults[0].Longitude);
      sgcVCLMap1.AddMarker(oResults[0].Latitude, oResults[0].Longitude,
        oResults[0].DisplayName);
    end
    else
      memoLog.Lines.Add('Geocode failed: ' + sgcMapGeocoder1.LastError);
  finally
    oResults.Free;
  end;
end;

procedure TForm1.btnReverseClick(Sender: TObject);
begin
  sgcMapGeocoder1.OnGeocodeResult := sgcMapGeocoder1GeocodeResult;
  sgcMapGeocoder1.ReverseGeocodeAsync(sgcVCLMap1.CenterLatitude,
    sgcVCLMap1.CenterLongitude);
end;

procedure TForm1.sgcMapGeocoder1GeocodeResult(Sender: TObject;
  aResults: TsgcMapGeocodingResults);
begin
  // aResults is owned by the component: copy what you need to keep
  if aResults.Count > 0 then
    memoLog.Lines.Add(aResults[0].DisplayName);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Provider: TsgcMapGeocodingProvider` | [TsgcMapGeocodingProvider](../types/TsgcMapGeocodingProvider.md) | `__property TsgcMapGeocodingProvider Provider;` | The geocoding service. |
| `NominatimURL: string` | `string` | `__property UnicodeString NominatimURL;` | Base URL of the Nominatim server. |
| `MaxResults: Integer` | `Integer` | `__property int MaxResults;` | Maximum number of results. |
| `CountryCodes: string` | `string` | `__property UnicodeString CountryCodes;` | Comma separated country filter with ISO 3166-1 alpha-2 codes ('es,fr'). HERE expects alpha-3 codes ('ESP,FRA') and Azure ignores it. |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` |  |
| `Language: string` | `string` | `__property UnicodeString Language;` |  |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |  |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |  |
| `Referer: string` | `string` | `__property UnicodeString Referer;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnGeocodeResult: TsgcMapGeocodeResultEvent` | [TsgcMapGeocodeResultEvent](../types/TsgcMapGeocodeResultEvent.md) | `__property TsgcMapGeocodeResultEvent OnGeocodeResult;` | The results of an asynchronous request, in the main thread. The list is freed when the event returns. |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](../types/TsgcMapServiceErrorEvent.md) | `__property TsgcMapServiceErrorEvent OnError;` |  |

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

| Methods | Description |
| --- | --- |
| `Geocode` | Searches an address or a place. True when at least one result was found. |
| `ReverseGeocode` | Finds the address at a coordinate. |
| `GeocodeAsync` | Asynchronous Geocode. The results arrive in OnGeocodeResult. |
| `ReverseGeocodeAsync` | Asynchronous ReverseGeocode. The results arrive in OnGeocodeResult. |
| `BuildURL` | The request URL for the current provider, useful for logging and tests. |
| `BuildReverseURL` | The request URL for the current provider, useful for logging and tests. |

## Method details

### Geocode

Searches an address or a place. True when at least one result was found.

```pascal
function Geocode(const aQuery: string; aResults: TsgcMapGeocodingResults): Boolean;
```

```cpp
bool __fastcall Geocode(const UnicodeString aQuery, TsgcMapGeocodingResults * aResults);
```

### ReverseGeocode

Finds the address at a coordinate.

```pascal
function ReverseGeocode(aLat, aLon: Double; aResults: TsgcMapGeocodingResults): Boolean;
```

```cpp
bool __fastcall ReverseGeocode(double aLat, double aLon, TsgcMapGeocodingResults * aResults);
```

### GeocodeAsync

Asynchronous Geocode. The results arrive in OnGeocodeResult.

```pascal
procedure GeocodeAsync(const aQuery: string);
```

```cpp
void __fastcall GeocodeAsync(const UnicodeString aQuery);
```

### ReverseGeocodeAsync

Asynchronous ReverseGeocode. The results arrive in OnGeocodeResult.

```pascal
procedure ReverseGeocodeAsync(aLat, aLon: Double);
```

```cpp
void __fastcall ReverseGeocodeAsync(double aLat, double aLon);
```

### BuildURL

The request URL for the current provider, useful for logging and tests.

```pascal
function BuildURL(const aQuery: string): string;
```

```cpp
UnicodeString __fastcall BuildURL(const UnicodeString aQuery);
```

### BuildReverseURL

The request URL for the current provider, useful for logging and tests.

```pascal
function BuildReverseURL(aLat, aLon: Double): string;
```

```cpp
UnicodeString __fastcall BuildReverseURL(double aLat, double aLon);
```

