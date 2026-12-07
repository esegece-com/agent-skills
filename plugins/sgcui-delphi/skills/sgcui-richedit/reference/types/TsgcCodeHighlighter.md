# TsgcCodeHighlighter

kind: class
unit: sgcRichEdit_Code_Highlighter

## Methods

```pascal
class function LanguageName: string;
class function DisplayName: string;
class function FileExtensions: string;
function InitialState: Integer;
procedure Tokenize(const aLine: TsgcCodeString; aState: Integer; aTokens: TsgcCodeTokenList; var aInfo: TsgcCodeLineInfo);
function LineComment: string;
function BlockCommentStart: string;
function BlockCommentEnd: string;
function BracketPairs: string;
function CaseSensitive: Boolean;
function IsWordChar(aChar: WideChar): Boolean;
function IndentsAfter(const aLine: TsgcCodeString; aTokens: TsgcCodeTokenList): Boolean;
function OutdentsOn(aChar: WideChar): Boolean;
```

