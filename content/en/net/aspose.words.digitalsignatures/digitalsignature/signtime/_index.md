---
title: "SignTime"
second_title: "Aspose.Words for .NET"
description: "Discover DigitalSignature SignTime. Track the exact time your documents are signed for enhanced security and efficient record-keeping."
type: docs
url: "/net/aspose.words.digitalsignatures/digitalsignature/signtime/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/digitalsignature/signtime/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:33+00:00"
---
## DigitalSignature.SignTime property {#digitalsignaturesigntime-property}

Gets the time the document was signed.

```csharp
public DateTime SignTime { get; }
```

## Examples {#examples}

Shows how to validate and display information about each signature in a document.

```csharp
Document doc = new Document(MyDir + "Digitally signed.docx");

foreach (DigitalSignature signature in doc.DigitalSignatures)
{
    Console.WriteLine($"{(signature.IsValid ? "Valid" : "Invalid")} signature: ");
    Console.WriteLine($"\tReason:\t{signature.Comments}");
    Console.WriteLine($"\tType:\t{signature.SignatureType}");
    Console.WriteLine($"\tSign time:\t{signature.SignTime}");
    Console.WriteLine($"\tSubject name:\t{signature.CertificateHolder.Certificate.SubjectName}");
    Console.WriteLine($"\tIssuer name:\t{signature.CertificateHolder.Certificate.IssuerName.Name}");
    Console.WriteLine();
}
```

### See Also {#see-also}

* class [DigitalSignature](../)
* namespace [Aspose.Words.DigitalSignatures](../../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../../)
