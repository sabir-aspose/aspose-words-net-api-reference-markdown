---
title: "Visible"
second_title: "Aspose.Words for .NET"
description: "Discover the ShadowFormat Visible property. Easily check if your formatting is visible, enhancing your document's appearance and clarity."
type: docs
url: "/net/aspose.words.drawing/shadowformat/visible/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shadowformat/visible/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:36+00:00"
---
## ShadowFormat.Visible property {#shadowformatvisible-property}

Returns `true` if the formatting applied to this instance is visible.

```csharp
public bool Visible { get; }
```

## Remarks {#remarks}

Unlike [`Clear`](../clear/), assigning `false` to Visible does not clear the formatting, it only hides the shape effect.

## Examples {#examples}

Shows how to work with a shadow formatting for the shape.

```csharp
Document doc = new Document(MyDir + "Shape stroke pattern border.docx");
Shape shape = (Shape)doc.GetChildNodes(NodeType.Shape, true)[0];

if (shape.ShadowFormat.Visible && shape.ShadowFormat.Type == ShadowType.Shadow2)
    shape.ShadowFormat.Type = ShadowType.Shadow7;

if (shape.ShadowFormat.Type == ShadowType.ShadowMixed)
    shape.ShadowFormat.Clear();
```

### See Also {#see-also}

* class [ShadowFormat](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
