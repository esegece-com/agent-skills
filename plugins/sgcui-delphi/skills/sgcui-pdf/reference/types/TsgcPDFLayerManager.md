# TsgcPDFLayerManager

kind: class
unit: sgcPDF_Layers

## Properties

| Delphi | Type |
| --- | --- |
| `Layers: TObjectList (read-only)` | [TObjectList](./TObjectList.md) |
| `Groups: TObjectList (read-only)` | [TObjectList](./TObjectList.md) |

## Methods

```pascal
function AddLayer(const AName: TsgcPDFWideString; ADefaultState: TsgcPDFLayerState = lsOn): TsgcPDFLayer;
function FindLayer(const AName: TsgcPDFWideString): TsgcPDFLayer;
function GetLayer(AIndex: Integer): TsgcPDFLayer;
function LayerCount: Integer;
procedure RemoveLayer(AIndex: Integer);
function AddGroup(const AName: TsgcPDFWideString): TsgcPDFLayerGroup;
function GetGroup(AIndex: Integer): TsgcPDFLayerGroup;
function GroupCount: Integer;
procedure LoadFromParser(AParser: TObject; ACatalog: TsgcPDFDictionary);
function CreateOCPropertiesDict(AWriter: TObject): TsgcPDFDictionary;
function BeginLayerMarkedContent(ALayer: TsgcPDFLayer): TsgcPDFAnsiString;
function EndLayerMarkedContent: TsgcPDFAnsiString;
```

