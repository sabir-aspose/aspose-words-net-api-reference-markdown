---
title: "WordOpenXML"
second_title: "Aspose.Words for .NET"
description: "Discover the IStructuredDocumentTag WordOpenXML property, access XML strings in FlatOpc format for enhanced document management and integration."
type: docs
url: "/net/aspose.words.markup/istructureddocumenttag/wordopenxml/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/istructureddocumenttag/wordopenxml/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:00+00:00"
---
## IStructuredDocumentTag.WordOpenXML property {#istructureddocumenttagwordopenxml-property}

Gets a string that represents the XML contained within the node in the FlatOpc format.

```csharp
public string WordOpenXML { get; }
```

## Examples {#examples}

Shows how to get XML contained within the node in the FlatOpc format.

```csharp
Document doc = new Document(MyDir + "Structured document tags.docx");

List<StructuredDocumentTag> tags = doc.GetChildNodes(NodeType.StructuredDocumentTag, true)
    .OfType<StructuredDocumentTag>().ToList();

Assert.That(tags[0].WordOpenXML
    .Contains(
        "<pkg:part pkg:name=\"/docProps/app.xml\" pkg:contentType=\"application/vnd.openxmlformats-officedocument.extended-properties+xml\">"), Is.True);
```

### See Also {#see-also}

* interface [IStructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
