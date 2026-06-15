---
title: "DigitalSignatureDetails"
second_title: "Aspose.Words for .NET"
description: "Discover the XpsSaveOptions DigitalSignatureDetails property to easily manage digital signatures for secure document signing and enhanced authenticity."
type: docs
url: "/net/aspose.words.saving/xpssaveoptions/digitalsignaturedetails/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/xpssaveoptions/digitalsignaturedetails/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:55:24+00:00"
---
## XpsSaveOptions.DigitalSignatureDetails property {#xpssaveoptionsdigitalsignaturedetails-property}

Gets or sets [`DigitalSignatureDetails`](../../digitalsignaturedetails/) object used to sign a document.

```csharp
public DigitalSignatureDetails DigitalSignatureDetails { get; set; }
```

## Examples {#examples}

Shows how to sign XPS document.

```csharp
Document doc = new Document(MyDir + "Document.docx");

CertificateHolder certificateHolder = CertificateHolder.Create(MyDir + "morzal.pfx", "aw");
SignOptions options = new SignOptions();
options.SignTime = DateTime.Now;
options.Comments = "Some comments";

DigitalSignatureDetails digitalSignatureDetails = new DigitalSignatureDetails(certificateHolder, options);

XpsSaveOptions saveOptions = new XpsSaveOptions();
saveOptions.DigitalSignatureDetails = digitalSignatureDetails;

Assert.That(digitalSignatureDetails.CertificateHolder, Is.EqualTo(certificateHolder));
Assert.That(digitalSignatureDetails.SignOptions.Comments, Is.EqualTo("Some comments"));

doc.Save(ArtifactsDir + "XpsSaveOptions.XpsDigitalSignature.docx", saveOptions);
```

### See Also {#see-also}

* class [DigitalSignatureDetails](../../digitalsignaturedetails/)
* class [XpsSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
