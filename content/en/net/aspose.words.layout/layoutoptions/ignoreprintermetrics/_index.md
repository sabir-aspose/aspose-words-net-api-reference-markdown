---
title: "IgnorePrinterMetrics"
second_title: "Aspose.Words for .NET"
description: "Discover the LayoutOptions IgnorePrinterMetrics property, control printer metrics for document layout. Optimize compatibility and enhance printing precision."
type: docs
url: "/net/aspose.words.layout/layoutoptions/ignoreprintermetrics/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/layoutoptions/ignoreprintermetrics/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:19+00:00"
---
## LayoutOptions.IgnorePrinterMetrics property {#layoutoptionsignoreprintermetrics-property}

Gets or sets indication of whether the “Use printer metrics to lay out document” compatibility option is ignored. Default is `true`.

```csharp
public bool IgnorePrinterMetrics { get; set; }
```

## Examples {#examples}

Shows how to ignore ‘Use printer metrics to lay out document’ option.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

doc.LayoutOptions.IgnorePrinterMetrics = false;

doc.Save(ArtifactsDir + "Document.IgnorePrinterMetrics.docx");
```

### See Also {#see-also}

* class [LayoutOptions](../)
* namespace [Aspose.Words.Layout](../../../aspose.words.layout/)
* assembly [Aspose.Words](../../../)
