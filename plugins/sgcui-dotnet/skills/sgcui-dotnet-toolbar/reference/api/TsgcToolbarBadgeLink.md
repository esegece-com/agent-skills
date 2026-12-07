# TsgcToolbarBadgeLink

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar
host: none (model, shared by every host)
delphi: TsgcToolbarBadgeLink (unit sgcToolbar_BadgeLink)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_BadgeLink. **Package:** sgcToolbar (runtime), on the **SGC Toolbar** palette page. .NET: TsgcToolbarBadgeLink.

**TsgcToolbarBadgeLink** is a non-visual component that shows a number as the Badge of a toolbar item or, in the Registered edition, of a ribbon item. The number comes from any component that implements IsgcUIBadgeSource of sgcUICore_Commands, such as the unread count of the sgcNavigation TsgcNotificationModel. The link knows the source only through that interface, so a toolbar shows the count of another product without code.

Whenever the count of the source changes, the source calls the link, the link reads the count, builds the text and writes it into the Badge of the item. The item repaints only when its text changed, and its accessible name includes the badge, for example "Inbox, 3".

The link with a toolbar is in every edition, Community included. A ribbon as the target is part of the Registered edition only, like the ribbon itself, see Editions.

### .NET

The .NET class is **TsgcToolbarBadgeLink**, a Component that implements IsgcUIBadgeObserver, with the delegate TsgcToolbarBadgeFormatEvent(object Sender, int aCount, ref string aText), in the esegece.sgcToolbar namespace. It has the same members, and a ribbon as the target is not in the Community build. See .NET Classes.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | True by default. False leaves the item alone. |
| `int Count { get; }` | `int` | Property, read only: the last count read from Source. |
| `int ItemIndex { get; set; }` | `int` | The index of the toolbar item that shows the badge. -1 by default. Toolbar items have no name. |
| `string ItemName { get; set; }` | `string` | The Name of the ribbon item that shows the badge. |
| `int MaxCount { get; set; }` | `int` | Above this count the text is MaxCount followed by a plus sign, for example 99+. 99 by default; a value below 1 shows every number. |
| `TsgcToolbarBadgeFormatEvent OnFormat { get; set; }` | [TsgcToolbarBadgeFormatEvent](../types/TsgcToolbarBadgeFormatEvent.md) | Has the last word on the text, after MaxCount and ShowZero. An empty aText clears the badge. |
| `bool ShowZero { get; set; }` | `bool` | False (the default) clears the badge when the count is 0. True shows 0. |
| `object Source { get; set; }` | `object` | The component that publishes the number. It must implement IsgcUIBadgeSource, else an exception is raised. Released when the source is freed. |
| `object Target { get; set; }` | `object` | A toolbar (TsgcVCLToolbar, TsgcFMXToolbar) or, Registered edition, a ribbon (TsgcVCLRibbon, TsgcFMXRibbon). Any other component raises an exception. Released when the target is freed. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Refresh()` | `void` | Reads the count of Source now and writes the text into the item. |

