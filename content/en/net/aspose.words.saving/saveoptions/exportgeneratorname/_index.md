---
title: "ExportGeneratorName"
second_title: "Aspose.Words for .NET"
description: "Enhance your documents with the SaveOptions ExportGeneratorName property. Embed Aspose.Words name and version for better traceability. Default, true."
type: docs
url: "/net/aspose.words.saving/saveoptions/exportgeneratorname/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/saveoptions/exportgeneratorname/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:24+00:00"
---
## SaveOptions.ExportGeneratorName property {#saveoptionsexportgeneratorname-property}

When `true`, causes the name and version of Aspose.Words to be embedded into produced files. Default value is `true`.

```csharp
public bool ExportGeneratorName { get; set; }
```

## Examples {#examples}

Shows how to disable adding name and version of Aspose.Words into produced files.

```csharp
Document doc = new Document();

// Use https://docs.aspose.com/words/net/generator-or-producer-name-included-in-output-documents/ to know how to check the result.
OoxmlSaveOptions saveOptions = new OoxmlSaveOptions { ExportGeneratorName = false };

doc.Save(ArtifactsDir + "OoxmlSaveOptions.ExportGeneratorName.docx", saveOptions);
```

### See Also {#see-also}

* class [SaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
