# TsgcHTMLComponent_SocialLogin - Example

Extracted from `sgcSaaS_Pages.pas` in the **60.HTML/01.RunTime/16.SaaS** demo: the interface `uses` clause, the `TsgcHTMLComponent_SocialLogin` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_SocialLogin](../reference/api/TsgcHTMLComponent_SocialLogin.md)
Source demo: `60.HTML/01.RunTime/16.SaaS` (file `sgcSaaS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes, System.Generics.Collections,
  // Data
  Data.DB,
  // sgc
  sgcSaaS_Types;

  oSocial: TsgcHTMLComponent_SocialLogin;

function TSaaSPages.BuildLoginPage(const aError, aInfo, aTheme: string): string;
var
  oRoot: TsgcHTMLNodeList;
  oRow, oCol: TsgcHTMLContainer;
  oLogin: TsgcHTMLComponent_Login;
  oSocial: TsgcHTMLComponent_SocialLogin;
  oWebAuthn: TsgcHTMLComponent_WebAuthnLogin;
  oList: TsgcHTMLComponent_ListGroup;
  oProvider: TsgcHTMLSocialProviderItem;
  oAlert: TsgcHTMLAlert;
begin
  oRoot := TsgcHTMLNodeList.Create;
  try
    if aInfo <> '' then
    begin
      oAlert := TsgcHTMLAlert.Create(aInfo);
      oAlert.Style := asInfo;
      oRoot.Add(oAlert);
    end;

    oRow := TsgcHTMLContainer.Create('div');
    oRow.CSSClass := 'row g-4 justify-content-center';

    oCol := TsgcHTMLContainer.Create('div');
    oCol.CSSClass := 'col-12 col-lg-5';
    oLogin := TsgcHTMLComponent_Login.Create(nil);
    try
      oLogin.Title := 'Sign in';
      oLogin.Subtitle := 'Workspace and vendor accounts use the same form.';
      oLogin.FormAction := '/login';
      oLogin.FormMethod := 'POST';
      oLogin.UserLabel := 'Sign-in name';
      oLogin.PasswordLabel := 'Password';
      oLogin.ButtonText := 'Sign in';
      oLogin.ButtonStyleEnum := bsPrimary;
      oLogin.ButtonBlock := True;
      oLogin.ShowRememberMe := True;
      oLogin.LoginStyle := lsCard;
      oLogin.ErrorMessage := aError;
      oLogin.FooterLinkText := 'Create a workspace';
      oLogin.FooterLinkURL := '/signup';
      oCol.AddRaw(oLogin.HTML);
    finally
      oLogin.Free;
    end;

    oWebAuthn := TsgcHTMLComponent_WebAuthnLogin.Create(nil);
    try
      oWebAuthn.Mode := wamAuthenticate;
      oWebAuthn.Title := 'Passkey';
      oWebAuthn.Description :=
        'Sign in with a device passkey instead of a password.';
      oWebAuthn.AuthenticateURL := '/passkey/login/options';
      oWebAuthn.CallbackURL := '/passkey/login/verify';
      oWebAuthn.AuthenticateButtonText := 'Use a passkey';
      oWebAuthn.AuthenticateButtonStyle := bsOutlinePrimary;
      oCol.AddRaw(CardWrap('', oWebAuthn.HTML));
    finally
      oWebAuthn.Free;
    end;
    oRow.Add(oCol);

    oCol := TsgcHTMLContainer.Create('div');
    oCol.CSSClass := 'col-12 col-lg-4';
    oSocial := TsgcHTMLComponent_SocialLogin.Create(nil);
    try
      oSocial.Title := 'Or continue with';
      oSocial.Subtitle :=
        'These start the OAuth dance and land on the callback page.';
      // Both this unit and the Stepper unit declare slVertical, so the
      // enum is qualified rather than left to uses-clause order.
      oSocial.Layout := sgcHTML_Component_SocialLogin.slVertical;
      oSocial.ShowDivider := False;
      oProvider := oSocial.Providers.Add;
      oProvider.Provider := spGoogle;
      oProvider.AuthURL := '/auth/social/google';
      oProvider := oSocial.Providers.Add;
      oProvider.Provider := spGitHub;
      oProvider.AuthURL := '/auth/social/github';
      oProvider := oSocial.Providers.Add;
      oProvider.Provider := spMicrosoft;
      oProvider.AuthURL := '/auth/social/microsoft';
      oCol.AddRaw(oSocial.HTML);
    finally
      oSocial.Free;
    end;

    oList := TsgcHTMLComponent_ListGroup.Create(nil);
    try
      oList.Flush := True;
      oList.AddItem('root / root', '', 'superadmin', bgDanger);
      oList.AddItem('support / root', '', 'read only', bgWarning);
      oList.AddItem('Any tenant owner: see the vendor console', '',
        'impersonate', bgInfo);
      oCol.AddRaw(CardWrap('Demo accounts', oList.HTML));
    finally
      oList.Free;
    end;
    oRow.Add(oCol);
    oRoot.Add(oRow);

    Result := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildPublicShell('Sign in', Result, 'login', aTheme);
end;

```

