---
title: "VerticalAlignment"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase VerticalAlignment property to optimize your shape's vertical positioning for enhanced design precision and visual appeal."
type: docs
url: "/net/aspose.words.drawing/shapebase/verticalalignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/verticalalignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:24:02+00:00"
---
## ShapeBase.VerticalAlignment property {#shapebaseverticalalignment-property}

Specifies how the shape is positioned vertically.

```csharp
public VerticalAlignment VerticalAlignment { get; set; }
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

* enum [VerticalAlignment](../../verticalalignment/)
* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
