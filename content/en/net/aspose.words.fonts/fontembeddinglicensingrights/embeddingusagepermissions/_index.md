---
title: "EmbeddingUsagePermissions"
second_title: "Aspose.Words for .NET"
description: "Unlock creative potential with Font Embedding Licensing Rights. Explore usage permissions for seamless font integration in your projects."
type: docs
url: "/net/aspose.words.fonts/fontembeddinglicensingrights/embeddingusagepermissions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontembeddinglicensingrights/embeddingusagepermissions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:38+00:00"
---
## FontEmbeddingLicensingRights.EmbeddingUsagePermissions property {#fontembeddinglicensingrightsembeddingusagepermissions-property}

Usage permissions.

```csharp
public FontEmbeddingUsagePermissions EmbeddingUsagePermissions { get; }
```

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

* enum [FontEmbeddingUsagePermissions](../../fontembeddingusagepermissions/)
* class [FontEmbeddingLicensingRights](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
