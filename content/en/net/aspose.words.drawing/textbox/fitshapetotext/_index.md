---
title: "FitShapeToText"
second_title: "Aspose.Words for .NET"
description: "Discover how the FitShapeToText property in Microsoft Word automatically adjusts shapes to perfectly fit your text, enhancing document presentation."
type: docs
url: "/net/aspose.words.drawing/textbox/fitshapetotext/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/textbox/fitshapetotext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:25:18+00:00"
---
## TextBox.FitShapeToText property {#textboxfitshapetotext-property}

Determines whether Microsoft Word will grow the shape to fit text.

```csharp
public bool FitShapeToText { get; set; }
```

## Remarks {#remarks}

The default value is `false`.

## Examples {#examples}

Shows how to get a text box to resize itself to fit its contents tightly.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape textBoxShape = builder.InsertShape(ShapeType.TextBox, 150, 100);
TextBox textBox = textBoxShape.TextBox;

// Apply these values to both these members to get the parent shape to fit
// tightly around the text contents, ignoring the dimensions we have set.
textBox.FitShapeToText = true;
textBox.TextBoxWrapMode = TextBoxWrapMode.None;

builder.MoveTo(textBoxShape.LastParagraph);
builder.Write("Text fit tightly inside textbox.");

doc.Save(ArtifactsDir + "Shape.TextBoxFitShapeToText.docx");
```

### See Also {#see-also}

* class [TextBox](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
