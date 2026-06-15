---
title: "PageLayout"
second_title: "Aspose.Words for .NET"
description: "Discover the PdfSaveOptions PageLayout property to customize your PDF\u2019s layout for optimal viewing in any reader. Enhance your document's presentation!"
type: docs
url: "/net/aspose.words.saving/pdfsaveoptions/pagelayout/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfsaveoptions/pagelayout/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:56+00:00"
---
## PdfSaveOptions.PageLayout property {#pdfsaveoptionspagelayout-property}

Specifies the page layout to be used when the document is opened in a PDF reader.

```csharp
public PdfPageLayout PageLayout { get; set; }
```

## Remarks {#remarks}

The default value is SinglePage.

## Examples {#examples}

Shows how to display pages when opened in a PDF reader.

```csharp
Document doc = new Document(MyDir + "Big document.docx");

// Display the pages two at a time, with odd-numbered pages on the left.
PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.PageLayout = PdfPageLayout.TwoPageLeft;

doc.Save(ArtifactsDir + "PdfSaveOptions.PageLayout.pdf", saveOptions);
```

### See Also {#see-also}

* enum [PdfPageLayout](../../pdfpagelayout/)
* class [PdfSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
