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

## Methods

Delphi

```pascal
procedure AddOrSetValue(const aKey, aValue: string);
procedure Clear;
function ContainsKey(const aKey: string): Boolean;
function Count: Integer;
function TryGetValue(const aKey: string; out aValue: string): Boolean;
```

C++Builder

```cpp
void __fastcall AddOrSetValue(const UnicodeString aKey, const UnicodeString aValue);
void __fastcall Clear();
bool __fastcall ContainsKey(const UnicodeString aKey);
int __fastcall Count();
bool __fastcall TryGetValue(const UnicodeString aKey, UnicodeString &aValue);
```

