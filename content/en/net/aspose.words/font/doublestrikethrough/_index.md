---
title: "DoubleStrikeThrough"
second_title: "Aspose.Words for .NET"
description: "Discover the Font DoubleStrikeThrough property. Easily format text with a double strikethrough for enhanced clarity and style in your documents."
type: docs
url: "/net/aspose.words/font/doublestrikethrough/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/doublestrikethrough/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:00+00:00"
---
## Font.DoubleStrikeThrough property {#fontdoublestrikethrough-property}

True if the font is formatted as double strikethrough text.

```csharp
public bool DoubleStrikeThrough { get; set; }
```

## Examples {#examples}

Shows how to add a line strikethrough to text.

```csharp
Document doc = new Document();
Paragraph para = (Paragraph)doc.GetChild(NodeType.Paragraph, 0, true);

Run run = new Run(doc, "Text with a single-line strikethrough.");
run.Font.StrikeThrough = true;
para.AppendChild(run);

para = (Paragraph)para.ParentNode.AppendChild(new Paragraph(doc));

run = new Run(doc, "Text with a double-line strikethrough.");
run.Font.DoubleStrikeThrough = true;
para.AppendChild(run);

doc.Save(ArtifactsDir + "Font.StrikeThrough.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
