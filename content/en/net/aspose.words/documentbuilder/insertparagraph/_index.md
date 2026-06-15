---
title: "InsertParagraph"
second_title: "Aspose.Words for .NET"
description: "Enhance your documents effortlessly with the DocumentBuilder InsertParagraph method, allowing seamless paragraph breaks for improved readability."
type: docs
url: "/net/aspose.words/documentbuilder/insertparagraph/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbuilder/insertparagraph/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:06:02+00:00"
---
## DocumentBuilder.InsertParagraph method {#documentbuilderinsertparagraph-method}

Inserts a paragraph break into the document.

```csharp
public Paragraph InsertParagraph()
```

### Return Value {#return-value}

The paragraph node that was just inserted. It is the same node as [`CurrentParagraph`](../currentparagraph/).

## Remarks {#remarks}

Current paragraph formatting specified by the [`ParagraphFormat`](../paragraphformat/) property is used.

Breaks the current paragraph in two. After inserting the paragraph, the cursor is placed at the beginning of the new paragraph.

An exception is thrown if it is not possible to insert a paragraph break at the current cursor position.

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

* class [Paragraph](../../paragraph/)
* class [DocumentBuilder](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
