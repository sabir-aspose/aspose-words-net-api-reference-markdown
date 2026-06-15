---
title: "Accept"
second_title: "Aspose.Words for .NET"
description: "Explore the StructuredDocumentTagRangeEnd Accept method. Enhance your document processing by efficiently managing visitor interactions."
type: docs
url: "/net/aspose.words.markup/structureddocumenttagrangeend/accept/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttagrangeend/accept/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:58+00:00"
---
## StructuredDocumentTagRangeEnd.Accept method {#structureddocumenttagrangeendaccept-method}

Accepts a visitor.

```csharp
public override bool Accept(DocumentVisitor visitor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| visitor | DocumentVisitor | The visitor that will visit the nodes. |

### Return Value {#return-value}

True if all nodes were visited; false if [`DocumentVisitor`](../../../aspose.words/documentvisitor/) stopped the operation before visiting all nodes.

## Remarks {#remarks}

Enumerates over this node and all of its children. Each node calls a corresponding method on [`DocumentVisitor`](../../../aspose.words/documentvisitor/).

For more info see the Visitor design pattern.

### See Also {#see-also}

* class [DocumentVisitor](../../../aspose.words/documentvisitor/)
* class [StructuredDocumentTagRangeEnd](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
