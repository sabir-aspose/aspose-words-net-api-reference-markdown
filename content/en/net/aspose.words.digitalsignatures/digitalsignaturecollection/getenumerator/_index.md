---
title: "GetEnumerator"
second_title: "Aspose.Words for .NET"
description: "Explore the DigitalSignatureCollection GetEnumerator method to easily iterate through all collection items with a convenient dictionary enumerator."
type: docs
url: "/net/aspose.words.digitalsignatures/digitalsignaturecollection/getenumerator/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/digitalsignaturecollection/getenumerator/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:40+00:00"
---
## DigitalSignatureCollection.GetEnumerator method {#digitalsignaturecollectiongetenumerator-method}

Returns a dictionary enumerator object that can be used to iterate over all items in the collection.

```csharp
public IEnumerator<DigitalSignature> GetEnumerator()
```

## Examples {#examples}

Shows how to print all the digital signatures of a signed document.

```csharp
DigitalSignatureCollection digitalSignatures =
    DigitalSignatureUtil.LoadSignatures(MyDir + "Digitally signed.docx");

using (IEnumerator<DigitalSignature> enumerator = digitalSignatures.GetEnumerator())
{
    while (enumerator.MoveNext())
    {
        DigitalSignature ds = enumerator.Current;

        if (ds != null)
            Console.WriteLine(ds.ToString());
    }
}
```

### See Also {#see-also}

* class [DigitalSignature](../../digitalsignature/)
* class [DigitalSignatureCollection](../)
* namespace [Aspose.Words.DigitalSignatures](../../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../../)
