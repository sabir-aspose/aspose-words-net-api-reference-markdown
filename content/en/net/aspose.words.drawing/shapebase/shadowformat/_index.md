---
title: "ShadowFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase ShadowFormat property to enhance your designs with customizable shadow effects for shapes. Elevate your visual appeal today!"
type: docs
url: "/net/aspose.words.drawing/shapebase/shadowformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/shadowformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:52+00:00"
---
## ShapeBase.ShadowFormat property {#shapebaseshadowformat-property}

Gets shadow formatting for the shape.

```csharp
public ShadowFormat ShadowFormat { get; }
```

## Examples {#examples}

Shows how to get shadow color.

```csharp
Document doc = new Document(MyDir + "Shadow color.docx");
Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
ShadowFormat shadowFormat = shape.ShadowFormat;

Assert.That(shadowFormat.Color.ToArgb(), Is.EqualTo(Color.Red.ToArgb()));
Assert.That(shadowFormat.Type, Is.EqualTo(ShadowType.ShadowMixed));
```

### See Also {#see-also}

* class [ShadowFormat](../../shadowformat/)
* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
