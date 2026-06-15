---
title: "MarkdownLoadOptions"
second_title: "Aspose.Words for .NET"
description: "Discover the MarkdownLoadOptions constructor to easily initialize MarkdownLoadOptions instances for enhanced document processing and customization."
type: docs
url: "/net/aspose.words.loading/markdownloadoptions/markdownloadoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/markdownloadoptions/markdownloadoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:15+00:00"
---
## MarkdownLoadOptions constructor {#markdownloadoptions-constructor}

Initializes a new instance of [`MarkdownLoadOptions`](../) class.

```csharp
public MarkdownLoadOptions()
```

## Remarks {#remarks}

Automatically sets [`LoadFormat`](../../../aspose.words/loadformat/) to Markdown.

## Examples {#examples}

Shows how to preserve empty line while load a document.

```csharp
string mdText = $"{Environment.NewLine}Line1{Environment.NewLine}{Environment.NewLine}Line2{Environment.NewLine}{Environment.NewLine}";
using (MemoryStream stream = new MemoryStream(Encoding.UTF8.GetBytes(mdText)))
{
    MarkdownLoadOptions loadOptions = new MarkdownLoadOptions() { PreserveEmptyLines = true };
    Document doc = new Document(stream, loadOptions);

    Assert.That(doc.GetText(), Is.EqualTo("\rLine1\r\rLine2\r\f"));
}
```

### See Also {#see-also}

* class [MarkdownLoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
