---
title: "CompressionLevel"
second_title: "Aspose.Words for .NET"
description: "Discover the XlsxSaveOptions CompressionLevel property to optimize document saving with customizable compression settings for efficient file management."
type: docs
url: "/net/aspose.words.saving/xlsxsaveoptions/compressionlevel/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/xlsxsaveoptions/compressionlevel/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:55:19+00:00"
---
## XlsxSaveOptions.CompressionLevel property {#xlsxsaveoptionscompressionlevel-property}

Specifies the compression level used to save document. The default value is Normal.

```csharp
public CompressionLevel CompressionLevel { get; set; }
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

* enum [CompressionLevel](../../compressionlevel/)
* class [XlsxSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
