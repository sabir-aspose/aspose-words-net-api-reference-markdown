---
title: "Shading"
second_title: "Aspose.Words for .NET"
description: "Discover the Font Shading property, which provides a Shading object for customizable font formatting, enhancing your text's visual appeal."
type: docs
url: "/net/aspose.words/font/shading/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/shading/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:21+00:00"
---
## Font.Shading property {#fontshading-property}

Returns a [`Shading`](../../shading/) object that refers to the shading formatting for the font.

```csharp
public Shading Shading { get; }
```

## Examples {#examples}

Shows how to apply shading to text created by a document builder.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Color = Color.White;

// One way to make the text created using our white font color visible
// is to apply a background shading effect.
Shading shading = builder.Font.Shading;
shading.Texture = TextureIndex.TextureDiagonalUp;
shading.BackgroundPatternColor = Color.OrangeRed;
shading.ForegroundPatternColor = Color.DarkBlue;

builder.Writeln("White text on an orange background with a two-tone texture.");

doc.Save(ArtifactsDir + "Font.Shading.docx");
```

### See Also {#see-also}

* class [Shading](../../shading/)
* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
