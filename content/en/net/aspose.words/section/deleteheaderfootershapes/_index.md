---
title: "DeleteHeaderFooterShapes"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove all drawing shapes from section headers and footers with the DeleteHeaderFooterShapes method for cleaner document presentation."
type: docs
url: "/net/aspose.words/section/deleteheaderfootershapes/"
source_url: "https://reference.aspose.com/words/net/aspose.words/section/deleteheaderfootershapes/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:08+00:00"
---
## Section.DeleteHeaderFooterShapes method {#sectiondeleteheaderfootershapes-method}

Deletes all shapes (drawing objects) from the headers and footers of this section.

```csharp
public void DeleteHeaderFooterShapes()
```

## Examples {#examples}

Shows how to remove all shapes from all headers footers in a section.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Create a primary header with a shape.
builder.MoveToHeaderFooter(HeaderFooterType.HeaderPrimary);
builder.InsertShape(ShapeType.Rectangle, 100, 100);

// Create a primary footer with an image.
builder.MoveToHeaderFooter(HeaderFooterType.FooterPrimary);
builder.InsertImage(ImageDir + "Logo icon.ico");

Assert.That(doc.FirstSection.HeadersFooters[HeaderFooterType.HeaderPrimary].GetChildNodes(NodeType.Shape, true).Count, Is.EqualTo(1));
Assert.That(doc.FirstSection.HeadersFooters[HeaderFooterType.FooterPrimary].GetChildNodes(NodeType.Shape, true).Count, Is.EqualTo(1));

// Remove all shapes from the headers and footers in the first section.
doc.FirstSection.DeleteHeaderFooterShapes();

Assert.That(doc.FirstSection.HeadersFooters[HeaderFooterType.HeaderPrimary].GetChildNodes(NodeType.Shape, true).Count, Is.EqualTo(0));
Assert.That(doc.FirstSection.HeadersFooters[HeaderFooterType.FooterPrimary].GetChildNodes(NodeType.Shape, true).Count, Is.EqualTo(0));
```

### See Also {#see-also}

* class [Section](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
