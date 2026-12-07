# TsgcDiagramDocument

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Overview

TsgcDiagramDocument (unit sgcDiagram_Model) holds a diagram: its nodes, connectors, layers and images, the selection and the undo history. Every view shows one document, published as its Diagram property, and a document also works alone, without a view, in a console application or a service.

### Threading

A document is changed only in the thread that owns it, the main thread when it is shown in a view.

## Properties

| Property | Type |
| --- | --- |
| `TsgcDiagramStyle ConnectorStyle { get; set; }` | [TsgcDiagramStyle](TsgcDiagramStyle.md) |
| `TsgcDiagramConnectors Connectors { get; }` | [TsgcDiagramConnectors](TsgcDiagramConnectors.md) |
| `TsgcDiagramConnectorKind DefaultConnectorKind { get; set; }` | [TsgcDiagramConnectorKind](TsgcDiagramConnectorKind.md) |
| `IList<TsgcDiagramConnector> FailedRoutes { get; }` | `IList<TsgcDiagramConnector>` |
| `int GridSize { get; set; }` | `int` |
| `TsgcDiagramDocumentGuides Guides { get; }` | [TsgcDiagramDocumentGuides](TsgcDiagramDocumentGuides.md) |
| `TsgcDiagramIdGenerator Ids { get; }` | [TsgcDiagramIdGenerator](TsgcDiagramIdGenerator.md) |
| `TsgcDiagramImages Images { get; }` | [TsgcDiagramImages](TsgcDiagramImages.md) |
| `bool InTransaction { get; }` | `bool` |
| `TsgcDiagramLayers Layers { get; }` | [TsgcDiagramLayers](TsgcDiagramLayers.md) |
| `bool Loading { get; }` | `bool` |
| `TsgcDiagramStyle NodeStyle { get; set; }` | [TsgcDiagramStyle](TsgcDiagramStyle.md) |
| `TsgcDiagramNodes Nodes { get; }` | [TsgcDiagramNodes](TsgcDiagramNodes.md) |
| `TsgcDiagramChangeEvent OnChange { get; set; }` | [TsgcDiagramChangeEvent](TsgcDiagramChangeEvent.md) |
| `TsgcDiagramDecodeImageEvent OnDecodeImage { get; set; }` | [TsgcDiagramDecodeImageEvent](TsgcDiagramDecodeImageEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `bool RouteDefer { get; set; }` | `bool` |
| `int RouteDirtyCount { get; }` | `int` |
| `bool RoutePending { get; }` | `bool` |
| `TsgcDiagramRouterCache RouterCache { get; set; }` | [TsgcDiagramRouterCache](TsgcDiagramRouterCache.md) |
| `TsgcDiagramRouting Routing { get; set; }` | [TsgcDiagramRouting](TsgcDiagramRouting.md) |
| `TsgcDiagramSelection Selection { get; }` | [TsgcDiagramSelection](TsgcDiagramSelection.md) |
| `TsgcDiagramSpatialIndex SpatialIndex { get; }` | [TsgcDiagramSpatialIndex](TsgcDiagramSpatialIndex.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `int UndoLimit { get; set; }` | `int` |
| `object UndoStack { get; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddChangeListener(TsgcDiagramChangeEvent aListener)` | `void` |
| `TsgcDiagramConnector AddConnector(TsgcDiagramNode aSource, TsgcDiagramNode aTarget, string aSourcePort, string aTargetPort)` | [TsgcDiagramConnector](TsgcDiagramConnector.md) |
| `TsgcDiagramNode AddNode(TsgcDiagramShape aShape, double aX, double aY, double aWidth, double aHeight, string aText)` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `void Assign(object Source)` | `void` |
| `void BeginTransaction(string aCaption)` | `void` |
| `void BeginUndoSuspend()` | `void` |
| `void BeginUpdate()` | `void` |
| `void BringToFront()` | `void` |
| `bool CanRedo()` | `bool` |
| `bool CanUndo()` | `bool` |
| `void ChildrenOf(TsgcDiagramNode aContainer, List<TsgcDiagramNode> aList)` | `void` |
| `void Clear()` | `void` |
| `void ClearRouteDirty()` | `void` |
| `void ConnectorsOf(TsgcDiagramNode aNode, List<TsgcDiagramConnector> aList)` | `void` |
| `TsgcDiagramRect ContentBounds()` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `string CopySelection()` | `string` |
| `void DeleteSelection()` | `void` |
| `void EndTransaction()` | `void` |
| `void EndUndoSuspend()` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcDiagramConnector FindConnector(string aId)` | [TsgcDiagramConnector](TsgcDiagramConnector.md) |
| `TsgcDiagramNode FindNode(string aId)` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `void FlushRoutes()` | `void` |
| `string Group()` | `string` |
| `void ItemsInRect(TsgcDiagramRect aRect, List<TsgcDiagramItem> aList, bool aFullyInside)` | `void` |
| `void LanesOf(TsgcDiagramNode aPool, List<TsgcDiagramNode> aList)` | `void` |
| `bool LayerLocked(string aName)` | `bool` |
| `bool LayerVisible(string aName)` | `bool` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void LoadFromJSON(string aJSON)` | `void` |
| `void LoadFromStream(Stream aStream)` | `void` |
| `void Paste(string aJSON)` | `void` |
| `TsgcDiagramNode PoolOf(TsgcDiagramNode aLane)` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `void Redo()` | `void` |
| `string RedoCaption()` | `string` |
| `void RemoveChangeListener(TsgcDiagramChangeEvent aListener)` | `void` |
| `TsgcDiagramResolvedStyle ResolveConnectorStyle(TsgcDiagramConnector aConnector)` | [TsgcDiagramResolvedStyle](TsgcDiagramResolvedStyle.md) |
| `TsgcDiagramResolvedStyle ResolveNodeStyle(TsgcDiagramNode aNode)` | [TsgcDiagramResolvedStyle](TsgcDiagramResolvedStyle.md) |
| `void RestackLanes(TsgcDiagramNode aPool, List<TsgcDiagramNode> aLanes, TsgcDiagramNode aResized)` | `void` |
| `void RestackPool(TsgcDiagramNode aPool, TsgcDiagramNode aResized)` | `void` |
| `void Rollback()` | `void` |
| `void RouteAll()` | `void` |
| `TsgcDiagramItem RouteDirtyItems(int aIndex)` | [TsgcDiagramItem](TsgcDiagramItem.md) |
| `void SaveToFile(string aFileName)` | `void` |
| `string SaveToJSON()` | `string` |
| `void SaveToStream(Stream aStream)` | `void` |
| `void SendToBack()` | `void` |
| `void Undo()` | `void` |
| `string UndoCaption()` | `string` |
| `void Ungroup()` | `void` |

