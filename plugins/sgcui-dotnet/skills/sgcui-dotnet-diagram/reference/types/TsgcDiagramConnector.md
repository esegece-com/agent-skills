# TsgcDiagramConnector

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Overview

A connector joins two nodes, or a node and a free point. Its route is computed by the router from its Kind. Connectors are created with Document.AddConnector and live in Document.Connectors.

### Community edition

Without SGC_DIAGRAM_ADVANCED a dgcOrthogonal connector is routed as an elbow: no obstacle avoidance and no nudging, and RouteFailed stays False.

## Properties

| Property | Type |
| --- | --- |
| `double ArrowSize { get; set; }` | `double` |
| `TsgcDiagramCollection Collection { get; }` | [TsgcDiagramCollection](TsgcDiagramCollection.md) |
| `string Data { get; set; }` | `string` |
| `TsgcDiagramDocument Document { get; }` | [TsgcDiagramDocument](TsgcDiagramDocument.md) |
| `TsgcDiagramArrow EndArrow { get; set; }` | [TsgcDiagramArrow](TsgcDiagramArrow.md) |
| `string Id { get; set; }` | `string` |
| `int Index { get; set; }` | `int` |
| `TsgcDiagramConnectorKind Kind { get; set; }` | [TsgcDiagramConnectorKind](TsgcDiagramConnectorKind.md) |
| `TsgcDiagramLabels Labels { get; set; }` | [TsgcDiagramLabels](TsgcDiagramLabels.md) |
| `string Layer { get; set; }` | `string` |
| `string LineStyle { get; set; }` | `string` |
| `bool Locked { get; set; }` | `bool` |
| `TsgcDiagramPoint[] Points { get; }` | [TsgcDiagramPoint[]](TsgcDiagramPoint.md) |
| `bool RouteFailed { get; }` | `bool` |
| `TsgcDiagramRect RouteOldBounds { get; }` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `bool RouteStale { get; set; }` | `bool` |
| `bool Selected { get; set; }` | `bool` |
| `int Slot { get; }` | `int` |
| `string SourceNodeId { get; set; }` | `string` |
| `TsgcDiagramPoint SourcePoint { get; set; }` | [TsgcDiagramPoint](TsgcDiagramPoint.md) |
| `string SourcePortId { get; set; }` | `string` |
| `TsgcDiagramArrow StartArrow { get; set; }` | [TsgcDiagramArrow](TsgcDiagramArrow.md) |
| `TsgcDiagramStyle Style { get; set; }` | [TsgcDiagramStyle](TsgcDiagramStyle.md) |
| `int Tag { get; set; }` | `int` |
| `string TargetNodeId { get; set; }` | `string` |
| `TsgcDiagramPoint TargetPoint { get; set; }` | [TsgcDiagramPoint](TsgcDiagramPoint.md) |
| `string TargetPortId { get; set; }` | `string` |
| `TsgcDiagramPoint[] Waypoints { get; set; }` | [TsgcDiagramPoint[]](TsgcDiagramPoint.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void Free()` | `void` |
| `bool IsLocked()` | `bool` |
| `bool IsVisible()` | `bool` |
| `TsgcDiagramRect ItemBounds()` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `void SetRoute(TsgcDiagramPoint[] aPoints, bool aFailed)` | `void` |

