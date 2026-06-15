---
title: "GetRawData"
second_title: "Aspose.Words for .NET"
description: "Discover OleFormat's GetRawData method to easily retrieve OLE object raw data, enhancing your data management and integration capabilities."
type: docs
url: "/net/aspose.words.drawing/oleformat/getrawdata/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/oleformat/getrawdata/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:12+00:00"
---
## OleFormat.GetRawData method {#oleformatgetrawdata-method}

Gets OLE object raw data.

```csharp
public byte[] GetRawData()
```

## Examples {#examples}

Shows how to access the raw data of an embedded OLE object.

```csharp
Document doc = new Document(MyDir + "OLE objects.docx");

foreach (Shape shape in doc.GetChildNodes(NodeType.Shape, true))
{
    OleFormat oleFormat = shape.OleFormat;
    if (oleFormat != null)
    {
        Console.WriteLine($"This is {(oleFormat.IsLink ? "a linked" : "an embedded")} object");
        byte[] oleRawData = oleFormat.GetRawData();

        Assert.That(oleRawData.Length, Is.EqualTo(24576));
    }
}
```

### See Also {#see-also}

* class [OleFormat](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
