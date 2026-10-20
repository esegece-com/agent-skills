# TsgcMapOfflineGeocoder

unit: sgcMaps_OfflineGeocoder

Add `sgcMaps_OfflineGeocoder` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

