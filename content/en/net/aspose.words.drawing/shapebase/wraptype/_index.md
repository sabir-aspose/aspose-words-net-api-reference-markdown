---
title: "WrapType"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase WrapType property, control inline or floating shapes and customize text wrapping for enhanced layout flexibility."
type: docs
url: "/net/aspose.words.drawing/shapebase/wraptype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/wraptype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:24:07+00:00"
---
## ShapeBase.WrapType property {#shapebasewraptype-property}

Defines whether the shape is inline or floating. For floating shapes defines the wrapping mode for text around the shape.

```csharp
public WrapType WrapType { get; set; }
```

## Remarks {#remarks}

The default value is None.

Has effect only for top level shapes.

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

* enum [WrapType](../../wraptype/)
* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
