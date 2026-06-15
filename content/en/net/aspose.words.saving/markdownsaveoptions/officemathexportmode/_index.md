---
title: "OfficeMathExportMode"
second_title: "Aspose.Words for .NET"
description: "Discover the MarkdownSaveOptions OfficeMathExportMode property to customize OfficeMath output. Optimize your files with flexible export settings!"
type: docs
url: "/net/aspose.words.saving/markdownsaveoptions/officemathexportmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/markdownsaveoptions/officemathexportmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:52:21+00:00"
---
## MarkdownSaveOptions.OfficeMathExportMode property {#markdownsaveoptionsofficemathexportmode-property}

Specifies how OfficeMath will be written to the output file. Default value is Text.

```csharp
public MarkdownOfficeMathExportMode OfficeMathExportMode { get; set; }
```

## Examples {#examples}

Shows how OfficeMath will be written to the document.

```csharp
Document doc = new Document(MyDir + "Office math.docx");

MarkdownSaveOptions saveOptions = new MarkdownSaveOptions();
saveOptions.OfficeMathExportMode = MarkdownOfficeMathExportMode.Image;

doc.Save(ArtifactsDir + "MarkdownSaveOptions.OfficeMathExportMode.md", saveOptions);
```

Shows how to export OfficeMath object as Latex.

```csharp
Document doc = new Document(MyDir + "Office math.docx");

MarkdownSaveOptions saveOptions = new MarkdownSaveOptions();
saveOptions.OfficeMathExportMode = MarkdownOfficeMathExportMode.Latex;

doc.Save(ArtifactsDir + "MarkdownSaveOptions.ExportOfficeMathAsLatex.md", saveOptions);
```

Shows how to export OfficeMath object as MarkItDown.

```csharp
Document doc = new Document(MyDir + "Office math.docx");

MarkdownSaveOptions saveOptions = new MarkdownSaveOptions();
saveOptions.OfficeMathExportMode = MarkdownOfficeMathExportMode.MarkItDown;

doc.Save(ArtifactsDir + "MarkdownSaveOptions.ExportOfficeMathAsMarkItDown.md", saveOptions);
```

### See Also {#see-also}

* enum [MarkdownOfficeMathExportMode](../../markdownofficemathexportmode/)
* class [MarkdownSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
