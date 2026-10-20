# TsgcPDFFormField

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `int Alignment { get; set; }` | `int` |
| `List<TsgcPDFFormField> Children { get; }` | `List<TsgcPDFFormField>` |
| `string DefaultValue { get; set; }` | `string` |
| `string ExportValue { get; set; }` | `string` |
| `string FieldName { get; }` | `string` |
| `TsgcPDFFieldType FieldType { get; }` | `TsgcPDFFieldType` |
| `int Flags { get; set; }` | `int` |
| `bool Flatten { get; set; }` | `bool` |
| `bool Flattened { get; }` | `bool` |
| `string FontName { get; set; }` | `string` |
| `double FontSize { get; set; }` | `double` |
| `string FullName { get; }` | `string` |
| `bool IsChecked { get; set; }` | `bool` |
| `int MaxLen { get; set; }` | `int` |
| `TsgcStringList Options { get; }` | [TsgcStringList](TsgcStringList.md) |
| `int PageIndex { get; set; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcPDFRect Rect { get; set; }` | [TsgcPDFRect](TsgcPDFRect.md) |
| `bool Required { get; set; }` | `bool` |
| `string Value { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFStream CreateAppearanceStream()` | [TsgcPDFStream](TsgcPDFStream.md) |
| `TsgcPDFDictionary CreateFieldDictionary(int APageRef)` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `bool GetChecked()` | `bool` |
| `string GetFlattenContent()` | `string` |
| `int GetSelectedIndex()` | `int` |
| `string GetValue()` | `string` |
| `string GetValues(int AIndex)` | `string` |
| `void SetChecked(bool AChecked)` | `void` |
| `void SetSelectedIndex(int AIndex)` | `void` |
| `void SetValue(string AValue)` | `void` |
| `void SetValues(string[] AValues)` | `void` |
| `int ValueCount()` | `int` |

