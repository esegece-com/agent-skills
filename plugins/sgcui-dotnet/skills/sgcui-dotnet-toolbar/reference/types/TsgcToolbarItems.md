# TsgcToolbarItems

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Overview

**Unit:** sgcToolbar_Model

**TsgcToolbarItems** is the collection of TsgcToolbarItem of a toolbar and of TsgcToolbarModel. A change of an item updates the bar.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Count { get; }` | `int` | The number of items. |
| `TsgcToolbarItem this[int Index] { get; set; }` | [TsgcToolbarItem](TsgcToolbarItem.md) | |
| `TsgcToolbarModel Owner { get; }` | [TsgcToolbarModel](TsgcToolbarModel.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcToolbarItem Add()` | [TsgcToolbarItem](TsgcToolbarItem.md) | Adds a tikButton item at the end and returns it. |
| `void Assign(TsgcToolbarItems Source)` | `void` | |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | Removes every item. |
| `void Delete(int Index)` | `void` | Removes an item. |
| `void EndUpdate()` | `void` | |
| `int IndexOf(TsgcToolbarItem aItem)` | `int` | |
| `TsgcToolbarItem Insert(int Index)` | [TsgcToolbarItem](TsgcToolbarItem.md) | |

