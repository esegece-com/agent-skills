# TsgcVCLAvatarGroup

unit: sgcUICore_Presence_VCL

Add `sgcUICore_Presence_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Shape: TsgcUIAvatarShape` | [TsgcUIAvatarShape](../types/TsgcUIAvatarShape.md) | `__property TsgcUIAvatarShape Shape;` |
| `AvatarSize: Integer` | `Integer` | `__property int AvatarSize;` |
| `ShowStatus: Boolean` | `Boolean` | `__property bool ShowStatus;` |
| `MaxVisible: Integer` | `Integer` | `__property int MaxVisible;` |
| `Overlap: Integer` | `Integer` | `__property int Overlap;` |
| `ShowOffline: Boolean` | `Boolean` | `__property bool ShowOffline;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Model: TsgcUIPresenceModel` | [TsgcUIPresenceModel](../types/TsgcUIPresenceModel.md) | `__property TsgcUIPresenceModel * Model;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnUserClick: TsgcUIPresenceUserEvent` | [TsgcUIPresenceUserEvent](../types/TsgcUIPresenceUserEvent.md) | `__property TsgcUIPresenceUserEvent OnUserClick;` |
| `OnMoreClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMoreClick;` |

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

