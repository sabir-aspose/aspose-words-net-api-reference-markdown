---
title: "Accept"
second_title: "Aspose.Words for .NET"
description: "Discover how the StructuredDocumentTagRangeStart Accept method enhances document processing by effectively accepting visitors for seamless integration."
type: docs
url: "/net/aspose.words.markup/structureddocumenttagrangestart/accept/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttagrangestart/accept/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:46:02+00:00"
---
## StructuredDocumentTagRangeStart.Accept method {#structureddocumenttagrangestartaccept-method}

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
* class [StructuredDocumentTagRangeStart](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
