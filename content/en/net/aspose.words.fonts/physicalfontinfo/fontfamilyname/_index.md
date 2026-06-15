---
title: "FontFamilyName"
second_title: "Aspose.Words for .NET"
description: "Discover the PhysicalFontInfo FontFamilyName property, your key to identifying and utilizing font families effectively in your projects."
type: docs
url: "/net/aspose.words.fonts/physicalfontinfo/fontfamilyname/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/physicalfontinfo/fontfamilyname/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:30+00:00"
---
## PhysicalFontInfo.FontFamilyName property {#physicalfontinfofontfamilyname-property}

Family name of the font.

```csharp
public string FontFamilyName { get; }
```

## Examples {#examples}

Shows how to list available fonts.

```csharp
// Configure Aspose.Words to source fonts from a custom folder, and then print every available font.
FontSourceBase[] folderFontSource = { new FolderFontSource(FontsDir, true) };

foreach (PhysicalFontInfo fontInfo in folderFontSource[0].GetAvailableFonts())
{
    Console.WriteLine("FontFamilyName : {0}", fontInfo.FontFamilyName);
    Console.WriteLine("FullFontName  : {0}", fontInfo.FullFontName);
    Console.WriteLine("Version  : {0}", fontInfo.Version);
    Console.WriteLine("FilePath : {0}\n", fontInfo.FilePath);
}
```

### See Also {#see-also}

* class [PhysicalFontInfo](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
