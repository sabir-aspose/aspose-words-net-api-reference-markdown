---
title: "ComHelper"
second_title: "Aspose.Words for .NET"
description: "Discover ComHelper, the powerful constructor that effortlessly initializes new class instances, enhancing your programming efficiency and productivity."
type: docs
url: "/net/aspose.words/comhelper/comhelper/"
source_url: "https://reference.aspose.com/words/net/aspose.words/comhelper/comhelper/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:13+00:00"
---
## ComHelper constructor {#comhelper-constructor}

Initializes a new instance of this class.

```csharp
public ComHelper()
```

## Examples {#examples}

Shows how to open documents using the ComHelper class.

```csharp
// The ComHelper class allows us to load documents from within COM clients.
ComHelper comHelper = new ComHelper();

// 1 -  Using a local system filename:
Document doc = comHelper.Open(MyDir + "Document.docx");

Assert.That(doc.GetText().Trim(), Is.EqualTo("Hello World!\r\rHello Word!\r\r\rHello World!"));

// 2 -  From a stream:
using (FileStream stream = new FileStream(MyDir + "Document.docx", FileMode.Open))
{
    doc = comHelper.Open(stream);

    Assert.That(doc.GetText().Trim(), Is.EqualTo("Hello World!\r\rHello Word!\r\r\rHello World!"));
}
```

### See Also {#see-also}

* class [ComHelper](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
