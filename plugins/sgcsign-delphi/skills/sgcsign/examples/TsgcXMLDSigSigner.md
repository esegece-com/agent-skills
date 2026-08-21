# TsgcXMLDSigSigner - Example

Full source of `frmMain.pas` from the **XMLDSig** demo, which uses `TsgcXMLDSigSigner`.

API reference: [TsgcXMLDSigSigner](../reference/api/TsgcXMLDSigSigner.md)
Source demo: `XMLDSig` (file `frmMain.pas`)

```pascal
{ ***************************************************************************
  sgcSign component

  written by eSeGeCe
  copyright © 2026
  Email : info@esegece.com
  Web : https://www.esegece.com
  *************************************************************************** }

unit frmMain;

interface

uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgcSign
  sgcSign_Types, sgcSign_Interfaces, sgcSign_Classes,
  sgcSign_KeyProvider_PFX, sgcSign_XMLDSig, sgcSign_Verifier;

type
  TFormMain = class(TForm)
    pnlTop: TPanel;
    lblPFXFile: TLabel;
    edPFXFile: TEdit;
    btnBrowse: TButton;
    lblPassword: TLabel;
    edPassword: TEdit;
    lblPreset: TLabel;
    cboPreset: TComboBox;
    btnLoadSample: TButton;
    pnlClient: TPanel;
    lblData: TLabel;
    memoData: TMemo;
    lblConfig: TLabel;
    memoConfig: TMemo;
    btnSign: TButton;
    btnVerify: TButton;
    btnSave: TButton;
    lblSignature: TLabel;
    memoSignature: TMemo;
    lblLog: TLabel;
    memoLog: TMemo;
    dlgOpen: TOpenDialog;
    dlgSave: TSaveDialog;
    procedure FormCreate(Sender: TObject);
    procedure btnBrowseClick(Sender: TObject);
    procedure btnLoadSampleClick(Sender: TObject);
    procedure cboPresetChange(Sender: TObject);
    procedure btnSignClick(Sender: TObject);
    procedure btnVerifyClick(Sender: TObject);
    procedure btnSaveClick(Sender: TObject);
  private
    procedure Log(const aMsg: string);
    function FindDemoFile(const aFileName: string): string;
    procedure LoadKeyProvider(aPFX: TsgcPFXKeyProvider);
    procedure SaveXMLToFile(const aFileName, aXML: string);
    procedure ConfigureSigner(aSigner: TsgcXMLDSigSigner);
    procedure ShowPresetConfiguration;
    procedure LoadPresetSample;
    function StatusToStr(aStatus: TsgcVerificationStatus): string;
  end;

const
  // The three standards covered by the SAME component, configuration only.
  cPresetSAML = 0;
  cPresetSOAP = 1;
  cPresetDocument = 2;

  { The demo ships no certificate: the signing key is always the one the user
    picks. These are the only three ways that can go wrong, and each one is
    reported in plain words instead of letting an exception surface from deep
    inside the library. }
  cErrNoCertificate = 'A certificate file must be selected first. ' +
    'Click Browse... to choose a PFX/P12 file and type its password.';
  cErrCertificateNotFound = 'Certificate file not found: ';
  cErrCertificateNotLoaded = 'The certificate could not be opened. ' +
    'Check that the file is a valid PFX/P12 and that the password is correct.';

var
  FormMain: TFormMain;

implementation

{$R *.dfm}

procedure TFormMain.FormCreate(Sender: TObject);
begin
  cboPreset.Items.Clear;
  cboPreset.Items.Add('SAML 2.0 assertion (exc-c14n #xs, SHA-1)');
  cboPreset.Items.Add('SOAP WS-Security (wsu:Id body, SHA-256)');
  cboPreset.Items.Add('Whole document, enveloped (URI="", SHA-256)');
  cboPreset.ItemIndex := cPresetSAML;

  // The certificate fields stay empty on purpose. The demo never guesses a
  // path and never falls back to a certificate of its own.
  edPFXFile.Text := '';
  edPassword.Text := '';

  LoadPresetSample;
  ShowPresetConfiguration;

  Log('XML-DSig demo ready. One TsgcXMLDSigSigner, three standards, ' +
    'configuration only.');
  Log('Select a PFX/P12 certificate and type its password before signing.');
end;

procedure TFormMain.Log(const aMsg: string);
begin
  memoLog.Lines.Add(FormatDateTime('hh:nn:ss', Now) + ' ' + aMsg);
end;

{ Looks for a file shipped with the demo. The compiled binary usually sits in
  the demo folder, but IDE output settings may place it one or two levels
  below, so a few parent folders are probed too. }
function TFormMain.FindDemoFile(const aFileName: string): string;
var
  vPath: string;
  i: Integer;
begin
  vPath := ExtractFilePath(ParamStr(0));
  for i := 0 to 3 do
  begin
    Result := vPath + aFileName;
    if FileExists(Result) then
      Exit;
    vPath := vPath + '..\';
  end;
  Result := ExtractFilePath(ParamStr(0)) + aFileName;
end;

{ Loads the certificate the user selected. Everything the user can get wrong,
  an empty box, a path that no longer exists, a bad password or a file that is
  not a PKCS#12 at all, is turned into a message that says what to fix. The
  caller runs this before any signing work starts, so a failure here means
  nothing was signed. }
procedure TFormMain.LoadKeyProvider(aPFX: TsgcPFXKeyProvider);
var
  vFileName: string;
begin
  vFileName := Trim(edPFXFile.Text);
  if vFileName = '' then
    raise Exception.Create(cErrNoCertificate);
  if not FileExists(vFileName) then
    raise Exception.Create(cErrCertificateNotFound + vFileName);

  aPFX.FileName := vFileName;
  aPFX.Password := edPassword.Text;
  try
    aPFX.LoadFromFile;
  except
    on E: Exception do
      raise Exception.Create(cErrCertificateNotLoaded + ' [' + E.Message + ']');
  end;
end;

{ Writes UTF-8 without a BOM. A byte order mark ahead of the document element
  breaks foreign XML-DSig verifiers, so the demo never emits one. }
procedure TFormMain.SaveXMLToFile(const aFileName, aXML: string);
var
  oStream: TFileStream;
  vBytes: TBytes;
begin
  vBytes := TEncoding.UTF8.GetBytes(aXML);
  oStream := TFileStream.Create(aFileName, fmCreate);
  try
    if Length(vBytes) > 0 then
      oStream.WriteBuffer(vBytes[0], Length(vBytes));
  finally
    oStream.Free;
  end;
end;

{ ---------------------------------------------------------------------------
  The whole point of the demo: the same component produces a SAML 2.0
  assertion signature, a SOAP WS-Security signature or a plain enveloped
  document signature. Nothing but the published properties changes.
  --------------------------------------------------------------------------- }

procedure TFormMain.ConfigureSigner(aSigner: TsgcXMLDSigSigner);
var
  oRef: TsgcXMLDSigReferenceItem;
begin
  aSigner.Options.References.Clear;
  oRef := aSigner.Options.References.Add;

  case cboPreset.ItemIndex of
    cPresetSOAP:
      begin
        // WS-Security: the body is referenced by its wsu:Id and the
        // signature goes into the wsse:Security header.
        aSigner.HashAlgorithm := haSHA256;
        aSigner.C14NMethod := cmExcC14N;

        oRef.ElementName := 'soap:Body';
        oRef.IdAttribute := 'wsu:Id';
        oRef.GenerateIdIfMissing := True;
        // The signature is NOT inside soap:Body, so no enveloped transform.
        oRef.Enveloped := False;
        oRef.TransformC14N := True;
        oRef.InclusiveNamespacesPrefixList := '';

        aSigner.Options.KeyInfo.Enabled := True;
        aSigner.Options.KeyInfo.Items := [kiX509Certificate];

        aSigner.Options.Placement.ParentElement := 'wsse:Security';
        aSigner.Options.Placement.Position := spFirstChild;
        aSigner.Options.Placement.RelativeElement := '';

        aSigner.Options.SignatureId := 'SIG-1';
        aSigner.Options.SignatureValueId := '';
      end;

    cPresetDocument:
      begin
        // Plain enveloped signature over the whole document.
        aSigner.HashAlgorithm := haSHA256;
        aSigner.C14NMethod := cmExcC14N;

        oRef.ElementName := '';
        oRef.URI := '';
        oRef.GenerateIdIfMissing := False;
        oRef.Enveloped := True;
        oRef.TransformC14N := True;
        oRef.InclusiveNamespacesPrefixList := '';

        aSigner.Options.KeyInfo.Enabled := True;
        aSigner.Options.KeyInfo.Items := [kiX509Certificate];

        // Empty parent = document root, appended as its last child.
        aSigner.Options.Placement.ParentElement := '';
        aSigner.Options.Placement.Position := spLastChild;
        aSigner.Options.Placement.RelativeElement := '';

        aSigner.Options.SignatureId := '';
        aSigner.Options.SignatureValueId := '';
      end;

  else
    begin
      // SAML 2.0: the assertion is referenced by its ID, the signature is
      // inserted right after saml2:Issuer as the schema requires, and the
      // xs prefix is kept visible through exclusive canonicalization.
      aSigner.HashAlgorithm := haSHA1;
      aSigner.C14NMethod := cmExcC14N;

      oRef.ElementName := 'saml2:Assertion';
      oRef.IdAttribute := 'ID';
      oRef.GenerateIdIfMissing := False;
      oRef.Enveloped := True;
      oRef.TransformC14N := True;
      oRef.InclusiveNamespacesPrefixList := 'xs';

      aSigner.Options.KeyInfo.Enabled := True;
      aSigner.Options.KeyInfo.Items := [kiX509Certificate];

      aSigner.Options.Placement.ParentElement := 'saml2:Assertion';
      aSigner.Options.Placement.Position := spAfterElement;
      aSigner.Options.Placement.RelativeElement := 'saml2:Issuer';

      // SAML profiles reject unexpected Id attributes on the signature.
      aSigner.Options.SignatureId := '';
      aSigner.Options.SignatureValueId := '';
    end;
  end;
end;

procedure TFormMain.ShowPresetConfiguration;
begin
  memoConfig.Lines.BeginUpdate;
  try
    memoConfig.Lines.Clear;
    case cboPreset.ItemIndex of
      cPresetSOAP:
        begin
          memoConfig.Lines.Add('// SOAP 1.1 WS-Security');
          memoConfig.Lines.Add('Signer.HashAlgorithm := haSHA256;');
          memoConfig.Lines.Add('Signer.C14NMethod := cmExcC14N;');
          memoConfig.Lines.Add('with Signer.Options.References.Add do');
          memoConfig.Lines.Add('begin');
          memoConfig.Lines.Add('  ElementName := ''soap:Body'';');
          memoConfig.Lines.Add('  IdAttribute := ''wsu:Id'';');
          memoConfig.Lines.Add('  GenerateIdIfMissing := True;');
          memoConfig.Lines.Add('  Enveloped := False;');
          memoConfig.Lines.Add('  TransformC14N := True;');
          memoConfig.Lines.Add('end;');
          memoConfig.Lines.Add
            ('Signer.Options.KeyInfo.Items := [kiX509Certificate];');
          memoConfig.Lines.Add
            ('Signer.Options.Placement.ParentElement := ''wsse:Security'';');
          memoConfig.Lines.Add
            ('Signer.Options.Placement.Position := spFirstChild;');
          memoConfig.Lines.Add('Signer.Options.SignatureId := ''SIG-1'';');
        end;
      cPresetDocument:
        begin
          memoConfig.Lines.Add('// Whole document, enveloped signature');
          memoConfig.Lines.Add('Signer.HashAlgorithm := haSHA256;');
          memoConfig.Lines.Add('Signer.C14NMethod := cmExcC14N;');
          memoConfig.Lines.Add('with Signer.Options.References.Add do');
          memoConfig.Lines.Add('begin');
          memoConfig.Lines.Add('  URI := '''';          // whole document');
          memoConfig.Lines.Add('  ElementName := '''';  // no element lookup');
          memoConfig.Lines.Add('  Enveloped := True;');
          memoConfig.Lines.Add('  TransformC14N := True;');
          memoConfig.Lines.Add('end;');
          memoConfig.Lines.Add
            ('Signer.Options.KeyInfo.Items := [kiX509Certificate];');
          memoConfig.Lines.Add
            ('Signer.Options.Placement.ParentElement := ''''; // root');
          memoConfig.Lines.Add
            ('Signer.Options.Placement.Position := spLastChild;');
        end;
    else
      begin
        memoConfig.Lines.Add('// SAML 2.0 assertion');
        memoConfig.Lines.Add('Signer.HashAlgorithm := haSHA1;');
        memoConfig.Lines.Add('Signer.C14NMethod := cmExcC14N;');
        memoConfig.Lines.Add('with Signer.Options.References.Add do');
        memoConfig.Lines.Add('begin');
        memoConfig.Lines.Add('  ElementName := ''saml2:Assertion'';');
        memoConfig.Lines.Add('  IdAttribute := ''ID'';');
        memoConfig.Lines.Add('  Enveloped := True;');
        memoConfig.Lines.Add('  TransformC14N := True;');
        memoConfig.Lines.Add('  InclusiveNamespacesPrefixList := ''xs'';');
        memoConfig.Lines.Add('end;');
        memoConfig.Lines.Add
          ('Signer.Options.KeyInfo.Items := [kiX509Certificate];');
        memoConfig.Lines.Add
          ('Signer.Options.Placement.ParentElement := ''saml2:Assertion'';');
        memoConfig.Lines.Add
          ('Signer.Options.Placement.Position := spAfterElement;');
        memoConfig.Lines.Add
          ('Signer.Options.Placement.RelativeElement := ''saml2:Issuer'';');
        memoConfig.Lines.Add('Signer.Options.SignatureId := '''';');
        memoConfig.Lines.Add('Signer.Options.SignatureValueId := '''';');
      end;
    end;
  finally
    memoConfig.Lines.EndUpdate;
  end;
end;

procedure TFormMain.LoadPresetSample;
var
  vFileName: string;
begin
  case cboPreset.ItemIndex of
    cPresetSOAP:
      vFileName := FindDemoFile('sample_soap.xml');
    cPresetDocument:
      vFileName := FindDemoFile('sample_document.xml');
  else
    vFileName := FindDemoFile('sample_saml.xml');
  end;

  if not FileExists(vFileName) then
  begin
    memoData.Lines.Clear;
    Log('ERROR: sample file not found: ' + vFileName);
    Exit;
  end;

  memoData.Lines.LoadFromFile(vFileName);
  memoSignature.Lines.Clear;
  Log('Sample loaded: ' + ExtractFileName(vFileName));
end;

procedure TFormMain.cboPresetChange(Sender: TObject);
begin
  ShowPresetConfiguration;
  LoadPresetSample;
end;

procedure TFormMain.btnLoadSampleClick(Sender: TObject);
begin
  LoadPresetSample;
end;

procedure TFormMain.btnBrowseClick(Sender: TObject);
begin
  dlgOpen.FileName := edPFXFile.Text;
  if dlgOpen.Execute then
    edPFXFile.Text := dlgOpen.FileName;
end;

procedure TFormMain.btnSignClick(Sender: TObject);
var
  oSigner: TsgcXMLDSigSigner;
  oPFX: TsgcPFXKeyProvider;
  vKeyProvider: IsgcKeyProvider;
  vSignedXML: string;
begin
  oPFX := TsgcPFXKeyProvider.Create(nil);
  oSigner := TsgcXMLDSigSigner.Create(nil);
  try
    try
      // The key comes first: if the certificate is missing or unreadable the
      // demo stops right here and no signature is ever attempted.
      LoadKeyProvider(oPFX);
      Log('Certificate loaded: ' + oPFX.Certificate.Subject);

      if Trim(memoData.Lines.Text) = '' then
        raise Exception.Create('There is no XML to sign.');

      Log('Signing with preset: ' + cboPreset.Text);

      // Held in an explicit variable so the reference can be dropped BEFORE
      // the provider component is destroyed. TComponent interfaces are not
      // reference counted, so a temporary left alive past oPFX.Free would be
      // released against freed memory.
      vKeyProvider := oPFX as IsgcKeyProvider;
      oSigner.KeyProvider := vKeyProvider;
      ConfigureSigner(oSigner);

      vSignedXML := oSigner.SignXML(memoData.Lines.Text);
      memoSignature.Lines.Text := vSignedXML;

      Log('SUCCESS: plain XML-DSig signature created (' +
        IntToStr(Length(vSignedXML)) + ' chars)');
    except
      on E: Exception do
        Log('ERROR: ' + E.Message);
    end;
  finally
    oSigner.Free;
    vKeyProvider := nil;
    oPFX.Free;
  end;
end;

function TFormMain.StatusToStr(aStatus: TsgcVerificationStatus): string;
begin
  case aStatus of
    vsValid:
      Result := 'VALID';
    vsInvalid:
      Result := 'INVALID';
    vsIndeterminate:
      Result := 'INDETERMINATE';
    vsCertificateExpired:
      Result := 'CERTIFICATE EXPIRED';
    vsCertificateRevoked:
      Result := 'CERTIFICATE REVOKED';
    vsTimestampInvalid:
      Result := 'TIMESTAMP INVALID';
  else
    Result := 'UNKNOWN';
  end;
end;

procedure TFormMain.btnVerifyClick(Sender: TObject);
var
  oVerifier: TsgcSignatureVerifier;
  vStatus: TsgcVerificationStatus;
  i: Integer;
begin
  if Trim(memoSignature.Lines.Text) = '' then
  begin
    Log('ERROR: No signed XML to verify. Sign first.');
    Exit;
  end;

  Log('Verifying signed XML...');

  oVerifier := TsgcSignatureVerifier.Create(nil);
  try
    try
      // Chain and revocation checks are switched off so that a self-signed
      // certificate still verifies: this demo checks the XML-DSig math, not
      // the trust chain, and it holds no trust anchors of its own.
      oVerifier.CheckCertificateValidity := False;
      oVerifier.CheckCertificateRevocation := False;

      vStatus := oVerifier.Verify(memoSignature.Lines.Text);
      Log('Verification result: ' + StatusToStr(vStatus));
      for i := 0 to oVerifier.GetDetailCount - 1 do
        Log('  [' + StatusToStr(oVerifier.GetDetail(i).Status) + '] ' +
          oVerifier.GetDetail(i).Step + ': ' + oVerifier.GetDetail(i).Message);
    except
      on E: Exception do
        Log('ERROR: ' + E.Message);
    end;
  finally
    oVerifier.Free;
  end;
end;

procedure TFormMain.btnSaveClick(Sender: TObject);
begin
  if Trim(memoSignature.Lines.Text) = '' then
  begin
    Log('ERROR: No signed XML to save.');
    Exit;
  end;

  dlgSave.FileName := 'signed_xmldsig.xml';
  if dlgSave.Execute then
  begin
    SaveXMLToFile(dlgSave.FileName, memoSignature.Lines.Text);
    Log('Signed XML saved to: ' + dlgSave.FileName);
  end;
end;

end.
```

