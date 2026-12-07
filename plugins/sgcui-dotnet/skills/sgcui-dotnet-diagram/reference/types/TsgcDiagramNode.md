# TsgcDiagramNode

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Overview

A node is a shape with a text: a process step, a decision, a person of an org chart or a container of other nodes. Nodes are created with Document.AddNode and live in Document.Nodes.

## Properties

| Property | Type |
| --- | --- |
| `double Angle { get; set; }` | `double` |
| `TsgcDiagramRect BoundsRect { get; }` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `TsgcDiagramPoint Center { get; }` | [TsgcDiagramPoint](TsgcDiagramPoint.md) |
| `bool ClipChildren { get; set; }` | `bool` |
| `bool Collapsed { get; set; }` | `bool` |
| `TsgcDiagramCollection Collection { get; }` | [TsgcDiagramCollection](TsgcDiagramCollection.md) |
| `string ContainerId { get; set; }` | `string` |
| `TsgcDiagramContainerKind ContainerKind { get; set; }` | [TsgcDiagramContainerKind](TsgcDiagramContainerKind.md) |
| `string Data { get; set; }` | `string` |
| `TsgcDiagramDocument Document { get; }` | [TsgcDiagramDocument](TsgcDiagramDocument.md) |
| `string GroupId { get; set; }` | `string` |
| `double HeaderSize { get; set; }` | `double` |
| `double Height { get; set; }` | `double` |
| `string Id { get; set; }` | `string` |
| `string ImageKey { get; set; }` | `string` |
| `int Index { get; set; }` | `int` |
| `string Layer { get; set; }` | `string` |
| `double Left { get; set; }` | `double` |
| `bool Locked { get; set; }` | `bool` |
| `TsgcDiagramContainerOrientation Orientation { get; set; }` | [TsgcDiagramContainerOrientation](TsgcDiagramContainerOrientation.md) |
| `string PathData { get; set; }` | `string` |
| `TsgcDiagramPorts Ports { get; set; }` | [TsgcDiagramPorts](TsgcDiagramPorts.md) |
| `TsgcDiagramProps Props { get; set; }` | [TsgcDiagramProps](TsgcDiagramProps.md) |
| `TsgcDiagramRect RouteOldBounds { get; }` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `bool Selected { get; set; }` | `bool` |
| `TsgcDiagramShape Shape { get; set; }` | [TsgcDiagramShape](TsgcDiagramShape.md) |
| `int Slot { get; }` | `int` |
| `string StencilId { get; set; }` | `string` |
| `TsgcDiagramStyle Style { get; set; }` | [TsgcDiagramStyle](TsgcDiagramStyle.md) |
| `int Tag { get; set; }` | `int` |
| `string Text { get; set; }` | `string` |
| `TsgcUITextHAlign TextAlign { get; set; }` | [TsgcUITextHAlign](TsgcUITextHAlign.md) |
| `TsgcUITextVAlign TextVAlign { get; set; }` | [TsgcUITextVAlign](TsgcUITextVAlign.md) |
| `double Top { get; set; }` | `double` |
| `bool Visible { get; set; }` | `bool` |
| `double Width { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void Free()` | `void` |
| `bool IsLocked()` | `bool` |
| `bool IsVisible()` | `bool` |
| `TsgcDiagramRect ItemBounds()` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `void MoveBy(double aDX, double aDY)` | `void` |
| `TsgcDiagramPoint PortPoint(string aPortId)` | [TsgcDiagramPoint](TsgcDiagramPoint.md) |
| `void SetBounds(double aLeft, double aTop, double aWidth, double aHeight)` | `void` |

