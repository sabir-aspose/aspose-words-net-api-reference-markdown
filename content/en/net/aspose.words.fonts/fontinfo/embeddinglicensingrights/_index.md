---
title: "EmbeddingLicensingRights"
second_title: "Aspose.Words for .NET"
description: "Discover the FontInfo EmbeddingLicensingRights property to easily access and manage your embedded font licensing rights for seamless design integration."
type: docs
url: "/net/aspose.words.fonts/fontinfo/embeddinglicensingrights/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontinfo/embeddinglicensingrights/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:47+00:00"
---
## FontInfo.EmbeddingLicensingRights property {#fontinfoembeddinglicensingrights-property}

Gets the embedded font licensing rights.

```csharp
public FontEmbeddingLicensingRights EmbeddingLicensingRights { get; }
```

## Remarks {#remarks}

The value may be null if font is not embedded.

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

* class [FontEmbeddingLicensingRights](../../fontembeddinglicensingrights/)
* class [FontInfo](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
