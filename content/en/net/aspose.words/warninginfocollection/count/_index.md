---
title: "Count"
second_title: "Aspose.Words for .NET"
description: "Discover the WarningInfoCollection Count property to easily access the total number of elements in your collection for efficient data management."
type: docs
url: "/net/aspose.words/warninginfocollection/count/"
source_url: "https://reference.aspose.com/words/net/aspose.words/warninginfocollection/count/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:16:27+00:00"
---
## WarningInfoCollection.Count property {#warninginfocollectioncount-property}

Gets the number of elements contained in the collection.

```csharp
public int Count { get; }
```

## Examples {#examples}

Shows how to get warnings about unsupported formats.

```csharp
WarningInfoCollection warnings = new WarningInfoCollection();
Document doc = new Document(MyDir + "FB2 document.fb2", new LoadOptions { WarningCallback = warnings });

Assert.That(warnings[0].Description, Is.EqualTo("The original file load format is FB2, which is not supported by Aspose.Words. The file is loaded as an XML document."));
Assert.That(warnings.Count, Is.EqualTo(1));
```

### See Also {#see-also}

* class [WarningInfoCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
