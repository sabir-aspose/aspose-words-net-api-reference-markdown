---
title: "ImportUnderlineFormatting"
second_title: "Aspose.Words for .NET"
description: "Discover the MarkdownLoadOptions ImportUnderlineFormatting property. Control underline text formatting with a simple boolean setting. Enhance your Markdown experience!"
type: docs
url: "/net/aspose.words.loading/markdownloadoptions/importunderlineformatting/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/markdownloadoptions/importunderlineformatting/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:14+00:00"
---
## MarkdownLoadOptions.ImportUnderlineFormatting property {#markdownloadoptionsimportunderlineformatting-property}

Gets or sets a boolean value indicating either to recognize a sequence of two plus characters “++” as underline text formatting. The default value is `false`.

```csharp
public bool ImportUnderlineFormatting { get; set; }
```

## Examples {#examples}

Shows how to recognize plus characters “++” as underline text formatting.

```csharp
using (MemoryStream stream = new MemoryStream(Encoding.ASCII.GetBytes("++12 and B++")))
{
    MarkdownLoadOptions loadOptions = new MarkdownLoadOptions() { ImportUnderlineFormatting = true };
    Document doc = new Document(stream, loadOptions);

    Paragraph para = (Paragraph)doc.GetChild(NodeType.Paragraph, 0, true);
    Assert.That(para.Runs[0].Font.Underline, Is.EqualTo(Underline.Single));

    loadOptions = new MarkdownLoadOptions() { ImportUnderlineFormatting = false };
    doc = new Document(stream, loadOptions);

    para = (Paragraph)doc.GetChild(NodeType.Paragraph, 0, true);
    Assert.That(para.Runs[0].Font.Underline, Is.EqualTo(Underline.None));
}
```

### See Also {#see-also}

* class [MarkdownLoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
