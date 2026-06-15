---
title: "RevisionGroup"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.RevisionGroup class, designed to efficiently manage and organize sequential Revision objects for streamlined document editing."
type: docs
url: "/net/aspose.words/revisiongroup/"
source_url: "https://reference.aspose.com/words/net/aspose.words/revisiongroup/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:44+00:00"
---
## RevisionGroup class {#revisiongroup-class}

Represents a group of sequential [`Revision`](../revision/) objects.

To learn more, visit the [Track Changes in a Document](https://docs.aspose.com/words/net/track-changes-in-a-document/) documentation article.

```csharp
public class RevisionGroup
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Author](../../aspose.words/revisiongroup/author/) { get; } | Gets the author of this revision group. |
| [RevisionType](../../aspose.words/revisiongroup/revisiontype/) { get; } | Gets the type of revisions included in this group. |
| [Text](../../aspose.words/revisiongroup/text/) { get; } | Returns inserted/deleted/moved text or description of format change. |

## Examples {#examples}

Shows how to print info about a group of revisions in a document.

```csharp
Document doc = new Document(MyDir + "Revisions.docx");

Assert.That(doc.Revisions.Groups.Count, Is.EqualTo(7));

foreach (RevisionGroup group in doc.Revisions.Groups)
{
    Console.WriteLine(
        $"Revision author: {group.Author}; Revision type: {group.RevisionType} \n\tRevision text: {group.Text}");
}
```

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
