# TsgcPDFPageTagging

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `bool Enabled { get; }` | `bool` |
| `bool IsOpen { get; }` | `bool` |
| `int MCIDCount { get; }` | `int` |
| `TsgcPDFStructureTree Tree { get; }` | [TsgcPDFStructureTree](TsgcPDFStructureTree.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddAnnotation(object AAnnotation)` | `void` |
| `void BeginArtifact(TsgcPDFArtifactKind AKind, TsgcPDFArtifactSubtype ASubtype)` | `void` |
| `TsgcPDFStructElement BeginCustomElement(string ATypeName, string ATitle)` | [TsgcPDFStructElement](TsgcPDFStructElement.md) |
| `TsgcPDFStructElement BeginElement(TsgcPDFStructType AType, string ATitle)` | [TsgcPDFStructElement](TsgcPDFStructElement.md) |
| `void EndArtifact()` | `void` |
| `void EndElement()` | `void` |

