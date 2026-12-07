# TsgcPDFDocumentInfo

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `string Author { get; set; }` | `string` |
| `string Creator { get; set; }` | `string` |
| `string Keywords { get; set; }` | `string` |
| `string Producer { get; set; }` | `string` |
| `string Subject { get; set; }` | `string` |
| `string Title { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearCustomProperties()` | `void` |
| `int CustomPropertyCount()` | `int` |
| `void DeleteCustomProperty(string AName)` | `void` |
| `string GetCustomProperty(string AName)` | `string` |
| `string GetCustomPropertyName(int AIndex)` | `string` |
| `bool HasCustomProperty(string AName)` | `bool` |
| `void SetCustomProperty(string AName, string AValue)` | `void` |

