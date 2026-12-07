# TsgcGridColumns

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Overview

The collection of TsgcGridColumn items of a grid or of a standalone TsgcGridData, in the unit sgcGrid_Columns.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Count { get; }` | `int` | |
| `TsgcGridColumn this[int Index] { get; set; }` | `TsgcGridColumn` | |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | Any property of a column changed. |
| `TsgcUINotifyEvent OnModelChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | A change that affects the data or the view, such as a sort or a new column. |
| `object Owner { get; }` | `object` | |
| `uint Version { get; }` | `uint` | Incremented on every change of the columns. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcGridColumn Add()` | `TsgcGridColumn` | Adds an empty column. |
| `TsgcGridColumn Add(TsgcGridColumn aColumn)` | `TsgcGridColumn` | Adds an empty column. |
| `TsgcGridColumn Add(string aFieldName, string aCaption, TsgcGridDataType aDataType)` | `TsgcGridColumn` | Adds an empty column. |
| `void Assign(TsgcGridColumns Source)` | `void` | |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Delete(int Index)` | `void` | |
| `void EndUpdate()` | `void` | |
| `TsgcGridColumn FindByField(string aFieldName)` | `TsgcGridColumn` | The column of a field name, nil when there is none. |
| `int IndexOf(TsgcGridColumn aItem)` | `int` | |
| `int IndexOfField(string aFieldName)` | `int` | The index of the column of a field name, -1 when there is none. |
| `TsgcGridColumn VisibleColumn(int Index)` | `TsgcGridColumn` | The visible columns in order. |
| `int VisibleCount()` | `int` | The number of visible columns. |

