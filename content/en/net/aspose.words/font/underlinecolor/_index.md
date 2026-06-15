---
title: "UnderlineColor"
second_title: "Aspose.Words for .NET"
description: "Discover the Font UnderlineColor property to easily customize your font's underline color for enhanced text styling and visual appeal."
type: docs
url: "/net/aspose.words/font/underlinecolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/underlinecolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:39+00:00"
---
## Font.UnderlineColor property {#fontunderlinecolor-property}

Gets or sets the color of the underline applied to the font.

```csharp
public Color UnderlineColor { get; set; }
```

## Examples {#examples}

Shows how to configure the style and color of a text underline.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Underline = Underline.Dotted;
builder.Font.UnderlineColor = Color.Red;

builder.Writeln("Underlined text.");

doc.Save(ArtifactsDir + "Font.Underlines.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
