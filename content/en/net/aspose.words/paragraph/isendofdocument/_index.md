---
title: "IsEndOfDocument"
second_title: "Aspose.Words for .NET"
description: "Discover the IsEndOfDocument property for paragraphs. Learn how to identify the last paragraph in your document's final section for effective formatting."
type: docs
url: "/net/aspose.words/paragraph/isendofdocument/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraph/isendofdocument/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:09+00:00"
---
## Paragraph.IsEndOfDocument property {#paragraphisendofdocument-property}

True if this paragraph is the last paragraph in the last section of the document.

```csharp
public bool IsEndOfDocument { get; }
```

## Examples {#examples}

Shows how to insert a paragraph into the document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Font font = builder.Font;
font.Size = 16;
font.Bold = true;
font.Color = Color.Blue;
font.Name = "Arial";
font.Underline = Underline.Dash;

ParagraphFormat paragraphFormat = builder.ParagraphFormat;
paragraphFormat.FirstLineIndent = 8;
paragraphFormat.Alignment = ParagraphAlignment.Justify;
paragraphFormat.AddSpaceBetweenFarEastAndAlpha = true;
paragraphFormat.AddSpaceBetweenFarEastAndDigit = true;
paragraphFormat.KeepTogether = true;

// The "Writeln" method ends the paragraph after appending text
// and then starts a new line, adding a new paragraph.
builder.Writeln("Hello world!");

Assert.That(builder.CurrentParagraph.IsEndOfDocument, Is.True);
```

### See Also {#see-also}

* class [Paragraph](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
