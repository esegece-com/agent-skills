# TsgcMapPlaces

unit: sgcMaps_Places

Add `sgcMaps_Places` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SessionToken: string (read-only)` | `string` | `__property UnicodeString SessionToken /* read-only */;` |
| `Provider: TsgcMapPlacesProvider` | [TsgcMapPlacesProvider](../types/TsgcMapPlacesProvider.md) | `__property TsgcMapPlacesProvider Provider;` |
| `NominatimURL: string` | `string` | `__property UnicodeString NominatimURL;` |
| `MaxResults: Integer` | `Integer` | `__property int MaxResults;` |
| `BiasLatitude: Double` | `Double` | `__property double BiasLatitude;` |
| `BiasLongitude: Double` | `Double` | `__property double BiasLongitude;` |
| `BiasRadius: Double` | `Double` | `__property double BiasRadius;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |
| `Referer: string` | `string` | `__property UnicodeString Referer;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnSuggestResult: TsgcMapSuggestResultEvent` | [TsgcMapSuggestResultEvent](../types/TsgcMapSuggestResultEvent.md) | `__property TsgcMapSuggestResultEvent OnSuggestResult;` |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](../types/TsgcMapServiceErrorEvent.md) | `__property TsgcMapServiceErrorEvent OnError;` |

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

