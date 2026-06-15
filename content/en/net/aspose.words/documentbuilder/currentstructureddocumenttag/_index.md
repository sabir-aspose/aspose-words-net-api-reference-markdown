---
title: "CurrentStructuredDocumentTag"
second_title: "Aspose.Words for .NET"
description: "Discover the CurrentStructuredDocumentTag property in DocumentBuilder. Easily access the selected structured document tag for efficient document management."
type: docs
url: "/net/aspose.words/documentbuilder/currentstructureddocumenttag/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbuilder/currentstructureddocumenttag/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:36+00:00"
---
## DocumentBuilder.CurrentStructuredDocumentTag property {#documentbuildercurrentstructureddocumenttag-property}

Gets the structured document tag that is currently selected in this [`DocumentBuilder`](../).

```csharp
public StructuredDocumentTag CurrentStructuredDocumentTag { get; }
```

## Examples {#examples}

Shows how to move cursor of DocumentBuilder inside a structured document tag.

```csharp
Document doc = new Document(MyDir + "Structured document tags.docx");
DocumentBuilder builder = new DocumentBuilder(doc);

// There is a several ways to move the cursor:
// 1 -  Move to the first character of structured document tag by index.
builder.MoveToStructuredDocumentTag(1, 1);

// 2 -  Move to the first character of structured document tag by object.
StructuredDocumentTag tag = (StructuredDocumentTag)doc.GetChild(NodeType.StructuredDocumentTag, 2, true);
builder.MoveToStructuredDocumentTag(tag, 1);
builder.Write(" New text.");

Assert.That(tag.GetText().Trim(), Is.EqualTo("R New text.ichText"));

// 3 -  Move to the end of the second structured document tag.
builder.MoveToStructuredDocumentTag(1, -1);
Assert.That(builder.IsAtEndOfStructuredDocumentTag, Is.True);

// Get currently selected structured document tag.
builder.CurrentStructuredDocumentTag.Color = Color.Green;

doc.Save(ArtifactsDir + "Document.MoveToStructuredDocumentTag.docx");
```

### See Also {#see-also}

* class [StructuredDocumentTag](../../../aspose.words.markup/structureddocumenttag/)
* class [DocumentBuilder](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
