---
title: "Revisions"
second_title: "Aspose.Words for .NET"
description: "Discover Range Revisions. Track and manage property changes effortlessly with our comprehensive collection of revisions for enhanced project clarity."
type: docs
url: "/net/aspose.words/range/revisions/"
source_url: "https://reference.aspose.com/words/net/aspose.words/range/revisions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:22+00:00"
---
## Range.Revisions property {#rangerevisions-property}

Gets a collection of revisions (tracked changes) that exist in this range.

```csharp
public RevisionCollection Revisions { get; }
```

## Remarks {#remarks}

The returned collection is a “live” collection, which means if you remove parts of a document that contain revisions, the deleted revisions will automatically disappear from this collection.

## Examples {#examples}

Shows how to work with revisions in range.

```csharp
Document doc = new Document(MyDir + "Revisions.docx");

Paragraph paragraph = doc.FirstSection.Body.FirstParagraph;
foreach (Revision revision in paragraph.Range.Revisions)
{
    if (revision.RevisionType == RevisionType.Deletion)
        revision.Accept();
}

// Reject the first section revisions.
doc.FirstSection.Range.Revisions.RejectAll();
```

### See Also {#see-also}

* class [RevisionCollection](../../revisioncollection/)
* class [Range](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
