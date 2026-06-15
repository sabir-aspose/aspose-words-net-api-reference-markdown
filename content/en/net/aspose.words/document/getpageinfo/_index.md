---
title: "GetPageInfo"
second_title: "Aspose.Words for .NET"
description: "Discover the GetPageInfo method to retrieve essential page size, orientation, and rendering details for optimized printing and enhanced document management."
type: docs
url: "/net/aspose.words/document/getpageinfo/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/getpageinfo/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:30+00:00"
---
## Document.GetPageInfo method {#documentgetpageinfo-method}

Gets the page size, orientation and other information about a page that might be useful for printing or rendering.

```csharp
public PageInfo GetPageInfo(int pageIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageIndex | Int32 | The 0-based page index. |

## Examples {#examples}

Shows how to check whether the page is in color or not.

```csharp
Document doc = new Document(MyDir + "Document.docx");

// Check that the first page of the document is not colored.
Assert.That(doc.GetPageInfo(0).Colored, Is.False);
```

### See Also {#see-also}

* class [PageInfo](../../../aspose.words.rendering/pageinfo/)
* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
