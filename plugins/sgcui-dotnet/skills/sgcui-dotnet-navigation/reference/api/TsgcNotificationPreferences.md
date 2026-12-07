# TsgcNotificationPreferences

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation
host: none (model, shared by every host)
delphi: TsgcNotificationPreferences (unit sgcNavigation_NotifyPrefs)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_NotifyPrefs. **Package:** sgcNavigation (runtime), on the **SGC Navigation** palette page. .NET: TsgcNotificationPreferences.

The notification preferences are a non visual, framework neutral component that stores which channel the user wants for each notification category: in app, pop-up, email and push. TsgcVCLNotificationPrefsEditor and TsgcFMXNotificationPrefsEditor edit them as a table of check boxes. The toast managers read them: with the component in their Preferences property, a notification whose Group has the pop-up channel off shows no toast. The other channels are data for your application, which asks IsEnabled before it shows a notification in the inbox or asks its server to send an email or a push message. See Notification Preferences.

The notification preferences are in every edition of sgcNavigation, Community included.

### Channels and categories

| TsgcNotificationChannel | Id | Text |
| --- | --- | --- |
| nchInApp | inapp | In app |
| nchToast | toast | Pop-up |
| nchEmail | email | Email |
| nchPush | push | Push |

The ids are stable and never translated (sgcNotificationChannelId, and sgcNotificationChannelFromId without case); the texts are translated (sgcNotificationChannelText).

Categories holds one TsgcNotificationCategory per category, with these properties. Categories.Add(aName, aCaption) adds one, Categories.Find(aName) and Categories.IndexOfName(aName) find one without case.

| Property | Type | Description |
| --- | --- | --- |
| Name | string | The key, matched without case with the Group of a notification. |
| Caption | string | The text of the row in the editor. Empty shows the Name. |
| Defaults | TsgcNotificationChannels | The channels that are on while no value is stored. Default [nchInApp, nchToast]: in app and pop-up on, email and push off until the user opts in. |

A stored value always wins over the Defaults. A group that is not a listed category counts as [nchInApp, nchToast].

### JSON document

An object with "version" (1) and "values", which has one object per category whose members are the channel ids with true or false. Every offered channel of every listed category is written. Any other stored value, of an unknown category, of an unknown channel or of a channel that is not offered, is kept on load and written back, so an older client never loses a value set by a newer one.

### .NET

The .NET class is **TsgcNotificationPreferences**, a Component, with TsgcNotificationCategory, the TsgcNotificationChannel enumeration and the flags enumeration TsgcNotificationChannels, in the esegece.sgcNavigation namespace. See .NET Classes.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcNotificationCategories Categories { get; }` | [TsgcNotificationCategories](../types/TsgcNotificationCategories.md) | The categories, in the order of the editor rows. |
| `TsgcNotificationChannels Channels { get; set; }` | [TsgcNotificationChannels](../types/TsgcNotificationChannels.md) | The channels your application offers: the editor shows one column for each, and Values and SaveToJSON write them. Default every channel. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | TNotifyEvent. A stored value, a category or the channels changed, for example from a click in the editor, and after AssignValues, ResetToDefaults, LoadFromJSON and LoadFromFile. A good place to save the preferences; assign it after the first load, as the example does. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AssignValues(IEnumerable<string> aValues)` | `void` | Replaces the stored values with such pairs. Empty, '0' and 'false' are off, anything else is on. Unknown categories and channels are kept. |
| `bool IsEnabled(string aCategory, TsgcNotificationChannel aChannel)` | `bool` | The stored value, else the Defaults of the category, else [nchInApp, nchToast] for a group that is not a category. Channels is not checked. |
| `void LoadFromFile(string aFileName)` | `void` | The same document as UTF-8 without BOM. |
| `void LoadFromJSON(string aJSON)` | `void` | The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed text and leaves the values unchanged; on success it replaces the stored values. |
| `void ResetToDefaults()` | `void` | Removes the stored values of the listed categories. The values of unknown categories stay. |
| `void SaveToFile(string aFileName)` | `void` | The same document as UTF-8 without BOM. |
| `string SaveToJSON()` | `string` | The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed text and leaves the values unchanged; on success it replaces the stored values. |
| `void SetEnabled(string aCategory, TsgcNotificationChannel aChannel, bool aValue)` | `void` | Stores a value. An empty aCategory is ignored. OnChange fires when the stored value changed. |
| `IList<string> Values()` | `IList<string>` | A read only TStrings with one 'category.channel=1' or '=0' pair, for example 'orders.email=1', for every listed category with a Name and every offered channel. This is the format of the sgcHTML preferences component. The list is valid until the next call. |

