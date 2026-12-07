# TsgcNotificationPreferences

kind: class
unit: sgcNavigation_NotifyPrefs

## Properties

| Delphi | Type |
| --- | --- |
| `Categories: TsgcNotificationCategories` | [TsgcNotificationCategories](./TsgcNotificationCategories.md) |
| `Channels: TsgcNotificationChannels` | `TsgcNotificationChannels` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function IsEnabled(const aCategory: string; aChannel: TsgcNotificationChannel): Boolean;
procedure SetEnabled(const aCategory: string; aChannel: TsgcNotificationChannel; aValue: Boolean);
procedure ResetToDefaults;
function Values: TStrings;
procedure AssignValues(aValues: TStrings);
function SaveToJSON: string;
procedure LoadFromJSON(const aJSON: string);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
```

