---
title: "TxtOfficeMathExportMode"
second_title: "Aspose.Words for .NET"
description: "TxtOfficeMathExportMode lets you choose how Word OfficeMath equations are exported to text for better accuracy and readability."
type: docs
url: "/net/aspose.words.saving/txtofficemathexportmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/txtofficemathexportmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:54+00:00"
---
## TxtOfficeMathExportMode enumeration {#txtofficemathexportmode-enumeration}

Specifies how Aspose.Words exports OfficeMath to Text.

```csharp
public enum TxtOfficeMathExportMode
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Text | `0` | Export OfficeMath as plain text. |
| Latex | `3` | Export OfficeMath as LaTeX. |

## Examples {#examples}

Shows how to export OfficeMath object as Latex in TXT.

```csharp
Document doc = new Document(MyDir + "Office math.docx");

TxtSaveOptions saveOptions = new TxtSaveOptions();
saveOptions.OfficeMathExportMode = TxtOfficeMathExportMode.Latex;

doc.Save(ArtifactsDir + "TxtSaveOptions.ExportOfficeMathAsLatexToText.txt", saveOptions);
```

### See Also {#see-also}

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
