---
title: "SkipPdfImages"
second_title: "Aspose.Words for .NET"
description: "Discover PdfLoadOptions' SkipPdfImages property to control image loading in PDFs. Enhance performance by skipping images for faster document processing."
type: docs
url: "/net/aspose.words.loading/pdfloadoptions/skippdfimages/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/pdfloadoptions/skippdfimages/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:20+00:00"
---
## PdfLoadOptions.SkipPdfImages property {#pdfloadoptionsskippdfimages-property}

Gets or sets the flag indicating whether images must be skipped while loading PDF document. Default is `false`.

```csharp
public bool SkipPdfImages { get; set; }
```

## Examples {#examples}

Shows how to skip images during loading PDF files.

```csharp
PdfLoadOptions options = new PdfLoadOptions();
options.SkipPdfImages = isSkipPdfImages;
options.PageIndex = 0;
options.PageCount = 1;

Document doc = new Document(MyDir + "Images.pdf", options);
NodeCollection shapeCollection = doc.GetChildNodes(NodeType.Shape, true);

if (isSkipPdfImages)
    Assert.That(0, Is.EqualTo(shapeCollection.Count));
else
    Assert.That(0, Is.Not.EqualTo(shapeCollection.Count));
```

### See Also {#see-also}

* class [PdfLoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
