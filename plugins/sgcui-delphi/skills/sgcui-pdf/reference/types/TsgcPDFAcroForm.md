# TsgcPDFAcroForm

kind: class
unit: sgcPDF_Forms

## Properties

| Delphi | Type |
| --- | --- |
| `AppearanceFontName: TsgcPDFWideString` | `TsgcPDFWideString` |
| `AppearanceFontFile: string` | `string` |
| `NeedAppearances: Boolean` | `Boolean` |
| `Fields: TObjectList (read-only)` | [TObjectList](./TObjectList.md) |
| `ImportUnknownCount: Integer (read-only)` | `Integer` |

## Methods

```pascal
function AddTextField(const AName: TsgcPDFAnsiString; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double): TsgcPDFFormField;
function AddCheckBox(const AName: TsgcPDFAnsiString; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double): TsgcPDFFormField;
function AddRadioGroup(const AName: TsgcPDFAnsiString): TsgcPDFFormField;
function AddRadioButton(AGroup: TsgcPDFFormField; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AExportValue: TsgcPDFAnsiString): TsgcPDFFormField;
function AddComboBox(const AName: TsgcPDFAnsiString; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AOptions: array of TsgcPDFWideString): TsgcPDFFormField;
function AddListBox(const AName: TsgcPDFAnsiString; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AOptions: array of TsgcPDFWideString): TsgcPDFFormField;
function AddButton(const AName: TsgcPDFAnsiString; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const ACaption: TsgcPDFWideString): TsgcPDFFormField;
function AddSignatureField(const AName: TsgcPDFAnsiString; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double): TsgcPDFFormField;
function FindField(const AName: TsgcPDFAnsiString): TsgcPDFFormField;
function GetField(AIndex: Integer): TsgcPDFFormField;
function FieldCount: Integer;
procedure FillField(const AName: TsgcPDFAnsiString; const AValue: TsgcPDFWideString);
procedure SetCheckBox(const AName: TsgcPDFAnsiString; AChecked: Boolean);
function GetFieldValue(const AName: TsgcPDFAnsiString): TsgcPDFWideString;
procedure FlattenFields;
procedure LoadFromParser(AParser: TObject; ACatalog: TsgcPDFDictionary);
procedure ExportFDF(AStream: TStream; const ASourceFile: string = '');
procedure ExportFDF(const AFileName: string; const ASourceFile: string = '');
function ImportFDF(AStream: TStream): Integer;
function ImportFDF(const AFileName: string): Integer;
procedure ExportXFDF(AStream: TStream; const ASourceFile: string = '');
procedure ExportXFDF(const AFileName: string; const ASourceFile: string = '');
function ImportXFDF(AStream: TStream): Integer;
function ImportXFDF(const AFileName: string): Integer;
function CreateAcroFormDictionary(AWriter: TObject; const APageRefs: array of Integer): TsgcPDFDictionary;
function CreateAcroFormDictionary(AWriter: TObject; const APageRefs: array of Integer; const APageDicts: array of TsgcPDFDictionary): TsgcPDFDictionary;
```

