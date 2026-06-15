---
title: "WordOpenXMLMinimal"
second_title: "Aspose.Words for .NET"
description: "Discover the StructuredDocumentTag WordOpenXMLMinimal property, which provides a clean XML string in FlatOpc format, excluding non-content elements for streamlined document processing."
type: docs
url: "/net/aspose.words.markup/structureddocumenttag/wordopenxmlminimal/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttag/wordopenxmlminimal/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:49+00:00"
---
## StructuredDocumentTag.WordOpenXMLMinimal property {#structureddocumenttagwordopenxmlminimal-property}

Gets a string that represents the XML contained within the node in the FlatOpc format. Unlike the [`WordOpenXML`](../wordopenxml/) property, this method generates a stripped-down document that excludes any non-content-related parts.

```csharp
public string WordOpenXMLMinimal { get; }
```

## Examples {#examples}

Shows how to work with styles for content control elements.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Below are two ways to apply a style from the document to a structured document tag.
// 1 -  Apply a style object from the document's style collection:
Style quoteStyle = doc.Styles[StyleIdentifier.Quote];
StructuredDocumentTag sdtPlainText =
    new StructuredDocumentTag(doc, SdtType.PlainText, MarkupLevel.Inline) { Style = quoteStyle };

// 2 -  Reference a style in the document by name:
StructuredDocumentTag sdtRichText =
    new StructuredDocumentTag(doc, SdtType.RichText, MarkupLevel.Inline) { StyleName = "Quote" };

builder.InsertNode(sdtPlainText);
builder.InsertNode(sdtRichText);

Assert.That(sdtPlainText.NodeType, Is.EqualTo(NodeType.StructuredDocumentTag));

NodeCollection tags = doc.GetChildNodes(NodeType.StructuredDocumentTag, true);

foreach (Node node in tags)
{
    StructuredDocumentTag sdt = (StructuredDocumentTag)node;

    Console.WriteLine(sdt.WordOpenXMLMinimal);

    Assert.That(sdt.Style.StyleIdentifier, Is.EqualTo(StyleIdentifier.Quote));
    Assert.That(sdt.StyleName, Is.EqualTo("Quote"));
}
```

### See Also {#see-also}

* class [StructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
