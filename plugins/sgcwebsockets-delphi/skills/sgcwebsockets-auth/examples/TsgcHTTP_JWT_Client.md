# TsgcHTTP_JWT_Client - Example

Extracted from `FJWT_Client.pas` in the **20.HTTP_Protocol/05.JWT** demo: the interface `uses` clause, the `TsgcHTTP_JWT_Client` instance declarations and the routines that use them.

API reference: [TsgcHTTP_JWT_Client](../reference/api/TsgcHTTP_JWT_Client.md)
Source demo: `20.HTTP_Protocol/05.JWT` (file `FJWT_Client.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ComCtrls, StdCtrls, ExtCtrls, DateUtils, sgcHTTP_Classes,
  sgcHTTP_JWT_Client, sgcHTTP, sgcBase_Classes, sgcSocket_Classes,
  sgcTCP_Classes, sgcWebSocket_Classes, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Client, sgcWebSocket, sgcHTTP_JWT_Types
{$IFDEF SGC_CRYPTO}, sgcCrypto_MLDSA, sgcHTTP_JWT_MLDSA{$ENDIF};

    JWTClient: TsgcHTTP_JWT_Client;

procedure TFRMJWT_Client.SetJWTOptions;
begin
  JWTClient.JWTOptions.Header.alg := TsgcHTTP_JWT_Algorithm(cboAlgorithm.ItemIndex + 1);
  JWTClient.JWTOptions.Payload.iss := txtIssuer.Text;
  JWTClient.JWTOptions.Payload.iat := StrToInt(GetDateTimeUnix(Now, False));
  JWTClient.JWTOptions.Payload.nbf := StrToInt(GetDateTimeUnix(dateValidFrom.Date + timeValidFrom.Time, False));
  JWTClient.JWTOptions.Payload.exp := StrToInt(GetDateTimeUnix(dateExpiration.Date + timeExpiration.Time, False));
end;

procedure TFRMJWT_Client.btnOpenWebSocketClick(Sender: TObject);
begin
  WSClient.Host := '127.0.0.1';
  WSClient.Port := 5430;

  SetJWTOptions;

  WSClient.Authentication.Enabled := True;
  WSClient.Authentication.URL.Enabled := False;
  WSClient.Authentication.Token.Enabled := True;
  WSClient.Authentication.Token.JWT := JWTClient;

  WSClient.Active := True;
end;

procedure TFRMJWT_Client.btnNewMLDSAKeyClick(Sender: TObject);
var
  oSeed, oPub, oPriv: TBytes;
  vParams: TsgcMLDSAParams;
begin
  if cboAlgorithm.ItemIndex < 9 then
  begin
    DoLog('#pick ML-DSA-44, ML-DSA-65 or ML-DSA-87 first');
    Exit;
  end;
  vParams := SelectedMLDSA;
  Screen.Cursor := crHourGlass;
  try
    sgcMLDSA_GenerateKeyPairAndSeed(vParams, oSeed, oPub, oPriv);
    JWTClient.JWTOptions.Algorithms.MLDSA.PrivateKey.Text :=
      sgcMLDSA_ExportPrivateKeyPEM(vParams, oSeed, oPriv);
    FJWK := sgcMLDSA_ExportPrivateJWK(vParams, oSeed);
  finally
    Screen.Cursor := crDefault;
  end;
  DoLog('#a new ' + sgcMLDSA_ParamsName(vParams) + ' key, PKCS#8 PEM:');
  DoLog(JWTClient.JWTOptions.Algorithms.MLDSA.PrivateKey.Text);
  { The server only ever sees the public half. Without it there it will
    reject every token this client signs, which is the point. }
  DoLog('#paste this into the server, Algorithms.MLDSA.PublicKey:');
  DoLog(sgcMLDSA_ExportPublicKeyPEM(vParams, oPub));
end;

procedure TFRMJWT_Client.btnMLDSAFromJWKClick(Sender: TObject);
var
  vPublicPEM, vPrivatePEM: string;
begin
  if FJWK = '' then
  begin
    DoLog('#generate a key first, the JWK is written from it');
    Exit;
  end;
  if not sgcMLDSA_ImportJWKAsPEM(FJWK, vPublicPEM, vPrivatePEM) then
  begin
    DoLog('#the JWK did not import');
    Exit;
  end;
  DoLog('#the AKP JWK, ' + IntToStr(Length(FJWK)) + ' characters:');
  DoLog(Copy(FJWK, 1, 96) + ' ... ' + Copy(FJWK, Length(FJWK) - 60, 61));
  { Both routes must land on the same private key, otherwise one of them is
    reading the key wrongly and only a signature check would ever notice. }
  DoLog('#the PEM it gives matches the one already loaded: ' +
    BoolToStr(vPrivatePEM = JWTClient.JWTOptions.Algorithms.MLDSA.PrivateKey.Text,
    True));
  JWTClient.JWTOptions.Algorithms.MLDSA.PrivateKey.Text := vPrivatePEM;
  DoLog('#key loaded from the JWK');
end;

procedure TFRMJWT_Client.btnSignTokenClick(Sender: TObject);
var
  vToken: string;
  vDot1, vDot2: Integer;
begin
  SetJWTOptions;
  Screen.Cursor := crHourGlass;
  try
    try
      vToken := JWTClient.Sign;
    except
      on E: Exception do
      begin
        DoLog('#sign failed: ' + E.Message);
        Exit;
      end;
    end;
  finally
    Screen.Cursor := crDefault;
  end;
  if vToken = '' then
  begin
    DoLog('#the token is empty');
    Exit;
  end;
  vDot1 := Pos('.', vToken);
  vDot2 := vDot1 + Pos('.', Copy(vToken, vDot1 + 1, Length(vToken)));
  DoLog('#alg ' + GetAlgorithmString(JWTClient.JWTOptions.Header.alg) +
    ', token ' + IntToStr(Length(vToken)) + ' characters');
  DoLog('  header    ' + Copy(vToken, 1, vDot1 - 1));
  DoLog('  payload   ' + Copy(vToken, vDot1 + 1, vDot2 - vDot1 - 1));
  DoLog('  signature ' + IntToStr(Length(vToken) - vDot2) +
    ' characters, starts ' + Copy(vToken, vDot2 + 1, 48) + '...');
end;

```

