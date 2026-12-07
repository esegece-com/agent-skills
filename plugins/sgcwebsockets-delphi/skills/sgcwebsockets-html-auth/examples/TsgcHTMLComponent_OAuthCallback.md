# TsgcHTMLComponent_OAuthCallback - Example

Extracted from `sgcSaaS_Pages.pas` in the **60.HTML/01.RunTime/16.SaaS** demo: the interface `uses` clause, the `TsgcHTMLComponent_OAuthCallback` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_OAuthCallback](../reference/api/TsgcHTMLComponent_OAuthCallback.md)
Source demo: `60.HTML/01.RunTime/16.SaaS` (file `sgcSaaS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes, System.Generics.Collections,
  // Data
  Data.DB,
  // sgc
  sgcSaaS_Types;

  oCallback: TsgcHTMLComponent_OAuthCallback;

function TSaaSPages.BuildOAuthCallbackPage(const aProvider,
  aTheme: string): string;
var
  oCallback: TsgcHTMLComponent_OAuthCallback;
  oRoot: TsgcHTMLNodeList;
  oAlert: TsgcHTMLAlert;
begin
  oRoot := TsgcHTMLNodeList.Create;
  try
    oCallback := TsgcHTMLComponent_OAuthCallback.Create(nil);
    try
      oCallback.Status := csError;
      oCallback.ProviderName := aProvider;
      oCallback.ErrorMessage :=
        'No OAuth client is configured in this demo, so the exchange ' +
        'stopped here. The page you are looking at is the real callback ' +
        'component: point it at a live provider and it completes.';
      oCallback.RedirectURL := '/login';
      oCallback.RedirectMethod := rmButtonOnly;
      oCallback.ShowUserInfo := False;
      oRoot.AddRaw(oCallback.HTML);
    finally
      oCallback.Free;
    end;

    oAlert := TsgcHTMLAlert.Create
      ('Social sign-in is wired up to the point of the redirect only. ' +
      'Nothing was sent to ' + aProvider + '.');
    oAlert.Style := asInfo;
    oRoot.Add(oAlert);

    Result := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildPublicShell('OAuth callback', Result, 'login', aTheme);
end;

```

