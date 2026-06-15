---
title: "TextBox"
second_title: "Aspose.Words for .NET"
description: "Customize your Shape TextBox properties to enhance text display and improve visual appeal in your designs. Unlock creative potential today!"
type: docs
url: "/net/aspose.words.drawing/shape/textbox/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shape/textbox/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:59+00:00"
---
## Shape.TextBox property {#shapetextbox-property}

Defines attributes that specify how text is displayed in a shape.

```csharp
public TextBox TextBox { get; }
```

## Examples {#examples}

Shows how to set the orientation of text inside a text box.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape textBoxShape = builder.InsertShape(ShapeType.TextBox, 150, 100);
TextBox textBox = textBoxShape.TextBox;

// Move the document builder to inside the TextBox and add text.
builder.MoveTo(textBoxShape.LastParagraph);
builder.Writeln("Hello world!");
builder.Write("Hello again!");

// Set the "LayoutFlow" property to set an orientation for the text contents of this text box.
textBox.LayoutFlow = layoutFlow;

doc.Save(ArtifactsDir + "Shape.TextBoxLayoutFlow.docx");
```

### See Also {#see-also}

* class [TextBox](../../textbox/)
* class [Shape](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
