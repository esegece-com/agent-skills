# TsgcVCLNotificationPrefsEditor

unit: sgcNavigation_NotifyPrefs_VCL

Add `sgcNavigation_NotifyPrefs_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_NotifyPrefs_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsNotificationPrefsEditor.

The VCL notification preferences editor, Windows only: a table that shows and edits a TsgcNotificationPreferences. The header row names the offered channels (In app, Pop-up, Email, Push, as set in Channels), and each category is a row with its Caption, or its Name, and one check box per channel. A click or Space writes the new value into the preferences at once, so there is no Save button, and fires OnToggle. See Notification Preferences.

The preferences editor is in every edition of sgcNavigation, Community included.

The control descends from TsgcUIVCLControl and owns a framework neutral TsgcNotificationPrefsEditorModel, public in EditorModel, with the cells, the layout, the hit test, the focus and the keyboard; TsgcFMXNotificationPrefsEditor uses the same model. The editor does not scroll: rows below its height are clipped, so give it room for every category. It publishes the properties and the event below plus Align, Anchors, BiDiMode, Enabled, Font, ParentBiDiMode, TabOrder, TabStop (True by default) and Visible.

### Mouse and keyboard

A click on a cell focuses and toggles it. The arrow keys move the focus between the cells, Home and End go to the first and the last channel of the row, and Space toggles the focused cell. A key with no focused cell focuses the first cell. The focus ring shows while the editor has the focus, unless a click gave it the focus and no key was used since. In right to left layouts (BiDiMode bdRightToLeft) the base control mirrors the canvas, the mouse and the accessible bounds, and the Left and Right keys keep their visual meaning.

The editor is a UI Automation table whose cells are check boxes named after the category and the channel, and a toggle raises the toggle event on the cell. The channel names and the header come from the sgcNavigation language packs. See Accessibility and Localization.

### Example

A settings form with the editor bound to the preferences of the application and the last change in the caption:

```pascal
uses
  Classes, Controls, Forms,
  sgcNavigation_NotifyPrefs, sgcNavigation_NotifyPrefs_VCL;

type
  TSettingsForm = class(TForm)
  private
    FEditor: TsgcVCLNotificationPrefsEditor;
    procedure EditorToggle(Sender: TObject; const aCategory: string;
      aChannel: TsgcNotificationChannel; aValue: Boolean);
  public
    procedure CreateEditor(aPrefs: TsgcNotificationPreferences);
  end;

procedure TSettingsForm.CreateEditor(aPrefs: TsgcNotificationPreferences);
begin
  FEditor := TsgcVCLNotificationPrefsEditor.Create(Self);
  FEditor.Parent := Self;
  FEditor.Align := alClient;
  FEditor.RowHeight := 40;
  // a click or Space writes into aPrefs at once
  FEditor.Preferences := aPrefs;
  FEditor.OnToggle := EditorToggle;
end;

procedure TSettingsForm.EditorToggle(Sender: TObject; const aCategory: string;
  aChannel: TsgcNotificationChannel; aValue: Boolean);
begin
  // for example "orders: Email off"
  if aValue then
    Caption := aCategory + ': ' + sgcNotificationChannelText(aChannel) + ' on'
  else
    Caption := aCategory + ': ' + sgcNotificationChannelText(aChannel) + ' off';
end;
```

```cpp
#include <vcl.h>
#include "sgcNavigation_NotifyPrefs.hpp"
#include "sgcNavigation_NotifyPrefs_VCL.hpp"

class TSettingsForm : public TForm
{
private:
  TsgcVCLNotificationPrefsEditor *FEditor;
  void __fastcall EditorToggle(TObject *Sender, const UnicodeString aCategory,
    TsgcNotificationChannel aChannel, bool aValue);
public:
  __fastcall TSettingsForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void CreateEditor(TsgcNotificationPreferences *aPrefs);
};

void TSettingsForm::CreateEditor(TsgcNotificationPreferences *aPrefs)
{
  FEditor = new TsgcVCLNotificationPrefsEditor(this);
  FEditor->Parent = this;
  FEditor->Align = alClient;
  FEditor->RowHeight = 40;
  // a click or Space writes into aPrefs at once
  FEditor->Preferences = aPrefs;
  FEditor->OnToggle = EditorToggle;
}

void __fastcall TSettingsForm::EditorToggle(TObject *Sender,
  const UnicodeString aCategory, TsgcNotificationChannel aChannel, bool aValue)
{
  // for example "orders: Email off"
  if (aValue)
    Caption = aCategory + ": " + sgcNotificationChannelText(aChannel) + " on";
  else
    Caption = aCategory + ": " + sgcNotificationChannelText(aChannel) + " off";
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `EditorModel: TsgcNotificationPrefsEditorModel (read-only)` | [TsgcNotificationPrefsEditorModel](../types/TsgcNotificationPrefsEditorModel.md) | `__property TsgcNotificationPrefsEditorModel * EditorModel /* read-only */;` | Public, read only. RowCount, ColumnCount, RowCategory(aRow), ColumnChannel(aColumn), IsChecked(aRow, aColumn), Toggle(aRow, aColumn), FocusRow, FocusColumn and the rectangles of the last layout. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Preferences: TsgcNotificationPreferences` | [TsgcNotificationPreferences](../types/TsgcNotificationPreferences.md) | `__property TsgcNotificationPreferences * Preferences;` | The categories, channels and values shown and edited. Not owned. A change made from code, for example LoadFromFile, shows at once. |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` | The height of every row, the header row too, in logical pixels. Default 36. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault by default, the application theme. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnToggle: TsgcNotificationToggleEvent` | [TsgcNotificationToggleEvent](../types/TsgcNotificationToggleEvent.md) | `__property TsgcNotificationToggleEvent OnToggle;` | TsgcNotificationToggleEvent(Sender, aCategory, aChannel, aValue). A cell was toggled by a click, Space or UI Automation. The new value is already stored in Preferences, which also fires its OnChange. |

## Methods

Delphi

```pascal
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

