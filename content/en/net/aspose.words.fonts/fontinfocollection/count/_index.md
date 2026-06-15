---
title: "Count"
second_title: "Aspose.Words for .NET"
description: "Discover the FontInfoCollection Count property, effortlessly retrieve the total number of elements in your collection for seamless data management."
type: docs
url: "/net/aspose.words.fonts/fontinfocollection/count/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontinfocollection/count/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:57+00:00"
---
## FontInfoCollection.Count property {#fontinfocollectioncount-property}

Gets the number of elements contained in the collection.

```csharp
public int Count { get; }
```

## Examples {#examples}

Shows info about the fonts that are present in the blank document.

```csharp
Document doc = new Document();

// A blank document contains 3 default fonts. Each font in the document
// will have a corresponding FontInfo object which contains details about that font.
Assert.That(doc.FontInfos.Count, Is.EqualTo(3));

Assert.That(doc.FontInfos.Contains("Times New Roman"), Is.True);
Assert.That(doc.FontInfos["Times New Roman"].Charset, Is.EqualTo(204));

Assert.That(doc.FontInfos.Contains("Symbol"), Is.True);
Assert.That(doc.FontInfos.Contains("Arial"), Is.True);
```

### See Also {#see-also}

* class [FontInfoCollection](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
