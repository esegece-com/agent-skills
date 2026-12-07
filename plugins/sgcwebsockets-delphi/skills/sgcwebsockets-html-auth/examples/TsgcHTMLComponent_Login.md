# TsgcHTMLComponent_Login - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_Login` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Login](../reference/api/TsgcHTMLComponent_Login.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oLogin: TsgcHTMLComponent_Login;

function TWMSPages.BuildLoginPage(const aTheme, aError, aDefaultUser,
  aDefaultPassword: string): string;
var
  oRoot: TsgcHTMLNodeList;
  oWrap: TsgcHTMLContainer;
  oCol: TsgcHTMLContainer;
  oLogo: TsgcHTMLContainer;
  oLogin: TsgcHTMLComponent_Login;
  oAuthn: TsgcHTMLComponent_WebAuthnLogin;
  oHint: TsgcHTMLParagraph;
  vBody: string;
begin
  oRoot := TsgcHTMLNodeList.Create;
  try
    oWrap := TsgcHTMLContainer.Create('div');
    oWrap.CSSClass :=
      'container py-5 d-flex justify-content-center align-items-center';
    oCol := TsgcHTMLContainer.Create('div');
    oCol.CSSClass := 'w-100';
    oCol.Style := 'max-width:26rem;';

    oLogo := TsgcHTMLContainer.Create('div');
    oLogo.CSSClass := 'text-center mb-3';
    oLogo.AddRaw(CS_LOGO_SVG);
    oCol.Add(oLogo);

    oLogin := TsgcHTMLComponent_Login.Create(nil);
    try
      oLogin.FormAction := '/login';
      oLogin.FormMethod := 'POST';
      oLogin.FormID := 'wmsLogin';
      oLogin.Title := 'Warehouse sign in';
      oLogin.Subtitle := 'Back office and handheld, one application.';
      oLogin.UserLabel := 'User name';
      oLogin.UserPlaceholder := 'admin';
      oLogin.PasswordLabel := 'Password';
      oLogin.ButtonText := 'Sign in';
      oLogin.ButtonStyleEnum := bsWarning;
      oLogin.ButtonBlock := True;
      oLogin.LoginStyle := lsCard;
      oLogin.ShowRememberMe := False;
      oLogin.UserValue := aDefaultUser;
      oLogin.PasswordValue := aDefaultPassword;
      oLogin.ErrorMessage := aError;
      oCol.AddRaw(oLogin.HTML);
    finally
      oLogin.Free;
    end;

    oAuthn := TsgcHTMLComponent_WebAuthnLogin.Create(nil);
    try
      oAuthn.WebAuthnID := 'wmsPasskey';
      oAuthn.Mode := wamAuthenticate;
      oAuthn.Title := 'Passkey';
      oAuthn.Description := 'Sign in with the passkey stored on this device.';
      oAuthn.AuthenticateURL := '/passkey/login';
      oAuthn.CallbackURL := '/';
      oAuthn.AuthenticateButtonText := 'Sign in with a passkey';
      oAuthn.AuthenticateButtonStyle := bsOutlineSecondary;
      oAuthn.UsernameSelector := '#wmsLogin input[name="username"]';
      oCol.AddRaw(oAuthn.HTML);
    finally
      oAuthn.Free;
    end;

    oHint := TsgcHTMLParagraph.Create
      ('Demo accounts: admin / admin (everything), ' +
      'supervisor / demo1234 (operations), operator / demo1234 (handheld).');
    oHint.CSSClass := 'text-muted small text-center mt-3';
    oCol.Add(oHint);

    oWrap.Add(oCol);
    oRoot.Add(oWrap);
    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := WrapTemplate('sgcWMS - Sign in', vBody, aTheme);
end;

```

