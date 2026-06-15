---
title: "SizeInPoints"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase SizeInPoints property to easily retrieve and manage shape dimensions in points for precise design control."
type: docs
url: "/net/aspose.words.drawing/shapebase/sizeinpoints/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/sizeinpoints/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:53+00:00"
---
## ShapeBase.SizeInPoints property {#shapebasesizeinpoints-property}

Gets the size of the shape in points.

```csharp
public SizeF SizeInPoints { get; }
```

## Examples {#examples}

Shows how to verify a shape’s size and markup language.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertImage(ImageDir + "Transparent background logo.png");

Assert.That(shape.MarkupLanguage, Is.EqualTo(ShapeMarkupLanguage.Dml));
Assert.That(shape.SizeInPoints, Is.EqualTo(new SizeF(300, 300)));
```

### See Also {#see-also}

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
