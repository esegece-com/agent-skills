# TsgcPDFLayerManager

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `List<TsgcPDFLayerGroup> Groups { get; }` | `List<TsgcPDFLayerGroup>` |
| `List<TsgcPDFLayer> Layers { get; }` | `List<TsgcPDFLayer>` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFLayerGroup AddGroup(string AName)` | [TsgcPDFLayerGroup](TsgcPDFLayerGroup.md) |
| `TsgcPDFLayer AddLayer(string AName, TsgcPDFLayerState ADefaultState)` | [TsgcPDFLayer](TsgcPDFLayer.md) |
| `string BeginLayerMarkedContent(TsgcPDFLayer ALayer)` | `string` |
| `TsgcPDFDictionary CreateOCPropertiesDict(object AWriter)` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `string EndLayerMarkedContent()` | `string` |
| `TsgcPDFLayer FindLayer(string AName)` | [TsgcPDFLayer](TsgcPDFLayer.md) |
| `TsgcPDFLayerGroup GetGroup(int AIndex)` | [TsgcPDFLayerGroup](TsgcPDFLayerGroup.md) |
| `TsgcPDFLayer GetLayer(int AIndex)` | [TsgcPDFLayer](TsgcPDFLayer.md) |
| `int GroupCount()` | `int` |
| `int LayerCount()` | `int` |
| `void LoadFromParser(object AParser, TsgcPDFDictionary ACatalog)` | `void` |
| `void RemoveLayer(int AIndex)` | `void` |

