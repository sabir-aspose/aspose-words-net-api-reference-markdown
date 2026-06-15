---
title: "RightIndent"
second_title: "Aspose.Words for .NET"
description: "Discover how to easily adjust the right indent of your paragraphs with the ParagraphFormat RightIndent property. Enhance your document formatting today!"
type: docs
url: "/net/aspose.words/paragraphformat/rightindent/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraphformat/rightindent/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:55+00:00"
---
## ParagraphFormat.RightIndent property {#paragraphformatrightindent-property}

Gets or sets the value (in points) that represents the right indent for paragraph.

```csharp
public double RightIndent { get; set; }
```

## Examples {#examples}

Shows how to configure paragraph formatting to create off-center text.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Center all text that the document builder writes, and set up indents.
// The indent configuration below will create a body of text that will sit asymmetrically on the page.
// The "center" that we align the text to will be the middle of the body of text, not the middle of the page.
ParagraphFormat paragraphFormat = builder.ParagraphFormat;
paragraphFormat.Alignment = ParagraphAlignment.Center;
paragraphFormat.LeftIndent = 100;
paragraphFormat.RightIndent = 50;
paragraphFormat.SpaceAfter = 25;

builder.Writeln(
    "This paragraph demonstrates how left and right indentation affects word wrapping.");
builder.Writeln(
    "The space between the above paragraph and this one depends on the DocumentBuilder's paragraph format.");

doc.Save(ArtifactsDir + "DocumentBuilder.SetParagraphFormatting.docx");
```

### See Also {#see-also}

* class [ParagraphFormat](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
