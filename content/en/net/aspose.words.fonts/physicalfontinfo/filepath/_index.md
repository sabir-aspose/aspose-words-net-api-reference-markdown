---
title: "FilePath"
second_title: "Aspose.Words for .NET"
description: "Discover the PhysicalFontInfo FilePath property, easily locate your font files for seamless design integration and enhanced typography in your projects."
type: docs
url: "/net/aspose.words.fonts/physicalfontinfo/filepath/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/physicalfontinfo/filepath/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:29+00:00"
---
## PhysicalFontInfo.FilePath property {#physicalfontinfofilepath-property}

Path to the font file if any.

```csharp
public string FilePath { get; }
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
