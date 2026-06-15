---
title: "NoSubsetting"
second_title: "Aspose.Words for .NET"
description: "Discover the Font Embedding Licensing Rights with No Subsetting. Ensure compliance and protect your fonts while enhancing your design projects."
type: docs
url: "/net/aspose.words.fonts/fontembeddinglicensingrights/nosubsetting/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontembeddinglicensingrights/nosubsetting/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:39+00:00"
---
## FontEmbeddingLicensingRights.NoSubsetting property {#fontembeddinglicensingrightsnosubsetting-property}

Indicates the “No subsetting” restriction.

```csharp
public bool NoSubsetting { get; }
```

## Remarks {#remarks}

When this flag is set, the font must not be subsetted prior to embedding. Other embedding restrictions also apply.

## Examples {#examples}

Shows how to get license rights information for embedded fonts (FontInfo).

```csharp
Document doc = new Document(MyDir + "Embedded font rights.docx");

// Get the list of document fonts.
FontInfoCollection fontInfos = doc.FontInfos;
foreach (FontInfo fontInfo in fontInfos)
{
    if (fontInfo.EmbeddingLicensingRights != null)
    {
        Console.WriteLine(fontInfo.EmbeddingLicensingRights.EmbeddingUsagePermissions);
        Console.WriteLine(fontInfo.EmbeddingLicensingRights.BitmapEmbeddingOnly);
        Console.WriteLine(fontInfo.EmbeddingLicensingRights.NoSubsetting);
    }
}
```

### See Also {#see-also}

* class [FontEmbeddingLicensingRights](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
