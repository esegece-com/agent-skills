# TsgcNavigationItems

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Overview

**Unit:** sgcNavigation_Model

**TsgcNavigationItems** is the collection of TsgcNavigationItem of a navigation bar, a TOwnedCollection, so the items are edited at design time with the standard collection editor and are stored in the form file. The order of the collection is the order of the rows. A group header owns the items that follow it until the next header.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Count { get; }` | `int` | |
| `TsgcNavigationItem this[int Index] { get; set; }` | [TsgcNavigationItem](TsgcNavigationItem.md) | |
| `TsgcNavigationModel Owner { get; }` | [TsgcNavigationModel](TsgcNavigationModel.md) | |
| `int UpdateCount { get; }` | `int` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcNavigationItem Add()` | [TsgcNavigationItem](TsgcNavigationItem.md) | Adds an empty item at the end. |
| `TsgcNavigationItem AddItem(string aCaption, string aGlyph, bool aIsGroup)` | [TsgcNavigationItem](TsgcNavigationItem.md) | Adds an item, or a group header when aIsGroup is True, with its Caption and Glyph, and returns it. |
| `void Assign(TsgcNavigationItems Source)` | `void` | |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Delete(int Index)` | `void` | |
| `void EndUpdate()` | `void` | |
| `int IndexOf(TsgcNavigationItem aItem)` | `int` | |
| `TsgcNavigationItem Insert(int Index)` | [TsgcNavigationItem](TsgcNavigationItem.md) | |

