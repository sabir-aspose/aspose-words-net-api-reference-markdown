---
title: "VerticalAnchor"
second_title: "Aspose.Words for .NET"
description: "Discover how the TextBox VerticalAnchor property enhances text alignment within shapes for improved design and readability in your projects."
type: docs
url: "/net/aspose.words.drawing/textbox/verticalanchor/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/textbox/verticalanchor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:25:33+00:00"
---
## TextBox.VerticalAnchor property {#textboxverticalanchor-property}

Specifies the vertical alignment of the text within a shape.

```csharp
public TextBoxAnchor VerticalAnchor { get; set; }
```

## Remarks {#remarks}

The default value is Top.

## Examples {#examples}

Shows how to vertically align the text contents of a text box.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertShape(ShapeType.TextBox, 200, 200);

// Set the "VerticalAnchor" property to "TextBoxAnchor.Top" to
// align the text in this text box with the top side of the shape.
// Set the "VerticalAnchor" property to "TextBoxAnchor.Middle" to
// align the text in this text box to the center of the shape.
// Set the "VerticalAnchor" property to "TextBoxAnchor.Bottom" to
// align the text in this text box to the bottom of the shape.
shape.TextBox.VerticalAnchor = verticalAnchor;

builder.MoveTo(shape.FirstParagraph);
builder.Write("Hello world!");

// The vertical aligning of text inside text boxes is available from Microsoft Word 2007 onwards.
doc.CompatibilityOptions.OptimizeFor(MsWordVersion.Word2007);
doc.Save(ArtifactsDir + "Shape.VerticalAnchor.docx");
```

### See Also {#see-also}

* enum [TextBoxAnchor](../../textboxanchor/)
* class [TextBox](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
