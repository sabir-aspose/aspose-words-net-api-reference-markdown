---
title: "RelativeHorizontalPosition"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase RelativeHorizontalPosition property to master horizontal positioning of shapes. Optimize your design with precision and control!"
type: docs
url: "/net/aspose.words.drawing/shapebase/relativehorizontalposition/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/relativehorizontalposition/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:43+00:00"
---
## ShapeBase.RelativeHorizontalPosition property {#shapebaserelativehorizontalposition-property}

Specifies relative to what the shape is positioned horizontally.

```csharp
public RelativeHorizontalPosition RelativeHorizontalPosition { get; set; }
```

## Remarks {#remarks}

The default value is Column.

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

* enum [RelativeHorizontalPosition](../../relativehorizontalposition/)
* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
