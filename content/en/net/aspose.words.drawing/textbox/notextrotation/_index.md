---
title: "NoTextRotation"
second_title: "Aspose.Words for .NET"
description: "Control text rotation in your TextBox with the NoTextRotation property. Ensure clear, readable text even when shapes are rotated. Enhance your design!"
type: docs
url: "/net/aspose.words.drawing/textbox/notextrotation/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/textbox/notextrotation/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:25:27+00:00"
---
## TextBox.NoTextRotation property {#textboxnotextrotation-property}

Gets or sets a boolean value indicating either text of the TextBox should not rotate when the shape is rotated.

```csharp
public bool NoTextRotation { get; set; }
```

## Remarks {#remarks}

The default value is `false`

## Examples {#examples}

Shows how to disable text rotation when the shape is rotate.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertShape(ShapeType.Ellipse, 20, 20);
shape.TextBox.NoTextRotation = true;

doc.Save(ArtifactsDir + "Shape.NoTextRotation.docx");
```

### See Also {#see-also}

* class [TextBox](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
