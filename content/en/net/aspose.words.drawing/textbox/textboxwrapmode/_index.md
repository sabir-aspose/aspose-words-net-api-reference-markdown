---
title: "TextBoxWrapMode"
second_title: "Aspose.Words for .NET"
description: "Discover the TextBox WrapMode property to enhance text wrapping within shapes, improving your design's clarity and visual appeal."
type: docs
url: "/net/aspose.words.drawing/textbox/textboxwrapmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/textbox/textboxwrapmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:25:30+00:00"
---
## TextBox.TextBoxWrapMode property {#textboxtextboxwrapmode-property}

Determines how text wraps inside a shape.

```csharp
public TextBoxWrapMode TextBoxWrapMode { get; set; }
```

## Remarks {#remarks}

The default value is Square.

## Examples {#examples}

Shows how to set a wrapping mode for the contents of a text box.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape textBoxShape = builder.InsertShape(ShapeType.TextBox, 300, 300);
TextBox textBox = textBoxShape.TextBox;

// Set the "TextBoxWrapMode" property to "TextBoxWrapMode.None" to increase the text box's width
// to accommodate text, should it be large enough.
// Set the "TextBoxWrapMode" property to "TextBoxWrapMode.Square" to
// wrap all text inside the text box, preserving its dimensions.
textBox.TextBoxWrapMode = textBoxWrapMode;

builder.MoveTo(textBoxShape.LastParagraph);
builder.Font.Size = 32;
builder.Write("Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.");

doc.Save(ArtifactsDir + "Shape.TextBoxContentsWrapMode.docx");
```

### See Also {#see-also}

* enum [TextBoxWrapMode](../../textboxwrapmode/)
* class [TextBox](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
