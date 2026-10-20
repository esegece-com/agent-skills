# TsgcVCLStepper

unit: sgcWizard_VCL

Add `sgcWizard_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcStepperModel (read-only)` | [TsgcStepperModel](../types/TsgcStepperModel.md) | `__property TsgcStepperModel * Model /* read-only */;` |
| `Wizard: TsgcVCLWizard (read-only)` | [TsgcVCLWizard](../types/TsgcVCLWizard.md) | `__property TsgcVCLWizard * Wizard /* read-only */;` |
| `Steps: TsgcWizardSteps` | [TsgcWizardSteps](../types/TsgcWizardSteps.md) | `__property TsgcWizardSteps * Steps;` |
| `Orientation: TsgcWizardOrientation` | [TsgcWizardOrientation](../types/TsgcWizardOrientation.md) | `__property TsgcWizardOrientation Orientation;` |
| `ActiveIndex: Integer` | `Integer` | `__property int ActiveIndex;` |
| `AutoStates: Boolean` | `Boolean` | `__property bool AutoStates;` |
| `ShowDescriptions: Boolean` | `Boolean` | `__property bool ShowDescriptions;` |
| `CircleSize: Integer` | `Integer` | `__property int CircleSize;` |
| `ConnectorThickness: Integer` | `Integer` | `__property int ConnectorThickness;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `Clickable: Boolean` | `Boolean` | `__property bool Clickable;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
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
| `OnStepClick: TsgcWizardStepClickEvent` | [TsgcWizardStepClickEvent](../types/TsgcWizardStepClickEvent.md) | `__property TsgcWizardStepClickEvent OnStepClick;` |
| `OnActiveChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnActiveChange;` |

## Methods

Delphi

```pascal
function StepAt(X, Y: Integer): Integer;
function StepRect(aIndex: Integer): TRect;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
int __fastcall StepAt(int X, int Y);
TRect __fastcall StepRect(int aIndex);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

