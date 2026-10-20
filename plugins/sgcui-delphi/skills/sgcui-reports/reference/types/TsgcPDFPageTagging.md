# TsgcPDFPageTagging

kind: class
unit: sgcPDF_Tagged

## Properties

| Delphi | Type |
| --- | --- |
| `Tree: TsgcPDFStructureTree (read-only)` | [TsgcPDFStructureTree](./TsgcPDFStructureTree.md) |
| `Enabled: Boolean (read-only)` | `Boolean` |
| `IsOpen: Boolean (read-only)` | `Boolean` |
| `MCIDCount: Integer (read-only)` | `Integer` |

## Methods

```pascal
function BeginElement(AType: TsgcPDFStructType; const ATitle: TsgcPDFWideString = ''): TsgcPDFStructElement;
function BeginCustomElement(const ATypeName: TsgcPDFAnsiString; const ATitle: TsgcPDFWideString = ''): TsgcPDFStructElement;
procedure EndElement;
procedure BeginArtifact(AKind: TsgcPDFArtifactKind; ASubtype: TsgcPDFArtifactSubtype = asNoSubtype);
procedure EndArtifact;
procedure AddAnnotation(AAnnotation: TObject);
```

