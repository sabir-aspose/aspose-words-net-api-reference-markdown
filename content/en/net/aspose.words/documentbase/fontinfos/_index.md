---
title: "FontInfos"
second_title: "Aspose.Words for .NET"
description: "Access detailed font properties with DocumentBase's FontInfos feature, enhancing your document's design and readability effortlessly."
type: docs
url: "/net/aspose.words/documentbase/fontinfos/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbase/fontinfos/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:23+00:00"
---
## DocumentBase.FontInfos property {#documentbasefontinfos-property}

Provides access to properties of fonts used in this document.

```csharp
public FontInfoCollection FontInfos { get; }
```

## Remarks {#remarks}

This collection of font definitions is loaded as is from the document. Font definitions might be optional, missing or incomplete in some documents.

Do not rely on this collection to ascertain that a particular font is used in the document. You should only use this collection to get information about fonts that might be used in the document.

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

Shows how to save a document with embedded TrueType fonts.

```csharp
Document doc = new Document(MyDir + "Document.docx");

FontInfoCollection fontInfos = doc.FontInfos;
fontInfos.EmbedTrueTypeFonts = embedAllFonts;
fontInfos.EmbedSystemFonts = embedAllFonts;
fontInfos.SaveSubsetFonts = embedAllFonts;

doc.Save(ArtifactsDir + "Font.FontInfoCollection.docx");
```

### See Also {#see-also}

* class [FontInfoCollection](../../../aspose.words.fonts/fontinfocollection/)
* class [DocumentBase](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
