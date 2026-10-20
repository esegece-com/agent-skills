# TsgcPDFDictionary

kind: class
unit: sgcPDF_Types

## Methods

```pascal
procedure SetValue(const AKey: TsgcPDFAnsiString; AValue: TsgcPDFObject);
function GetValue(const AKey: TsgcPDFAnsiString): TsgcPDFObject;
function GetString(const AKey: TsgcPDFAnsiString; const ADefault: TsgcPDFAnsiString = ''): TsgcPDFAnsiString;
function GetInteger(const AKey: TsgcPDFAnsiString; ADefault: Int64 = 0): Int64;
function GetReal(const AKey: TsgcPDFAnsiString; ADefault: Double = 0.0): Double;
function GetBoolean(const AKey: TsgcPDFAnsiString; ADefault: Boolean = False): Boolean;
function GetName(const AKey: TsgcPDFAnsiString; const ADefault: TsgcPDFAnsiString = ''): TsgcPDFAnsiString;
function GetArray(const AKey: TsgcPDFAnsiString): TsgcPDFArray;
function GetDict(const AKey: TsgcPDFAnsiString): TsgcPDFDictionary;
function ContainsKey(const AKey: TsgcPDFAnsiString): Boolean;
procedure Remove(const AKey: TsgcPDFAnsiString);
function Keys: TStringList;
function Count: Integer;
```

