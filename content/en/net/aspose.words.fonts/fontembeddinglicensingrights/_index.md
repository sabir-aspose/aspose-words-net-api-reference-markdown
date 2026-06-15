---
title: "FontEmbeddingLicensingRights"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Fonts.FontEmbeddingLicensingRights class to manage font embedding rights effortlessly and enhance your document's presentation."
type: docs
url: "/net/aspose.words.fonts/fontembeddinglicensingrights/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontembeddinglicensingrights/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:36+00:00"
---
## FontEmbeddingLicensingRights class {#fontembeddinglicensingrights-class}

Represents embedding licensing rights for the font.

```csharp
public class FontEmbeddingLicensingRights
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [BitmapEmbeddingOnly](../../aspose.words.fonts/fontembeddinglicensingrights/bitmapembeddingonly/) { get; } | Indicates the “Bitmap embedding only” restriction. |
| [EmbeddingUsagePermissions](../../aspose.words.fonts/fontembeddinglicensingrights/embeddingusagepermissions/) { get; } | Usage permissions. |
| [NoSubsetting](../../aspose.words.fonts/fontembeddinglicensingrights/nosubsetting/) { get; } | Indicates the “No subsetting” restriction. |

## Remarks {#remarks}

To learn more, visit the [OpenType specification section](https://learn.microsoft.com/en-us/typography/opentype/spec/os2#fstype) on Microsoft Typography portal.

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

* namespace [Aspose.Words.Fonts](../../aspose.words.fonts/)
* assembly [Aspose.Words](../../)
