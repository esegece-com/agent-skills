# TsgcMapPlaces

unit: sgcMaps_Places

Add `sgcMaps_Places` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_Places

Place autocomplete: suggestions for the text the user is typing, typically shown in a list under a search box.

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Key |
| --- | --- | --- |
| mplPhoton | Photon (komoot). The default. It accepts only the languages de, en and fr; any other Language is not sent. | No |
| mplNominatim | Nominatim. Throttled to one request per second, so do not use the public server for keystroke autocomplete. | No |
| mplGoogle | Google Places API (New). Suggestions have no coordinates: call Retrieve. | Yes |
| mplHere | HERE Autosuggest | Yes |
| mplMapBox | Mapbox Search Box API. Suggestions have no coordinates: call Retrieve. | Yes |
| mplGeoApify | Geoapify Autocomplete | Yes |

### Results

Each suggestion is a TsgcMapPlace with **Id** (the identifier of the provider, used by Retrieve), **Name**, **Address**, **Latitude**, **Longitude**, **HasCoordinates**, **Category** and **Distance** (meters from the bias position, -1 when unknown).

### Example: Suggestions while typing

```pascal
procedure TForm1.edtSearchChange(Sender: TObject);
begin
  if Length(edtSearch.Text) < 3 then
    Exit;
  // prefer the places near the center of the map
  sgcMapPlaces1.BiasLatitude := sgcVCLMap1.CenterLatitude;
  sgcMapPlaces1.BiasLongitude := sgcVCLMap1.CenterLongitude;
  sgcMapPlaces1.SuggestAsync(edtSearch.Text);
end;

procedure TForm1.sgcMapPlaces1SuggestResult(Sender: TObject;
  aResults: TsgcMapPlaceResults);
var
  i: Integer;
begin
  lbPlaces.Items.Clear;
  for i := 0 to aResults.Count - 1 do
    lbPlaces.Items.Add(aResults[i].Name + ', ' + aResults[i].Address);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SessionToken: string (read-only)` | `string` | `__property UnicodeString SessionToken /* read-only */;` | Token of the current search session. Public. |
| `Provider: TsgcMapPlacesProvider` | [TsgcMapPlacesProvider](../types/TsgcMapPlacesProvider.md) | `__property TsgcMapPlacesProvider Provider;` | The autocomplete service. |
| `NominatimURL: string` | `string` | `__property UnicodeString NominatimURL;` | Base URL of the Nominatim server. |
| `MaxResults: Integer` | `Integer` | `__property int MaxResults;` | Maximum number of suggestions. |
| `BiasLatitude: Double` | `Double` | `__property double BiasLatitude;` | Results near this position are preferred and get their Distance filled. Not used when both are 0. |
| `BiasLongitude: Double` | `Double` | `__property double BiasLongitude;` | Results near this position are preferred and get their Distance filled. Not used when both are 0. |
| `BiasRadius: Double` | `Double` | `__property double BiasRadius;` | Radius around the bias position, in meters. 0 means no radius. Used by Google, HERE and Nominatim. |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` |  |
| `Language: string` | `string` | `__property UnicodeString Language;` |  |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |  |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |  |
| `Referer: string` | `string` | `__property UnicodeString Referer;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnSuggestResult: TsgcMapSuggestResultEvent` | [TsgcMapSuggestResultEvent](../types/TsgcMapSuggestResultEvent.md) | `__property TsgcMapSuggestResultEvent OnSuggestResult;` | The suggestions of an asynchronous request, in the main thread. The list is freed when the event returns. |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](../types/TsgcMapServiceErrorEvent.md) | `__property TsgcMapServiceErrorEvent OnError;` |  |

## Methods

Delphi

```pascal
function HasBias: Boolean;
procedure NewSession;
function Suggest(const aText: string; aResults: TsgcMapPlaceResults): Boolean;
procedure SuggestAsync(const aText: string);
function Retrieve(aPlace: TsgcMapPlace): Boolean;
function BuildURL(const aText: string): string;
function BuildBody(const aText: string): string;
function BuildRetrieveURL(aPlace: TsgcMapPlace): string;
class procedure ParseResponse(aProvider: TsgcMapPlacesProvider; const aJSON: string; aResults: TsgcMapPlaceResults);
class procedure ParsePhoton(const aJSON: string; aResults: TsgcMapPlaceResults);
class procedure ParseNominatim(const aJSON: string; aResults: TsgcMapPlaceResults);
class procedure ParseGoogle(const aJSON: string; aResults: TsgcMapPlaceResults);
class procedure ParseHere(const aJSON: string; aResults: TsgcMapPlaceResults);
class procedure ParseMapBox(const aJSON: string; aResults: TsgcMapPlaceResults);
class procedure ParseGeoApify(const aJSON: string; aResults: TsgcMapPlaceResults);
class procedure ParseGoogleRetrieve(const aJSON: string; aPlace: TsgcMapPlace);
class procedure ParseMapBoxRetrieve(const aJSON: string; aPlace: TsgcMapPlace);
```

C++Builder

```cpp
bool __fastcall HasBias();
void __fastcall NewSession();
bool __fastcall Suggest(const UnicodeString aText, TsgcMapPlaceResults * aResults);
void __fastcall SuggestAsync(const UnicodeString aText);
bool __fastcall Retrieve(TsgcMapPlace * aPlace);
UnicodeString __fastcall BuildURL(const UnicodeString aText);
UnicodeString __fastcall BuildBody(const UnicodeString aText);
UnicodeString __fastcall BuildRetrieveURL(TsgcMapPlace * aPlace);
static void __fastcall ParseResponse(TsgcMapPlacesProvider aProvider, const UnicodeString aJSON, TsgcMapPlaceResults * aResults);
static void __fastcall ParsePhoton(const UnicodeString aJSON, TsgcMapPlaceResults * aResults);
static void __fastcall ParseNominatim(const UnicodeString aJSON, TsgcMapPlaceResults * aResults);
static void __fastcall ParseGoogle(const UnicodeString aJSON, TsgcMapPlaceResults * aResults);
static void __fastcall ParseHere(const UnicodeString aJSON, TsgcMapPlaceResults * aResults);
static void __fastcall ParseMapBox(const UnicodeString aJSON, TsgcMapPlaceResults * aResults);
static void __fastcall ParseGeoApify(const UnicodeString aJSON, TsgcMapPlaceResults * aResults);
static void __fastcall ParseGoogleRetrieve(const UnicodeString aJSON, TsgcMapPlace * aPlace);
static void __fastcall ParseMapBoxRetrieve(const UnicodeString aJSON, TsgcMapPlace * aPlace);
```

| Methods | Description |
| --- | --- |
| `NewSession` | Starts a new search session with a new SessionToken. |
| `Suggest` | Returns the suggestions for a text. True when at least one was found. |
| `SuggestAsync` | Asynchronous Suggest. The suggestions arrive in OnSuggestResult. |
| `Retrieve` | Fills the coordinates, and a missing name or address, of a suggestion. Only Google and Mapbox make a request; for the other providers it returns HasCoordinates. |

## Method details

### NewSession

Starts a new search session with a new SessionToken.

```pascal
procedure NewSession;
```

```cpp
void __fastcall NewSession();
```

### Suggest

Returns the suggestions for a text. True when at least one was found.

```pascal
function Suggest(const aText: string; aResults: TsgcMapPlaceResults): Boolean;
```

```cpp
bool __fastcall Suggest(const UnicodeString aText, TsgcMapPlaceResults * aResults);
```

### SuggestAsync

Asynchronous Suggest. The suggestions arrive in OnSuggestResult.

```pascal
procedure SuggestAsync(const aText: string);
```

```cpp
void __fastcall SuggestAsync(const UnicodeString aText);
```

### Retrieve

Fills the coordinates, and a missing name or address, of a suggestion. Only Google and Mapbox make a request; for the other providers it returns HasCoordinates.

```pascal
function Retrieve(aPlace: TsgcMapPlace): Boolean;
```

```cpp
bool __fastcall Retrieve(TsgcMapPlace * aPlace);
```

