# TsgcPDFSignatureVerifier - Example

From the shipped demo `PDF\PDFSignature\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFSignatureVerifier`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPDF;

        private void btnVerifyClick(object Sender, EventArgs e)
        {
            if (dlgOpen.ShowDialog(this) != DialogResult.OK)
                return;

            memoLog.Clear();
            Log("Verifying signatures in: " + Path.GetFileName(dlgOpen.FileName));

            TsgcPDFSignatureVerifier vVerifier = new TsgcPDFSignatureVerifier();
            try
            {
                vVerifier.LoadDocument(dlgOpen.FileName);
                int vCount = vVerifier.GetSignatureCount();

                if (vCount == 0)
                {
                    Log("No digital signatures found in this PDF.");
                    return;
                }

                Log("Found " + sgcPDF_RTL.IntToStr(vCount) + " signature(s):");
                Log("");

                for (int I = 0; I < vCount; I++)
                {
                    Log("Signature " + sgcPDF_RTL.IntToStr(I + 1) + ":");
                    TsgcPDFCertificateInfo vInfo = vVerifier.GetSignatureInfo(I);
                    Log("  Signer: " + vInfo.SubjectName);
                    Log("  Issuer: " + vInfo.IssuerName);
                    Log("  Serial: " + vInfo.SerialNumber);

                    bool vValid = vVerifier.VerifySignature(I);
                    if (vValid)
                        Log("  Status: VALID");
                    else
                        Log("  Status: INVALID or could not verify");
                    Log("");
                }

                Log("Verification complete.");
            }
            catch (Exception E)
            {
                Log("");
                Log("ERROR: " + E.Message);
            }
        }
```
