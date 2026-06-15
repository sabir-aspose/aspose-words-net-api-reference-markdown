---
title: "PageIndex"
second_title: "Aspose.Words for .NET"
description: "Discover PdfLoadOptions PageIndex. Easily set the starting page index for PDF reading with this flexible property. Optimize your PDF handling today!"
type: docs
url: "/net/aspose.words.loading/pdfloadoptions/pageindex/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/pdfloadoptions/pageindex/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:19+00:00"
---
## PdfLoadOptions.PageIndex property {#pdfloadoptionspageindex-property}

Gets or sets the 0-based index of the first page to read. Default is 0.

```csharp
public int PageIndex { get; set; }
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
