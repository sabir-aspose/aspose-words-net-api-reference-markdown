---
title: "FontEmbeddingUsagePermissions"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.Fonts.FontEmbeddingUsagePermissions enum, enabling precise control over font embedding permissions for enhanced document management."
type: docs
url: "/net/aspose.words.fonts/fontembeddingusagepermissions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontembeddingusagepermissions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:39+00:00"
---
## FontEmbeddingUsagePermissions enumeration {#fontembeddingusagepermissions-enumeration}

Represents the font embedding usage permissions.

```csharp
public enum FontEmbeddingUsagePermissions
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Installable | `0` | The font may be embedded, and may be permanently installed for use on a remote systems, or for use by other users. |
| RestrictedLicense | `1` | The font must not be modified, embedded or exchanged in any manner without first obtaining explicit permission of the legal owner. |
| PrintAndPreview | `2` | The font may be embedded, and may be temporarily loaded on other systems for purposes of viewing or printing the document. |
| Editable | `3` | The font may be embedded, and may be temporarily loaded on other systems. |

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
