---
title: "HashAlgorithm"
second_title: "Aspose.Words for .NET"
description: "Discover the PdfDigitalSignatureDetails HashAlgorithm property\u2014efficiently manage and customize your hash algorithms for enhanced digital security."
type: docs
url: "/net/aspose.words.saving/pdfdigitalsignaturedetails/hashalgorithm/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfdigitalsignaturedetails/hashalgorithm/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:18+00:00"
---
## PdfDigitalSignatureDetails.HashAlgorithm property {#pdfdigitalsignaturedetailshashalgorithm-property}

Gets or sets the hash algorithm.

```csharp
public PdfDigitalSignatureHashAlgorithm HashAlgorithm { get; set; }
```

## Remarks {#remarks}

The default value is the SHA-256 algorithm.

## Examples {#examples}

Shows how to sign a generated PDF document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Contents of signed PDF.");

CertificateHolder certificateHolder = CertificateHolder.Create(MyDir + "morzal.pfx", "aw");

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
PdfSaveOptions options = new PdfSaveOptions();

// Configure the "DigitalSignatureDetails" object of the "SaveOptions" object to
// digitally sign the document as we render it with the "Save" method.
DateTime signingTime = new DateTime(2015, 7, 20);
options.DigitalSignatureDetails =
    new PdfDigitalSignatureDetails(certificateHolder, "Test Signing", "My Office", signingTime);
options.DigitalSignatureDetails.HashAlgorithm = PdfDigitalSignatureHashAlgorithm.RipeMD160;

Assert.That(options.DigitalSignatureDetails.Reason, Is.EqualTo("Test Signing"));
Assert.That(options.DigitalSignatureDetails.Location, Is.EqualTo("My Office"));
Assert.That(options.DigitalSignatureDetails.SignatureDate.ToLocalTime(), Is.EqualTo(signingTime));
Assert.That(options.DigitalSignatureDetails.CertificateHolder, Is.EqualTo(certificateHolder));

doc.Save(ArtifactsDir + "PdfSaveOptions.PdfDigitalSignature.pdf", options);
```

### See Also {#see-also}

* enum [PdfDigitalSignatureHashAlgorithm](../../pdfdigitalsignaturehashalgorithm/)
* class [PdfDigitalSignatureDetails](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
