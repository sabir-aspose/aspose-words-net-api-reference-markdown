---
title: "EmbedTrueTypeFonts"
second_title: "Aspose.Words for .NET"
description: "Learn how the EmbedTrueTypeFonts property in FontInfoCollection enhances document quality by allowing TrueType font embedding. Default is false."
type: docs
url: "/net/aspose.words.fonts/fontinfocollection/embedtruetypefonts/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontinfocollection/embedtruetypefonts/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:58+00:00"
---
## FontInfoCollection.EmbedTrueTypeFonts property {#fontinfocollectionembedtruetypefonts-property}

Specifies whether or not to embed TrueType fonts in a document when it is saved. Default value for this property is `false`.

```csharp
public bool EmbedTrueTypeFonts { get; set; }
```

## Remarks {#remarks}

Embedding TrueType fonts allows others to view the document with the same fonts that were used to create it, but may substantially increase the document size.

This option works for DOC, DOCX and RTF formats only.

## Examples {#examples}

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

* class [FontInfoCollection](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
