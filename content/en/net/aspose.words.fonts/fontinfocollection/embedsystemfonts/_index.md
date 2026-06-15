---
title: "EmbedSystemFonts"
second_title: "Aspose.Words for .NET"
description: "Discover how the FontInfoCollection EmbedSystemFonts property enhances your documents by embedding system fonts. Learn its default value and benefits!"
type: docs
url: "/net/aspose.words.fonts/fontinfocollection/embedsystemfonts/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontinfocollection/embedsystemfonts/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:37:57+00:00"
---
## FontInfoCollection.EmbedSystemFonts property {#fontinfocollectionembedsystemfonts-property}

Specifies whether or not to embed System fonts into the document. Default value for this property is `false`.

This option works only when [`EmbedTrueTypeFonts`](../embedtruetypefonts/) option is set to `true`.

```csharp
public bool EmbedSystemFonts { get; set; }
```

## Remarks {#remarks}

Setting this property to `true` is useful if the user is on an East Asian system and wants to create a document that is readable by others who do not have fonts for that language on their system. For example, a user on a Japanese system could choose to embed the fonts in a document so that the Japanese document would be readable on all systems.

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
