---
title: "UnlinkFields"
second_title: "Aspose.Words for .NET"
description: "Discover the Range UnlinkFields method to effortlessly unlink fields in your document range, enhancing your workflow and document management."
type: docs
url: "/net/aspose.words/range/unlinkfields/"
source_url: "https://reference.aspose.com/words/net/aspose.words/range/unlinkfields/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:26+00:00"
---
## Range.UnlinkFields method {#rangeunlinkfields-method}

Unlinks fields in this range.

```csharp
public void UnlinkFields()
```

## Remarks {#remarks}

Replaces all the fields in this range with their most recent results.

To unlink fields in the whole document use `UnlinkFields`.

## Examples {#examples}

Shows how to unlink all fields in a range.

```csharp
Document doc = new Document(MyDir + "Linked fields.docx");

Section newSection = (Section)doc.Sections[0].Clone(true);
doc.Sections.Add(newSection);

doc.Sections[1].Range.UnlinkFields();
```

### See Also {#see-also}

* class [Range](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
