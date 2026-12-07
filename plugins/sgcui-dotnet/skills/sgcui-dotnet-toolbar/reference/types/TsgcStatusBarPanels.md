# TsgcStatusBarPanels

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Overview

**Unit:** sgcToolbar_Model

**TsgcStatusBarPanels** is the collection of TsgcStatusBarPanel of a status bar and of TsgcStatusBarModel.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Count { get; }` | `int` | The number of panels. |
| `TsgcStatusBarPanel this[int Index] { get; set; }` | [TsgcStatusBarPanel](TsgcStatusBarPanel.md) | |
| `TsgcStatusBarModel Owner { get; }` | [TsgcStatusBarModel](TsgcStatusBarModel.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcStatusBarPanel Add()` | [TsgcStatusBarPanel](TsgcStatusBarPanel.md) | Adds a spkText panel at the end and returns it. |
| `void Assign(TsgcStatusBarPanels Source)` | `void` | |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | Removes every panel. |
| `void Delete(int Index)` | `void` | Removes a panel. |
| `void EndUpdate()` | `void` | |
| `int IndexOf(TsgcStatusBarPanel aItem)` | `int` | |
| `TsgcStatusBarPanel Insert(int Index)` | [TsgcStatusBarPanel](TsgcStatusBarPanel.md) | |

