---
title: "PageCount"
second_title: "Aspose.Words for .NET"
description: "Control page reading with PdfLoadOptions' PageCount property. Easily set the number of pages to read, ensuring efficient document handling."
type: docs
url: "/net/aspose.words.loading/pdfloadoptions/pagecount/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/pdfloadoptions/pagecount/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:18+00:00"
---
## PdfLoadOptions.PageCount property {#pdfloadoptionspagecount-property}

Gets or sets the number of pages to read. Default is MaxValue which means all pages of the document will be read.

```csharp
public int PageCount { get; set; }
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
