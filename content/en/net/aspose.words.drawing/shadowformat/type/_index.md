---
title: "Type"
second_title: "Aspose.Words for .NET"
description: "Explore the ShadowFormat Type property to easily customize your shadow effects. Get or set the ShadowType for enhanced design flexibility."
type: docs
url: "/net/aspose.words.drawing/shadowformat/type/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shadowformat/type/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:35+00:00"
---
## ShadowFormat.Type property {#shadowformattype-property}

Gets or sets the specified [`ShadowType`](../../shadowtype/) for ShadowFormat.

```csharp
public ShadowType Type { get; set; }
```

## Remarks {#remarks}

Setting a new shadow type will reset Color and Transparency values to their default ones. Therefore, it makes sense to first set the desired shadow type and only then Color and Transparency values.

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

* enum [ShadowType](../../shadowtype/)
* class [ShadowFormat](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
