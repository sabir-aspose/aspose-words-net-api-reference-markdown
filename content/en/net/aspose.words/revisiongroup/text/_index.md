---
title: "Text"
second_title: "Aspose.Words for .NET"
description: "Explore the RevisionGroup Text property to access inserted, deleted, or moved text, enhancing your document's formatting insights and editing efficiency."
type: docs
url: "/net/aspose.words/revisiongroup/text/"
source_url: "https://reference.aspose.com/words/net/aspose.words/revisiongroup/text/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:46+00:00"
---
## RevisionGroup.Text property {#revisiongrouptext-property}

Returns inserted/deleted/moved text or description of format change.

```csharp
public string Text { get; }
```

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

* class [RevisionGroup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
