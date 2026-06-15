---
title: "Item"
second_title: "Aspose.Words for .NET"
description: "Access specific WarningInfoCollection items effortlessly by index. Streamline your data management with our intuitive property feature!"
type: docs
url: "/net/aspose.words/warninginfocollection/item/"
source_url: "https://reference.aspose.com/words/net/aspose.words/warninginfocollection/item/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:16:29+00:00"
---
## WarningInfoCollection indexer {#warninginfocollection-indexer}

Gets an item at the specified index.

```csharp
public WarningInfo this[int index] { get; }
```

| Parameter | Description |
| --- | --- |
| index | Zero-based index of the item. |

## Examples {#examples}

Shows how to get warnings about unsupported formats.

```csharp
WarningInfoCollection warnings = new WarningInfoCollection();
Document doc = new Document(MyDir + "FB2 document.fb2", new LoadOptions { WarningCallback = warnings });

Assert.That(warnings[0].Description, Is.EqualTo("The original file load format is FB2, which is not supported by Aspose.Words. The file is loaded as an XML document."));
Assert.That(warnings.Count, Is.EqualTo(1));
```

### See Also {#see-also}

* class [WarningInfo](../../warninginfo/)
* class [WarningInfoCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
