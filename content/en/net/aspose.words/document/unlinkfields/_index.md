---
title: "UnlinkFields"
second_title: "Aspose.Words for .NET"
description: "Discover how to use the UnlinkFields method to efficiently unlink fields throughout your entire document, enhancing your editing workflow."
type: docs
url: "/net/aspose.words/document/unlinkfields/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/unlinkfields/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:08+00:00"
---
## Document.UnlinkFields method {#documentunlinkfields-method}

Unlinks fields in the whole document.

```csharp
public void UnlinkFields()
```

## Remarks {#remarks}

Replaces all the fields in the whole document with their most recent results.

To unlink fields in a specific part of the document use [`UnlinkFields`](../../range/unlinkfields/).

## Examples {#examples}

Shows how to unlink all fields in the document.

```csharp
Document doc = new Document(MyDir + "Linked fields.docx");

doc.UnlinkFields();
```

### See Also {#see-also}

* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
