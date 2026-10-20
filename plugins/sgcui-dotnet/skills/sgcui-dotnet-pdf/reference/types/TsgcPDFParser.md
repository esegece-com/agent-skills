# TsgcPDFParser

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `long MemoryThreshold { get; set; }` | `long` |
| `int ObjectCount { get; }` | `int` |
| `TsgcPDFDecryptStreamEvent OnDecryptStream { get; set; }` | [TsgcPDFDecryptStreamEvent](TsgcPDFDecryptStreamEvent.md) |
| `TsgcPDFDecryptStringEvent OnDecryptString { get; set; }` | [TsgcPDFDecryptStringEvent](TsgcPDFDecryptStringEvent.md) |
| `bool Repaired { get; }` | `bool` |
| `long Size { get; }` | `long` |
| `string SourceFileName { get; }` | `string` |
| `bool StreamBacked { get; }` | `bool` |
| `TsgcPDFDictionary Trailer { get; }` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `string Version { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void CloseSource()` | `void` |
| `void Dispose()` | `void` |
| `TsgcPDFObject GetObject(int AObjNum, int AGenNum)` | [TsgcPDFObject](TsgcPDFObject.md) |
| `bool IsSourceFile(string AFileName)` | `bool` |
| `void LoadFromBytes(byte[] AData)` | `void` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void LoadFromStream(Stream AStream)` | `void` |
| `void LoadFromStream(Stream AStream, bool AOwnsStream)` | `void` |
| `void MoveSource(string ANewFileName)` | `void` |
| `void Parse()` | `void` |
| `byte[] ReadSourceBytes(long AOffset, int ACount)` | `byte[]` |
| `void ReopenSource(string AFileName)` | `void` |
| `TsgcPDFObject ResolveReference(TsgcPDFObject AObj)` | [TsgcPDFObject](TsgcPDFObject.md) |
| `void SaveSourceToStream(Stream AStream)` | `void` |
| `long StartXRef()` | `long` |

