# TsgcToolbarBadgeLink

unit: sgcToolbar_BadgeLink

Add `sgcToolbar_BadgeLink` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_BadgeLink. **Package:** sgcToolbar (runtime), on the **SGC Toolbar** palette page. .NET: TsgcToolbarBadgeLink.

**TsgcToolbarBadgeLink** is a non-visual component that shows a number as the Badge of a toolbar item or, in the Registered edition, of a ribbon item. The number comes from any component that implements IsgcUIBadgeSource of sgcUICore_Commands, such as the unread count of the sgcNavigation TsgcNotificationModel. The link knows the source only through that interface, so a toolbar shows the count of another product without code.

Whenever the count of the source changes, the source calls the link, the link reads the count, builds the text and writes it into the Badge of the item. The item repaints only when its text changed, and its accessible name includes the badge, for example "Inbox, 3".

The link with a toolbar is in every edition, Community included. A ribbon as the target is part of the Registered edition only, like the ribbon itself, see Editions.

### Example

A model whose unread count shows on a new Inbox button of a toolbar, with 9+ above nine, and on the ribbon item named btnInbox, where OnFormat writes OK instead of 0:

```pascal
uses
  Classes, SysUtils, Forms,
  sgcNavigation_Notification, sgcToolbar_Model, sgcToolbar_VCL,
  sgcToolbar_Ribbon_VCL, sgcToolbar_BadgeLink;

type
  TMainForm = class(TForm)
  private
    FToolbarLink: TsgcToolbarBadgeLink;
    FRibbonLink: TsgcToolbarBadgeLink;
    procedure BadgeFormat(Sender: TObject; aCount: Integer; var aText: string);
  public
    procedure LinkToolbar(aModel: TsgcNotificationModel;
      aToolbar: TsgcVCLToolbar);
    procedure LinkRibbon(aModel: TsgcNotificationModel; aRibbon: TsgcVCLRibbon);
  end;

procedure TMainForm.LinkToolbar(aModel: TsgcNotificationModel;
  aToolbar: TsgcVCLToolbar);
var
  oItem: TsgcToolbarItem;
begin
  oItem := aToolbar.Items.Add;
  oItem.Caption := 'Inbox';
  // the unread count of the model on the new button, 9+ above 9
  FToolbarLink := TsgcToolbarBadgeLink.Create(Self);
  FToolbarLink.Source := aModel;
  FToolbarLink.Target := aToolbar;
  FToolbarLink.ItemIndex := oItem.Index;
  FToolbarLink.MaxCount := 9;
end;

procedure TMainForm.LinkRibbon(aModel: TsgcNotificationModel;
  aRibbon: TsgcVCLRibbon);
begin
  // Registered edition: the ribbon item named btnInbox
  FRibbonLink := TsgcToolbarBadgeLink.Create(Self);
  FRibbonLink.Source := aModel;
  FRibbonLink.Target := aRibbon;
  FRibbonLink.ItemName := 'btnInbox';
  FRibbonLink.ShowZero := True;
  FRibbonLink.OnFormat := BadgeFormat;
end;

procedure TMainForm.BadgeFormat(Sender: TObject; aCount: Integer;
  var aText: string);
begin
  // with ShowZero True, a 0 count shows OK
  if aCount = 0 then
    aText := 'OK';
end;
```

```cpp
#include <vcl.h>
#include "sgcNavigation_Notification.hpp"
#include "sgcToolbar_Model.hpp"
#include "sgcToolbar_VCL.hpp"
#include "sgcToolbar_Ribbon_VCL.hpp"
#include "sgcToolbar_BadgeLink.hpp"

class TMainForm : public TForm
{
private:
  TsgcToolbarBadgeLink *FToolbarLink;
  TsgcToolbarBadgeLink *FRibbonLink;
  void __fastcall BadgeFormat(TObject *Sender, int aCount,
    UnicodeString &aText);
public:
  __fastcall TMainForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void LinkToolbar(TsgcNotificationModel *aModel, TsgcVCLToolbar *aToolbar);
  void LinkRibbon(TsgcNotificationModel *aModel, TsgcVCLRibbon *aRibbon);
};

void TMainForm::LinkToolbar(TsgcNotificationModel *aModel,
  TsgcVCLToolbar *aToolbar)
{
  TsgcToolbarItem *oItem = aToolbar->Items->Add();
  oItem->Caption = "Inbox";
  // the unread count of the model on the new button, 9+ above 9
  FToolbarLink = new TsgcToolbarBadgeLink(this);
  FToolbarLink->Source = aModel;
  FToolbarLink->Target = aToolbar;
  FToolbarLink->ItemIndex = oItem->Index;
  FToolbarLink->MaxCount = 9;
}

void TMainForm::LinkRibbon(TsgcNotificationModel *aModel,
  TsgcVCLRibbon *aRibbon)
{
  // Registered edition: the ribbon item named btnInbox
  FRibbonLink = new TsgcToolbarBadgeLink(this);
  FRibbonLink->Source = aModel;
  FRibbonLink->Target = aRibbon;
  FRibbonLink->ItemName = "btnInbox";
  FRibbonLink->ShowZero = true;
  FRibbonLink->OnFormat = BadgeFormat;
}

void __fastcall TMainForm::BadgeFormat(TObject *Sender, int aCount,
  UnicodeString &aText)
{
  // with ShowZero true, a 0 count shows OK
  if (aCount == 0)
    aText = "OK";
}
```

In a Community build remove LinkRibbon, a ribbon is not a valid target there. The same code works in FireMonkey with TsgcFMXToolbar and TsgcFMXRibbon.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Count: Integer (read-only)` | `Integer` | `__property int Count /* read-only */;` | Property, read only: the last count read from Source. |
| `Source: TComponent` | `TComponent` | `__property TComponent * Source;` | The component that publishes the number. It must implement IsgcUIBadgeSource, else an exception is raised. Released when the source is freed. |
| `Target: TComponent` | `TComponent` | `__property TComponent * Target;` | A toolbar (TsgcVCLToolbar, TsgcFMXToolbar) or, Registered edition, a ribbon (TsgcVCLRibbon, TsgcFMXRibbon). Any other component raises an exception. Released when the target is freed. |
| `ItemIndex: Integer` | `Integer` | `__property int ItemIndex;` | The index of the toolbar item that shows the badge. -1 by default. Toolbar items have no name. |
| `ItemName: string` | `string` | `__property UnicodeString ItemName;` | The Name of the ribbon item that shows the badge. |
| `MaxCount: Integer` | `Integer` | `__property int MaxCount;` | Above this count the text is MaxCount followed by a plus sign, for example 99+. 99 by default; a value below 1 shows every number. |
| `ShowZero: Boolean` | `Boolean` | `__property bool ShowZero;` | False (the default) clears the badge when the count is 0. True shows 0. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | True by default. False leaves the item alone. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnFormat: TsgcToolbarBadgeFormatEvent` | [TsgcToolbarBadgeFormatEvent](../types/TsgcToolbarBadgeFormatEvent.md) | `__property TsgcToolbarBadgeFormatEvent OnFormat;` | Has the last word on the text, after MaxCount and ShowZero. An empty aText clears the badge. |

## Methods

Delphi

```pascal
procedure Refresh;
```

C++Builder

```cpp
void __fastcall Refresh();
```

| Methods | Description |
| --- | --- |
| `Refresh` | Reads the count of Source now and writes the text into the item. |

## Method details

### Refresh

Reads the count of Source now and writes the text into the item.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

