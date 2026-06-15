---
title: "ListExportMode"
second_title: "Aspose.Words for .NET"
description: "Discover the ListExportMode property of MarkdownSaveOptions, which controls how list items are output. Optimize your files with flexible MarkdownSyntax!"
type: docs
url: "/net/aspose.words.saving/markdownsaveoptions/listexportmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/markdownsaveoptions/listexportmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:52:20+00:00"
---
## MarkdownSaveOptions.ListExportMode property {#markdownsaveoptionslistexportmode-property}

Specifies how list items will be written to the output file. Default value is MarkdownSyntax.

```csharp
public MarkdownListExportMode ListExportMode { get; set; }
```

## Remarks {#remarks}

When this property is set to PlainText all list labels are updated using [`UpdateListLabels`](../../../aspose.words/document/updatelistlabels/) and exported with their actual values. Such lists can be non-compatible with Markdown format and will be recognized as plain text upon importing in this case.

When this property is set to MarkdownSyntax, writer tries to export list items in manner that allows to numerate list items in automatic mode by Markdown.

## Examples {#examples}

Shows how to list items will be written to the markdown document.

```csharp
Document doc = new Document(MyDir + "List item.docx");

// Use MarkdownListExportMode.PlainText or MarkdownListExportMode.MarkdownSyntax to export list.
MarkdownSaveOptions options = new MarkdownSaveOptions { ListExportMode = markdownListExportMode };
doc.Save(ArtifactsDir + "MarkdownSaveOptions.ListExportMode.md", options);
```

### See Also {#see-also}

* enum [MarkdownListExportMode](../../markdownlistexportmode/)
* class [MarkdownSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
