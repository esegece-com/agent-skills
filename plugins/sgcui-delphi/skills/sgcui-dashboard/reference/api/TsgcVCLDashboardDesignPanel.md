# TsgcVCLDashboardDesignPanel

unit: sgcDashboard_Designer_VCL

Add `sgcDashboard_Designer_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Properties: TsgcDashboardDesignProperties (read-only)` | [TsgcDashboardDesignProperties](../types/TsgcDashboardDesignProperties.md) | `__property TsgcDashboardDesignProperties * Properties /* read-only */;` |
| `Palette: TListBox (read-only)` | `TListBox` | `__property TListBox * Palette /* read-only */;` |
| `AddButton: TButton (read-only)` | `TButton` | `__property TButton * AddButton /* read-only */;` |
| `EditModeCheck: TCheckBox (read-only)` | `TCheckBox` | `__property TCheckBox * EditModeCheck /* read-only */;` |
| `RemoveButton: TButton (read-only)` | `TButton` | `__property TButton * RemoveButton /* read-only */;` |
| `UndoButton: TButton (read-only)` | `TButton` | `__property TButton * UndoButton /* read-only */;` |
| `RedoButton: TButton (read-only)` | `TButton` | `__property TButton * RedoButton /* read-only */;` |
| `Dashboard: TsgcVCLDashboard` | [TsgcVCLDashboard](../types/TsgcVCLDashboard.md) | `__property TsgcVCLDashboard * Dashboard;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `Color` |  | `__property Color;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |

## Methods

Delphi

```pascal
procedure UpdateTexts;
procedure UpdatePanel;
function ApplyProperty(const aName, aValue: string): Boolean;
function PaletteKind(aIndex: Integer): string;
function PropertyEditor(const aName: string): TControl;
```

C++Builder

```cpp
void __fastcall UpdateTexts();
void __fastcall UpdatePanel();
bool __fastcall ApplyProperty(const UnicodeString aName, const UnicodeString aValue);
UnicodeString __fastcall PaletteKind(int aIndex);
TControl * __fastcall PropertyEditor(const UnicodeString aName);
```

