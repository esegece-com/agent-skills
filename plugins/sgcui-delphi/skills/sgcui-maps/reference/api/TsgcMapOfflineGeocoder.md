# TsgcMapOfflineGeocoder

unit: sgcMaps_OfflineGeocoder

Add `sgcMaps_OfflineGeocoder` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_OfflineGeocoder

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

Geocoding and reverse geocoding with no network connection, on a SQLite index built from the GeoNames dumps by TsgcMapGeoIndexBuilder. It uses the FireDAC SQLite driver, so it needs Delphi XE7 or later.

Forward searches accept a place name, a prefix and an optional country or region: 'Madrid', 'mostol', 'Toledo, US', 'Madrid ES' or 'Toledo, Ohio'. Results are ranked by exact match before prefix match, then by population, then by feature code (capital, then administrative seat, then other populated places). Reverse searches return the nearest places within 50 km, populated places first, each group sorted by distance.

Each component owns one SQLite connection and must be used from one thread at a time. To query the same index from several threads, create one component per thread; the file is opened read only.

### Example: Offline search

```pascal
procedure TForm1.btnOfflineSearchClick(Sender: TObject);
var
  oResults: TsgcMapGeocodingResults;
  i: Integer;
begin
  sgcMapOfflineGeocoder1.DatabaseFile := 'geonames.db';
  sgcMapOfflineGeocoder1.MaxResults := 5;
  sgcMapOfflineGeocoder1.Open;
  oResults := TsgcMapGeocodingResults.Create;
  try
    if sgcMapOfflineGeocoder1.Geocode('Toledo, US', oResults) then
      for i := 0 to oResults.Count - 1 do
        memoLog.Lines.Add(Format('%s (%.4f, %.4f)', [oResults[i].DisplayName,
          oResults[i].Latitude, oResults[i].Longitude]));
    memoLog.Lines.Add('Country at the map center: ' +
      sgcMapOfflineGeocoder1.ReverseGeocodeCountry(sgcVCLMap1.CenterLatitude,
      sgcVCLMap1.CenterLongitude));
  finally
    oResults.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Opens or closes the index. |
| `DatabaseFile: string` | `string` | `__property UnicodeString DatabaseFile;` | The SQLite index file. |
| `MaxResults: Integer` | `Integer` | `__property int MaxResults;` | Maximum number of results. |
| `CountryCodes: string` | `string` | `__property UnicodeString CountryCodes;` | Comma separated ISO alpha-2 codes that restrict every search. |
| `Language: string` | `string` | `__property UnicodeString Language;` | Language hint. The GeoNames dumps carry no language per alternate name, so the value is currently ignored. |

## Methods

Delphi

```pascal
procedure Open;
procedure Close;
function Geocode(const aQuery: string; aResults: TsgcMapGeocodingResults): Boolean;
function ReverseGeocode(aLatitude, aLongitude: Double; aResults: TsgcMapGeocodingResults): Boolean;
function ReverseGeocodeCountry(aLatitude, aLongitude: Double): string;
```

C++Builder

```cpp
void __fastcall Open();
void __fastcall Close();
bool __fastcall Geocode(const UnicodeString aQuery, TsgcMapGeocodingResults * aResults);
bool __fastcall ReverseGeocode(double aLatitude, double aLongitude, TsgcMapGeocodingResults * aResults);
UnicodeString __fastcall ReverseGeocodeCountry(double aLatitude, double aLongitude);
```

| Methods | Description |
| --- | --- |
| `Open` | Opens or closes the index. |
| `Close` | Opens or closes the index. |
| `Geocode` | Forward search. True when at least one place was found. |
| `ReverseGeocode` | The nearest places within 50 km. |
| `ReverseGeocodeCountry` | ISO code of the country of the nearest place, empty when there is none within 50 km. |

## Method details

### Open

Opens or closes the index.

```pascal
procedure Open;
```

```cpp
void __fastcall Open();
```

### Close

Opens or closes the index.

```pascal
procedure Close;
```

```cpp
void __fastcall Close();
```

### Geocode

Forward search. True when at least one place was found.

```pascal
function Geocode(const aQuery: string; aResults: TsgcMapGeocodingResults): Boolean;
```

```cpp
bool __fastcall Geocode(const UnicodeString aQuery, TsgcMapGeocodingResults * aResults);
```

### ReverseGeocode

The nearest places within 50 km.

```pascal
function ReverseGeocode(aLatitude, aLongitude: Double; aResults: TsgcMapGeocodingResults): Boolean;
```

```cpp
bool __fastcall ReverseGeocode(double aLatitude, double aLongitude, TsgcMapGeocodingResults * aResults);
```

### ReverseGeocodeCountry

ISO code of the country of the nearest place, empty when there is none within 50 km.

```pascal
function ReverseGeocodeCountry(aLatitude, aLongitude: Double): string;
```

```cpp
UnicodeString __fastcall ReverseGeocodeCountry(double aLatitude, double aLongitude);
```

