---
title: "Count"
second_title: "Aspose.Words for .NET"
description: "Discover the Count property of RevisionGroupCollection. Easily retrieve the total number of revision groups, enhancing your data management efficiency."
type: docs
url: "/net/aspose.words/revisiongroupcollection/count/"
source_url: "https://reference.aspose.com/words/net/aspose.words/revisiongroupcollection/count/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:48+00:00"
---
## RevisionGroupCollection.Count property {#revisiongroupcollectioncount-property}

Returns the number of revision groups in the collection.

```csharp
public int Count { get; }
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

* class [RevisionGroupCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
