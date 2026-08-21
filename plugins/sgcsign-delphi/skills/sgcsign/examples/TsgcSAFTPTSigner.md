# TsgcSAFTPTSigner - Example

Full source of `frmMain.pas` from the **SAFTPT** demo, which uses `TsgcSAFTPTSigner`.

API reference: [TsgcSAFTPTSigner](../reference/api/TsgcSAFTPTSigner.md)
Source demo: `SAFTPT` (file `frmMain.pas`)

```pascal
{ ***************************************************************************
  sgcSign component

  written by eSeGeCe
  copyright (c) 2026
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
  sgcSign_DocumentSigner, sgcSign_KeyProvider_WinCertStore,
  sgcSign_KeyProvider_PEM, sgcSign_KeyProvider_PFX,
  sgcSign_Verifier;

type
  TFormMain = class(TForm)
    memoXML: TMemo;
    memoResult: TMemo;
    memoLog: TMemo;
    btnSign: TButton;
    btnVerify: TButton;
    btnListCerts: TButton;
    edCertFilter: TEdit;
    lblCertFilter: TLabel;
    lblSourceXML: TLabel;
    lblSignedXML: TLabel;
    lblLog: TLabel;
    pnlTop: TPanel;
    pnlClient: TPanel;
    rgCertSource: TRadioGroup;
    lblCertFile: TLabel;
    edCertFile: TEdit;
    btnBrowseCert: TButton;
    lblKeyFile: TLabel;
    edKeyFile: TEdit;
    btnBrowseKey: TButton;
    lblKeyPassword: TLabel;
    edKeyPassword: TEdit;
    dlgOpen: TOpenDialog;
    gbInvoiceSignature: TGroupBox;
    lblInvoiceDate: TLabel;
    edInvoiceDate: TEdit;
    lblSystemEntryDate: TLabel;
    edSystemEntryDate: TEdit;
    lblInvoiceNo: TLabel;
    edInvoiceNo: TEdit;
    lblGrossTotal: TLabel;
    edGrossTotal: TEdit;
    lblPreviousHash: TLabel;
    edPreviousHash: TEdit;
    btnSignInvoice: TButton;
    memoSAFT: TMemo;
    procedure btnSignClick(Sender: TObject);
    procedure btnVerifyClick(Sender: TObject);
    procedure btnListCertsClick(Sender: TObject);
    procedure btnSignInvoiceClick(Sender: TObject);
    procedure FormCreate(Sender: TObject);
    procedure rgCertSourceClick(Sender: TObject);
    procedure btnBrowseCertClick(Sender: TObject);
    procedure btnBrowseKeyClick(Sender: TObject);
    procedure edCertFileChange(Sender: TObject);
  private
    procedure Log(const aMsg: string);
    function IsPFXExt(const aFileName: string): Boolean;
    procedure UpdateCertSourceUI;
    function CreateKeyProvider: TComponent;
  end;

var
  FormMain: TFormMain;

implementation

{$R *.dfm}

procedure TFormMain.FormCreate(Sender: TObject);
begin
  memoXML.Lines.Text := '<?xml version="1.0" encoding="UTF-8"?>' + sLineBreak +
    '<AuditFile xmlns="urn:OECD:StandardAuditFile-Tax:PT_1.04_01">' + sLineBreak
    + '  <Header>' + sLineBreak +
    '    <AuditFileVersion>1.04_01</AuditFileVersion>' + sLineBreak +
    '    <CompanyID>500123456</CompanyID>' + sLineBreak +
    '    <TaxRegistrationNumber>500123456</TaxRegistrationNumber>' + sLineBreak
    + '    <CompanyName>Empresa Demo Lda</CompanyName>' + sLineBreak +
    '    <FiscalYear>2026</FiscalYear>' + sLineBreak +
    '    <StartDate>2026-01-01</StartDate>' + sLineBreak +
    '    <EndDate>2026-12-31</EndDate>' + sLineBreak +
    '    <CurrencyCode>EUR</CurrencyCode>' + sLineBreak + '  </Header>' +
    sLineBreak + '  <SourceDocuments>' + sLineBreak + '    <SalesInvoices>' +
    sLineBreak + '      <NumberOfEntries>1</NumberOfEntries>' + sLineBreak +
    '      <TotalDebit>0.00</TotalDebit>' + sLineBreak +
    '      <TotalCredit>1230.00</TotalCredit>' + sLineBreak + '      <Invoice>'
    + sLineBreak + '        <InvoiceNo>FT 2026/1</InvoiceNo>' + sLineBreak +
    '        <InvoiceDate>2026-03-08</InvoiceDate>' + sLineBreak +
    '        <InvoiceType>FT</InvoiceType>' + sLineBreak + '        <Line>' +
    sLineBreak + '          <LineNumber>1</LineNumber>' + sLineBreak +
    '          <Description>Servicos de consultoria</Description>' + sLineBreak
    + '          <Quantity>10</Quantity>' + sLineBreak +
    '          <UnitPrice>100.00</UnitPrice>' + sLineBreak +
    '          <CreditAmount>1000.00</CreditAmount>' + sLineBreak +
    '          <Tax><TaxType>IVA</TaxType><TaxPercentage>23</TaxPercentage></Tax>'
    + sLineBreak + '        </Line>' + sLineBreak + '        <DocumentTotals>' +
    sLineBreak + '          <TaxPayable>230.00</TaxPayable>' + sLineBreak +
    '          <NetTotal>1000.00</NetTotal>' + sLineBreak +
    '          <GrossTotal>1230.00</GrossTotal>' + sLineBreak +
    '        </DocumentTotals>' + sLineBreak + '      </Invoice>' + sLineBreak +
    '    </SalesInvoices>' + sLineBreak + '  </SourceDocuments>' + sLineBreak +
    '</AuditFile>';
  UpdateCertSourceUI;
  Log('SAF-T PT demo ready. Choose certificate source and click Sign.');
end;

function TFormMain.IsPFXExt(const aFileName: string): Boolean;
var
  vExt: string;
begin
  vExt := LowerCase(ExtractFileExt(aFileName));
  Result := (vExt = '.pfx') or (vExt = '.p12');
end;

procedure TFormMain.UpdateCertSourceUI;
var
  vStore: Boolean;
  vKeyEnabled: Boolean;
begin
  vStore := rgCertSource.ItemIndex = 0;

  lblCertFilter.Visible := vStore;
  edCertFilter.Visible := vStore;
  btnListCerts.Visible := vStore;

  lblCertFile.Visible := not vStore;
  edCertFile.Visible := not vStore;
  btnBrowseCert.Visible := not vStore;
  lblKeyFile.Visible := not vStore;
  edKeyFile.Visible := not vStore;
  btnBrowseKey.Visible := not vStore;
  lblKeyPassword.Visible := not vStore;
  edKeyPassword.Visible := not vStore;

  if not vStore then
  begin
    vKeyEnabled := not IsPFXExt(edCertFile.Text);
    lblKeyFile.Enabled := vKeyEnabled;
    edKeyFile.Enabled := vKeyEnabled;
    btnBrowseKey.Enabled := vKeyEnabled;
  end;
end;

procedure TFormMain.rgCertSourceClick(Sender: TObject);
begin
  UpdateCertSourceUI;
end;

procedure TFormMain.edCertFileChange(Sender: TObject);
begin
  UpdateCertSourceUI;
end;

procedure TFormMain.btnBrowseCertClick(Sender: TObject);
begin
  dlgOpen.Filter := 'Certificate / Bundle (*.pem;*.crt;*.cer;*.pfx;*.p12)|' +
    '*.pem;*.crt;*.cer;*.pfx;*.p12|All files (*.*)|*.*';
  dlgOpen.FileName := edCertFile.Text;
  if dlgOpen.Execute then
    edCertFile.Text := dlgOpen.FileName;
end;

procedure TFormMain.btnBrowseKeyClick(Sender: TObject);
begin
  dlgOpen.Filter := 'PEM key (*.pem;*.key)|*.pem;*.key|All files (*.*)|*.*';
  dlgOpen.FileName := edKeyFile.Text;
  if dlgOpen.Execute then
    edKeyFile.Text := dlgOpen.FileName;
end;

function TFormMain.CreateKeyProvider: TComponent;
var
  vCertFile: string;
  vKeyFile: string;
  vUsePFX: Boolean;
  oWin: TsgcWindowsCertStoreProvider;
  oPFX: TsgcPFXKeyProvider;
  oPEM: TsgcPEMKeyProvider;
begin
  Result := nil;
  if rgCertSource.ItemIndex = 0 then
  begin
    if Trim(edCertFilter.Text) = '' then
    begin
      Log('ERROR: Please enter a certificate filter');
      Exit;
    end;
    oWin := TsgcWindowsCertStoreProvider.Create(nil);
    oWin.SelectCertificateBySubject(edCertFilter.Text);
    Result := oWin;
  end
  else
  begin
    vCertFile := Trim(edCertFile.Text);
    if vCertFile = '' then
    begin
      Log('ERROR: Please select a certificate file');
      Exit;
    end;
    if not FileExists(vCertFile) then
    begin
      Log('ERROR: Certificate file not found: ' + vCertFile);
      Exit;
    end;
    vUsePFX := IsPFXExt(vCertFile);
    if vUsePFX then
    begin
      oPFX := TsgcPFXKeyProvider.Create(nil);
      oPFX.FileName := vCertFile;
      oPFX.Password := edKeyPassword.Text;
      Result := oPFX;
    end
    else
    begin
      vKeyFile := Trim(edKeyFile.Text);
      if vKeyFile = '' then
      begin
        Log('ERROR: Please select a private key file');
        Exit;
      end;
      if not FileExists(vKeyFile) then
      begin
        Log('ERROR: Private key file not found: ' + vKeyFile);
        Exit;
      end;
      oPEM := TsgcPEMKeyProvider.Create(nil);
      oPEM.CertificateFile := vCertFile;
      oPEM.PrivateKeyFile := vKeyFile;
      oPEM.PrivateKeyPassword := edKeyPassword.Text;
      Result := oPEM;
    end;
  end;
end;

procedure TFormMain.btnSignClick(Sender: TObject);
var
  vSigner: TsgcDocumentSigner;
  vKeyProvider: TComponent;
  vProviderIntf: IsgcKeyProvider;
  vSignedXML: string;
begin
  vKeyProvider := CreateKeyProvider;
  if vKeyProvider = nil then
    Exit;

  Log('Signing XML with SAF-T PT profile...');

  vSigner := TsgcDocumentSigner.Create(nil);
  try
    try
      if vKeyProvider is TsgcPFXKeyProvider then
      begin
        TsgcPFXKeyProvider(vKeyProvider).LoadFromFile;
        Log('Certificate loaded (PFX): ' + TsgcPFXKeyProvider(vKeyProvider)
          .Certificate.Subject);
      end
      else if vKeyProvider is TsgcPEMKeyProvider then
      begin
        TsgcPEMKeyProvider(vKeyProvider).LoadFromFile;
        Log('Certificate loaded (PEM): ' + TsgcPEMKeyProvider(vKeyProvider)
          .Certificate.Subject);
      end
      else if vKeyProvider is TsgcWindowsCertStoreProvider then
        Log('Certificate found: ' + TsgcWindowsCertStoreProvider(vKeyProvider)
          .Certificate.Subject);

      // Hold the interface in an explicit local: an inline "as" cast
      // would leave a compiler-generated interface temporary alive in
      // this stack frame until the routine returns, i.e. past
      // vKeyProvider.Free, and releasing it would touch freed memory.
      vProviderIntf := vKeyProvider as IsgcKeyProvider;
      vSigner.KeyProvider := vProviderIntf;
      vSigner.Profile := spSAFTPT;
      vSignedXML := vSigner.SignXML(memoXML.Lines.Text);

      memoResult.Lines.Text := vSignedXML;
      Log('SUCCESS: XML signed with SAF-T PT profile');
      Log('Signed XML length: ' + IntToStr(Length(vSignedXML)) + ' bytes');
    except
      on E: Exception do
        Log('ERROR: ' + E.Message);
    end;
  finally
    vSigner.Free;
    vProviderIntf := nil;
    vKeyProvider.Free;
  end;
end;

procedure TFormMain.btnSignInvoiceClick(Sender: TObject);
var
  vKeyProvider: TComponent;
  vProviderIntf: IsgcKeyProvider;
  vText: string;
  vSignature: string;
  oSigner: TsgcSAFTPTSigner;
begin
  vKeyProvider := CreateKeyProvider;
  if vKeyProvider = nil then
    Exit;

  oSigner := TsgcSAFTPTSigner.Create(nil);
  try
    try
      if vKeyProvider is TsgcPFXKeyProvider then
        TsgcPFXKeyProvider(vKeyProvider).LoadFromFile
      else if vKeyProvider is TsgcPEMKeyProvider then
        TsgcPEMKeyProvider(vKeyProvider).LoadFromFile;

      // Hold the interface in an explicit local: an inline "as" cast
      // would leave a compiler-generated interface temporary alive in
      // this stack frame until the routine returns, i.e. past
      // vKeyProvider.Free, and releasing it would touch freed memory.
      vProviderIntf := vKeyProvider as IsgcKeyProvider;
      oSigner.KeyProvider := vProviderIntf;

      vText := TsgcSAFTPTSigner.BuildStringToSign(edInvoiceDate.Text,
        edSystemEntryDate.Text, edInvoiceNo.Text, edGrossTotal.Text,
        edPreviousHash.Text);
      memoSAFT.Lines.Add('String to sign: ' + vText);

      vSignature := oSigner.SignInvoice(edInvoiceDate.Text,
        edSystemEntryDate.Text, edInvoiceNo.Text, edGrossTotal.Text,
        edPreviousHash.Text);
      memoSAFT.Lines.Add('Signature (Base64): ' + vSignature);
      memoSAFT.Lines.Add('Printable characters (1,11,21,31): ' +
        TsgcSAFTPTSigner.GetPrintableCharacters(vSignature));

      Log('SUCCESS: Invoice signed per Portaria 363/2010');
    except
      on E: Exception do
        memoSAFT.Lines.Add('ERROR: ' + E.Message);
    end;
  finally
    oSigner.Free;
    vProviderIntf := nil;
    vKeyProvider.Free;
  end;
end;

procedure TFormMain.btnVerifyClick(Sender: TObject);
var
  vVerifier: TsgcSignatureVerifier;
  vStatus: TsgcVerificationStatus;
begin
  if Trim(memoResult.Lines.Text) = '' then
  begin
    Log('ERROR: No signed XML to verify. Sign first.');
    Exit;
  end;

  Log('Verifying signature...');

  vVerifier := TsgcSignatureVerifier.Create(nil);
  try
    vStatus := vVerifier.Verify(memoResult.Lines.Text);
    case vStatus of
      vsValid:
        Log('VERIFICATION: VALID - Signature is correct');
      vsInvalid:
        Log('VERIFICATION: INVALID - Signature verification failed');
      vsIndeterminate:
        Log('VERIFICATION: INDETERMINATE');
      vsCertificateExpired:
        Log('VERIFICATION: Certificate has expired');
      vsCertificateRevoked:
        Log('VERIFICATION: Certificate has been revoked');
      vsTimestampInvalid:
        Log('VERIFICATION: Timestamp is invalid');
    end;
    Log(vVerifier.GetVerificationDetails);
  except
    on E: Exception do
      Log('VERIFY ERROR: ' + E.Message);
  end;
  vVerifier.Free;
end;

procedure TFormMain.btnListCertsClick(Sender: TObject);
var
  vProvider: TsgcWindowsCertStoreProvider;
  vCerts: TStringList;
  I: Integer;
begin
  Log('Listing certificates from Windows Certificate Store (MY)...');

  vProvider := TsgcWindowsCertStoreProvider.Create(nil);
  try
    vCerts := vProvider.EnumerateCertificates;
    try
      if vCerts.Count = 0 then
        Log('No certificates found in store.')
      else
      begin
        Log('Found ' + IntToStr(vCerts.Count) + ' certificates:');
        for I := 0 to vCerts.Count - 1 do
          Log('  [' + IntToStr(I + 1) + '] ' + vCerts[I]);
      end;
    finally
      vCerts.Free;
    end;
  except
    on E: Exception do
      Log('ERROR: ' + E.Message);
  end;
  vProvider.Free;
end;

procedure TFormMain.Log(const aMsg: string);
begin
  memoLog.Lines.Add(FormatDateTime('hh:nn:ss', Now) + ' ' + aMsg);
end;

end.
```

