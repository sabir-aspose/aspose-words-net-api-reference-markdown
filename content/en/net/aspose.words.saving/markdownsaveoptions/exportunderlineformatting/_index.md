---
title: "ExportUnderlineFormatting"
second_title: "Aspose.Words for .NET"
description: "Discover how the MarkdownSaveOptions ExportUnderlineFormatting property enhances your text export. Control underline formatting easily with this boolean setting."
type: docs
url: "/net/aspose.words.saving/markdownsaveoptions/exportunderlineformatting/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/markdownsaveoptions/exportunderlineformatting/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:52:13+00:00"
---
## MarkdownSaveOptions.ExportUnderlineFormatting property {#markdownsaveoptionsexportunderlineformatting-property}

Gets or sets a boolean value indicating either to export underline text formatting as sequence of two plus characters “++”. The default value is `false`.

```csharp
public bool ExportUnderlineFormatting { get; set; }
```

## Examples {#examples}

Shows how to export underline formatting as ++.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Underline = Underline.Single;
builder.Write("Lorem ipsum. Dolor sit amet.");

MarkdownSaveOptions saveOptions = new MarkdownSaveOptions() { ExportUnderlineFormatting = true };
doc.Save(ArtifactsDir + "MarkdownSaveOptions.ExportUnderlineFormatting.md", saveOptions);
```

### See Also {#see-also}

* class [MarkdownSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
