---
title: "Author"
second_title: "Aspose.Words for .NET"
description: "Discover the RevisionGroup Author property to easily identify the author of each revision group, enhancing your document management efficiency."
type: docs
url: "/net/aspose.words/revisiongroup/author/"
source_url: "https://reference.aspose.com/words/net/aspose.words/revisiongroup/author/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:45+00:00"
---
## RevisionGroup.Author property {#revisiongroupauthor-property}

Gets the author of this revision group.

```csharp
public string Author { get; }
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
