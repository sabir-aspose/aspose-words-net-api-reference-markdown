---
title: "SplitOptions"
second_title: "Aspose.Words for .NET"
description: "Discover how to optimize document management with SplitterContext's SplitOptions property for efficient and flexible content splitting. Enhance your workflow today."
type: docs
url: "/net/aspose.words.lowcode/splittercontext/splitoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lowcode/splittercontext/splitoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:42:47+00:00"
---
## SplitterContext.SplitOptions property {#splittercontextsplitoptions-property}

Document split options.

```csharp
public SplitOptions SplitOptions { get; }
```

## Examples {#examples}

Shows how to split document by pages using context.

```csharp
string doc = MyDir + "Big document.docx";

SplitterContext splitterContext = new SplitterContext();
splitterContext.SplitOptions.SplitCriteria = SplitCriteria.Page;

Splitter.Create(splitterContext)
    .From(doc)
    .To(ArtifactsDir + "LowCode.SplitContextDocument.docx")
    .Execute();
```

Shows how to split document from the stream by pages using context.

```csharp
using (FileStream streamIn = new FileStream(MyDir + "Big document.docx", FileMode.Open, FileAccess.Read))
{
    SplitterContext splitterContext = new SplitterContext();
    splitterContext.SplitOptions.SplitCriteria = SplitCriteria.Page;

    List<Stream> pages = new List<Stream>();
    Splitter.Create(splitterContext)
        .From(streamIn)
        .To(pages, SaveFormat.Docx)
        .Execute();
}
```

### See Also {#see-also}

* class [SplitOptions](../../splitoptions/)
* class [SplitterContext](../)
* namespace [Aspose.Words.LowCode](../../../aspose.words.lowcode/)
* assembly [Aspose.Words](../../../)
