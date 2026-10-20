# TsgcPDFWriter

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `bool CompressObjects { get; set; }` | `bool` |
| `bool CompressStreams { get; set; }` | `bool` |
| `int NextObjectNumber { get; set; }` | `int` |
| `int ObjectCount { get; }` | `int` |
| `TsgcPDFWriterEncryptEvent OnEncryptStream { get; set; }` | `TsgcPDFWriterEncryptEvent` |
| `bool OwnsObjects { get; set; }` | `bool` |
| `string Version { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddObject(TsgcPDFObject AObj)` | `int` |
| `int AddObjectWithNumber(TsgcPDFObject AObj, int AObjNum)` | `int` |
| `TsgcPDFIndirectObject IndirectObjects(int AIndex)` | `TsgcPDFIndirectObject` |
| `void SaveIncrementalToStream(Stream AStream, byte[] AOriginal, TsgcPDFDictionary ATrailerDict, long APrevXRef, int APrevSize, bool AXRefStream)` | `void` |
| `void SaveIncrementalToStream(Stream AStream, long AOriginalStart, bool AEndsWithEOL, TsgcPDFDictionary ATrailerDict, long APrevXRef, int APrevSize, bool AXRefStream)` | `void` |
| `void SaveToFile(string AFileName, TsgcPDFDictionary ATrailerDict)` | `void` |
| `void SaveToStream(Stream AStream, TsgcPDFDictionary ATrailerDict)` | `void` |

