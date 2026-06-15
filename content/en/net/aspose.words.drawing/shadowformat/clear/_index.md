---
title: "Clear"
second_title: "Aspose.Words for .NET"
description: "Effortlessly reset your shadow format with the ShadowFormat Clear method. Enhance your design with a clean slate today!"
type: docs
url: "/net/aspose.words.drawing/shadowformat/clear/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shadowformat/clear/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:33+00:00"
---
## ShadowFormat.Clear method {#shadowformatclear-method}

Clears shadow format.

```csharp
public void Clear()
```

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
