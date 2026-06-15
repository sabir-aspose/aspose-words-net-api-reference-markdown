---
title: "SaveFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the XlsxSaveOptions SaveFormat property to effortlessly save documents in Xlsx format, ensuring compatibility and quality for your files."
type: docs
url: "/net/aspose.words.saving/xlsxsaveoptions/saveformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/xlsxsaveoptions/saveformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:55:21+00:00"
---
## XlsxSaveOptions.SaveFormat property {#xlsxsaveoptionssaveformat-property}

Specifies the format in which the document will be saved if this save options object is used. Can only be Xlsx.

```csharp
public override SaveFormat SaveFormat { get; set; }
```

## Examples {#examples}

Shows how to compress XLSX document.

```csharp
Document doc = new Document(MyDir + "Shape with linked chart.docx");

XlsxSaveOptions xlsxSaveOptions = new XlsxSaveOptions();
xlsxSaveOptions.CompressionLevel = CompressionLevel.Maximum;
xlsxSaveOptions.SaveFormat = SaveFormat.Xlsx;

doc.Save(ArtifactsDir + "XlsxSaveOptions.CompressXlsx.xlsx", xlsxSaveOptions);
```

### See Also {#see-also}

* enum [SaveFormat](../../../aspose.words/saveformat/)
* class [XlsxSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
