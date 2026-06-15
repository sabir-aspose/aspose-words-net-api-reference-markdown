---
title: "Comments"
second_title: "Aspose.Words for .NET"
description: "Discover the DigitalSignature Comments property to enhance your signing process with clear purpose comments. Boost efficiency and clarity in your documents!"
type: docs
url: "/net/aspose.words.digitalsignatures/digitalsignature/comments/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/digitalsignature/comments/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:28+00:00"
---
## DigitalSignature.Comments property {#digitalsignaturecomments-property}

Gets the signing purpose comment.

```csharp
public string Comments { get; }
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
