# TsgcJSON

kind: class
unit: sgcJSON

## Properties

| Delphi | Type |
| --- | --- |
| `Node[const aName: String]: IsgcObjectJSON` | [IsgcObjectJSON](./IsgcObjectJSON.md) |
| `Item[i: Integer]: IsgcObjectJSON` | [IsgcObjectJSON](./IsgcObjectJSON.md) |
| `Count: Integer (read-only)` | `Integer` |
| `IsArray: Boolean` | `Boolean` |
| `Text: String (read-only)` | `String` |
| `EscapeStrings: Boolean` | `Boolean` |
| `Valid: Boolean (read-only)` | `Boolean` |
| `LastError: String (read-only)` | `String` |
| `StrictMode: Boolean` | `Boolean` |

## Methods

```pascal
function AddPair(const aName, aValue: String; aObjectAsString: Boolean = False): IsgcObjectJSON;
function AddPair(const aName: String; const aValue: Integer): IsgcObjectJSON;
function AddPair(const aName: String; const aValue: Int64): IsgcObjectJSON;
function AddPair(const aName: String; const aValue: Double): IsgcObjectJSON;
function AddPair(const aName: String; const aValue: Boolean): IsgcObjectJSON;
function AddPair(const aName: String): IsgcObjectJSON;
function AddObject(const aName: string; const aValue: string = ''): IsgcObjectJSON;
function AddArray(const aName: string; const aValue: string = ''): IsgcObjectJSON;
procedure Clear;
procedure Read(aText: String);
procedure SaveToFile(const aFilename: string);
function ReadEx(const aText: String): Boolean;
procedure BeforeDestruction;
procedure FreeInstance;
```

