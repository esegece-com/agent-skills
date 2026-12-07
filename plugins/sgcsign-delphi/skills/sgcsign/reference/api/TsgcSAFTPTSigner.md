# TsgcSAFTPTSigner

unit: sgcSign_DocumentSigner

Add `sgcSign_DocumentSigner` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_DocumentSigner

Produces the invoice digital signature required from Portuguese invoicing software under Portaria 363/2010. The signature is a plain RSA-SHA1 (PKCS#1 v1.5) signature computed over a semicolon-joined string of invoice fields and returned Base64-encoded. The SAF-T (PT) export file itself is not signed; only the per-invoice string is signed. Four characters of the resulting signature are printed on the invoice and carried in QR-code field Q, and the full signature is chained into the next document of the series.

This component covers the legal invoice signature. To produce an XAdES signature over the whole SAF-T (PT) XML file, use TsgcDocumentSigner with the `spSAFTPT` profile.

### Invoice Fields

- **InvoiceDate**: Invoice issue date, formatted YYYY-MM-DD.
- **SystemEntryDate**: Timestamp the record was entered in the system, formatted YYYY-MM-DDTHH:MM:SS.
- **InvoiceNo**: Invoice identifier including series and number, for example FT 2026/1.
- **GrossTotal**: Gross total with two decimals and a dot as the decimal separator, for example 1230.00.
- **PreviousHash**: The signature of the previous document in the same series. Empty for the first document of a series.

### How It Works

1. The five fields are joined with a semicolon, for example `2026-03-08;2026-03-08T11:22:19;FT 2026/1;1230.00;`.
2. The UTF-8 bytes of that string are signed with the certificate private key using RSA-SHA1 (PKCS#1 v1.5).
3. The signature is Base64-encoded.
4. The four characters at positions 1, 11, 21 and 31 are printed on the invoice, and the full signature becomes the PreviousHash that chains the next document of the series.

### Example: Sign an Invoice

```pascal
var
  vSigner: TsgcSAFTPTSigner;
  vPFX: TsgcPFXKeyProvider;
  vSignature: string;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'cert.pfx';
    vPFX.Password := 'secret';
    vPFX.LoadFromFile;

    vSigner := TsgcSAFTPTSigner.Create(nil);
    try
      vSigner.KeyProvider := vPFX;

      // aPreviousHash is empty for the first document of a series
      vSignature := vSigner.SignInvoice('2026-03-08',
        '2026-03-08T11:22:19', 'FT 2026/1',
        '1230.00', '');

      memoSignature.Text := vSignature;
      // 4 characters printed on the invoice / QR field Q
      lblHash.Caption := TsgcSAFTPTSigner.GetPrintableCharacters(vSignature);
    finally
      vSigner.Free;
    end;
  finally
    vPFX.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *vPFX = new TsgcPFXKeyProvider(NULL);
try {
    vPFX->FileName = "cert.pfx";
    vPFX->Password = "secret";
    vPFX->LoadFromFile();

    TsgcSAFTPTSigner *vSigner = new TsgcSAFTPTSigner(NULL);
    try {
        vSigner->KeyProvider = vPFX;

        // aPreviousHash is empty for the first document of a series
        String vSignature = vSigner->SignInvoice("2026-03-08",
            "2026-03-08T11:22:19", "FT 2026/1",
            "1230.00", "");

        memoSignature->Text = vSignature;
        // 4 characters printed on the invoice / QR field Q
        lblHash->Caption = TsgcSAFTPTSigner::GetPrintableCharacters(vSignature);
    }
    __finally {
        delete vSigner;
    }
}
__finally {
    delete vPFX;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Key provider that supplies the certificate and RSA private key used to sign. The signer forces the SHA-1 hash algorithm on the provider, as mandated by Portaria 363/2010. Supported providers include TsgcPFXKeyProvider, TsgcPEMKeyProvider and TsgcWindowsCertStoreProvider. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
class function BuildStringToSign(const aInvoiceDate, aSystemEntryDate, aInvoiceNo, aGrossTotal, aPreviousHash: string): string;
function SignInvoice(const aInvoiceDate, aSystemEntryDate, aInvoiceNo, aGrossTotal, aPreviousHash: string): string;
class function GetPrintableCharacters(const aSignatureBase64: string): string;
```

C++Builder

```cpp
static UnicodeString __fastcall BuildStringToSign(const UnicodeString aInvoiceDate, const UnicodeString aSystemEntryDate, const UnicodeString aInvoiceNo, const UnicodeString aGrossTotal, const UnicodeString aPreviousHash);
UnicodeString __fastcall SignInvoice(const UnicodeString aInvoiceDate, const UnicodeString aSystemEntryDate, const UnicodeString aInvoiceNo, const UnicodeString aGrossTotal, const UnicodeString aPreviousHash);
static UnicodeString __fastcall GetPrintableCharacters(const UnicodeString aSignatureBase64);
```

| Methods | Description |
| --- | --- |
| `BuildStringToSign` | Class method. Joins the five invoice fields with a semicolon to build the exact string that is signed. Useful for logging or for computing the signature with an external key. |
| `SignInvoice` | Signs the invoice fields with RSA-SHA1 (PKCS#1 v1.5) using the assigned KeyProvider and returns the signature Base64-encoded. A 1024-bit key yields 172 Base64 characters. Requires KeyProvider to be assigned and available, otherwise an exception is raised. |
| `GetPrintableCharacters` | Class method. Returns the four characters at 1-based positions 1, 11, 21 and 31 of the Base64 signature. These are the characters printed on the invoice and carried in QR-code field Q. |

## Method details

### BuildStringToSign

Class method. Joins the five invoice fields with a semicolon to build the exact string that is signed. Useful for logging or for computing the signature with an external key.

```pascal
class function BuildStringToSign(const aInvoiceDate, aSystemEntryDate, aInvoiceNo, aGrossTotal, aPreviousHash: string): string;
```

```cpp
static UnicodeString __fastcall BuildStringToSign(const UnicodeString aInvoiceDate, const UnicodeString aSystemEntryDate, const UnicodeString aInvoiceNo, const UnicodeString aGrossTotal, const UnicodeString aPreviousHash);
```

**Returns:** string

### SignInvoice

Signs the invoice fields with RSA-SHA1 (PKCS#1 v1.5) using the assigned KeyProvider and returns the signature Base64-encoded. A 1024-bit key yields 172 Base64 characters. Requires KeyProvider to be assigned and available, otherwise an exception is raised.

```pascal
function SignInvoice(const aInvoiceDate, aSystemEntryDate, aInvoiceNo, aGrossTotal, aPreviousHash: string): string;
```

```cpp
UnicodeString __fastcall SignInvoice(const UnicodeString aInvoiceDate, const UnicodeString aSystemEntryDate, const UnicodeString aInvoiceNo, const UnicodeString aGrossTotal, const UnicodeString aPreviousHash);
```

**Returns:** string

### GetPrintableCharacters

Class method. Returns the four characters at 1-based positions 1, 11, 21 and 31 of the Base64 signature. These are the characters printed on the invoice and carried in QR-code field Q.

```pascal
class function GetPrintableCharacters(const aSignatureBase64: string): string;
```

```cpp
static UnicodeString __fastcall GetPrintableCharacters(const UnicodeString aSignatureBase64);
```

**Returns:** string

