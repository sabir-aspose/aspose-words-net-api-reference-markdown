---
title: "EmbeddingLicensingRights"
second_title: "Aspose.Words for .NET"
description: "Discover the PhysicalFontInfo EmbeddingLicensingRights property\u2014unlock essential font embedding rights for seamless design integration."
type: docs
url: "/net/aspose.words.fonts/physicalfontinfo/embeddinglicensingrights/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/physicalfontinfo/embeddinglicensingrights/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:28+00:00"
---
## PhysicalFontInfo.EmbeddingLicensingRights property {#physicalfontinfoembeddinglicensingrights-property}

Embedding licensing rights for the font.

```csharp
public FontEmbeddingLicensingRights EmbeddingLicensingRights { get; }
```

## Examples {#examples}

Shows how to get license rights information for embedded fonts (PhysicalFontInfo).

```csharp
FontSettings settings = FontSettings.DefaultInstance;
FontSourceBase source = settings.GetFontsSources()[0];

// Get the list of available fonts.
IList<PhysicalFontInfo> fontInfos = source.GetAvailableFonts();
foreach (PhysicalFontInfo fontInfo in fontInfos)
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
* class [PhysicalFontInfo](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
