---
title: "HorizontalResolution"
second_title: "Aspose.Words for .NET"
description: "Set or get horizontal resolution for signatures. Ensure crisp output and device consistency. Default 1920."
type: docs
url: "/net/aspose.words.digitalsignatures/signoptions/horizontalresolution/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/signoptions/horizontalresolution/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:49+00:00"
---
## SignOptions.HorizontalResolution property {#signoptionshorizontalresolution-property}

Gets or sets the horizontal resolution for the digital signature. Default value is 1920.

```csharp
public int HorizontalResolution { get; set; }
```

## Examples {#examples}

Shows how to sign a document with additional signing options.

```csharp
SignOptions signOptions = new SignOptions()
{
    WindowsVersion = "10.0",
    ApplicationVersion = "16.0.19127",
    OfficeVersion = "16.0.19127/27",
    HorizontalResolution = 1024,
    VerticalResolution = 768,
    ColorDepth = 24
};

byte[] certBytes = File.ReadAllBytes(MyDir + "morzal.pfx");
CertificateHolder cert = CertificateHolder.Create(certBytes, "aw");
DigitalSignatureUtil.Sign(MyDir + "Digitally signed.docx", ArtifactsDir + "DigitalSignatureUtil.docx", cert, signOptions);

Document signedDoc = new Document(ArtifactsDir + "DigitalSignatureUtil.docx");

DigitalSignature signature = signedDoc.DigitalSignatures[0];
Assert.That(signedDoc.DigitalSignatures.Count, Is.EqualTo(1));
Assert.That(signature.IsValid, Is.True);
Assert.That(signature.WindowsVersion, Is.EqualTo("10.0"));
Assert.That(signature.ApplicationVersion, Is.EqualTo("16.0.19127"));
Assert.That(signature.OfficeVersion, Is.EqualTo("16.0.19127/27"));
Assert.That(signature.HorizontalResolution, Is.EqualTo(1024));
Assert.That(signature.VerticalResolution, Is.EqualTo(768));
Assert.That(signature.ColorDepth, Is.EqualTo(24));
```

### See Also {#see-also}

* class [SignOptions](../)
* namespace [Aspose.Words.DigitalSignatures](../../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../../)
