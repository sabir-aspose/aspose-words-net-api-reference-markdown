---
title: "RemoveBlankPages"
second_title: "Aspose.Words for .NET"
description: "Effortlessly enhance your documents with the RemoveBlankPages method, eliminating unwanted blank pages for a polished, professional finish."
type: docs
url: "/net/aspose.words/document/removeblankpages/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/removeblankpages/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:51+00:00"
---
## Document.RemoveBlankPages method {#documentremoveblankpages-method}

Removes blank pages from the document.

```csharp
public List<int> RemoveBlankPages()
```

### Return Value {#return-value}

List of page numbers has been considered as blank and removed.

## Remarks {#remarks}

The resulting document will not contain pages considered to be blank while other content, including numbering, headers/footers and overall layout should remain unchanged. Page is considered to be blank when body of the page have no visible content, for example, empty table having no borders will be considered as invisible and therefore page will be detected as blank.

## Examples {#examples}

Shows how to remove blank pages from the document.

```csharp
Document doc = new Document(MyDir + "Blank pages.docx");
Assert.That(doc.PageCount, Is.EqualTo(2));
doc.RemoveBlankPages();
doc.UpdatePageLayout();
Assert.That(doc.PageCount, Is.EqualTo(1));
```

### See Also {#see-also}

* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
