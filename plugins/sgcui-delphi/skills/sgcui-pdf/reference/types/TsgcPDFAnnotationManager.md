# TsgcPDFAnnotationManager

kind: class
unit: sgcPDF_Annotations

## Properties

| Delphi | Type |
| --- | --- |
| `Annotations: TObjectList (read-only)` | [TObjectList](./TObjectList.md) |
| `Modified: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
function AddText(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AText: TsgcPDFWideString): TsgcPDFTextAnnotation;
function AddLink(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; ADestPage: Integer): TsgcPDFLinkAnnotation;
function AddLinkURI(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AURI: TsgcPDFAnsiString) : TsgcPDFLinkAnnotation;
function AddFreeText(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AText: TsgcPDFWideString) : TsgcPDFFreeTextAnnotation;
function AddHighlight(APageIndex: Integer; const AQuadPoints: array of Double): TsgcPDFHighlightAnnotation;
function AddUnderline(APageIndex: Integer; const AQuadPoints: array of Double): TsgcPDFHighlightAnnotation;
function AddStrikeOut(APageIndex: Integer; const AQuadPoints: array of Double): TsgcPDFHighlightAnnotation;
function AddStamp(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AStampName: TsgcPDFAnsiString): TsgcPDFStampAnnotation;
function AddLine(APageIndex: Integer; AX1, AY1, AX2, AY2: Double) : TsgcPDFLineAnnotation;
function AddInk(APageIndex: Integer; const APoints: array of Double) : TsgcPDFInkAnnotation;
function AddSquare(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double): TsgcPDFShapeAnnotation;
function AddCircle(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double): TsgcPDFShapeAnnotation;
function AddReply(AParent: TsgcPDFAnnotation; const AText: TsgcPDFWideString): TsgcPDFTextAnnotation;
function AddReviewState(AParent: TsgcPDFAnnotation; const AStateModel, AState: string; const AAuthor: TsgcPDFWideString = '') : TsgcPDFTextAnnotation;
function GetAnnotationsForPage(APageIndex: Integer): TList;
function GetReplies(AAnnotation: TsgcPDFAnnotation): TList;
function GetReviewStates(AAnnotation: TsgcPDFAnnotation): TList;
function Count: Integer;
procedure Clear;
procedure Remove(AAnnotation: TsgcPDFAnnotation);
procedure LoadFromPage(AParser: TObject; APageDict: TsgcPDFDictionary; APageIndex: Integer);
procedure LinkReplies;
procedure ResetModified;
procedure MarkLoaded;
function ChangedSinceLoad: Boolean;
```

