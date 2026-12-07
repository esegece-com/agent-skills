# TsgcFMXNotificationPrefsEditor

unit: sgcNavigation_NotifyPrefs_FMX

Add `sgcNavigation_NotifyPrefs_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_NotifyPrefs_FMX. **Package:** sgcNavigationFMX (runtime), on the **SGC Navigation** palette page. .NET: TsgcWpfNotificationPrefsEditor and TsgcAvaloniaNotificationPrefsEditor.

The FireMonkey notification preferences editor, from Delphi XE6: a table of check boxes that shows and edits a TsgcNotificationPreferences, one row per category and one column per offered channel. A tap, a click or Space writes the new value into the preferences at once and fires OnToggle. It shows and behaves like TsgcVCLNotificationPrefsEditor and owns the same framework neutral TsgcNotificationPrefsEditorModel, public in EditorModel. See Notification Preferences.

The preferences editor is in every edition of sgcNavigation, Community included.

The control descends from TsgcUIFMXControl. It does not scroll: rows below its height are clipped. Besides the properties of the table it publishes Align, Anchors, CanFocus (True by default), Enabled, Height, HitTest, Margins, Opacity, Position, Size, TabOrder, TabStop, Visible, Width, ParentShowHint and ShowHint.

### Mouse, touch and keyboard

A tap or click on a cell focuses and toggles it. The arrow keys move the focus, Home and End go to the first and the last channel of the row, and Space toggles the focused cell. Right to left (BiDiMode bdRightToLeft) mirrors the canvas, the pointer and the accessible bounds, and the Left and Right keys keep their visual meaning. The accessible root is a table of check boxes, and a toggle raises the toggle event on the cell. See Accessibility.

### Example

A settings form for a mobile application without email: the preferences offer three channels, so the editor shows three columns, and every change is sent to the server as JSON.

```pascal
uses
  System.Classes, FMX.Types, FMX.Forms,
  sgcNavigation_NotifyPrefs, sgcNavigation_NotifyPrefs_FMX;

type
  TSettingsForm = class(TForm)
  private
    FPrefs: TsgcNotificationPreferences;
    FEditor: TsgcFMXNotificationPrefsEditor;
    procedure EditorToggle(Sender: TObject; const aCategory: string;
      aChannel: TsgcNotificationChannel; aValue: Boolean);
  public
    procedure CreateEditor;
  end;

procedure TSettingsForm.CreateEditor;
begin
  FPrefs := TsgcNotificationPreferences.Create(Self);
  // no email on this device: the editor shows three columns
  FPrefs.Channels := [nchInApp, nchToast, nchPush];
  FPrefs.Categories.Add('messages', 'Messages');
  FPrefs.Categories.Add('reminders', 'Reminders');
  FEditor := TsgcFMXNotificationPrefsEditor.Create(Self);
  FEditor.Parent := Self;
  FEditor.Align := TAlignLayout.Client;
  FEditor.Preferences := FPrefs;
  FEditor.OnToggle := EditorToggle;
end;

procedure TSettingsForm.EditorToggle(Sender: TObject; const aCategory: string;
  aChannel: TsgcNotificationChannel; aValue: Boolean);
begin
  // the value is already in FPrefs; send it to your server here
  Caption := FPrefs.SaveToJSON;
end;
```

```cpp
#include <fmx.h>
#include "sgcNavigation_NotifyPrefs.hpp"
#include "sgcNavigation_NotifyPrefs_FMX.hpp"

class TSettingsForm : public TForm
{
private:
  TsgcNotificationPreferences *FPrefs;
  TsgcFMXNotificationPrefsEditor *FEditor;
  void __fastcall EditorToggle(TObject *Sender, const UnicodeString aCategory,
    TsgcNotificationChannel aChannel, bool aValue);
public:
  __fastcall TSettingsForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void CreateEditor();
};

void TSettingsForm::CreateEditor()
{
  FPrefs = new TsgcNotificationPreferences(this);
  // no email on this device: the editor shows three columns
  FPrefs->Channels = TsgcNotificationChannels() << nchInApp << nchToast
    << nchPush;
  FPrefs->Categories->Add("messages", "Messages");
  FPrefs->Categories->Add("reminders", "Reminders");
  FEditor = new TsgcFMXNotificationPrefsEditor(this);
  FEditor->Parent = this;
  FEditor->Align = TAlignLayout::Client;
  FEditor->Preferences = FPrefs;
  FEditor->OnToggle = EditorToggle;
}

void __fastcall TSettingsForm::EditorToggle(TObject *Sender,
  const UnicodeString aCategory, TsgcNotificationChannel aChannel, bool aValue)
{
  // the value is already in FPrefs; send it to your server here
  Caption = FPrefs->SaveToJSON();
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `EditorModel: TsgcNotificationPrefsEditorModel (read-only)` | [TsgcNotificationPrefsEditorModel](../types/TsgcNotificationPrefsEditorModel.md) | `__property TsgcNotificationPrefsEditorModel * EditorModel /* read-only */;` | Public, read only. The cells, the focus and the rectangles of the last layout. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Preferences: TsgcNotificationPreferences` | [TsgcNotificationPreferences](../types/TsgcNotificationPreferences.md) | `__property TsgcNotificationPreferences * Preferences;` | The categories, channels and values shown and edited. Not owned. |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` | The height of every row, the header row too, in logical units. Default 36. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault by default, the application theme. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnToggle: TsgcNotificationToggleEvent` | [TsgcNotificationToggleEvent](../types/TsgcNotificationToggleEvent.md) | `__property TsgcNotificationToggleEvent OnToggle;` | TsgcNotificationToggleEvent(Sender, aCategory, aChannel, aValue). A cell was toggled by a tap, a click, Space or the accessibility client. The value is already stored in Preferences. |

## Methods

Delphi

```pascal
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

