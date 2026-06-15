---
title: "InternalMarginBottom"
second_title: "Aspose.Words for .NET"
description: "Discover the TextBox InternalMarginBottom property to customize your shape's inner bottom margin in points for enhanced design precision."
type: docs
url: "/net/aspose.words.drawing/textbox/internalmarginbottom/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/textbox/internalmarginbottom/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:25:18+00:00"
---
## TextBox.InternalMarginBottom property {#textboxinternalmarginbottom-property}

Specifies the inner bottom margin in points for a shape.

```csharp
public double InternalMarginBottom { get; set; }
```

## Remarks {#remarks}

The default value is 1/20 inch.

## Examples {#examples}

Shows how to set internal margins for a text box.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert another textbox with specific margins.
Shape textBoxShape = builder.InsertShape(ShapeType.TextBox, 100, 100);
TextBox textBox = textBoxShape.TextBox;
textBox.InternalMarginTop = 15;
textBox.InternalMarginBottom = 15;
textBox.InternalMarginLeft = 15;
textBox.InternalMarginRight = 15;

builder.MoveTo(textBoxShape.LastParagraph);
builder.Write("Text placed according to textbox margins.");

doc.Save(ArtifactsDir + "Shape.TextBoxMargins.docx");
```

### See Also {#see-also}

* class [TextBox](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
