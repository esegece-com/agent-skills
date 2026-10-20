# TsgcPDFAnnotationManager

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `List<TsgcPDFAnnotation> Annotations { get; }` | `List<TsgcPDFAnnotation>` |
| `bool Modified { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFShapeAnnotation AddCircle(int APageIndex, double ALeft, double ABottom, double ARight, double ATop)` | [TsgcPDFShapeAnnotation](TsgcPDFShapeAnnotation.md) |
| `TsgcPDFFreeTextAnnotation AddFreeText(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string AText)` | [TsgcPDFFreeTextAnnotation](TsgcPDFFreeTextAnnotation.md) |
| `TsgcPDFHighlightAnnotation AddHighlight(int APageIndex, double[] AQuadPoints)` | [TsgcPDFHighlightAnnotation](TsgcPDFHighlightAnnotation.md) |
| `TsgcPDFInkAnnotation AddInk(int APageIndex, double[] APoints)` | [TsgcPDFInkAnnotation](TsgcPDFInkAnnotation.md) |
| `TsgcPDFLineAnnotation AddLine(int APageIndex, double AX1, double AY1, double AX2, double AY2)` | [TsgcPDFLineAnnotation](TsgcPDFLineAnnotation.md) |
| `TsgcPDFLinkAnnotation AddLink(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, int ADestPage)` | [TsgcPDFLinkAnnotation](TsgcPDFLinkAnnotation.md) |
| `TsgcPDFLinkAnnotation AddLinkURI(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string AURI)` | [TsgcPDFLinkAnnotation](TsgcPDFLinkAnnotation.md) |
| `TsgcPDFTextAnnotation AddReply(TsgcPDFAnnotation AParent, string AText)` | [TsgcPDFTextAnnotation](TsgcPDFTextAnnotation.md) |
| `TsgcPDFTextAnnotation AddReviewState(TsgcPDFAnnotation AParent, string AStateModel, string AState, string AAuthor)` | [TsgcPDFTextAnnotation](TsgcPDFTextAnnotation.md) |
| `TsgcPDFShapeAnnotation AddSquare(int APageIndex, double ALeft, double ABottom, double ARight, double ATop)` | [TsgcPDFShapeAnnotation](TsgcPDFShapeAnnotation.md) |
| `TsgcPDFStampAnnotation AddStamp(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string AStampName)` | [TsgcPDFStampAnnotation](TsgcPDFStampAnnotation.md) |
| `TsgcPDFHighlightAnnotation AddStrikeOut(int APageIndex, double[] AQuadPoints)` | [TsgcPDFHighlightAnnotation](TsgcPDFHighlightAnnotation.md) |
| `TsgcPDFTextAnnotation AddText(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string AText)` | [TsgcPDFTextAnnotation](TsgcPDFTextAnnotation.md) |
| `TsgcPDFHighlightAnnotation AddUnderline(int APageIndex, double[] AQuadPoints)` | [TsgcPDFHighlightAnnotation](TsgcPDFHighlightAnnotation.md) |
| `bool ChangedSinceLoad()` | `bool` |
| `void Clear()` | `void` |
| `int Count()` | `int` |
| `List<TsgcPDFAnnotation> GetAnnotationsForPage(int APageIndex)` | `List<TsgcPDFAnnotation>` |
| `List<TsgcPDFAnnotation> GetReplies(TsgcPDFAnnotation AAnnotation)` | `List<TsgcPDFAnnotation>` |
| `List<TsgcPDFAnnotation> GetReviewStates(TsgcPDFAnnotation AAnnotation)` | `List<TsgcPDFAnnotation>` |
| `void LinkReplies()` | `void` |
| `void LoadFromPage(object AParser, TsgcPDFDictionary APageDict, int APageIndex)` | `void` |
| `void MarkLoaded()` | `void` |
| `void Remove(TsgcPDFAnnotation AAnnotation)` | `void` |
| `void ResetModified()` | `void` |

