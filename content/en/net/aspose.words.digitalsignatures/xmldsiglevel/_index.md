---
title: "XmlDsigLevel"
second_title: "Aspose.Words for .NET"
description: "Explore Aspose.Words.DigitalSignatures.XmlDsigLevel enum to enhance your digital signatures with XMLDSig standards for secure and reliable document integrity."
type: docs
url: "/net/aspose.words.digitalsignatures/xmldsiglevel/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/xmldsiglevel/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:58+00:00"
---
## XmlDsigLevel enumeration {#xmldsiglevel-enumeration}

Specifies the level of a digital signature based on XML-DSig standard.

```csharp
public enum XmlDsigLevel
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| XmlDSig | `0` | Specifies XML-DSig signature level. |
| XAdEsEpes | `1` | Specifies XAdES-EPES signature level. |

## Examples {#examples}

Shows how to sign document based on XML-DSig standard.

```csharp
CertificateHolder certificateHolder = CertificateHolder.Create(MyDir + "morzal.pfx", "aw");
SignOptions signOptions = new SignOptions { XmlDsigLevel = XmlDsigLevel.XAdEsEpes };

string inputFileName = MyDir + "Document.docx";
string outputFileName = ArtifactsDir + "DigitalSignatureUtil.XmlDsig.docx";
DigitalSignatureUtil.Sign(inputFileName, outputFileName, certificateHolder, signOptions);
```

### See Also {#see-also}

* namespace [Aspose.Words.DigitalSignatures](../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../)
