# TsgcDiagramStyle

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Overview

Every node and connector has a Style, and the document has a NodeStyle and a ConnectorStyle. A colour or a size left at 0 comes from the document style, and a colour still 0 there comes from the theme, so a diagram follows a theme change unless its colours are set.

## Properties

| Property | Type |
| --- | --- |
| `double CornerRadius { get; set; }` | `double` |
| `TsgcDiagramDash Dash { get; set; }` | `TsgcDiagramDash` |
| `uint Fill { get; set; }` | `uint` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `uint Stroke { get; set; }` | `uint` |
| `double StrokeWidth { get; set; }` | `double` |
| `TsgcUITextStyle Text { get; set; }` | `TsgcUITextStyle` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |

