# TsgcVCLReportDesigner

unit: sgcReports_Designer_VCL

Add `sgcReports_Designer_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Document: TsgcReportDesignDocument (read-only)` | [TsgcReportDesignDocument](../types/TsgcReportDesignDocument.md) | `__property TsgcReportDesignDocument * Document /* read-only */;` |
| `Controller: TsgcReportDesignController (read-only)` | [TsgcReportDesignController](../types/TsgcReportDesignController.md) | `__property TsgcReportDesignController * Controller /* read-only */;` |
| `Renderer: TsgcReportDesignRenderer (read-only)` | [TsgcReportDesignRenderer](../types/TsgcReportDesignRenderer.md) | `__property TsgcReportDesignRenderer * Renderer /* read-only */;` |
| `Ruler: TsgcReportDesignRulerModel (read-only)` | [TsgcReportDesignRulerModel](../types/TsgcReportDesignRulerModel.md) | `__property TsgcReportDesignRulerModel * Ruler /* read-only */;` |
| `Inspector: TsgcReportDesignInspector (read-only)` | [TsgcReportDesignInspector](../types/TsgcReportDesignInspector.md) | `__property TsgcReportDesignInspector * Inspector /* read-only */;` |
| `Outline: TsgcReportDesignOutline (read-only)` | [TsgcReportDesignOutline](../types/TsgcReportDesignOutline.md) | `__property TsgcReportDesignOutline * Outline /* read-only */;` |
| `Palette: TsgcReportDesignPalette (read-only)` | [TsgcReportDesignPalette](../types/TsgcReportDesignPalette.md) | `__property TsgcReportDesignPalette * Palette /* read-only */;` |
| `Surface: TsgcVCLReportDesignSurface (read-only)` | [TsgcVCLReportDesignSurface](../types/TsgcVCLReportDesignSurface.md) | `__property TsgcVCLReportDesignSurface * Surface /* read-only */;` |
| `Preview: TsgcReportPreviewVCL (read-only)` | [TsgcReportPreviewVCL](../types/TsgcReportPreviewVCL.md) | `__property TsgcReportPreviewVCL * Preview /* read-only */;` |
| `ToolboxTree: TTreeView (read-only)` | `TTreeView` | `__property TTreeView * ToolboxTree /* read-only */;` |
| `OutlineTree: TTreeView (read-only)` | `TTreeView` | `__property TTreeView * OutlineTree /* read-only */;` |
| `DataTree: TTreeView (read-only)` | `TTreeView` | `__property TTreeView * DataTree /* read-only */;` |
| `TreeImages: TImageList (read-only)` | `TImageList` | `__property TImageList * TreeImages /* read-only */;` |
| `PreviewActive: Boolean (read-only)` | `Boolean` | `__property bool PreviewActive /* read-only */;` |
| `FileName: string` | `string` | `__property UnicodeString FileName;` |
| `Modified: Boolean` | `Boolean` | `__property bool Modified;` |
| `Saved: Boolean` | `Boolean` | `__property bool Saved;` |
| `Engine: TsgcReportEngine` | [TsgcReportEngine](../types/TsgcReportEngine.md) | `__property TsgcReportEngine * Engine;` |
| `Report: TsgcReport` | [TsgcReport](../types/TsgcReport.md) | `__property TsgcReport * Report;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |

## Methods

Delphi

```pascal
procedure LoadFromFile(const aFileName: string);
procedure SaveToFile(const aFileName: string);
procedure NewReport;
function Undo: Boolean;
function Redo: Boolean;
procedure ZoomIn;
procedure ZoomOut;
procedure ShowDesign;
procedure ShowPreview;
procedure RefreshPanels;
function DropPayload(const aPayload: string; const aX, aY: Double) : TsgcReportItem;
procedure AddDataSource(aSource: TsgcReportDataSource);
procedure RemoveDataSource(aSource: TsgcReportDataSource);
procedure RefreshDataSources;
function FindEditor(const aPath: string): TControl;
```

C++Builder

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall NewReport();
bool __fastcall Undo();
bool __fastcall Redo();
void __fastcall ZoomIn();
void __fastcall ZoomOut();
void __fastcall ShowDesign();
void __fastcall ShowPreview();
void __fastcall RefreshPanels();
TsgcReportItem * __fastcall DropPayload(const UnicodeString aPayload, const double aX, const double aY);
void __fastcall AddDataSource(TsgcReportDataSource * aSource);
void __fastcall RemoveDataSource(TsgcReportDataSource * aSource);
void __fastcall RefreshDataSources();
TControl * __fastcall FindEditor(const UnicodeString aPath);
```

