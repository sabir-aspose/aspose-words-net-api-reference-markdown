---
title: "OfficeMathExportMode"
second_title: "Aspose.Words for .NET"
description: "Control how OfficeMath is written in TXT output with OfficeMathExportMode for consistent formatting and clear mathematical content."
type: docs
url: "/net/aspose.words.saving/txtsaveoptions/officemathexportmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/txtsaveoptions/officemathexportmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:58+00:00"
---
## TxtSaveOptions.OfficeMathExportMode property {#txtsaveoptionsofficemathexportmode-property}

Specifies how OfficeMath will be written to the output file. Default value is Text.

```csharp
public TxtOfficeMathExportMode OfficeMathExportMode { get; set; }
```

## Examples {#examples}

Shows how to export OfficeMath object as Latex in TXT.

```csharp
Document doc = new Document(MyDir + "Office math.docx");

TxtSaveOptions saveOptions = new TxtSaveOptions();
saveOptions.OfficeMathExportMode = TxtOfficeMathExportMode.Latex;

doc.Save(ArtifactsDir + "TxtSaveOptions.ExportOfficeMathAsLatexToText.txt", saveOptions);
```

### See Also {#see-also}

* enum [TxtOfficeMathExportMode](../../txtofficemathexportmode/)
* class [TxtSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
