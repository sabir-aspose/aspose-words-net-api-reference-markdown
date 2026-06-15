---
title: "AlternativeText"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase AlternativeText property, which enhances accessibility by providing descriptive text for graphics, improving user experience and SEO."
type: docs
url: "/net/aspose.words.drawing/shapebase/alternativetext/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/alternativetext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:04+00:00"
---
## ShapeBase.AlternativeText property {#shapebasealternativetext-property}

Defines alternative text to be displayed instead of a graphic.

```csharp
public string AlternativeText { get; set; }
```

## Remarks {#remarks}

The default value is an empty string.

## Examples {#examples}

Shows how to use a shape’s alternative text.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
Shape shape = builder.InsertShape(ShapeType.Cube, 150, 150);
shape.Name = "MyCube";

shape.AlternativeText = "Alt text for MyCube.";

// We can access the alternative text of a shape by right-clicking it, and then via "Format AutoShape" -> "Alt Text".
doc.Save(ArtifactsDir + "Shape.AltText.docx");

// Save the document to HTML, and then delete the linked image that belongs to our shape.
// The browser that is reading our HTML will display the alt text in place of the missing image.
doc.Save(ArtifactsDir + "Shape.AltText.html");
File.Delete(ArtifactsDir + "Shape.AltText.001.png");
```

### See Also {#see-also}

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
