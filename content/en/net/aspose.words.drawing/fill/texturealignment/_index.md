---
title: "TextureAlignment"
second_title: "Aspose.Words for .NET"
description: "Set the TextureAlignment property to optimize tile texture fill. Easily customize alignment for enhanced visual appeal and design precision."
type: docs
url: "/net/aspose.words.drawing/fill/texturealignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/fill/texturealignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:07+00:00"
---
## Fill.TextureAlignment property {#filltexturealignment-property}

Gets or sets the alignment for tile texture fill.

```csharp
public TextureAlignment TextureAlignment { get; set; }
```

## Examples {#examples}

Shows how to fill and tiling the texture inside the shape.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertShape(ShapeType.Rectangle, 80, 80);

// Apply texture alignment to the shape fill.
shape.Fill.PresetTextured(PresetTexture.Canvas);
shape.Fill.TextureAlignment = TextureAlignment.TopRight;

// Use the compliance option to define the shape using DML if you want to get "TextureAlignment"
// property after the document saves.
OoxmlSaveOptions saveOptions = new OoxmlSaveOptions { Compliance = OoxmlCompliance.Iso29500_2008_Strict };

doc.Save(ArtifactsDir + "Shape.TextureFill.docx", saveOptions);

doc = new Document(ArtifactsDir + "Shape.TextureFill.docx");
shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);

Assert.That(shape.Fill.TextureAlignment, Is.EqualTo(TextureAlignment.TopRight));
Assert.That(shape.Fill.PresetTexture, Is.EqualTo(PresetTexture.Canvas));
```

### See Also {#see-also}

* enum [TextureAlignment](../../texturealignment/)
* class [Fill](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
