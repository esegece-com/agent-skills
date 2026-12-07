# TsgcHTMLComponent_WebAuthnLogin - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_WebAuthnLogin` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_WebAuthnLogin](../reference/api/TsgcHTMLComponent_WebAuthnLogin.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oAuthn: TsgcHTMLComponent_WebAuthnLogin;
  oAuthn: TsgcHTMLComponent_WebAuthnLogin;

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

function TWMSPages.BuildSecurityPage(const aCtx: TWMSPageCtx): string;
var
  oRoot: TsgcHTMLNodeList;
  oAuthn: TsgcHTMLComponent_WebAuthnLogin;
  oGrid: TsgcHTMLComponent_Grid;
  vKeys: TArray<TWMSPasskey>;
  vI: Integer;
  vBody: string;
begin
  oRoot := TsgcHTMLNodeList.Create;
  try
    oAuthn := TsgcHTMLComponent_WebAuthnLogin.Create(nil);
    try
      oAuthn.WebAuthnID := 'wmsRegKey';
      oAuthn.Mode := wamRegister;
      oAuthn.Title := 'Passkeys';
      oAuthn.Description := 'Register the biometric or security key on this ' +
        'device so the handheld can be unlocked without typing a password.';
      oAuthn.RegisterURL := '/passkey/register';
      oAuthn.CallbackURL := '/security';
      oAuthn.RegisterButtonText := 'Register a passkey';
      oAuthn.RegisterButtonStyle := bsWarning;
      oRoot.AddRaw(Card('Sign-in security', '', oAuthn.HTML));
    finally
      oAuthn.Free;
    end;

    vKeys := FDB.GetPasskeysByUser(aCtx.UserId);
    oGrid := TsgcHTMLComponent_Grid.Create(nil);
    try
      oGrid.TableID := 'wmsKeys';
      oGrid.Responsive := True;
      oGrid.Striped := True;
      oGrid.CSSClass := 'wms-tight';
      oGrid.EmptyText := 'No passkey registered on this account yet.';
      with oGrid.Columns.Add do
      begin
        Name := 'device';
        Title := 'Device';
      end;
      with oGrid.Columns.Add do
      begin
        Name := 'created';
        Title := 'Registered';
      end;
      with oGrid.Columns.Add do
      begin
        Name := 'used';
        Title := 'Last used';
      end;
      for vI := 0 to High(vKeys) do
        oGrid.AddRow([vKeys[vI].DeviceName, FmtDate(vKeys[vI].CreatedAt),
          FmtDate(vKeys[vI].LastUsedAt)]);
      oRoot.AddRaw(Card('Registered passkeys', '', oGrid.HTML));
    finally
      oGrid.Free;
    end;

    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildShell(aCtx, 'Security', vBody, ['Dashboard', '/',
    'Security', '']);
end;

```

