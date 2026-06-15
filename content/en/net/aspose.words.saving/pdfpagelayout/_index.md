---
title: "PdfPageLayout"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Saving.PdfPageLayout enum for optimal PDF viewing. Customize page layouts for enhanced readability in any PDF reader."
type: docs
url: "/net/aspose.words.saving/pdfpagelayout/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfpagelayout/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:33+00:00"
---
## PdfPageLayout enumeration {#pdfpagelayout-enumeration}

Specifies the page layout to be used when the document is opened in a PDF reader.

```csharp
public enum PdfPageLayout
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| SinglePage | `0` | Display one page at a time. |
| OneColumn | `1` | Display the pages in one column. |
| TwoColumnLeft | `2` | Display the pages in two columns, with odd-numbered pages on the left. |
| TwoColumnRight | `3` | Display the pages in two columns, with odd-numbered pages on the right. |
| TwoPageLeft | `4` | Display the pages two at a time, with odd-numbered pages on the left. |
| TwoPageRight | `5` | Display the pages two at a time, with odd-numbered pages on the right. |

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

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
