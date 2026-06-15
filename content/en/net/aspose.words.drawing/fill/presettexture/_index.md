---
title: "PresetTexture"
second_title: "Aspose.Words for .NET"
description: "Discover how to set the PresetTexture property effortlessly and enhance your designs with stunning fill options. Unlock your creative potential today!"
type: docs
url: "/net/aspose.words.drawing/fill/presettexture/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/fill/presettexture/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:03+00:00"
---
## Fill.PresetTexture property {#fillpresettexture-property}

Gets a [`PresetTexture`](../../presettexture/) for the fill.

```csharp
public PresetTexture PresetTexture { get; }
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

* enum [PresetTexture](../../presettexture/)
* class [Fill](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
