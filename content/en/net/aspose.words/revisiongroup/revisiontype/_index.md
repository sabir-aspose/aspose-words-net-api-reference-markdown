---
title: "RevisionType"
second_title: "Aspose.Words for .NET"
description: "Discover the RevisionGroup RevisionType property to easily identify and manage the types of revisions in your project. Streamline your workflow today!"
type: docs
url: "/net/aspose.words/revisiongroup/revisiontype/"
source_url: "https://reference.aspose.com/words/net/aspose.words/revisiongroup/revisiontype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:45+00:00"
---
## RevisionGroup.RevisionType property {#revisiongrouprevisiontype-property}

Gets the type of revisions included in this group.

```csharp
public RevisionType RevisionType { get; }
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

* enum [RevisionType](../../revisiontype/)
* class [RevisionGroup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
