---
title: "SignatureValue"
second_title: "Aspose.Words for .NET"
description: "Discover the DigitalSignature SignatureValue property, which provides a byte array for secure signature representation. Enhance your digital security today!"
type: docs
url: "/net/aspose.words.digitalsignatures/digitalsignature/signaturevalue/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/digitalsignature/signaturevalue/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:33+00:00"
---
## DigitalSignature.SignatureValue property {#digitalsignaturesignaturevalue-property}

Gets an array of bytes representing a signature value.

```csharp
public byte[] SignatureValue { get; }
```

## Examples {#examples}

Shows how to get a digital signature value from a digitally signed document.

```csharp
Document doc = new Document(MyDir + "Digitally signed.docx");

foreach (DigitalSignature digitalSignature in doc.DigitalSignatures)
{
    string signatureValue = Convert.ToBase64String(digitalSignature.SignatureValue);
    Assert.That(signatureValue, Is.EqualTo("K1cVLLg2kbJRAzT5WK+m++G8eEO+l7S+5ENdjMxxTXkFzGUfvwxREuJdSFj9AbD" +
        "MhnGvDURv9KEhC25DDF1al8NRVR71TF3CjHVZXpYu7edQS5/yLw/k5CiFZzCp1+MmhOdYPcVO+Fm" +
        "+9fKr2iNLeyYB+fgEeZHfTqTFM2WwAqo="));
}
```

### See Also {#see-also}

* class [DigitalSignature](../)
* namespace [Aspose.Words.DigitalSignatures](../../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../../)
