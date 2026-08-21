# TsgcOCSPClient - Example

Full source of `frmMain.pas` from the **CertificateInfo** demo, which uses `TsgcOCSPClient`.

API reference: [TsgcOCSPClient](../reference/api/TsgcOCSPClient.md)
Source demo: `CertificateInfo` (file `frmMain.pas`)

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
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, WinInet,
  // sgcSign
  sgcSign_Types, sgcSign_X509, sgcSign_OCSP;

type
  TFormMain = class(TForm)
    pnlTop: TPanel;
    pnlIssuer: TPanel;
    pnlOutput: TPanel;
    grpCert: TGroupBox;
    grpIssuer: TGroupBox;
    grpOutput: TGroupBox;
    memoCert: TMemo;
    memoIssuer: TMemo;
    memoOutput: TMemo;
    pnlCertButtons: TPanel;
    pnlIssuerButtons: TPanel;
    btnLoadCert: TButton;
    btnDecode: TButton;
    btnLoadIssuer: TButton;
    btnOCSP: TButton;
    btnVerifyIssuer: TButton;
    lblOCSPResult: TLabel;
    dlgOpen: TOpenDialog;
    procedure FormCreate(Sender: TObject);
    procedure btnLoadCertClick(Sender: TObject);
    procedure btnDecodeClick(Sender: TObject);
    procedure btnLoadIssuerClick(Sender: TObject);
    procedure btnOCSPClick(Sender: TObject);
    procedure btnVerifyIssuerClick(Sender: TObject);
  private
    procedure LoadFileIntoMemo(aMemo: TMemo);
    function DownloadBytes(const aURL: string; out aData: TBytes): Boolean;
  public
    function LoadCert(const aText: string): TsgcX509Certificate;
  end;

var
  FormMain: TFormMain;

implementation

{$R *.dfm}

const
  CRLF = sLineBreak;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  memoOutput.Clear;
  lblOCSPResult.Caption := '';
end;

function TFormMain.LoadCert(const aText: string): TsgcX509Certificate;
var
  vText: string;
begin
  vText := Trim(aText);
  if vText = '' then
    raise Exception.Create('No certificate data. Paste or load a certificate.');

  Result := TsgcX509Certificate.Create;
  try
    if Pos('-----BEGIN', vText) > 0 then
      Result.LoadFromPEM(vText)
    else
      // raw base64 with no headers: wrap it as PEM
      Result.LoadFromPEM('-----BEGIN CERTIFICATE-----' + CRLF + vText + CRLF +
        '-----END CERTIFICATE-----');
  except
    Result.Free;
    raise;
  end;
end;

procedure TFormMain.LoadFileIntoMemo(aMemo: TMemo);
var
  vBytes: TBytes;
  oStream: TFileStream;
  oCert: TsgcX509Certificate;
begin
  if not dlgOpen.Execute then
    Exit;

  // read the raw file bytes
  oStream := TFileStream.Create(dlgOpen.FileName, fmOpenRead or
    fmShareDenyWrite);
  try
    SetLength(vBytes, oStream.Size);
    if Length(vBytes) > 0 then
      oStream.ReadBuffer(vBytes[0], Length(vBytes));
  finally
    oStream.Free;
  end;

  // PEM / text file -> drop the text straight into the memo
  if (Length(vBytes) >= 5) and (vBytes[0] = Ord('-')) and (vBytes[1] = Ord('-'))
  then
  begin
    aMemo.Lines.LoadFromFile(dlgOpen.FileName);
    Exit;
  end;

  // binary DER -> convert to PEM via the certificate so the memo stays usable
  oCert := TsgcX509Certificate.Create;
  try
    oCert.LoadFromFile(dlgOpen.FileName);
    aMemo.Lines.Text := oCert.ToPEM;
  finally
    oCert.Free;
  end;
end;

procedure TFormMain.btnLoadCertClick(Sender: TObject);
begin
  LoadFileIntoMemo(memoCert);
end;

procedure TFormMain.btnLoadIssuerClick(Sender: TObject);
begin
  LoadFileIntoMemo(memoIssuer);
end;

procedure TFormMain.btnDecodeClick(Sender: TObject);
var
  oCert: TsgcX509Certificate;
  vKeyUsageNames: array [0 .. 8] of string;
  i: Integer;
  vOID, vCPS, vNotice: string;
  vAny: Boolean;

  procedure AddLine(const aText: string);
  begin
    memoOutput.Lines.Add(aText);
  end;

begin
  memoOutput.Lines.BeginUpdate;
  try
    memoOutput.Clear;
    try
      oCert := LoadCert(memoCert.Lines.Text);
      try
        vKeyUsageNames[0] := 'digitalSignature';
        vKeyUsageNames[1] := 'nonRepudiation';
        vKeyUsageNames[2] := 'keyEncipherment';
        vKeyUsageNames[3] := 'dataEncipherment';
        vKeyUsageNames[4] := 'keyAgreement';
        vKeyUsageNames[5] := 'keyCertSign';
        vKeyUsageNames[6] := 'cRLSign';
        vKeyUsageNames[7] := 'encipherOnly';
        vKeyUsageNames[8] := 'decipherOnly';

        AddLine('[Subject]');
        AddLine('  Subject       : ' + oCert.Subject);
        AddLine('  Common Name   : ' + oCert.SubjectCN);
        AddLine('  Organization  : ' + oCert.SubjectO);
        AddLine('  Org. Unit     : ' + oCert.SubjectOU);
        AddLine('  Country       : ' + oCert.SubjectC);
        AddLine('  serialNumber  : ' + oCert.SubjectSerialNumber);
        AddLine('');

        AddLine('[Issuer]');
        AddLine('  Issuer        : ' + oCert.Issuer);
        AddLine('  Common Name   : ' + oCert.IssuerCN);
        AddLine('  Organization  : ' + oCert.IssuerO);
        AddLine('  Org. Unit     : ' + oCert.IssuerOU);
        AddLine('  Country       : ' + oCert.IssuerC);
        AddLine('  serialNumber  : ' + oCert.IssuerSerialNumber);
        AddLine('');

        AddLine('[Validity]');
        AddLine('  Valid From    : ' + FormatDateTime('yyyy-mm-dd hh:nn:ss',
          oCert.NotBeforeLocal) + ' (local)');
        AddLine('  Valid To      : ' + FormatDateTime('yyyy-mm-dd hh:nn:ss',
          oCert.NotAfterLocal) + ' (local)');
        if oCert.IsExpired then
          AddLine('  Expired       : Yes')
        else
          AddLine('  Expired       : No');
        if oCert.IsSelfSigned then
          AddLine('  Self-signed   : Yes')
        else
          AddLine('  Self-signed   : No');
        AddLine('');

        AddLine('[Key]');
        AddLine('  Key Size      : ' + IntToStr(oCert.KeySize) + ' bits');
        AddLine('  Key Algorithm : ' + oCert.PublicKeyAlgorithmName + ' [' +
          oCert.PublicKeyAlgorithm + ']');
        AddLine('');

        AddLine('[Signature]');
        AddLine('  Sig. Algorithm: ' + oCert.SignatureAlgorithmName + ' [' +
          oCert.SignatureAlgorithm + ']');
        AddLine('');

        AddLine('[Serial]');
        AddLine('  Serial Number : ' + oCert.SerialNumberColon + ' (' +
          oCert.SerialNumberDecimal + ')');
        AddLine('');

        AddLine('[Version]');
        AddLine('  Version       : v' + IntToStr(oCert.Version));
        AddLine('');

        AddLine('[Extensions]');

        if oCert.IsCA then
          AddLine('  Basic Constraints: CA:TRUE (CA Certificate)')
        else
          AddLine('  Basic Constraints: CA:FALSE (End-entity)');

        AddLine('  Key Usage:');
        vAny := False;
        for i := 0 to 8 do
          if (oCert.KeyUsage and (1 shl i)) <> 0 then
          begin
            AddLine('     - ' + vKeyUsageNames[i]);
            vAny := True;
          end;
        if not vAny then
          AddLine('     (none)');

        AddLine('  Extended Key Usage:');
        if oCert.GetExtKeyUsageCount = 0 then
          AddLine('     (none)');
        for i := 0 to oCert.GetExtKeyUsageCount - 1 do
        begin
          vOID := oCert.GetExtKeyUsageOID(i);
          AddLine('     - ' + vOID + ' (' + sgcX509OIDName(vOID) + ')');
        end;

        AddLine('  Subject Alternative Name:');
        if oCert.GetSubjectAltNameCount = 0 then
          AddLine('     (none)');
        for i := 0 to oCert.GetSubjectAltNameCount - 1 do
          AddLine('     - ' + oCert.GetSubjectAltName(i));

        AddLine('  Certificate Policies:');
        if oCert.GetCertificatePolicyCount = 0 then
          AddLine('     (none)');
        for i := 0 to oCert.GetCertificatePolicyCount - 1 do
        begin
          vOID := oCert.GetCertificatePolicyOID(i);
          AddLine('     - ' + vOID + ' (' + sgcX509OIDName(vOID) + ')');
          vCPS := oCert.GetCertificatePolicyCPS(i);
          if vCPS <> '' then
            AddLine('       CPS: ' + vCPS);
          vNotice := oCert.GetCertificatePolicyUserNotice(i);
          if vNotice <> '' then
            AddLine('       User Notice: ' + vNotice);
        end;

        AddLine('  CRL Distribution Points:');
        if oCert.GetCDPURLCount = 0 then
          AddLine('     (none)');
        for i := 0 to oCert.GetCDPURLCount - 1 do
          AddLine('     - ' + oCert.GetCDPURL(i));

        AddLine('  Authority Information Access:');
        if oCert.GetAIAURLCount = 0 then
          AddLine('     (none)');
        for i := 0 to oCert.GetAIAURLCount - 1 do
          AddLine('     - ' + oCert.GetAIAURL(i));
        if oCert.OCSPURL <> '' then
          AddLine('  OCSP URL      : ' + oCert.OCSPURL)
        else
          AddLine('  OCSP URL      : (none)');
        if oCert.CAIssuersURL <> '' then
          AddLine('  CA Issuers URL: ' + oCert.CAIssuersURL)
        else
          AddLine('  CA Issuers URL: (none)');

        if oCert.SubjectKeyIdentifier <> '' then
          AddLine('  Subject Key Identifier  : ' + oCert.SubjectKeyIdentifier);
        if oCert.AuthorityKeyIdentifier <> '' then
          AddLine('  Authority Key Identifier: ' +
            oCert.AuthorityKeyIdentifier);
        AddLine('');

        AddLine('[Fingerprints]');
        AddLine('  SHA256: ' + oCert.ThumbprintSHA256Colon);
        AddLine('  SHA1  : ' + oCert.ThumbprintSHA1Colon);
        AddLine('  MD5   : ' + oCert.ThumbprintMD5Colon);
        AddLine('  SPKI SHA256 (hex)   : ' + oCert.SPKISHA256HexColon);
        AddLine('  SPKI SHA256 (base64): ' + oCert.SPKISHA256Base64);
      finally
        oCert.Free;
      end;
    except
      on E: Exception do
        memoOutput.Lines.Add('ERROR: ' + E.Message);
    end;
  finally
    memoOutput.Lines.EndUpdate;
  end;
end;

function TFormMain.DownloadBytes(const aURL: string; out aData: TBytes)
  : Boolean;
var
  hNet, hURL: HINTERNET;
  vBuf: array [0 .. 8191] of Byte;
  vRead: Cardinal;
  oStream: TMemoryStream;
begin
  Result := False;
  SetLength(aData, 0);
  if Trim(aURL) = '' then
    Exit;

  hNet := InternetOpen('sgcSign CertificateInfo', INTERNET_OPEN_TYPE_PRECONFIG,
    nil, nil, 0);
  if hNet = nil then
    Exit;
  try
    hURL := InternetOpenUrl(hNet, PChar(aURL), nil, 0, INTERNET_FLAG_RELOAD or
      INTERNET_FLAG_NO_CACHE_WRITE, 0);
    if hURL = nil then
      Exit;
    try
      oStream := TMemoryStream.Create;
      try
        repeat
          vRead := 0;
          if not InternetReadFile(hURL, @vBuf[0], Length(vBuf), vRead) then
            Exit;
          if vRead > 0 then
            oStream.WriteBuffer(vBuf[0], vRead);
        until vRead = 0;

        SetLength(aData, oStream.Size);
        if oStream.Size > 0 then
        begin
          oStream.Position := 0;
          oStream.ReadBuffer(aData[0], oStream.Size);
          Result := True;
        end;
      finally
        oStream.Free;
      end;
    finally
      InternetCloseHandle(hURL);
    end;
  finally
    InternetCloseHandle(hNet);
  end;
end;

procedure TFormMain.btnVerifyIssuerClick(Sender: TObject);
var
  oCert, oIssuer: TsgcX509Certificate;
  vNameMatch, vKeyMatch, vSigValid, vMatches: Boolean;
  vAKI, vSKI: string;

  procedure AddLine(const aText: string);
  begin
    memoOutput.Lines.Add(aText);
  end;

begin
  if Trim(memoCert.Lines.Text) = '' then
  begin
    lblOCSPResult.Caption := 'Paste/load a certificate in the Certificate box.';
    Exit;
  end;
  if Trim(memoIssuer.Lines.Text) = '' then
  begin
    lblOCSPResult.Caption :=
      'Verify Issuer needs the issuing CA certificate in the Issuer box.';
    Exit;
  end;

  oCert := nil;
  oIssuer := nil;
  try
    try
      oCert := LoadCert(memoCert.Lines.Text);
      oIssuer := LoadCert(memoIssuer.Lines.Text);

      vNameMatch := SameText(oIssuer.Subject, oCert.Issuer);

      vAKI := oCert.AuthorityKeyIdentifier;
      vSKI := oIssuer.SubjectKeyIdentifier;
      if (vAKI = '') or (vSKI = '') then
        vKeyMatch := False
      else
        vKeyMatch := SameText(vAKI, vSKI);

      vSigValid := oCert.VerifySignatureBy(oIssuer);
      vMatches := oCert.MatchesIssuer(oIssuer, True);

      AddLine('');
      AddLine('[Verify Issuer]');
      AddLine('  Cert Issuer DN  : ' + oCert.Issuer);
      AddLine('  CA Subject DN   : ' + oIssuer.Subject);
      if vNameMatch then
        AddLine('  Name match      : YES')
      else
        AddLine('  Name match      : NO');

      if vAKI = '' then
        AddLine('  Cert AKI        : (n/a)')
      else
        AddLine('  Cert AKI        : ' + vAKI);
      if vSKI = '' then
        AddLine('  CA SKI          : (n/a)')
      else
        AddLine('  CA SKI          : ' + vSKI);
      if (vAKI = '') or (vSKI = '') then
        AddLine('  Key match       : n/a')
      else if vKeyMatch then
        AddLine('  Key match       : YES')
      else
        AddLine('  Key match       : NO');

      if vSigValid then
        AddLine('  Signature valid : YES')
      else
        AddLine('  Signature valid : NO');

      if vMatches then
        AddLine('  MatchesIssuer   : YES (issuer verified)')
      else
        AddLine('  MatchesIssuer   : NO');

      if vMatches then
        lblOCSPResult.Caption := 'Issuer VERIFIED (signature valid)'
      else if vNameMatch and vKeyMatch then
        lblOCSPResult.Caption := 'Name/Key match but SIGNATURE INVALID'
      else
        lblOCSPResult.Caption := 'NOT the issuer of this certificate';

      AddLine('  Result          : ' + lblOCSPResult.Caption);
    except
      on E: Exception do
      begin
        lblOCSPResult.Caption := 'Verify Issuer error: ' + E.Message;
        memoOutput.Lines.Add('[Verify Issuer] ERROR: ' + E.Message);
      end;
    end;
  finally
    oCert.Free;
    oIssuer.Free;
  end;
end;

procedure TFormMain.btnOCSPClick(Sender: TObject);
var
  oCert, oIssuer: TsgcX509Certificate;
  oOCSP: TsgcOCSPClient;
  vStatus: TsgcVerificationStatus;
  vResult: string;
  i: Integer;
  vURL: string;
  vData: TBytes;
begin
  oCert := nil;
  oIssuer := nil;
  oOCSP := nil;
  try
    try
      oCert := LoadCert(memoCert.Lines.Text);

      // No issuer pasted: try to auto-load it from the AIA caIssuers URL.
      if Trim(memoIssuer.Lines.Text) = '' then
      begin
        if oCert.CAIssuersURL = '' then
        begin
          lblOCSPResult.Caption :=
            'No CA Issuers URL in AIA - paste the issuing CA certificate ' +
            'in the Issuer box';
          memoOutput.Lines.Add('');
          memoOutput.Lines.Add('[OCSP] ' + lblOCSPResult.Caption);
          Exit;
        end;

        memoOutput.Lines.Add('');
        memoOutput.Lines.Add('[OCSP] Downloading issuer from CA Issuers URL: ' +
          oCert.CAIssuersURL);
        if not DownloadBytes(oCert.CAIssuersURL, vData) or (Length(vData) = 0)
        then
        begin
          lblOCSPResult.Caption :=
            'Failed to download issuer - paste the issuing CA certificate ' +
            'in the Issuer box';
          memoOutput.Lines.Add('[OCSP] ' + lblOCSPResult.Caption);
          Exit;
        end;

        oIssuer := TsgcX509Certificate.Create;
        try
          oIssuer.LoadFromDER(vData);
        except
          on E: Exception do
          begin
            FreeAndNil(oIssuer);
            lblOCSPResult.Caption :=
              'Downloaded issuer is not a raw DER certificate (maybe PKCS#7) ' +
              '- paste the issuing CA certificate in the Issuer box';
            memoOutput.Lines.Add('[OCSP] ' + lblOCSPResult.Caption);
            Exit;
          end;
        end;
        memoIssuer.Lines.Text := oIssuer.ToPEM;
        memoOutput.Lines.Add('[OCSP] Issuer downloaded and loaded.');
      end
      else
        oIssuer := LoadCert(memoIssuer.Lines.Text);

      // verify the issuer relationship before querying OCSP
      if oCert.MatchesIssuer(oIssuer, True) then
        memoOutput.Lines.Add('[OCSP] Issuer verified (MatchesIssuer = True).')
      else
        memoOutput.Lines.Add('[OCSP] WARNING: issuer does NOT match this ' +
          'certificate (MatchesIssuer = False).');

      memoOutput.Lines.Add('[OCSP] Responder URLs from AIA:');
      for i := 0 to oCert.GetAIAURLCount - 1 do
      begin
        vURL := oCert.GetAIAURL(i);
        if Pos('ocsp', LowerCase(vURL)) > 0 then
          memoOutput.Lines.Add('     - ' + vURL);
      end;

      oOCSP := TsgcOCSPClient.Create(nil);
      vStatus := oOCSP.CheckCertificateAuto(oCert.RawData, oIssuer.RawData);

      case vStatus of
        vsValid:
          vResult := 'GOOD - certificate is NOT revoked';
        vsCertificateRevoked:
          vResult := 'REVOKED';
        vsCertificateExpired:
          vResult := 'EXPIRED';
        vsIndeterminate:
          vResult := 'UNKNOWN (responder could not determine status)';
      else
        vResult := 'INDETERMINATE / error';
      end;

      lblOCSPResult.Caption := 'OCSP: ' + vResult;
      memoOutput.Lines.Add('[OCSP] Result: ' + vResult);
    except
      on E: Exception do
      begin
        lblOCSPResult.Caption := 'OCSP error: ' + E.Message;
        memoOutput.Lines.Add('[OCSP] ERROR: ' + E.Message);
      end;
    end;
  finally
    oCert.Free;
    oIssuer.Free;
    oOCSP.Free;
  end;
end;

end.
```

