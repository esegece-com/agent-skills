# TsgcNotificationPreferences

unit: sgcNavigation_NotifyPrefs

Add `sgcNavigation_NotifyPrefs` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```
{"version":1,"values":{
  "orders":{"inapp":true,"toast":true,"email":false},
  "billing":{"inapp":true,"toast":true,"email":true}}}
```

### Example

Preferences with three categories, billing with email on by default and product news only in the app, kept in a file and given to a toast manager. WantsEmail is what a server call would check before it sends an email.

```pascal
uses
  Classes, SysUtils, Forms,
  sgcNavigation_Notification, sgcNavigation_NotifyPrefs,
  sgcNavigation_Toast_VCL;

type
  TMainForm = class(TForm)
  private
    FPrefs: TsgcNotificationPreferences;
    function PrefsFile: string;
    procedure PrefsChange(Sender: TObject);
  public
    procedure CreatePreferences(aToasts: TsgcVCLToastManager);
    function WantsEmail(aItem: TsgcNotificationItem): Boolean;
  end;

procedure TMainForm.CreatePreferences(aToasts: TsgcVCLToastManager);
begin
  FPrefs := TsgcNotificationPreferences.Create(Self);
  // the channels this application can deliver
  FPrefs.Channels := [nchInApp, nchToast, nchEmail];
  FPrefs.Categories.Add('orders', 'Orders');
  FPrefs.Categories.Add('billing', 'Billing').Defaults :=
    [nchInApp, nchToast, nchEmail];
  FPrefs.Categories.Add('news', 'Product news').Defaults := [nchInApp];
  if FileExists(PrefsFile) then
    FPrefs.LoadFromFile(PrefsFile);
  FPrefs.OnChange := PrefsChange;
  // no toast for a group whose pop-up channel is off
  aToasts.Preferences := FPrefs;
end;

function TMainForm.PrefsFile: string;
begin
  Result := ExtractFilePath(ParamStr(0)) + 'preferences.json';
end;

procedure TMainForm.PrefsChange(Sender: TObject);
begin
  FPrefs.SaveToFile(PrefsFile);
end;

function TMainForm.WantsEmail(aItem: TsgcNotificationItem): Boolean;
begin
  // your server sends the email, the preferences only keep the choice
  Result := FPrefs.IsEnabled(aItem.Group, nchEmail);
end;
```

```cpp
#include <vcl.h>
#include "sgcNavigation_Notification.hpp"
#include "sgcNavigation_NotifyPrefs.hpp"
#include "sgcNavigation_Toast_VCL.hpp"

class TMainForm : public TForm
{
private:
  TsgcNotificationPreferences *FPrefs;
  UnicodeString PrefsFile();
  void __fastcall PrefsChange(TObject *Sender);
public:
  __fastcall TMainForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void CreatePreferences(TsgcVCLToastManager *aToasts);
  bool WantsEmail(TsgcNotificationItem *aItem);
};

void TMainForm::CreatePreferences(TsgcVCLToastManager *aToasts)
{
  FPrefs = new TsgcNotificationPreferences(this);
  // the channels this application can deliver
  FPrefs->Channels = TsgcNotificationChannels() << nchInApp << nchToast
    << nchEmail;
  FPrefs->Categories->Add("orders", "Orders");
  FPrefs->Categories->Add("billing", "Billing")->Defaults =
    TsgcNotificationChannels() << nchInApp << nchToast << nchEmail;
  FPrefs->Categories->Add("news", "Product news")->Defaults =
    TsgcNotificationChannels() << nchInApp;
  if (FileExists(PrefsFile()))
    FPrefs->LoadFromFile(PrefsFile());
  FPrefs->OnChange = PrefsChange;
  // no toast for a group whose pop-up channel is off
  aToasts->Preferences = FPrefs;
}

UnicodeString TMainForm::PrefsFile()
{
  return ExtractFilePath(ParamStr(0)) + "preferences.json";
}

void __fastcall TMainForm::PrefsChange(TObject *Sender)
{
  FPrefs->SaveToFile(PrefsFile());
}

bool TMainForm::WantsEmail(TsgcNotificationItem *aItem)
{
  // your server sends the email, the preferences only keep the choice
  return FPrefs->IsEnabled(aItem->Group, nchEmail);
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Categories: TsgcNotificationCategories` | [TsgcNotificationCategories](../types/TsgcNotificationCategories.md) | `__property TsgcNotificationCategories * Categories;` | The categories, in the order of the editor rows. |
| `Channels: TsgcNotificationChannels` | `TsgcNotificationChannels` | `__property TsgcNotificationChannels Channels;` | The channels your application offers: the editor shows one column for each, and Values and SaveToJSON write them. Default every channel. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | TNotifyEvent. A stored value, a category or the channels changed, for example from a click in the editor, and after AssignValues, ResetToDefaults, LoadFromJSON and LoadFromFile. A good place to save the preferences; assign it after the first load, as the example does. |

## Methods

Delphi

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

C++Builder

```cpp
bool __fastcall IsEnabled(const UnicodeString aCategory, TsgcNotificationChannel aChannel);
void __fastcall SetEnabled(const UnicodeString aCategory, TsgcNotificationChannel aChannel, bool aValue);
void __fastcall ResetToDefaults();
TStrings * __fastcall Values();
void __fastcall AssignValues(TStrings * aValues);
UnicodeString __fastcall SaveToJSON();
void __fastcall LoadFromJSON(const UnicodeString aJSON);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `IsEnabled` | The stored value, else the Defaults of the category, else [nchInApp, nchToast] for a group that is not a category. Channels is not checked. |
| `SetEnabled` | Stores a value. An empty aCategory is ignored. OnChange fires when the stored value changed. |
| `ResetToDefaults` | Removes the stored values of the listed categories. The values of unknown categories stay. |
| `Values` | A read only TStrings with one 'category.channel=1' or '=0' pair, for example 'orders.email=1', for every listed category with a Name and every offered channel. This is the format of the sgcHTML preferences component. The list is valid until the next call. |
| `AssignValues` | Replaces the stored values with such pairs. Empty, '0' and 'false' are off, anything else is on. Unknown categories and channels are kept. |
| `SaveToJSON` | The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed text and leaves the values unchanged; on success it replaces the stored values. |
| `LoadFromJSON` | The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed text and leaves the values unchanged; on success it replaces the stored values. |
| `SaveToFile` | The same document as UTF-8 without BOM. |
| `LoadFromFile` | The same document as UTF-8 without BOM. |

## Method details

### IsEnabled

The stored value, else the Defaults of the category, else [nchInApp, nchToast] for a group that is not a category. Channels is not checked.

```pascal
function IsEnabled(const aCategory: string; aChannel: TsgcNotificationChannel): Boolean;
```

```cpp
bool __fastcall IsEnabled(const UnicodeString aCategory, TsgcNotificationChannel aChannel);
```

### SetEnabled

Stores a value. An empty aCategory is ignored. OnChange fires when the stored value changed.

```pascal
procedure SetEnabled(const aCategory: string; aChannel: TsgcNotificationChannel; aValue: Boolean);
```

```cpp
void __fastcall SetEnabled(const UnicodeString aCategory, TsgcNotificationChannel aChannel, bool aValue);
```

### ResetToDefaults

Removes the stored values of the listed categories. The values of unknown categories stay.

```pascal
procedure ResetToDefaults;
```

```cpp
void __fastcall ResetToDefaults();
```

### Values

A read only TStrings with one 'category.channel=1' or '=0' pair, for example 'orders.email=1', for every listed category with a Name and every offered channel. This is the format of the sgcHTML preferences component. The list is valid until the next call.

```pascal
function Values: TStrings;
```

```cpp
TStrings * __fastcall Values();
```

### AssignValues

Replaces the stored values with such pairs. Empty, '0' and 'false' are off, anything else is on. Unknown categories and channels are kept.

```pascal
procedure AssignValues(aValues: TStrings);
```

```cpp
void __fastcall AssignValues(TStrings * aValues);
```

### SaveToJSON

The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed text and leaves the values unchanged; on success it replaces the stored values.

```pascal
function SaveToJSON: string;
```

```cpp
UnicodeString __fastcall SaveToJSON();
```

### LoadFromJSON

The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed text and leaves the values unchanged; on success it replaces the stored values.

```pascal
procedure LoadFromJSON(const aJSON: string);
```

```cpp
void __fastcall LoadFromJSON(const UnicodeString aJSON);
```

### SaveToFile

The same document as UTF-8 without BOM.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

### LoadFromFile

The same document as UTF-8 without BOM.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

