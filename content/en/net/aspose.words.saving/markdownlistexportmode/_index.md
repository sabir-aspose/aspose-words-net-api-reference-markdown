---
title: "MarkdownListExportMode"
second_title: "Aspose.Words for .NET"
description: "Discover how Aspose.Words' MarkdownListExportMode enum enhances list export to Markdown, ensuring precise formatting and seamless integration for your documents."
type: docs
url: "/net/aspose.words.saving/markdownlistexportmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/markdownlistexportmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:52:09+00:00"
---
## MarkdownListExportMode enumeration {#markdownlistexportmode-enumeration}

Specifies how lists are exported into Markdown.

```csharp
public enum MarkdownListExportMode
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| MarkdownSyntax | `0` | Export list items compatible with Markdown syntax. |
| PlainText | `1` | Export list items as plain text. |

## Examples {#examples}

Shows how to list items will be written to the markdown document.

```csharp
Document doc = new Document(MyDir + "List item.docx");

// Use MarkdownListExportMode.PlainText or MarkdownListExportMode.MarkdownSyntax to export list.
MarkdownSaveOptions options = new MarkdownSaveOptions { ListExportMode = markdownListExportMode };
doc.Save(ArtifactsDir + "MarkdownSaveOptions.ListExportMode.md", options);
```

### See Also {#see-also}

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
