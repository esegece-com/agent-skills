# TsgcPDFStructureTree

kind: class
unit: sgcPDF_Tagged

## Properties

| Delphi | Type |
| --- | --- |
| `Enabled: Boolean` | `Boolean` |
| `Root: TsgcPDFStructElement (read-only)` | [TsgcPDFStructElement](./TsgcPDFStructElement.md) |
| `Current: TsgcPDFStructElement (read-only)` | [TsgcPDFStructElement](./TsgcPDFStructElement.md) |
| `Lang: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `Annotations: TObjectList` | [TObjectList](./TObjectList.md) |
| `PDF2Namespace: Boolean` | `Boolean` |

## Methods

```pascal
procedure Clear;
function BeginElement(AType: TsgcPDFStructType; const ATitle: TsgcPDFWideString = ''): TsgcPDFStructElement;
function BeginElement(AType: TsgcPDFStructType; APage: TsgcPDFPageTagging; const ATitle: TsgcPDFWideString = ''): TsgcPDFStructElement;
function BeginCustomElement(const ATypeName: TsgcPDFAnsiString; APage: TsgcPDFPageTagging = nil; const ATitle: TsgcPDFWideString = ''): TsgcPDFStructElement;
procedure EndElement;
procedure AddRole(const ACustomType: TsgcPDFAnsiString; AStandardType: TsgcPDFStructType);
procedure Validate;
procedure BeginSave;
function RegisterPage(APage: TsgcPDFPageTagging; APageObjNum: Integer): Integer;
function RegisterAnnotation(AAnnot: TObject; AIsLink: Boolean; ADict: TsgcPDFDictionary; AObjNum, APageObjNum: Integer): Integer;
procedure WriteToWriter(AWriter: TsgcPDFWriter; ACatalog: TsgcPDFDictionary);
function PageStructElement(APageObjNum: Integer): Integer;
```

