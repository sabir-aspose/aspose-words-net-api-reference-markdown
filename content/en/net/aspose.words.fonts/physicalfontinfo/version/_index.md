---
title: "Version"
second_title: "Aspose.Words for .NET"
description: "Discover the PhysicalFontInfo Version property, easily access the font's version string for enhanced design consistency and improved typography."
type: docs
url: "/net/aspose.words.fonts/physicalfontinfo/version/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/physicalfontinfo/version/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:31+00:00"
---
## PhysicalFontInfo.Version property {#physicalfontinfoversion-property}

Version string of the font.

```csharp
public string Version { get; }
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
