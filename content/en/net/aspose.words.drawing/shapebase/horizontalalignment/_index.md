---
title: "HorizontalAlignment"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase HorizontalAlignment property to optimize horizontal positioning of shapes in your design for enhanced layout control."
type: docs
url: "/net/aspose.words.drawing/shapebase/horizontalalignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/horizontalalignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:22+00:00"
---
## ShapeBase.HorizontalAlignment property {#shapebasehorizontalalignment-property}

Specifies how the shape is positioned horizontally.

```csharp
public HorizontalAlignment HorizontalAlignment { get; set; }
```

## Remarks {#remarks}

The default value is None.

Has effect only for top level floating shapes.

## Examples {#examples}

Shows how to insert a floating image to the center of a page.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert a floating image that will appear behind the overlapping text and align it to the page's center.
Shape shape = builder.InsertImage(ImageDir + "Logo.jpg");
shape.WrapType = WrapType.None;
shape.BehindText = true;
shape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
shape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
shape.HorizontalAlignment = HorizontalAlignment.Center;
shape.VerticalAlignment = VerticalAlignment.Center;

doc.Save(ArtifactsDir + "Image.CreateFloatingPageCenter.docx");
```

### See Also {#see-also}

* enum [HorizontalAlignment](../../horizontalalignment/)
* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
