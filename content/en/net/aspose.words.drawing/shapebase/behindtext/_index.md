---
title: "BehindText"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase BehindText property to control shape layering in your designs, enhancing text visibility and layout precision effortlessly."
type: docs
url: "/net/aspose.words.drawing/shapebase/behindtext/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/behindtext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:06+00:00"
---
## ShapeBase.BehindText property {#shapebasebehindtext-property}

Specifies whether the shape is below or above text.

```csharp
public bool BehindText { get; set; }
```

## Remarks {#remarks}

Has effect only for top level shapes.

The default value is `false`.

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

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
