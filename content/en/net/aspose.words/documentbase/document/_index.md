---
title: "Document"
second_title: "Aspose.Words for .NET"
description: "Explore DocumentBase properties to efficiently manage your documents. Unlock seamless access and enhance your workflow today!"
type: docs
url: "/net/aspose.words/documentbase/document/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbase/document/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:22+00:00"
---
## DocumentBase.Document property {#documentbasedocument-property}

Gets this instance.

```csharp
public override DocumentBase Document { get; }
```

## Examples {#examples}

Shows how to create simple document.

```csharp
Document doc = new Document();

// New Document objects by default come with the minimal set of nodes
// required to begin adding content such as text and shapes: a Section, a Body, and a Paragraph.
doc.AppendChild(new Section(doc))
    .AppendChild(new Body(doc))
    .AppendChild(new Paragraph(doc))
    .AppendChild(new Run(doc, "Hello world!"));
```

### See Also {#see-also}

* class [DocumentBase](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
