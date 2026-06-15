---
title: "StructuredDocumentTagRangeEnd"
second_title: "Aspose.Words for .NET"
description: "Discover the StructuredDocumentTagRangeEnd constructor\u2014efficiently initialize document tag ranges for enhanced content management and seamless integration."
type: docs
url: "/net/aspose.words.markup/structureddocumenttagrangeend/structureddocumenttagrangeend/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttagrangeend/structureddocumenttagrangeend/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:46:00+00:00"
---
## StructuredDocumentTagRangeEnd constructor {#structureddocumenttagrangeend-constructor}

Initializes a new instance of the **Structured document tag range end** class.

```csharp
public StructuredDocumentTagRangeEnd(DocumentBase doc, int id)
```

| Parameter | Type | Description |
| --- | --- | --- |
| doc | DocumentBase | The owner document. |
| id | Int32 | Identifier of the corresponding structured document tag range start. |

## Examples {#examples}

Shows how to create/remove structured document tag and its content.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln("StructuredDocumentTag element");

StructuredDocumentTagRangeStart rangeStart = InsertStructuredDocumentTagRanges(doc);

// Removes ranged structured document tag, but keeps content inside.
rangeStart.RemoveSelfOnly();

rangeStart = (StructuredDocumentTagRangeStart)doc.GetChild(
    NodeType.StructuredDocumentTagRangeStart, 0, false);
Assert.That(rangeStart, Is.EqualTo(null));

StructuredDocumentTagRangeEnd rangeEnd = (StructuredDocumentTagRangeEnd)doc.GetChild(
    NodeType.StructuredDocumentTagRangeEnd, 0, false);

Assert.That(rangeEnd, Is.EqualTo(null));
Assert.That(doc.GetText().Trim(), Is.EqualTo("StructuredDocumentTag element"));

rangeStart = InsertStructuredDocumentTagRanges(doc);

Node paragraphNode = rangeStart.LastOrDefault();
Assert.That(paragraphNode?.GetText().Trim(), Is.EqualTo("StructuredDocumentTag element"));

// Removes ranged structured document tag and content inside.
rangeStart.RemoveAllChildren();

paragraphNode = rangeStart.LastOrDefault();
Assert.That(paragraphNode?.GetText(), Is.EqualTo(null));
```

Shows how to create/remove structured document tag and its content (InsertStructuredDocumentTagRanges).

```csharp
public StructuredDocumentTagRangeStart InsertStructuredDocumentTagRanges(Document doc)
{
    StructuredDocumentTagRangeStart rangeStart = new StructuredDocumentTagRangeStart(doc, SdtType.PlainText);
    StructuredDocumentTagRangeEnd rangeEnd = new StructuredDocumentTagRangeEnd(doc, rangeStart.Id);

    doc.FirstSection.Body.InsertBefore(rangeStart, doc.FirstSection.Body.FirstParagraph);
    doc.LastSection.Body.InsertAfter(rangeEnd, doc.FirstSection.Body.FirstParagraph);

    return rangeStart;
}
```

### See Also {#see-also}

* class [DocumentBase](../../../aspose.words/documentbase/)
* class [StructuredDocumentTagRangeEnd](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
