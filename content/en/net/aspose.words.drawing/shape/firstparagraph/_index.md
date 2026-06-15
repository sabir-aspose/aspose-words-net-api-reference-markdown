---
title: "FirstParagraph"
second_title: "Aspose.Words for .NET"
description: "Retrieve the first paragraph of a shape effortlessly. Enhance your document's layout with our easy-to-use Shape FirstParagraph feature."
type: docs
url: "/net/aspose.words.drawing/shape/firstparagraph/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shape/firstparagraph/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:45+00:00"
---
## Shape.FirstParagraph property {#shapefirstparagraph-property}

Gets the first paragraph in the shape.

```csharp
public Paragraph FirstParagraph { get; }
```

## Examples {#examples}

Shows how to create and format a text box.

```csharp
Document doc = new Document();

// Create a floating text box.
Shape textBox = new Shape(doc, ShapeType.TextBox);
textBox.WrapType = WrapType.None;
textBox.Height = 50;
textBox.Width = 200;

// Set the horizontal, and vertical alignment of the text inside the shape.
textBox.HorizontalAlignment = HorizontalAlignment.Center;
textBox.VerticalAlignment = VerticalAlignment.Top;

// Add a paragraph to the text box and add a run of text that the text box will display.
textBox.AppendChild(new Paragraph(doc));
Paragraph para = textBox.FirstParagraph;
para.ParagraphFormat.Alignment = ParagraphAlignment.Center;
Run run = new Run(doc);
run.Text = "Hello world!";
para.AppendChild(run);

doc.FirstSection.Body.FirstParagraph.AppendChild(textBox);

doc.Save(ArtifactsDir + "Shape.CreateTextBox.docx");
```

### See Also {#see-also}

* class [Paragraph](../../../aspose.words/paragraph/)
* class [Shape](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
