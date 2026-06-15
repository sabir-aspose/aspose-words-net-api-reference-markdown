---
title: "EmphasisMark"
second_title: "Aspose.Words for .NET"
description: "Discover how to use the Font Emphasis Mark property to enhance your text formatting. Learn to set and customize emphasis marks for better readability."
type: docs
url: "/net/aspose.words/font/emphasismark/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/emphasismark/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:02+00:00"
---
## Font.EmphasisMark property {#fontemphasismark-property}

Gets or sets the emphasis mark applied to this formatting.

```csharp
public EmphasisMark EmphasisMark { get; set; }
```

## Examples {#examples}

Shows how to add additional character rendered above/below the glyph-character.

```csharp
DocumentBuilder builder = new DocumentBuilder();

// Possible types of emphasis mark:
// https://apireference.aspose.com/words/net/aspose.words/emphasismark
builder.Font.EmphasisMark = emphasisMark;

builder.Write("Emphasis text");
builder.Writeln();
builder.Font.ClearFormatting();
builder.Write("Simple text");

builder.Document.Save(ArtifactsDir + "Fonts.SetEmphasisMark.docx");
```

### See Also {#see-also}

* enum [EmphasisMark](../../emphasismark/)
* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
