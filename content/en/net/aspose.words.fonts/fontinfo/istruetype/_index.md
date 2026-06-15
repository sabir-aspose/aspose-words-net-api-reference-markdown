---
title: "IsTrueType"
second_title: "Aspose.Words for .NET"
description: "Discover FontInfo's IsTrueType property, ensuring your font is TrueType or OpenType for superior quality\u2014perfect for crisp and scalable designs."
type: docs
url: "/net/aspose.words.fonts/fontinfo/istruetype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontinfo/istruetype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:52+00:00"
---
## FontInfo.IsTrueType property {#fontinfoistruetype-property}

Indicates that this font is a TrueType or OpenType font as opposed to a raster or vector font. Default is `true`.

```csharp
public bool IsTrueType { get; set; }
```

## Examples {#examples}

Shows how to print the details of what fonts are present in a document.

```csharp
Document doc = new Document(MyDir + "Embedded font.docx");

FontInfoCollection allFonts = doc.FontInfos;
// Print all the used and unused fonts in the document.
for (int i = 0; i < allFonts.Count; i++)
{
    Console.WriteLine($"Font index #{i}");
    Console.WriteLine($"\tName: {allFonts[i].Name}");
    Console.WriteLine($"\tIs {(allFonts[i].IsTrueType ? "" : "not ")}a trueType font");
}
```

### See Also {#see-also}

* class [FontInfo](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
