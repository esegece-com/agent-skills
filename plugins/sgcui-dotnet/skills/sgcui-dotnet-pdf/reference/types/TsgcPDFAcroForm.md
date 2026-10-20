# TsgcPDFAcroForm

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `string AppearanceFontFile { get; set; }` | `string` |
| `string AppearanceFontName { get; set; }` | `string` |
| `List<TsgcPDFFormField> Fields { get; }` | `List<TsgcPDFFormField>` |
| `int ImportUnknownCount { get; }` | `int` |
| `bool NeedAppearances { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFFormField AddButton(string AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string ACaption)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `TsgcPDFFormField AddCheckBox(string AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `TsgcPDFFormField AddComboBox(string AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string[] AOptions)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `TsgcPDFFormField AddListBox(string AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string[] AOptions)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `TsgcPDFFormField AddRadioButton(TsgcPDFFormField AGroup, int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string AExportValue)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `TsgcPDFFormField AddRadioGroup(string AName)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `TsgcPDFFormField AddSignatureField(string AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `TsgcPDFFormField AddTextField(string AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `TsgcPDFDictionary CreateAcroFormDictionary(object AWriter, int[] APageRefs)` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `TsgcPDFDictionary CreateAcroFormDictionary(object AWriter, int[] APageRefs, TsgcPDFDictionary[] APageDicts)` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `void ExportFDF(Stream AStream, string ASourceFile)` | `void` |
| `void ExportFDF(string AFileName, string ASourceFile)` | `void` |
| `void ExportXFDF(Stream AStream, string ASourceFile)` | `void` |
| `void ExportXFDF(string AFileName, string ASourceFile)` | `void` |
| `int FieldCount()` | `int` |
| `void FillField(string AName, string AValue)` | `void` |
| `TsgcPDFFormField FindField(string AName)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `void FlattenFields()` | `void` |
| `TsgcPDFFormField GetField(int AIndex)` | [TsgcPDFFormField](TsgcPDFFormField.md) |
| `string GetFieldValue(string AName)` | `string` |
| `int ImportFDF(Stream AStream)` | `int` |
| `int ImportFDF(string AFileName)` | `int` |
| `int ImportXFDF(Stream AStream)` | `int` |
| `int ImportXFDF(string AFileName)` | `int` |
| `void LoadFromParser(object AParser, TsgcPDFDictionary ACatalog)` | `void` |
| `void SetCheckBox(string AName, bool AChecked)` | `void` |

