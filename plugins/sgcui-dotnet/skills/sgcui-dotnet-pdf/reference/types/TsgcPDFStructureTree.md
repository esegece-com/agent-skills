# TsgcPDFStructureTree

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `List<TsgcPDFAnnotation> Annotations { get; set; }` | `List<TsgcPDFAnnotation>` |
| `TsgcPDFStructElement Current { get; }` | [TsgcPDFStructElement](TsgcPDFStructElement.md) |
| `bool Enabled { get; set; }` | `bool` |
| `string Lang { get; set; }` | `string` |
| `bool PDF2Namespace { get; set; }` | `bool` |
| `TsgcPDFStructElement Root { get; }` | [TsgcPDFStructElement](TsgcPDFStructElement.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddRole(string ACustomType, TsgcPDFStructType AStandardType)` | `void` |
| `TsgcPDFStructElement BeginCustomElement(string ATypeName, TsgcPDFPageTagging APage, string ATitle)` | [TsgcPDFStructElement](TsgcPDFStructElement.md) |
| `TsgcPDFStructElement BeginElement(TsgcPDFStructType AType, string ATitle)` | [TsgcPDFStructElement](TsgcPDFStructElement.md) |
| `TsgcPDFStructElement BeginElement(TsgcPDFStructType AType, TsgcPDFPageTagging APage, string ATitle)` | [TsgcPDFStructElement](TsgcPDFStructElement.md) |
| `void BeginSave()` | `void` |
| `void Clear()` | `void` |
| `void EndElement()` | `void` |
| `int PageStructElement(int APageObjNum)` | `int` |
| `int RegisterAnnotation(object AAnnot, bool AIsLink, TsgcPDFDictionary ADict, int AObjNum, int APageObjNum)` | `int` |
| `int RegisterPage(TsgcPDFPageTagging APage, int APageObjNum)` | `int` |
| `void Validate()` | `void` |
| `void WriteToWriter(TsgcPDFWriter AWriter, TsgcPDFDictionary ACatalog)` | `void` |

